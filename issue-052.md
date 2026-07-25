# Issue #52 — #P5-2 — Package hygiene + npx cold-start

**Plan task:** #P5-2 · **Phase:** 5 · **PR(s):** — · **Closed:** 2026-07-23 · [GitHub issue #52](https://github.com/foyzulkarim/claude-lens/issues/52)

Publish-readiness verification against architecture §12's hard rules: ship `dist/` only, no
postinstall, no native modules, package size within the "a few MB" target, and `.storybook/`,
`*.stories.tsx`, and `cypress/` all absent from the tarball. Closed **by verifying the already-live
published package** rather than by a code change — no PR was needed, because the release being
checked (`@foyzulkarim/claude-lens@1.0.1`) had shipped ahead of this issue.

Measured results recorded on close:

- **Unpacked size** 1.5 MB — within the "a few MB" target
- **Tarball contents** (7 files): `LICENSE`, `dist/cli.js`, `dist/public/*`, `package.json`, `README.md`
- **Dev-tooling exclusion** confirmed absent — no `.storybook/`, `*.stories.tsx`, `cypress/`, or test files
- **Cold `npx` boot** verified manually, per the issue's own caveat that this is not a CI gate
  (consciously skipped, decisions log 2026-07-06)

## Docs

— (no `REQ-` / `ARCH-` / review report was produced; the task was a verification pass against a
published artifact, with the measurements recorded in the closing comment.)

## Outcome

All acceptance criteria met. The correct install command is
`npx @foyzulkarim/claude-lens@latest` — the scoped name secured under #P0-4, not the unscoped
`claude-lens` the issue body and plan doc still cite (that name belongs to another publisher; see
[issue-054](issue-054)).
