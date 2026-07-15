**Plan task:** #P3-3 · **Phase:** 3 · **PR(s):** #80 · **Closed:** 2026-07-15 · [GitHub issue #30](https://github.com/foyzulkarim/claude-lens/issues/30)

## Summary

The global filter bar with query-string state — permalinks and cross-page filter persistence (spec §0 requirement). Third task of Phase 3 (steel thread), unblocking #P3-4.

## Artifacts

- [Architecture](ARCH-filter-bar-url-sync) — client-only `filters/` module: URL query string as the sole source of filter state (date-range presets/custom + project/model/branch/host chips), wouter `useSearch`/`navigate` for reactive read/write, lazy TanStack-cached chip options via the existing metrics engine (no new `/api/facets` endpoint)
- [Review](CODE-REVIEW-PR-80) — code review report: verdict ⚠️ PASS WITH FINDINGS (no Critical/High findings; three 🟡 Medium — chip-array cache-key canonicalization, duplicated `Chip`/`FacetDimension` remap tables, missing partial-custom-range test — plus two T2 checklist items left unverified this session: WS regression guard, Back-button behavior)

## Outcome

Merged in PR #80. The filter bar renders on every page via `AppShell`, Dashboard consumes real filter state instead of its hardcoded 7-day placeholder, and pasting a filtered URL reproduces the view — satisfying the issue's acceptance criteria. `npm run verify` green (266/266 tests); the review's should-address items (chip-order canonicalization, type dedupe, extra test coverage) were left as follow-up rather than blocking merge.
