**Plan task:** #P2-4 · **Phase:** 2 · **PR(s):** #72 · **Closed:** 2026-07-13 · [GitHub issue #21](https://github.com/foyzulkarim/claude-lens/issues/21)

## Summary

Byte-offset incremental tailer: reads only appended bytes on growth, never consumes a partial trailing line (no remainder buffer — offset advances only to the last newline), and falls back to a full drop-and-reparse on truncation. `Tailer` owns a per-file state map (`offset`, `seen`, `chain`, `readErrorCount`), implements the poller's `IngestEvents` shape while staying directly callable for testing, and emits `TailerEvents` (`onRecords` / `onFileReset` / `onFileRemoved`) with a guaranteed reset-before-reparse ordering on truncation. Delivered as a standalone module under `server/ingest/` with no change to `poller.ts` or `parse-transcript.ts` — pipeline wiring into `app.ts` is #P2-7.

## Artifacts

- [ARCH-tailer.md](issue-021/ARCH-tailer.md) — Architecture and design decisions
- [CODE-REVIEW-PR-72.md](issue-021/CODE-REVIEW-PR-72.md) — Code review report

## Outcome

⚠️ APPROVE WITH COMMENTS in PR #72: all 11 spec'd test scenarios (§13 priority list) pass, scope boundaries respected, `poller.ts`/`parse-transcript.ts` untouched, 59/59 ingest suite green, typecheck/lint clean. One real gap flagged — an unguarded `handle.close()` in the `finally` block that, combined with the per-file promise chain, can silently and permanently stop tailing a file if `close()` ever rejects (findings A1/A2) — recommended as a fast-follow fix before #P2-7 wires the tailer into the live pipeline.
