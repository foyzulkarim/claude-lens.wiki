# Issue #122 — bug: Dashboard tokens-mode chart contradicts the Total-tokens tile (plots uncached input only)

**Plan task:** — (unphased) · **Phase:** — (unphased) · **PR(s):** #123 · **Closed:** 2026-07-26 · [GitHub issue #122](https://github.com/foyzulkarim/claude-lens/issues/122)

On the Dashboard, the "Cost over time" chart in **tokens** mode and the **Total tokens** stat tile
disagreed by orders of magnitude — the chart plotted only `inputTokens` + `outputTokens` while the
tile summed all four token measures, so the dominant `cacheReadTokens` volume (routinely ~95% of
total token volume, since Claude Code's prompt cache makes per-call `input_tokens` typically
single-digit) was invisible on the chart. Investigation confirmed both widgets were reading correct
data — this was a presentation bug, not a calculation bug.

The fix redefines the client's `tokens` display unit as all four token measures (input, output,
cache-create, cache-read, in that stack order), stacks the Dashboard chart's filled areas/bars so
the cumulative top edge reconciles with the tile, fixes a latent data-table column collision (four
same-labeled series were collapsing into one last-write-wins column), sums all series per day in
the Trends calendar heatmap (which had the same latent single-series bug), and adds a guarded
`"NN% cache reads"` explanatory sub-line to the Total-tokens tile — deliberately using a different
denominator from the existing Cache-hit-% tile, which answers a different question.

## Docs

- [Architecture](ARCH-122-fix-dashboard-tokens-chart) — four-measure token semantics, stacking
  design, canonical series naming, and the T1–T4 task breakdown
- [Review](CODE-REVIEW-PIPELINE-122-fix-dashboard-tokens-chart) — pipeline review of the ARCH-122
  implementation

## Outcome

Shipped in PR #123 (`fix/122/fix-dashboard-tokens-chart` → `main`), all four tasks (T1–T4) done.
Review verdict **⚠️ PASS WITH FINDINGS** (0 Critical/High, 4 Medium test-evidence gaps, 3 Low
maintainability notes) — no reproduced production defect. `npm run verify` passed at 1,704 tests;
live Dashboard and Trends smoke tests confirmed the stacked chart's cumulative edge matches the
Total-tokens tile (20M tokens, 97% cache reads), all four measures render as distinct table columns,
and the Trends calendar request carries all four ordered token measures.
