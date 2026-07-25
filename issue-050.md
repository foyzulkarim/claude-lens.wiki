# Issue #50 — #P4-18 — Cross-page E2E flows (Cypress)

**Plan task:** #P4-18 · **Phase:** 4 · **PR(s):** — · **Closed:** 2026-07-21 · [GitHub issue #50](https://github.com/foyzulkarim/claude-lens/issues/50)

Scoped as the Phase 4 exit guard: five cross-page Cypress journeys, run against the fixture-root
harness from #P3-5, each spanning pages rather than exercising one in isolation — prompt search →
Session Detail at the matching turn; drill-anywhere from a Dashboard chart slice → Sessions filtered
to that slice; permalink copy → paste reproduces the exact view; CSV export downloads; gate evidence
link → Turn Inspector at the exact turn. Its stated dependency was every Phase 4 page and feature
issue (#35–#49) merged, running alone with no other Phase 4 work in flight.

**Closed without implementation.** The closing comment reads, in full, "## NOT PLANNED FOR NOW" — no
flows were written and none run in CI. Note that GitHub records the state reason as `COMPLETED`
rather than `NOT_PLANNED`, so the API state and the closing comment disagree; the comment is the
accurate account. The per-page smoke specs and the #P3-5 steel-thread spec remain the E2E coverage
that actually exists.

## Docs

— (no `REQ-` / `ARCH-` / review report was produced; the issue closed before any implementation
work started.)

## Outcome

Not shipped. Phase 4's exit criteria still name "#P4-18 flows green in CI", so this is a real,
knowingly-accepted gap in the phase's exit guard rather than work that landed elsewhere — the
cross-page journeys are unverified end-to-end. `specs/claude-lens-plan.md` carries the task as `[x]`
with a drift note recording the 2026-07-21 close. Reopen with the five journeys as concrete scope if
cross-page regression coverage becomes worth the harness cost.
