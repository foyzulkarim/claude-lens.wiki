# Issue #40 — Models page

**Plan task:** #P4-8 · **Phase:** 4 — Pages & features · **PR(s):** #96 · **Closed:** 2026-07-19 · [GitHub issue #40](https://github.com/foyzulkarim/claude-lens/issues/40)

Built the Models page (pages spec §6): token/$ split, model mix over time, efficiency ratios
by model, CC-version before/after, and entrypoint breakdown — purely compositional over the
existing `/api/metrics` engine, no server changes. Latency/throughput sections render 🟡
timestamp-delta fallbacks until #P4-13 upgrades them with premium capture; $/1k-lines by model
is a 🔴 `LockedCard` until then. While verifying against real transcript data, also fixed a
pre-existing bug in the shared `client/src/charts/Chart.tsx` wrapper — `LegendComponent` was
never registered, so any chart with a `legend` option (Models and the already-shipped Cache Lab)
silently rendered with no legend; that fix absorbed bug report #94.

## Docs

- [Architecture](ARCH-models-page) — page-composition design over the existing metrics engine,
  🟡/🔴 fallback derivations, version-bucketing helper, task breakdown

## Outcome

`npm run verify` (typecheck, lint, format, 965 unit tests) passes; Cypress `models.cy.ts` smoke
spec covers all §6 sections rendering from fixtures with one drill-link landing filtered on
`/sessions`; Storybook covers populated/empty/loading/error states across all panels; manual
visual sign-off against real local transcript data matches `specs/pages/models.html`, including
the model-mix legend rendering correctly after the Chart.tsx fix.
