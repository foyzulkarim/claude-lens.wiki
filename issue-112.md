# Issue #112 — feat: ship producer side of premium cost-capture tier

**Plan task:** #P4-21 · **Phase:** — (unphased, ad-hoc) · **PR(s):** #115 · **Closed:** 2026-07-23 · [GitHub issue #112](https://github.com/foyzulkarim/claude-lens/issues/112)

Phase 4 built the premium cost-capture tier parser-first (`server/ingest/parse-premium.ts` and Data
Health reconciliation read three sidecar formats — C `<uuid>.cost.jsonl`, B
`<uuid>.turn-boundaries.jsonl`, L `~/.claude/cost-log.jsonl` — that upgrade a session from computed
🟡 to observed 🟢), but the **producer** side that actually writes those files was never authored or
vendored in, leaving `CostCaptureGuide.tsx` pointing at phantom files. This issue vendors the real
capture scripts (`cost-logger.cjs`, `turn-logger.cjs`, `statusline-wrapper.cjs`,
`statusline-command.cjs`, plus supporting helpers) into a new top-level `capture/` directory, adds an
idempotent `install.sh` that merges statusline + Stop-hook wiring into `~/.claude/settings.json`
without clobbering existing config, and repoints the setup guide at real paths — closing the tier
system end-to-end so the 🟡→🟢 upgrade is reproducible by a user. Filed and closed as an explicitly
unphased standalone enhancement, then promoted to #P4-21 (same pattern as #P4-20/#98) since its scope
completes #P4-13's premium tier end-to-end.

## Docs

- [Architecture](ARCH-producer-cost-capture-tier) — vendoring design, npx-reachability problem
  (`GET /api/capture-assets`), inferred requirements R1–R8
- [Review](REV-PR-115) — PR #115 review

## Outcome

Shipped in PR #115. Review found 3 High + 8 Medium + 8 Low findings — all 3 High and all but one
Medium/two Low fixed in the same session (guarded `JSON.parse` in `statusline-command.cjs`, real
`SIGKILL` timeout enforcement in `statusline-wrapper.cjs`'s `spawnSync`, new tests for
`cost-logger.cjs`'s guard branches, file-mode preservation on settings rewrite, state files moved out
of shared tmpdir, etc.). `npm run verify` and `npm pack --dry-run` both confirmed clean post-fix.
Left open by disclosed developer choice: AC5/R5 end-to-end 🟢 upgrade verification against a real
`~/.claude` install is a tracked manual-check item, not a merge blocker.
