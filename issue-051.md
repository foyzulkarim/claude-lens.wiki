# Issue #51 — #P5-1 — Performance pass

**Plan task:** #P5-1 · **Phase:** 5 · **PR(s):** #117 · **Closed:** 2026-07-23 · [GitHub issue #51](https://github.com/foyzulkarim/claude-lens/issues/51)

Measured cold/warm boot and RSS on a large, real `~/.claude/projects` history (~128 sessions / 5,541
calls / 83 MB of transcripts) against the #P2-7 baseline, verified the warm-cache hit, and recorded
the numbers in the plan's benchmark log — profiling only if the targets were missed. All four
success criteria cleared on the first pass, so **no profiling or production-code changes were
needed**: cold boot **0.29s** (< 1s), warm boot **0.06s** (< 100ms), RSS **230.6MB** (< 500MB), and
warm/cold ratio **0.20×** confirming the cache is real. The single-threaded ingest model was
confirmed sufficient per architecture §5.7 — no worker pool introduced.

The only code touched was tooling: `server/ingest/benchmark.ts` gained a **data-size column** (total
transcript-JSONL bytes, excluding cost/turn-boundary sidecars, via the shared `classifyPath`
classifier), a **`--roots <path>` flag** (through a shared `parseRootsFlag`/`argv.ts` helper that
`cli.ts` also adopts so the two can't drift), and a ready-to-paste Markdown output row. The #P5-1 row
and checkbox in `specs/claude-lens-plan.md` were filled/flipped.

## Docs

- [Review](CODE-REVIEW-PR-117) — general review of PR #117 (`perf/51/performance-pass` → `main`),
  4 sub-checks; the round-2 fixes are recorded in the PR body

## Outcome

Shipped in PR #117. All four target bands cleared with no production-code change — the exercise
recorded the numbers, confirmed the warm-cache trick, and left a benchmark row for the next person as
the corpus grows. Review verdict **⚠️ APPROVE WITH COMMENTS** (0 Critical, 0 High, 2 Medium, 6 Low) →
**✅ APPROVE** after all 7 findings were addressed in the round-2 commit; `npm run verify` green
(typecheck + lint + format + 1,624 tests). §5.7 follow-up: revisit this row only if a future corpus
reaches ~10× the current size.
