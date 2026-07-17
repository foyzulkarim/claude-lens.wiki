# Issue #85 — chore: parallel worktree execution infrastructure

**Plan task:** — (unphased) · **Phase:** — · **PR(s):** #86 · **Closed:** 2026-07-17 · [GitHub issue #85](https://github.com/foyzulkarim/claude-lens/issues/85)

Made the Phase 4 parallel-scheduling contract executable before the first lane opened. Shipped the
project-local `/move-to-worktree` and `/finish-worktree` skills (fail-closed on dirty or ambiguous
state; finish verifies a merged PR and closed issue before any destructive cleanup), rewrote the
Phase 4 issue records and GitHub bodies (#33–#50) from the old serial `Depends on`/`Unblocks` chain
to the hard start gates in `specs/claude-lens-phase4-parallelization.md`, filed #P4-19 as #84 into
the serial spine between #33 and #34, and isolated every lane's ports behind one
`CLAUDE_LENS_PORT_BASE` value (backend = base, Vite = base+1, E2E = base+2, Storybook = base+3;
`/move-to-worktree` assigns `4128 + 10 × issue#` per lane). The motivating hazard: `server/cli.ts`
auto-bumps a busy port while Vite's proxy target was hardcoded to 4128, so two concurrent
`npm run dev` lanes silently cross-wired — lane B's UI proxying into lane A's backend — instead of
failing. Vite now derives its port and proxy from the base with `strictPort: true`, so collisions
fail loudly; the CLI's end-user auto-bump is deliberately unchanged.

No REQ/ARCH/review sub-pages — infrastructure chore, delivered directly via PR #86.

## Outcome

Merged in PR #86 with `npm run verify` green (353 tests), a deliberate duplicate-port dev launch
failing loudly with no orphan listeners, and `CLAUDE_LENS_PORT_BASE=63000 npm run test:e2e` honoring
the derived E2E port. Unblocked `/start-task 33` — the worktree lifecycle and port isolation are in
place from the first Phase 4 issue onward.
