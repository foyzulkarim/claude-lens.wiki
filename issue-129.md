# Issue #129 — #P6-1 — Release cut with premium-tier C/B/L parsers (#109)

**Plan task:** #P6-1 · **Phase:** 6 — Comprehension, differentiation & distribution · **PR(s):** — · **Closed:** 2026-08-05 · [GitHub issue #129](https://github.com/foyzulkarim/claude-lens/issues/129)

Clears the shipped-vs-published gap flagged during Phase 6 planning: `origin/main` had published
`v1.0.1` *before* #109's premium-tier cost/API-latency/lines-changed parsers merged, so
`npx claude-lens@latest` was missing them. Superseded/reconciled the stale #P5-4
([issue #54](https://github.com/foyzulkarim/claude-lens/issues/54)), which had recorded that same
pre-#109 `v1.0.1` as done.

No requirements/architecture/review docs — a version-bump-and-publish task, not a code change; no
PR.

## Outcome

`v1.3.0` published to npm 2026-08-05, tagged, and released on GitHub — well past `1.0.1`, and
includes #109's premium-tier parsers plus every release shipped since (`v1.1.0`, `v1.1.1`, `v1.2.0`'s
cache scorecard, `v1.3.0`'s Report Card/Cache Scorecard glossary from #127).

- [v1.3.0 release](https://github.com/foyzulkarim/claude-lens/releases/tag/v1.3.0)
- [npm package](https://www.npmjs.com/package/@foyzulkarim/claude-lens)
