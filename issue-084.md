# Issue #84 — #P4-19 — Accessible time-series charts

**Plan task:** #P4-19 · **Phase:** 4 · **PR(s):** #88 · **Closed:** 2026-07-17 · [GitHub issue #84](https://github.com/foyzulkarim/claude-lens/issues/84)

Extended the shared `ChartCard` boundary with a non-canvas equivalent of every time-series chart's
range, trend, and bucket values, so Phase 4 pages inherit accessibility instead of retrofitting it.
Reused the existing `DataTable` primitive to give every chart bucket a real, keyboard-focusable
drill-down action, shared one `sessionsHrefForBucket` helper between the canvas-click and
table-row paths so they can't drift, added a visible range/trend summary, and brought loading/error
status text up to WCAG 2.1 AA contrast using the design system's vetted color tokens. This is the
last link in the `#P4-1 → #P4-19 → #P4-2` serial spine — Dashboard (#34) and all later pages compose
this foundation directly.

## Docs

- [Review](CODE-REVIEW-PR-88) — round 1: ⚠️ approve with comments (TC1 High — axe scan never
  exercised the loading/error/open-table states this PR itself changed); round 2 after remediation:
  ✅ approve, all 13 actionable findings resolved

## Outcome

Every time-series chart exposes its range, trend, and bucket values without relying on the canvas;
every drillable bucket reaches the same filtered Sessions view by keyboard (verified live via
browser automation: Tab through the toolbar and opened data table reaches a row action in 3 tabs,
Enter navigates to the correct `/sessions?from=...&to=...` URL); loading/error status text meets
WCAG 2.1 AA contrast; keyboard and screen-reader validation passes via dedicated Cypress specs for
the loading, error, and open-table states. `npm run verify` (376 unit tests) and `npm run test:e2e`
(6/6 Cypress) both pass clean. Unblocks #P4-2 / #34.
