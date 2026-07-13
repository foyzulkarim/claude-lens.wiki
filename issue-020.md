**Plan task:** #P2-3 · **Phase:** 2 · **PR(s):** #71 · **Closed:** 2026-07-13 · [GitHub issue #20](https://github.com/foyzulkarim/claude-lens/issues/20)

## Summary

File discovery (fast-glob + T/C/B/L filename classification) and the two-speed polling loop that notices growth and brand-new session files. Discovery is a stateless `fast-glob` snapshot that classifies each `.jsonl` file by its dot-separated name and checks the L-file (`cost-log.jsonl`) explicitly at `~/.claude/` (outside the projects glob). The poller owns a `FileRegistry` keyed by absolute path (where overlapping-root dedupe happens) and runs two timers: a fast `fs.stat` loop (2–5s) that detects file growth, and a slow re-discovery loop (~30s) that adds or removes sessions. Delivered as standalone, fully-tested modules under `server/ingest/` with no change to the running server — assembly into app boot is #P2-7.

## Artifacts

- [ARCH-discovery-polling.md](issue-020/ARCH-discovery-polling.md) — Architecture and design decisions
- [CODE-REVIEW-PR-71.md](issue-020/CODE-REVIEW-PR-71.md) — Code review report

## Outcome

✓ All acceptance criteria verified in PR #71: classification unit tests (16 tests), new files picked up within one slow-loop interval, deleted files pruned on next discovery, overlapping roots deduped by absolute path, missing/empty roots boot cleanly. 48/48 tests pass; typecheck and lint clean.
