**Plan task:** #P3-2 · **Phase:** 3 · **PR(s):** #79 · **Closed:** 2026-07-15 · [GitHub issue #29](https://github.com/foyzulkarim/claude-lens/issues/29)

## Summary

The React shell: wouter routes for all 11 page stubs, TanStack Query with a query-key factory, and the reconnecting WS client that invalidates by key prefix. Second task of Phase 3 (steel thread), unblocking #P3-3.

## Artifacts

- [Architecture](ARCH-react-shell) — greenfield client design: lean query-key factory (`qk.metrics` only, forward-looking prefixes documented), prefix-map WS invalidation, hand-rolled reconnect/backoff (no library)
- [Review](CODE-REVIEW-PR-79) — code review report: verdict ⚠️ APPROVE WITH COMMENTS (one 🟠 High Dashboard refetch-loop bug, one 🟠 High test-coverage gap, four 🟡 Medium findings — all fixed in a follow-up commit before merge; no Critical or security findings)

## Outcome

Merged in PR #79. Navigation works across all 11 page stubs, the WS client reconnects with capped exponential backoff after a server restart, and invalidation is scoped by key prefix so only mounted queries refetch — satisfying the issue's acceptance criteria.
