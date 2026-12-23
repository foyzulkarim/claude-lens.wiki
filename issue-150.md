# Issue #150 — bug: computed cost is $0 or stale because the pricing table does not match current models

**Plan task:** — (unphased) · **Phase:** — · **PR(s):** #152 · **Closed:** 2026-12-23 · [GitHub issue #150](https://github.com/foyzulkarim/claude-lens/issues/150)

`costComputed` was $0 or stale for most API calls. The default prices were one flat placeholder rate
for four old models, the lookup needed an exact model id, the Settings editor showed and saved zeros,
a saved table replaced all defaults, and a save did not reach every route. PR #152 ships real list
prices for 18 model ids, normalizes `[1m]` and `-YYYYMMDD` ids, merges overrides over the defaults,
and makes each route read the live table. Scope change of 2026-12-02: the family fallback was
dropped. A model with no price stays unpriced, and an app-wide banner names it until the user saves
a price.

## Docs

- [Architecture](ARCH-150-pricing-unpriced-prompt) — one effective pricing table, one lookup,
  `GET /api/pricing`, unpriced-model banner, rejected alternatives

## Outcome

On real transcripts, per-model costs matched an independent calculation from the raw files, where
`main` returned $0. That check also found that one `<synthetic>` entry made Cache Lab show
"Unpriced"; this was fixed before the merge (`lookupRate` prices pseudo-models at $0).
`npm run verify` (1969 tests) and `npm run test:e2e` passed. No review report exists. The remaining
cost problems (1-hour cache writes, partial output counts, Cache Lab "Net", Haiku 5.5 long prompts)
are tracked in [issue #155](https://github.com/foyzulkarim/claude-lens/issues/155).
