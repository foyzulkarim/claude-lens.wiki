# Issue #124 — Cache scorecard: per-session hygiene grade + Biggest Lever dashboard card

**Plan task:** — (unphased) · **PR(s):** #125 · **Closed:** 2026-07-28 · [GitHub issue #124](https://github.com/foyzulkarim/claude-lens/issues/124)

Added a per-session **cache scorecard**: quantifies cache-creation tokens that were re-writes of
already-cached content ("waste"), attributes each waste event to a cause via the existing K2
cache-cause classifier, and rolls fixable events up into a letter **hygiene grade** (idle/TTL
expiry cost is shown as informational, never graded). Surfaced as a Session Detail scorecard
section and one dashboard card — "Biggest lever this week" — the single largest waste event in the
active time range, with cause, token/dollar consequence, and a deep link. Ad-hoc enhancement
(verbal brief → REQ, not a `specs/claude-lens-plan.md` phase task); built on the K2 classifier and
Report Card gate precedent.

## Docs

- [Requirements](REQ-124-cache-scorecard) — behaviors, edge-case decisions, decisions log; ten
  acceptance criteria (R1–R10) plus three non-functional requirements (N1–N3)
- [Architecture](ARCH-124-cache-scorecard) — engine/fleet-projector split, ten-task breakdown
  (T1–T10), Cypress E2E scope
- [Review](CODE-REVIEW-PIPELINE-124-cache-scorecard) — pipeline review of
  `feat/124/cache-scorecard` (PR #125): initial verdict ❌ FAIL (R7's deep-link criterion unmet,
  masked by inconsistent test fixtures; ARCH's pre-merge Cypress E2E requirement unmet); both fixed
  before merge (`6111bed0` — Biggest Lever always deep-links to the scorecard section; `8b46d4ca` —
  added the required E2E scenarios), along with the review's other findings (settings-validation
  merge-order bug, accessibility captions/labels)

## Outcome

All 10 architecture tasks (T1–T10) shipped, each as its own commit. The pipeline review's initial
FAIL was resolved by follow-up commits addressing every finding — R7's deep-link bug, the missing
Cypress E2E scenarios, a settings-threshold validation gap, and accessibility findings — before the
PR merged. `npm run verify` (1838 tests), `npm run bench:ingest` (no material regression), and
`npm run test:e2e` (same 2 pre-existing, unrelated failures) all passed at merge.
