# Issue #118 — bug: wide-range /api/metrics queries pin the event loop for 15–90s

**Plan task:** — (unphased) · **Phase:** — (unphased) · **PR(s):** #120 · **Closed:** 2026-07-24 · [GitHub issue #118](https://github.com/foyzulkarim/claude-lens/issues/118)

Series-mode `/api/metrics` queries over wide date ranges burned 15–90s of **synchronous** event-loop
time, head-of-line-blocking every concurrent request — the user-visible "stale data for 15–30s on
page navigation" freeze reported against the live `npx` deployment. The cause was the
`measure × group × bucket` triple loop in `computeSeriesForRange`: every cell called `scopeFor`,
which re-filtered `group.calls`, **all** turns, and **all** sessions and re-ran `Date.parse` on the
same timestamps, giving `O(measures × groups × buckets × (calls + turns + sessions))` — doubled by
`compare: "previous-period"`. Found while diagnosing the #P5-1 benchmark's blind spot: ingest and
the other endpoints were already fast, and the benchmark never exercised these query shapes.

The fix inverts the loop into `buildCellScopes` — a single pass that parses each call/turn/session
once, matches it to its group(s), and drops it into its `(group, bucket)` cell, leaving the read
loop to only format points. Dense empty cells resolve to a shared frozen `EMPTY_SCOPE`,
byte-for-byte identical to the old empty-`scopeFor` result; `scopeFor` survives as a range+group-only
builder for the distribution `null`-bucket path. No shared-contract, parser, store, route, or client
change, and the engine stays single-threaded per architecture §5.7 (result cache and worker thread
both explicitly deferred — ARCH decision A5).

## Docs

- [Architecture](ARCH-118-event-loop-metrics) — single-pass series-metrics inversion (Phase 2 ARCH doc)
- [Review](CODE-REVIEW-PIPELINE-118-event-loop-metrics) — pipeline review of PR #120 (`fix/118/event-loop-metrics` → `main`), including the re-review delta

## Outcome

`O(M×G×B×(C+T+S))` collapses to `O(C + T×G + S×G)`: the two repro shapes went 28.8s → **0.04s** and
91.5s → **0.05s** (~1,800×) on a corpus larger than the original repro — well inside the #P5-1 100ms
query target. Equivalence was the real risk (the engine is the single source for every chart), so 6
hand-computed tests were written green against the **old** engine first, pinning multi-group ×
multi-bucket placement, the empty-cell 0-vs-`null` contract, per-record bucketing of turns and
sessions, tool fan-out under bucketing, and dense hour-grain density. `bench:ingest` now times both
wide-range shapes so the path regresses loudly, with the numbers recorded in the plan's benchmark
log. Review verdict ⚠️ PASS WITH FINDINGS (no must-fix) → **✅ PASS** after all should-fix Mediums
and actionable Lows were fixed in-branch; `npm run verify` green at 1,633 tests. One optimization
(turn/session group-key indexing) was intentionally deferred as unwarranted, and confirming the
committed plan-log latencies from a real `bench:ingest` run remains a manual check.
