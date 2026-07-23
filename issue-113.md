# Issue #113 — bug: Sessions page - Prompt search index failed to build

**Plan task:** — (unphased) · **Phase:** — (unphased) · **PR(s):** #114 · **Closed:** 2026-07-23 · [GitHub issue #113](https://github.com/foyzulkarim/claude-lens/issues/113)

Prompt search index failed to build with a MiniSearch duplicate-ID crash. The crash was a symptom
of a deeper defect: Claude Code now writes sub-agent (sidechain) activity to
`<session-uuid>/subagents/agent-<id>.jsonl` instead of inline in the parent transcript. Discovery's
`**/*.jsonl` glob picked these files up and keyed each by filename stem, turning every agent file
into its own phantom top-level session while every line inside still carried the parent's
`sessionId` — causing duplicate `sessionId:promptId` occurrence IDs, ~37% phantom sessions
(67 of ~180), and a silently inert `main`/`sidechain` dimension across gates, cache, and turn
derivation.

Scope was deliberately merged into this one issue (crash + attribution + `turnNumber`) rather than
split.

## Docs

- [Review](REV-PR-114) — code review of PR #114 (`fix/113/prompt-search-index-build` → `main`)

## Outcome

New `classifyPath()` routes `<uuid>/subagents/agent-<id>.jsonl` to `{sessionId: <uuid>, agentId: <id>}`
at discovery/ingest, so downstream consumers needed no changes — they already branch on
`isSidechain` within a session. Session-to-files indexing lets a session survive one agent file's
truncation; `setTranscriptPath` is pinned to the parent via the `agentId` marker; `occurrences` was
hoisted to function scope in `build-search-snapshot.ts` as a defensive backstop. Verified against
real data: 0 phantom `agent-*` sessions (was 67), 1127 search docs with 0 duplicate ids, session
`84509ee5…` correctly split 35 main + 15 sidechain. `npm run verify` green (1600 tests, +11).
