**Plan task:** #P2-8 · **Phase:** 2 · **PR(s):** #75 · **Closed:** 2026-07-14 · [GitHub issue #25](https://github.com/foyzulkarim/claude-lens/issues/25)

## Summary

The core `metrics(query) → Series[]` engine — every measure × dimension × grain, computed-vs-observed cost labeling. Shipped as four pure-function modules, `server/metrics/{grain,dimensions,measures,engine}.ts`: `grain.ts` buckets epoch ms into hour/day/week/month (local timezone, `Intl` labels, no date library); `dimensions.ts` extracts per-dimension values off `ApiCall`/`Turn` and matches them against query filters, including the multi-valued `tool` fan-out and the `gateStatus`/`host` dimensions that don't map to a single scalar field yet; `measures.ts` aggregates all 16 measures plus the default per-model `PricingTable` (placeholder rates, real structure); `engine.ts` composes the three into the full filter → group → bucket → aggregate pipeline. Decided during `/plan-architecture` to take plain `MetricsInput` arrays rather than a live `Store` instance, matching the existing `derive-turns.ts`/`derive-session.ts` pure-function precedent and keeping the engine testable without `Store`'s debounce/WS machinery — the resulting gap (something still needs a `Store` cross-session read method to feed the engine in production) is explicitly left for #P2-10, not this task. `distributions.ts` (percentiles/histogram/pareto/`ma7`/previous-period compare) and the `POST /api/metrics` route are also out of scope, per #P2-9 and #P2-10 respectively.

## Artifacts

- [Architecture](issue-025/ARCH-metrics-engine.md) — tech choices, data models, module boundaries, change footprint, and the T1–T4 task breakdown (grain / dimensions / measures / engine, each `tdd`-verified)
- [Review](issue-025/CODE-REVIEW-PR-75.md) — code review report: initial ❌ FAIL (2 High findings), resolved same-day

## Outcome

Initial review verdict was ❌ **FAIL**: two High-severity findings, both in the same failure family (unguarded `Date.parse` on malformed/empty timestamps — a real, reachable shape per the parser's own empty-string fallback) — `wallMinutes` could be poisoned to `NaN`, and range filtering could silently *admit* an out-of-range record instead of excluding it. Both fixed with explicit `Number.isFinite` guards, plus the review's Medium/Low findings (compiler-enforced exhaustiveness in `grain.ts`'s `nextBucket`, `UNKNOWN` constant reuse, `turnDimensionValue`'s empty-string handling) and 12 new regression/coverage tests (session-grain grouping, `gateStatus` breakdown, turn/session range-exclusion, zero-match breakdown dimensions). Merged in PR #75 at 174/174 tests passing, `npm run verify` clean. Unblocks #P2-9.
