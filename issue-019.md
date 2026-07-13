# Issue #19 — #P2-2 — Transcript parser + dedupe

**Plan task:** #P2-2 · **Phase:** 2 · **PR(s):** #70 · **Closed:** 2026-07-13 · [GitHub issue #19](https://github.com/foyzulkarim/claude-lens/issues/19)

The line-level transcript parser: JSONL line → `ApiCall`, with `message.id` dedupe and
malformed-line counting that never throws — plus the synthetic fixture tree it's tested against
(absorbed from `#P0-3`/#8, whose original issue #8 closed `NOT_PLANNED` without shipping fixtures).

## Docs

- [Architecture](ARCH-transcript-parser-dedupe) — tech choices, module boundaries, decisions log
  (A1–A6), single task (T1) breakdown with full TDD test plan
- [Review](CODE-REVIEW-PR-70) — code review of PR #70: ✅ pass, one Low cosmetic observation, no
  blocking findings

## Outcome

`server/ingest/parse-transcript.ts` ships as a pure, unwired module (`shared/types.ts` its only
dependency) mapping `assistant` lines to deduped `ApiCall`s and `user` lines to
`PromptTextRecord`/`ToolResultBytesRecord`, with malformed lines counted and never thrown. The
hand-authored synthetic fixture tree (`test/fixtures/`, absorbed from the superseded #P0-3) landed
alongside it with a README, covering multi-turn/sidechain/model-switch/cache-TTL, malformed-line,
and partial-trailing-line scenarios. 21/21 tests passing, typecheck and lint clean. Unblocks #P2-3.
