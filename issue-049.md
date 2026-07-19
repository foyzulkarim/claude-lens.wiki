# Issue #49 — #P4-17 — Export

**Plan task:** #P4-17 · **Phase:** 4 — Pages & features · **PR(s):** #101 · **Closed:** 2026-07-19 · [GitHub issue #49](https://github.com/foyzulkarim/claude-lens/issues/49)

Streaming CSV/JSON export of the current filtered Sessions view, plus export + copy-permalink
buttons in the global layer. Ships `GET /api/export?format=csv|json` (`server/routes/export.ts`),
reusing the existing Sessions-page population/sort/projection logic verbatim, and a new
`GlobalActionsBar` client component (Export CSV, Export JSON, Copy permalink) mounted in
`AppShell` next to `FilterBar`, visible only on the Sessions list route. No new runtime
dependency — CSV is hand-rolled and both formats stream via a Node `Readable`.

## Docs

- [Architecture](ARCH-csv-json-export) — tech choices, module boundaries, API contract for
  `GET /api/export`, risk/stress-test scenarios, and known limits (90-day span cap, 20-value
  filter cap, full-set memory materialization before streaming)
- [Review](CODE-REVIEW-PR-101) — code review of PR #101: all 3 acceptance criteria verified,
  all 7 ARCH decisions (A1–A7) followed; initial findings (2 High React-patterns, 2 Medium
  security, 3 low-severity) all fixed in a post-review pass — clipboard-rejection handling,
  ARIA affordances, date-span/filter-cardinality caps — before merge

## Outcome

Exported CSV of a filtered Sessions view opens correctly (RFC4180 quoting, 23-column header,
header-only for empty populations); exported JSON round-trips losslessly through `JSON.parse`;
copy-permalink reproduces the view via `window.location.href` (URL-as-state architecture, no
server-side shortening). `npm run verify` — typecheck, lint, format, 105 test files / 1194
tests — all green. Unblocks #P4-18 / #50 (cross-page E2E flows).
