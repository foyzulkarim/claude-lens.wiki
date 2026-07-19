# Issue #47 — #P4-15 — Settings page + config/local-store

**Plan task:** #P4-15 · **Phase:** 4 — Pages & features · **PR(s):** #102 · **Closed:** 2026-07-19 · [GitHub issue #47](https://github.com/foyzulkarim/claude-lens/issues/47)

Built the Settings page (pages spec §10) and the config/local-store it edits: pricing, scan roots with host labels, budget/anomaly/gate thresholds, saved views, tags, and the cost-capture setup guide. The existing `~/.claude-lens/config.json` (from #P4-10's budget-only carve-out) was extended to carry the full `AppConfig`; a new `~/.claude-lens/local.json` stores saved views and the session-tag map. Two propagation mechanisms carry config changes to running state — live `Store` mutation for fields baked into `Session` at derive time (pricing, host labels), and the existing per-request `readConfig()` pattern for fields computed fresh on each call (gate thresholds, anomaly factor). The task also lands the real `Session.host` value, replacing the hardcoded `"default"` constant the metrics engine had been synthesizing.

## Docs

- [Architecture](ARCH-settings-local-store) — config/local-store split, two propagation mechanisms, the A1–A7 decisions log, and the seven-arch-doc-derived risk scenarios
- [Review](CODE-REVIEW-PR-102) — initial review of PR #102 surfaced four High findings around the three-panels-one-resource stale-write theme plus a missing Storybook DoD; all addressed before merge

## Outcome

The four High/Medium review findings (panel stale-write coordination across Pricing/ScanRoots/Thresholds, `updateHostLabels` missing dirty-marking, missing Storybook coverage, and the cross-request budget-regression test gap) were all addressed pre-merge alongside the four 🟠/🟡 Medium findings. `Session.host` is now sourced from the originating scan root's label instead of the `"default"` constant, eliminating the Dashboard/Trends-vs-Sessions host-value drift that review #13 had previously flagged.
