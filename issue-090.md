# Issue #90 — Replace placeholder model context-window limits with verified values

**Plan task:** — (unphased) · **Phase:** — (unphased, ad-hoc) · **PR(s):** — · **Closed:** 2026-07-23 · [GitHub issue #90](https://github.com/foyzulkarim/claude-lens/issues/90)

Ad-hoc follow-up from PR #89's review finding CQ5: `server/metrics/model-metadata.ts` ships a
uniform 200,000-token placeholder in `DEFAULT_CONTEXT_WINDOWS`, which makes the Dashboard's
`contextPctEstimated` column technically true for every model rather than reflecting real per-model
limits. Scope was to source verified per-model numbers from the official Anthropic model reference,
update the catalog without changing exact model-key matching, add regression coverage for models
whose limits differ, and keep the Dashboard column flagged 🟡 estimated.

**Closed as not planned** — the catalog values were never changed, because the per-model numbers
could not be sourced. Two blockers, both recorded on the issue:
`docs.claude.com/en/docs/about-claude/models/overview` is JS-rendered and returns no model table to
a fetch, so the numbers aren't machine-readable; and `claude-fable-5` is a Claude Code advisor model
with no public API documentation, so even if the other three were verified that one would remain a
guess. Against that, 200K is the *documented* Claude Code standard (anthropics/claude-code CHANGELOG
2.1.210 cites it as the default context window), the field is already surfaced as 🟡 estimated per
architecture §4 so users are told not to read it as precise, and the Dashboard's actual "healthy vs
clamped" use case works fine against a uniform cap.

Work did land on the branch `fix/90/replace-placeholder-context-limits` (commits `f78ca8e` +
`fcd6186`), never opened as a PR: the in-file TODO in `model-metadata.ts` was rewritten from an open
TODO into a documented not-planned decision citing the CHANGELOG 2.1.210 source, so future
maintainers don't reopen it by reflex; a new test pins the "all four use 200K" decision so any move
to per-model precision breaks deliberately and must update the UI's 🟡 flagging in the same change;
and the existing tests were tightened — the "known model returns catalog window" test now reads from
the catalog instead of pinning a literal, and the purity test uses 320K to make explicit that
resolver behavior is number-independent. Local `npm run verify` was green (1,628 tests, typecheck +
lint + format:check clean).

## Docs

— (no `REQ-` / `ARCH-` / review report was produced; this was a scoped follow-up from PR #89's
review, and it closed before reaching a PR of its own.)

## Outcome

Not shipped — closed `NOT_PLANNED` with the uniform 200K baseline kept deliberately. **The branch's
documentation and test hardening never reached `main`, and the branch itself no longer exists on
`origin`** (verified at archive time: `main`'s `model-metadata.ts` still carries the original
`TODO(#90)` open-TODO header, and no `fix/90/*` ref remains). So the intended durable outcome — a
file header that reads as a settled decision rather than an open TODO, plus a test pinning the "all
four use 200K" choice — was lost with the branch; only this page records it. Per-model precision
remains a deliberate future choice: reopen with concrete numbers in hand if a model ships a non-200K
window that materially changes the Dashboard read.
