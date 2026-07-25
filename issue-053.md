# Issue #53 — #P5-3 — Docs

**Plan task:** #P5-3 · **Phase:** 5 · **PR(s):** #116 · **Closed:** 2026-07-23 · [GitHub issue #53](https://github.com/foyzulkarim/claude-lens/issues/53)

Closed the user-facing docs gap so a new user can go from `npx @foyzulkarim/claude-lens@latest` to
🟢 observed sessions on the docs alone. The path already worked in the product — `npx install →
Dashboard shows 🟡 + 🔴 CTAs → click any "Set up cost capture" → arrive at the /settings panel → run
`bash capture/install.sh` → next session flips to 🟢` — what was missing was the connecting prose in
the root README, plus a CHANGELOG. Docs-only: two files, no code, no test impact.

`README.md` gained two sections between "How it works" and the spec links — **"Tier accuracy"**
(what the 🟡/🟢/🔴 labels mean, where each appears in the UI, and the fleet-tier header dot on the
Dashboard, per architecture §4) and **"Cost capture (unlocks 🟢 observed values)"** (the install
command, what the installer touches — `~/.claude/scripts/` plus `~/.claude/settings.json` with an
idempotent re-run and a timestamped backup — the manual-setup alternative via
`capture/settings.snippet.json`, and the verification step of checking the /settings "Cost capture
setup" panel). The existing "How it works" tiered-accuracy bullet was tightened to point at the new
section rather than repeat it. `CHANGELOG.md` was added at the repo root covering v1.0.1 and v1.0.0,
in the same `## vX.Y.Z — YYYY-MM-DD` format as `legacy/CHANGELOG.md` and cross-linked to it so V1
history stays findable.

Deliberately left alone: `capture/README.md` was already comprehensive (install flow, manual setup,
field contract, the known concurrent-session limitation, rollback), so the root README links to it
instead of duplicating it; and the 3-step "Cost capture setup" panel already existed on the Settings
page, so no UI work was needed.

## Docs

— (no `REQ-` / `ARCH-` / review report was produced; a docs-only change against settled specs
didn't warrant the requirements or architecture phases.)

## Outcome

Shipped in PR #116. Acceptance criterion met — the install → 🟢 path is documented end-to-end.
`npm run verify` green (1,624 tests, typecheck + lint + format:check clean), enforced by the
pre-push hook on the landing push.
