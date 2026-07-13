# Issue #66 — Wiki-archive maintenance: backfill issue-013 PR(s) field; archive #8/#18

**Plan task:** #P1-6 · **Phase:** 1 · **PR(s):** #69 · **Closed:** 2026-07-13 · [GitHub issue #66](https://github.com/foyzulkarim/claude-lens/issues/66)

Backfilled the wiki's [issue-013](issue-013) hub with the mandatory `PR(s):` metadata field
introduced by #P0-8 (#65) — `issue-013`'s review was branch-mode (no PR) so the field had been left
out entirely, deliberately deferred as a named follow-up by #65's own ARCH decision A11. Retired
issues #8 (#P0-3, closed `NOT_PLANNED` — no fixtures ever shipped) and #18 (#P2-1, closed via PR
#67) out of `specs/` into [issue-008](issue-008) / [issue-018](issue-018), and swept up two stray
`CODE-REVIEW-*.md` files (`CODE-REVIEW-PR-63.md`, `CODE-REVIEW-PR-67.md`) that had landed at the
repo root instead of `specs/`.

## Docs

- [Review](CODE-REVIEW-PR-69) — code review of PR #69: ⚠️ approve with comments, one Medium (stale `docs/` path prefix) and one Low (dangling ARCH reference) documentation finding, neither blocking

## Outcome

Pure repo-hygiene PR: retired 6 files from `specs/`/root verified byte-identical (or
content-equivalent, for the folded-into-hub cases) to their already-pushed wiki copies, fixed one
stale plan.md checkbox with a matching decisions-log entry, and promoted an ad-hoc chore into a
tracked plan task (`#P1-6`). No Critical or High findings. `specs/` no longer holds any artifacts
for closed issues #8/#18.
