# Issue #18 — Shared contracts

**Plan task:** #P2-1 · **Phase:** 2 · **PR(s):** #67 · **Closed:** 2026-07-12 · [GitHub issue #18](https://github.com/foyzulkarim/claude-lens/issues/18)

Designed and implemented the shared TS contracts (`shared/types.ts`, `shared/metrics-contract.ts`,
`shared/ws-protocol.ts`) that both server and client import — `CompactCall`/`Turn`/`Session`/
`TierFlags`, `MetricsQuery`/`Series` per architecture §8, and the three `WsServerMessage` shapes per
§7 — derived from the observed-field evidence in `claude-lens-data-model.md`/
`claude-lens-field-definitions.md` (#P0-7). Removed the now-unused `shared/placeholder.ts` and wired
minimal `import type` stubs into `server/app.ts` and `client/src/placeholder.ts` to prove both roots
can consume `shared/`.

## Docs

- [Architecture](issue-018-ARCH-shared-contracts) — tech choices, module boundaries, task breakdown, field-derivation decisions (A1–A7)
- [Review](issue-018-CODE-REVIEW-PR-67) — code review of PR #67: ✅ approve, one Medium (scope) finding, two Low typescript-strictness findings, none blocking

## Outcome

`npm run typecheck`/`lint`/`format:check` pass across all three roots; server boots (`/api/ping`,
`/ws` origin gate intact); derived `CompactCall`/`Turn`/`Session`/`TierFlags` shapes verified
field-for-field against `claude-lens-data-model.md`; `MetricsQuery`/`Series` conform to architecture
§8 and `ws-protocol.ts` to §7. Review flagged that two "stub" imports carry more logic than the
task's Scope Boundaries called for (accepted as a non-blocking deviation, not trimmed) and two Low
typing tightenings (`stopReason` left as a bare string, a duplicated `"computed" | "observed"` union)
left as follow-up polish rather than blockers. Unblocks #P2-2 onward.
