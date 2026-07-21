# Issue #45 — Premium tier: C/B/L parsers + upgrades

**Plan task:** #P4-13 · **Phase:** 4 · **PR(s):** #109 · **Closed:** 2026-07-21 · [GitHub issue #45](https://github.com/foyzulkarim/claude-lens/issues/45)

Parsed the three premium capture files — **C** (`<uuid>.cost.jsonl`), **B** (`<uuid>.turn-boundaries.jsonl`), and **L** (`~/.claude/cost-log.jsonl`) — and wired per-session tier detection through to `TierFlags` so every 🟡 estimated value flips to observed 🟢 upgrade-by-upgrade: observed cost, intra-day resolution, true context %, waterfall widths from `api_duration_ms`, Δlines and api-vs-wall columns, Models latency/throughput, Cache Lab context-growth curves, and the Session Detail drift badge. Transcript-only sessions stay on computed/estimated tiers, verified by running the Cypress harness twice (T-only, then T+C/B/L), with Storybook stories covering the hard-to-reproduce tier-upgrade component states.

## Documents

- [Architecture — ARCH-45](ARCH-45)
- [Code review — CODE-REVIEW-PR-109](CODE-REVIEW-PR-109)

## Outcome

Shipped and merged (PR #109, 1522 tests passing) with the observed-value upgrade mechanism cleanly implemented and covered. The PR-mode review returned ❌ FAIL at review time, flagging one Critical gap — `malformedCount` produced by the parsers but discarded at the pipeline boundary and never surfaced, which is the gating dependency for #P4-14 (Data Health) — plus two High reconciler contract fixes (D3 call-span fallback; cross-session ID validation). These are carried forward as follow-up work (Data Health surfacing lands with #P4-14 / #46).
