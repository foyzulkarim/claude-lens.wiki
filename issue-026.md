**Plan task:** #P2-9 · **Phase:** 2 · **PR(s):** #76 · **Closed:** 2026-07-14 · [GitHub issue #26](https://github.com/foyzulkarim/claude-lens/issues/26)

## Summary

Distribution mode (percentiles, histograms, pareto), `ma7` smoothing, and previous-period compare alignment for the metrics engine — the three no-ops #P2-8 deliberately left in `engine.ts`. Shipped as `server/metrics/distributions.ts`, a pure math module with no knowledge of `Group`/`MeasureScope`/pricing: nearest-rank percentiles (p50/p90/p99), a 10-bucket histogram over `[min, max]`, a sorted-descending pareto curve with a `topDecileValuePct` headline stat, an expanding-window `ma7` (null-skipping, never fabricates `0`), and ordinal-index previous-period alignment (truncate/pad-null on bucket-count mismatch). `engine.ts` becomes the real orchestrator: distribution mode reuses its own `scopeFor()` grouping to build a per-entity value array (session/turn/call, selected by a new `distributionEntity` query field) and calls the existing `computeMeasure` once per entity; `compare: "previous-period"` re-runs the group→bucket→aggregate pipeline against a shifted `[from−duration, from)` range; `smoothing: "ma7"` passes aggregated points through the moving average. `shared/metrics-contract.ts`'s `Distribution` gains nullable percentiles, numeric histogram bounds (`{rangeStart, rangeEnd, count}` instead of pre-formatted strings), and a `pareto` field; `MetricsQuery` becomes a discriminated union requiring `distributionEntity` when `mode: "distribution"`. No HTTP route consumes this yet (#P2-10's job), so the contract edit had zero live consumers.

## Artifacts

- [Architecture](issue-026/ARCH-distributions-smoothing-compare.md) — tech choices, data models, module boundaries, change footprint, and the T1–T3 task breakdown (distribution math / series post-processing / engine wiring, each `tdd`/`test-after`-verified)

## Outcome

Merged in PR #76 at 201/201 tests passing, `npm run verify` clean. Percentile/histogram/pareto tests verified against hand-computed known inputs; previous-period alignment tested across time-bucketed, non-time-bucketed, and month-grain bucket-count-mismatch cases (DST/month-boundary correctness, the acceptance criterion). Unblocks #P2-10.
