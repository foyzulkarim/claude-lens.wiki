# Issue #126 — feat: explain Report Card / Cache Scorecard jargon via info modals

**Plan task:** — (unphased) · **Phase:** — · **PR(s):** #127 · **Closed:** 2026-07-29 · [GitHub issue #126](https://github.com/foyzulkarim/claude-lens/issues/126)

The Report Card (Session Detail) showed bare gate codes (`V1`, `K2`, ...) and raw evidence strings
with no legend, and the Cache Scorecard had the same problem ("Hygiene B", "waste ratio", "prefix
bust") — a first-time viewer had no way to know what a code meant, why it mattered, or what the
score/grade represented. Added a reusable "?" info-modal affordance (`InfoModal`/`InfoButton`,
dependency-free, accessible) plus inline human-readable gate labels so both sections are
self-explanatory without leaving the page.

## Docs

- [Context](126) — task intake record (type, source, description)
- [Review](CODE-REVIEW-PR-127) — code review of PR #127: ⚠️ approve with comments, 0 Critical/High,
  7 Medium/Low findings (2 addressed same-session — modal scroll-lock + `handleClose` memoization —
  rest are test-coverage gaps / a pre-existing #124 DRY loose end)

## Outcome

Report Card gate rows show an inline label (e.g. "V1 · Edit-without-verify") next to the bare code
plus a "?" opening what the gate checks, why it matters, and the session's actual configured
threshold. The overall score badge and the Cache Scorecard's hygiene grade badge each get a "?"
explaining their formula and this session's resolved bands/letter cutoffs. Cache Scorecard's
decomposition metrics and the four waste-event kinds get the same treatment. `npm run verify`
(typecheck → lint → format:check → 1903 tests) passed.
