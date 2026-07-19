# Issue #43 — Gates engine

**Plan task:** #P4-11 · **Phase:** 4 — Pages & features · **PR(s):** #100 · **Closed:** 2026-07-19 · [GitHub issue #43](https://github.com/foyzulkarim/claude-lens/issues/43)

The gates engine: six gates over shared preprocessing, session scoring, and evidence deep-links per
`gates.md`. Ships `server/gates/engine.ts` + six gate files (V1, V2, P3, C3, K2, E1/E2), shared
preprocessing (dedupe, sidechain exclusion, edit/command call classification), evidence with Turn
Inspector deep-links, session scoring per `gates.md`, and configurable thresholds — plus the
gate-scenario fixtures (per-gate pass/fail transcripts) under the #P0-3 `test/fixtures/` README
convention. K2 imports the miss-attribution classifier built in #P4-9 (Cache Lab) rather than
reimplementing it. Unblocks #P4-12 (all gate-result UI, including the Projects stub replacement).

## Docs

- [Architecture](ARCH-gates-engine) — tech choices, module boundaries, data models (`GateEvidence`,
  `GateResult`, `GateReport`, `GateThresholds`), API contracts, risk/stress-test scenarios
- [Review](CODE-REVIEW-PR-100) — code review of PR #100: ❌ fail on first pass (6 High findings —
  path-traversal in `@import` handling, missing `{error, cause}` translation, unreadable-file
  misclassification), resolved in a follow-up commit before merge; task-completion was 100% green
  throughout (all 15 inferred requirements + 12 ARCH decisions traced clean)

## Outcome

All per-gate fixture tests pass (86/86), including N/A-turn denominators and E1/E2 filesystem
checks; `npm run typecheck` clean. V1 applies the softer final-turn framing; V2 detects repeated
failing commands via `tool_result.is_error` and exit-code markers; P3 treats a user-message
attachment containing the target file path as a prior read; C3 evidence includes the recurring-cost
estimate; K2 fixture tests cover all four classifier branches; E1/E2 follows `@import` one level.
Merged as PR #100 after addressing the review's High findings (path-traversal guard, route error
translation, unreadable-vs-missing distinction).
