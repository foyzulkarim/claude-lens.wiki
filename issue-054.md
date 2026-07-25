# Issue #54 — #P5-4 — Publish v0.1.0

**Plan task:** #P5-4 · **Phase:** 5 · **PR(s):** — · **Closed:** 2026-07-23 · [GitHub issue #54](https://github.com/foyzulkarim/claude-lens/issues/54)

The plan's last task: npm publish, GitHub release, tag — manual, with no release automation
(consciously skipped, decisions log 2026-07-06). Closed by **recording a publish that had already
happened** rather than by performing one, so there is no PR: `origin/main` was already at `1.0.1`
with a `chore: release v1.0.1` commit, and the package was live on npm.

What actually shipped, versus what the task was written against:

- **Package** `@foyzulkarim/claude-lens` — the scoped name secured under #P0-4
- **Version** `1.0.1`, well past the planned `v0.1.0`
- **Install command** `npx @foyzulkarim/claude-lens@latest`
- Manual publish by `foyzulkarim`, matching the no-automation decision

**Correction to the acceptance criterion.** The issue body (and `specs/claude-lens-plan.md`) state
`npx claude-lens@latest`, but the unscoped `claude-lens` name on npm belongs to another publisher,
so that literal command resolves to an unrelated package. #P0-4 had already secured the scoped name
correctly; the issue text and plan doc are simply stale on this point, and the criterion is met by
the scoped command. This was flagged at close as needing a separate refresh of the plan doc, not
fixed inline.

## Docs

— (no `REQ-` / `ARCH-` / review report was produced; the task was a publish/record step with the
outcome captured in the closing comment.)

## Outcome

Published and closed. The version target in the task title was already overtaken by events — the
plan doc's own #P5-4 note (2026-07-22) flags that a release shipped ahead of this issue and that
#P6-1 must now publish past it with #109 included. Open follow-ups carried out of this issue: refresh
the stale unscoped install command in `specs/claude-lens-plan.md`, and reconcile #P5-4's version
target against #P6-1 before Phase 5 is called done. See also [issue-052](issue-052) for the tarball
hygiene verification against this same release.
