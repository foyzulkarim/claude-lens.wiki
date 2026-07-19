# Issue #98 — Dashboard live-update flicker fix

**Plan task:** #P4-20 · **Phase:** — (unphased, ad-hoc) · **PR(s):** #95 · **Closed:** 2026-07-19 · [GitHub issue #98](https://github.com/foyzulkarim/claude-lens/issues/98)

Filed as a follow-up on the already-closed #P4-2 (Dashboard page), not a reopen — the page still
matches its mockup; this was a regression under concurrent load. Started as a discussion on whether
to move the server to Rust/Go to fix dashboard chart flicker under several concurrent Claude Code
sessions; investigation traced the symptom to the client/WS layer, not server request latency,
ruling out a rewrite. Root cause: coarse per-session WS invalidation fan-out (every session's flush
invalidated the entire `metrics`/`sessions` query prefixes), a self-churning `SubscriptionWindow`
query key (`extentTo` advancing on every append), and `Chart.tsx` doing a full redraw
(`notMerge: true`) instead of an in-place merge on every update.

No GitHub issue existed while the fix was built — filed retroactively via issue #98 once the
scoped work had already shipped, to give it a wiki-archival anchor. `specs/context/<N>.md` was never
created for it since it didn't go through `/start-task`.

## Docs

- [Review](CODE-REVIEW-PR-95) — code review of PR #95 (`claude/server-language-rust-go-1fva2v` → `main`)

## Outcome

2 of 3 proposed fixes shipped in PR #95: WS invalidation coalescing (200ms batch window, dedup) in
`client/src/ws.ts`, and `SubscriptionWindow`'s `extentTo` floored to the enclosing minute to stop
query-key churn. The third fix — `Chart.tsx`'s `notMerge: true` → partial-merge on live updates — is
**deferred**: it's a shared-component boundary (ARCH A9, every chart family depends on it) needing a
consumer audit for `notMerge`-dependent behavior first, disproportionate to bundle with the other two.
Closed as complete-as-scoped; the deferred `Chart.tsx` change is not tracked under this issue.
