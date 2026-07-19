# Issue #39 — Projects page

**Plan task:** #P4-7 · **Phase:** 4 · **PR(s):** #99 · **Closed:** 2026-07-19 · [GitHub issue #39](https://github.com/foyzulkarim/claude-lens/issues/39)

Built the Projects page (pages spec §5): spend + WoW growth, stacked-area composition, per-project
efficiency table, per-branch breakdown, and project → sessions drill links. Composed entirely from
existing `POST /api/metrics` engine output — no new server route, no new engine mode, no new
dependency. The directory shape (`client/src/pages/projects/`) mirrors the closed Models / Cache Lab
/ Trends pages, so Stories / Vitest / Cypress coverage pattern match its siblings. Gate pass-rate
column in the efficiency table reserves its slot with a `—` stub until #P4-12 (P4-12) supplies the
live signal; the top-N+other composition cap and top-3+more branch disclosure reuse existing engine
output with no aggregation in the panel.

## Docs

- [Architecture](ARCH-projects-page) — four-section page shell, `useProjectsQueries` hook bundle, sibling `buildSpendCompositionAreaOption` chart helper, top-N+other and top-3+more caps, gate pass-rate stub

## Outcome

Page matches `projects.html`. Merged via PR #99 (`feat/39/projects-page` → `main`). Depends on
#P4-2 / #34 (page-pattern gate); the only follow-up is #P4-12 replacing the gate-pass-rate stub with
live results — a one-cell edit, no layout ripple.
