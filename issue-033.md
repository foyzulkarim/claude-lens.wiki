# Issue #33 — #P4-1 — Shared dashboard primitives

**Plan task:** #P4-1 · **Phase:** 4 · **PR(s):** #87 · **Closed:** 2026-07-17 · [GitHub issue #33](https://github.com/foyzulkarim/claude-lens/issues/33)

The six shared dashboard primitives (stat-card, data-table, tier-badge, locked-card, empty-state,
chip), built stories-first in Storybook — every Phase 4 page composes these. Six hand-built,
presentational React components landed in `client/src/components/`: `StatCard` (delta + inline-SVG
sparkline + `StatRow` wrapper), `DataTable` (TanStack Table headless, opt-in virtualization),
`Badge`/`TierBadge`, `LockedCard`, `EmptyState`, and `Chip` — pure props-in/JSX-out, no data
fetching or URL state, Tailwind only, no component library. `client/src/example/` (ExampleStat) was
removed as superseded.

## Docs

- [Architecture](ARCH-shared-dashboard-primitives) — tech choices, component contracts (R1–R9),
  task breakdown
- [Review round 1](CODE-REVIEW-PR-87) — ⚠️ approve with comments (A1 keyboard-accessibility on
  clickable `DataTable` rows, Q2 duplicated `<th>` branches, D1 stale ARCH contract)
- [Review round 2](CODE-REVIEW-PR-87-2) — ✅ approve, after remediation

## Outcome

All six primitives shipped with Storybook stories covering the acceptance-named states (stat-card
delta up/down/flat + sparkline, tier-badge 🟢/🟡/🔴, locked-card CTA, empty-state, chip
active/inactive/removable, table loading/virtualized rows). Round-1 findings (keyboard access on
`DataTable` rows, duplicated header markup, stale ARCH doc) were remediated before round-2 approval.
Unblocks #P4-19 / #84.
