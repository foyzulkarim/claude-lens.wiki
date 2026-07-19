# Issue #42 — Trends, Calendar & Budget page

**Plan task:** #P4-10 · **Phase:** 4 · **PR(s):** #97 · **Closed:** 2026-07-19 · [GitHub issue #42](https://github.com/foyzulkarim/claude-lens/issues/42)

Built the Trends, Calendar & Budget page (pages spec §8): calendar heatmap, hour×weekday heatmap,
stacked weekly bars, Pareto panel, rolling efficiency, EWMA/linear forecast, and budget config with
a projection band and a Dashboard threshold alert. Composed almost entirely from existing
metrics-engine and chart-layer capabilities — the two new pieces were the calendar/hour×weekday
ECharts chart families and a minimal `settings.ts` + `GET/PUT /api/config` store scoped to the
budget value only (left deliberately narrow for #P4-15 to extend into the full config surface).
Gate pass-rate trend ships as a static stub until #P4-12 lands the gates engine.

## Docs

- [Architecture](ARCH-trends-calendar-budget) — seven-section page shell design, tech choices
  (ECharts heatmap families, client-side hour×weekday bucketing, combined budget/forecast panel,
  minimal config store), task breakdown
- [Review](CODE-REVIEW-PR-97) — code review of PR #97 (`feat/42/trends-calendar-budget` → `main`)

## Outcome

Page matches `trends.html`; budget value persists in `~/.claude-lens/config.json`. Merged via PR #97
(55 files, +3989/-14). Unblocks #P4-15 (extends this task's budget-only config store).
