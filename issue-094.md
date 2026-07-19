# Issue #94 — ECharts legend silently dropped in shared Chart wrapper

**Plan task:** — (unphased) · **Phase:** — (unphased, ad-hoc) · **PR(s):** #96 · **Closed:** 2026-07-19 · [GitHub issue #94](https://github.com/foyzulkarim/claude-lens/issues/94)

Filed as a bug discovered during the manual visual sign-off of #40 (Models page) — the legend on
the rendered Model mix chart was silently absent. ECharts logged a console error
(`Component legend is used but not imported`) instead of throwing, so the gap was only caught on
manual review. The same gap already existed on the shipped /cache (Cache Lab, #41/#P4-9) — its
`chart-options.ts` had been setting a `legend` key against the shared `Chart.tsx` wrapper's
`ComposeOption` union since it landed.

Root cause: `client/src/charts/Chart.tsx`'s `echarts.use([...])` registered
`LineChart / BarChart / ScatterChart / GridComponent / TooltipComponent / CanvasRenderer` but never
`LegendComponent`, even though the downstream option builders set `legend: {…}` in their rendered
options. Fixed directly on the `feat/40/models` branch as part of closing #40 — `LegendComponent`
added to both the import list and the `ChartOption` type union, and the `echarts/components` mock
in `Chart.test.tsx` was updated to match.

Bundled into PR #96 (feat/40/models) rather than getting its own PR — the bug didn't justify a
standalone branch given the fix was one import and a mock update. Closed retroactively once the
scoped work had shipped, purely so the work has a wiki-archival anchor. No open work remains.

## Docs

— (no `REQ-` / `ARCH-` / review report was produced for this bug; the fix was one-line against a
foundation module and rode PR #96's existing review for the Models page.)

## Outcome

Shipped in PR #96 along with #40 (Models page): both `/models` (new) and `/cache` (already-shipped)
now render their ECharts legends as expected, with no console warning. No follow-up tracked — the
bug is a regression-shaped one-line fix and the broader shared `Chart.tsx` merge-semantics question
is handled separately under issue #98 / #P4-20.
