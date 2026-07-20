# Issue #35 — Search index + prompt search

**Plan task:** #P4-3 · **Phase:** 4 · **PR(s):** #105 · **Closed:** 2026-07-20 · [GitHub issue #35](https://github.com/foyzulkarim/claude-lens/issues/35)

Server-built MiniSearch index + client-side search-as-you-type over all prompt text, deep-linking to Session Detail at the matching turn. `GET /api/search-index` ships the prompt corpus once per session; the client builds a `MiniSearch` index lazily and runs keystroke-local search with no per-stroke server round-trip. A new `session-prompts-changed` WS message invalidates the search-index query key on prompt appends so live sessions stay searchable. Result rows deep-link to `/sessions/:id?turn=N`, reusing Session Detail's existing turn anchor.

## Docs

- [Architecture](ARCH-p4-3-search-index) — wire format, WS bus change, component/module boundaries, debounce + invalidation decisions, performance + security notes
- [Review](CODE-REVIEW-PR-105) — code review of PR #105: ❌ REQUEST CHANGES — two critical defects (response-shape guard, per-keystroke perf) and four high-severity gaps (URL-state wiping on sibling cards, three missing defense-in-depth guarantees); acceptance criteria satisfied, architecture followed closely, broad test surface

## Outcome

Acceptance criteria met: search-as-you-type runs entirely against the client-built MiniSearch index with no server round-trip per keystroke; result rows deep-link to Session Detail at the matching turn via `?turn=N`. Review surfaced real defects before merge and the PR was iterated to address them before squash-merge. Fills the stable search slot shipped by #P4-4; unblocks the `prompt search → Session Detail at the matching turn` flow in #P4-18.