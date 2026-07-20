# Issue #44 — Report Card UI + gate feeds

**Plan task:** #P4-12 · **Phase:** 4 — Pages & features · **PR(s):** #106 · **Closed:** 2026-07-20 · [GitHub issue #44](https://github.com/foyzulkarim/claude-lens/issues/44)

Rendered gate results across every surface they touch: Report Card section on Session Detail, anomaly
+ gate-failure feed on Dashboard, weekly gate-pass-rate trend on Trends, gate-status filter +
`gateScore` column on Sessions, and a live `gatePassRate` cell replacing the `null` stub on
Projects. One new server module (`server/cache/gates-cache.ts`, mirroring `analysis.ts`) memoizes
`GateReportSummary` per session with WS-debounced invalidation so the Sessions row hydration and
Dashboard feed iteration don't pay N×engine per render. The `MetricsQuery.gatePassRate` measure —
a deliberate `null` seam — is finally de-nulled to `mean(score)` via the same cache batch helper.
No new HTTP routes, no new dependencies.

## Docs

- [Architecture](ARCH-p4-12-report-card-gate-feeds) — five UI surfaces, one shared `GateStatusBadge`,
  the per-session `gates-cache` module, de-null of `gatePassRate`, and the WS-invalidation hook
- [Review](CODE-REVIEW-PR-106) — code review of `feat/44/report-card-gate-feeds` (PR #106): ❌
  request changes, 2 🔴 + 14 🟠 findings (broken WS-invalidation wiring for `gates` prefix, lazy
  mount defeated by `useInView` default, Projects `gatePassRate` cell hardcoded em-dash, missing
  tests for two new components) addressed in the merge-followup cycle before close

## Outcome

All five page surfaces flip to live data: Report Card renders the score letter + per-gate evidence
with turn-keyed drills to Turn Inspector and session-keyed E1/E2 inline expands; Dashboard
`AnomalyFeed` merges the worst-N gate-failures into the same discriminated union as anomalies;
Trends' `GatePassRatePanel` replaces `GatePassRateStub` with a weekly chart; Sessions exposes
pass/warn/fail filtering and a sortable `gateScore` column; Projects' efficiency-table cell surfaces
real percentages. The `MetricsQuery.gatePassRate` measure returns `mean(score)` per bucket — the
seam that was waiting for this task. Cache invalidates per-session on the existing debounced WS
hook, so transcript appends refresh gate scores within ~200–500ms. Terminal gate-UI integration;
unblocks no further plan tasks.
