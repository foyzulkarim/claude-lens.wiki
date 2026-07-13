**Plan task:** #P2-5 · **Phase:** 2 · **PR(s):** #73 · **Closed:** 2026-07-13 · [GitHub issue #22](https://github.com/foyzulkarim/claude-lens/issues/22)

## Summary

Warm-start cache of parsed compact records keyed on `(path,size,mtime)`, so unchanged files skip parsing on reboot. `server/ingest/warm-cache.ts` provides a `(path,size,mtime)`-keyed NDJSON cache of parsed transcript results under `~/.claude-lens/cache/`, one file per transcript (filename = hash of the absolute path), validated against a file's current stat via a header line. `Tailer` (from #P2-4) gains an optional `WarmCache` collaborator: on `onFileAdded`, a cache hit replays cached records and seeds dedupe state without reading the transcript from disk; a miss parses as before and best-effort writes the result back. Fail-open throughout — any corruption, mismatch, or I/O failure degrades to "parse it, like today." Full pipeline boot wiring (constructing `WarmCache` and passing it into `Tailer`) is #P2-7's job, not this task's.

## Artifacts

- [ARCH-warm-start-cache.md](issue-022/ARCH-warm-start-cache.md) — Architecture and design decisions
- [CODE-REVIEW-PR-73.md](issue-022/CODE-REVIEW-PR-73.md) — Code review report

## Outcome

⚠️ APPROVE WITH COMMENTS in PR #73: solid, well-tested feature matching its architecture doc closely — the cache-check placement inside `Tailer`'s existing `enqueue()` chain correctly preserves the serialization guarantee flagged as fragile in PR #72, and async-pattern review found zero issues. No Critical or High findings. Two independent checks converged on the same real but low-severity gap — `deserializeEntry` validates the cache header rigorously but not the payload records before casting — plus two missing edge-case tests, both flagged as follow-ups rather than blockers. Merged as-is.
