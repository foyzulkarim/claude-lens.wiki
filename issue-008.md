# Issue #8 — Synthetic JSONL fixtures

**Plan task:** #P0-3 · **Phase:** 0 · **PR(s):** — · **Closed:** 2026-07-10 · [GitHub issue #8](https://github.com/foyzulkarim/claude-lens/issues/8)

Author synthetic JSONL fixtures matching the field shapes catalogued in `claude-lens-data-model.md`
(#P0-7) — the single coherent, bootable `test/fixtures/` tree every Phase 2 parser/metrics test and
the P3-5 Cypress harness were meant to run against. No real `~/.claude` data would be copied into
the repo; curated fixtures for determinism/CI, not privacy.

## Outcome

Closed `NOT_PLANNED`, not shipped. During the 2026-07-10 Phase-0 exit-criteria audit, #P0-3 was
re-gated from a Phase-1 blocker to a Phase-2 entry gate (first consumer is #P2-2; no Phase-1 task
reads `test/fixtures/`) and the tracking issue was closed as part of that re-scope. No fixtures
were authored — `test/fixtures/` does not exist. `specs/claude-lens-plan.md`'s #P2-1 exit-criteria
row still holds `#P0-3` as the owner of the bootable fixture tree; the work remains to be done
(and re-tracked) before Phase 2's parser/metrics tests can run. The plan's own 2026-07-11
decisions-log entry flags this closure as a possible premature-closure bug, not a checkbox-
maintenance gap.
