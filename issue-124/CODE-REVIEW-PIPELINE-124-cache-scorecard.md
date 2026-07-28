# Review Report

## Metadata

| Field | Value |
|-------|-------|
| **Review Mode** | Pipeline: ARCH-124-cache-scorecard |
| **Target** | `specs/architecture/ARCH-124-cache-scorecard.md` (+ linked `specs/requirements/REQ-124-cache-scorecard.md`) against branch `feat/124/cache-scorecard` (PR #125) |
| **Date** | 2026-07-28 13:20 |
| **Tech Stack** | TypeScript (strict, ESM, 5 tsconfig projects), Fastify server, React 19 + wouter + TanStack Query client, Biome, no database (in-memory Store) |
| **Checks Run** | task-completion, code-quality, test-coverage, performance, typescript-strictness, react-patterns, accessibility, error-handling, async-patterns |
| **Checks Skipped** | security (no-auth localhost `/api/*`, no new attack surface), documentation (spec updates already in-diff, covered by task-completion), config-dependencies (ARCH states no new deps), runtime-behavior (no new timers/listeners), express-patterns (server is Fastify, not Express), database-patterns (no DB), migration (additive only per ARCH) |
| **Files Changed** | 42 |
| **Lines Changed** | +5278 / -61 |

## Review Process

- [x] Preflight checks passed
- [x] Diff gathered (42 files, 5339 lines)
- [x] Tech stack detected: TypeScript, Fastify, React/wouter/TanStack Query, no DB
- [x] Context read (CLAUDE.md, AGENTS.md, ARCH-124 + REQ-124 in full)
- [x] Triage proposed and developer confirmed
- [x] 9 checks dispatched in parallel: task-completion, code-quality, test-coverage, performance, typescript-strictness, react-patterns, accessibility, error-handling, async-patterns
- [x] Results collected, cross-verified against source, and deduplicated
- [x] Report compiled
- [x] Verdict determined
- [x] Report saved to specs/reviews/

## Verdict: ❌ FAIL

The engineering is strong — the engine/fleet split is clean, deterministic, well-tested (297/297 tests pass across the in-scope files), and 9 of 10 REQs are correctly implemented with good tier-honesty discipline (never `$0`, never a fabricated grade). But **R7's own acceptance criterion is not met**: the Dashboard's "Biggest Lever" card deep-links into Turn Inspector instead of the session's scorecard section for the common case (any event with a resolvable turn), and this is masked by test fixtures that hand-set an inconsistent combination the real server never produces. Combined with the ARCH doc's own explicit pre-merge Cypress E2E requirement being unmet, this needs a fix-and-re-review pass before merge. Everything else below is real but not blocking.

### Finding Counts

| Category | 🔴 | 🟠 | 🟡 | 💭 | ⚠️ |
|----------|-----|-----|-----|-----|-----|
| task-completion | 1 | 1 | 0 | 1 | 1 |
| code-quality | 0 | 0 | 3 | 2 | 0 |
| test-coverage | 0 | 1 | 2 | 3 | 0 |
| performance / async / error-handling (store.ts hot path, consolidated) | 0 | 1 | 1 | 1 | 1 |
| typescript-strictness | 0 | 0 | 1 | 2 | 0 |
| react-patterns | 0 | 0 | 1 | 2 | 0 |
| accessibility | 0 | 1 | 2 | 0 | 0 |
| error-handling (other) | 0 | 0 | 1 | 1 | 0 |
| async-patterns (other) | 0 | 0 | 1 | 1 | 0 |
| **Total** | **1** | **3** | **10** | **13** | **2** |

*(One error-handling finding — `hitRatio` returning `0` on a zero denominator — was checked against the ARCH doc and found to be an explicit, documented design decision (ARCH-124 lines 85/372/425: "`hitRatio` deliberately does not" use `null` semantics, matching `derive-session.ts`'s `cacheHitPct`). It is **not** included below as a finding.)*

---

## Task Completion

**Source chain:** REQ-124 → ARCH-124 (10 tasks, all `Status: done`) → implementation. 9/10 REQs verified satisfied with direct code+test evidence; N1–N3 non-functional requirements verified (N2 partially — see manual check).

| REQ | Status |
|-----|--------|
| R1–R6, R8–R10, N1, N3 | ✅ Verified (decomposition matches hand-calc; R2 shares one classifier call between engine and CacheStrip; R3 excludes ttl-lapse/unknown from grading; R5's calibration cap tested; R6/R8 render correctly; R10 never substitutes `$0`) |
| **R7** | ❌ **Not satisfied** — see Finding #1 |
| N2 | ⚠️ Manual — see Finding #6 (performance) |

### Findings

| # | Severity | File | Line | Issue |
|---|----------|------|------|-------|
| 1 | 🔴 **Critical** | `server/scorecard/fleet.ts:110-115` (`buildDeepLink`), `fleet.ts:232-240` (`selectBiggestLever`'s event branch), rendered at `client/src/pages/dashboard/BiggestLeverCard.tsx:107` | **R7's acceptance criterion is not met.** R7 requires the Biggest Lever card to deep-link "to that session's scorecard section"; T9's own Verification Checklist spells out the exact expected shape: `/sessions/:id#cache-scorecard`. But `selectBiggestLever`'s event branch (`fleet.ts:232`) does `const view = priceWasteEntry(best.entry, best.sessionId, pricing); return { ...view, state: "event", ... }` — spreading in `priceWasteEntry`'s `deepLink`, which is built by `buildDeepLink(sessionId, turnNumber)` (`fleet.ts:110-115`): `turnNumber !== null ? "/session/:id/turn/:n" : "/sessions/:id#cache-scorecard"`. Since a resolvable turn is the *common* case (T2: "a missing turn resolves to the anchor" is the rare exception), the Biggest Lever card's "Investigate →" link points into **Turn Inspector**, not the session's Cache Scorecard section, for virtually every real waste event. I verified this directly: `server/scorecard/fleet.test.ts:178-185` itself proves the behavior (`priceWasteEntry` with `turnNumber: 4` → `deepLink === "/session/s1/turn/4"`), and `selectBiggestLever` reuses that exact function with no override. The bug is masked in the client: `BiggestLeverCard.test.tsx` (line 24 `turnNumber: 6`, line 35 `deepLink: "/sessions/session-aaaa1111#cache-scorecard"`) and the matching Storybook fixture both hand-set a combination the real server would never produce together. `server/routes/scorecard.test.ts` never asserts `deepLink` on the biggest-lever endpoint at all. **Recommendation:** give `selectBiggestLever` (or a thin wrapper in `routes/scorecard.ts`) its own deep-link builder that always returns `/sessions/:id#cache-scorecard`, independent of `turnNumber` — reserve `buildDeepLink`'s turn-aware behavior for T8's per-event rows only, where it's correct. Add a route-level test asserting this for a winning event with a resolvable turn. |
| 2 | 🟠 High | `cypress/e2e/session-detail.cy.ts`, `cypress/e2e/dashboard.cy.ts` | ARCH-124's own "Cypress E2E (spanning T5/T8/T9 — run before merge)" section and Change Footprint row call for new deep-link, range-selection, and live-append→WS→refetch scenarios in these two files. `git diff main...feat/124/cache-scorecard --stat -- cypress/` is **empty** — zero scorecard-related changes. This leaves R9's actual acceptance criterion ("appending fixture lines that introduce a bust updates the visible scorecard without a page reload") unverified end-to-end; only unit-level WS-invalidation logic and isolated component rendering are covered. *(Mitigating: the PR description already discloses this explicitly as a "Known gap," citing the ARCH doc's own "not a standalone task" framing — this is a disclosed, not hidden, gap. Still, ARCH says "run before merge," so it's listed here as a blocking item, not a surprise.)* **Recommendation:** add the deep-link/range-selection/live-append scenarios and run `npm run test:e2e` before merge — or explicitly re-scope/defer this in the ARCH doc if the team decides it's genuinely out of scope for this PR. |
| 3 | ⚠️ Manual | `server/ingest/benchmark.ts`, N2 | `computeScorecard` is verified O(n log n) by inspection and correctly wired into the existing lazy `recompute()` gate. But no `bench:ingest` benchmark-log entry exists for this PR in `specs/claude-lens-plan.md`, and (per the performance check below) `bench:ingest` doesn't exercise the two new HTTP routes at all — only ingest + the metrics engine. The PR description's "no material `bench:ingest` regression" claim is true for recompute cost but doesn't cover the routes' allocation cost (see the consolidated store.ts finding below). **Action:** run and record `bench:ingest` per the plan's convention, and treat the route-level cost as a separate, not-yet-measured concern. |

Also noted, not a standalone finding: `server/turn-inspector/projector.ts` (+ its test) was touched to match T6's `buildCacheStrip` signature change — a correct, necessary edit, but not listed anywhere in ARCH's Change Footprint or T6's Files Expected. Low-severity scope-drift, not a defect. `WasteCostBasis`'s `"estimated"` union member (`shared/scorecard-contract.ts:79`) is never produced by any code path (only `"computed"`/`"unavailable"` are) — dead code, harmless.

---

## Code Quality

No Critical/High findings. Layer boundaries, naming, and TS usage are solid and consistent with the `gates/` reference implementation this PR explicitly mirrors.

| # | Severity | File | Line | Issue |
|---|----------|------|------|-------|
| 4 | 🟡 Medium | `shared/settings-contract.ts` (`isValidScorecardThresholds`) vs. `server/scorecard/thresholds.ts` (`getScorecardThresholds`) | — | **Verified by direct execution.** `isValidScorecardThresholds({ A: 40 })` returns `true` (it only checks ordering pairwise among fields *present in the patch*), but `getScorecardThresholds({ scorecardThresholds: { A: 40 } })` merges that over the defaults (`B: 85`), the merged-order check `40 > 85` fails, and the resolver silently reverts **all four bands** to `{A:95,B:85,C:70,D:50}` — the validated `A: 40` never takes effect, with no error surfaced anywhere. A `PUT /api/config` with that single-field patch returns 200 and echoes `{A:40}` back, implying it's live when it silently isn't. Not reachable via the shipped Settings UI (`ThresholdsPanel.tsx` always submits all four bands together and pre-validates), but reachable via the documented `PUT /api/config` API directly. **Recommendation:** either validate the *proposed patch merged onto current effective values*, or have the resolver report which field(s) it fell back on instead of silently discarding a validated value. |
| 5 | 🟡 Medium | `server/scorecard/engine.ts` | `computeScorecard`, ~115 lines | One function does setup, the full per-call fold (running-state bookkeeping, K2 classification, decomposition math, duplicated-warmup detection, event construction), and the final aggregate math, all inline — well over the project's ~40-line guideline. `server/gates/engine.ts` keeps its orchestrator thin by delegating each check to its own named function; this engine does the analogous per-event work inline in the loop body. **Recommendation:** consider extracting the per-call step into a named helper (e.g. `classifyWrite(stream, index, state)`) so `computeScorecard` reads as a thin fold plus a final aggregate calc — not blocking, a maintainability suggestion. |
| 6 | 🟡 Medium | `server/session-detail/projector.ts` | `buildTimeline`, ~L290 (`compactionsAfterCall`) | `buildTimeline` still builds and returns `compactionsAfterCall: boolean[]`, but after T6's refactor to source `cause` from the shared classifier, neither caller (`projectSessionDetail`, `turn-inspector/projector.ts`'s `buildCacheNarrative`) reads it anymore — both destructure only `{ timeline }`. Confirmed via grep: the only remaining references are the declaration/accumulation/return inside `buildTimeline` itself. **Recommendation:** drop `compactionsAfterCall` from the return type and the per-call push — it's now dead computation on every Session Detail / Turn Inspector projection. |
| 7 | 💭 Low | `server/store/store.ts` | `getPricer()`, ~L230 | New public `Store.getPricer()` has no production caller (grepped across `server/` and `client/`) — only referenced from `store.test.ts`. `routes/scorecard.ts` uses the sibling `getPricing()`, which *is* wired. Either remove it or note what future caller it's for. |
| 8 | 💭 Low | `client/src/pages/session-detail/Scorecard.tsx`, `client/src/pages/dashboard/BiggestLeverCard.tsx` | — | Byte-identical `KIND_LABEL` map duplicated in both files (below the project's 3+-occurrence extraction threshold — flagged as an observation, not a hard finding). |

---

## Test Coverage

`tdd`/`test-after` tasks (T1–T7) are thoroughly covered. The three `ui`-mode tasks (T8–T10) deserve — and got — the closest look, since there's no red/green discipline guaranteeing coverage there.

| # | Severity | File | Line | Issue |
|---|----------|------|------|-------|
| 9 | 🟠 High | `client/src/pages/settings/ThresholdsPanel.tsx` | whole file | **No `.test.tsx` exists at all** — only `.stories.tsx`, and AGENTS.md explicitly states Storybook "is not a behavior test." Untested: `handleSave`'s `isValidScorecardThresholds` gate blocking the save with a `role="alert"` on invalid band order; `updateScorecardBandField`'s per-keystroke `[0,100]` clamp; and — most importantly — `onSuccess`'s double invalidation of `qk.prefixes.config` **and** `qk.prefixes.scorecard` (the entire reason a threshold edit propagates to every session's grade). `cypress/e2e/settings.cy.ts` only checks panel visibility and that budget/anomaly fields exist — it never touches the scorecard inputs, clicks Save, or exercises the validation error path. *(Mitigating: sibling settings panels — `PricingEditor`, `ScanRootsEditor` — share this same story-only gap, so it may be a pre-existing project convention rather than something new to this PR. Still flagged High because this is the exact seam that decides every session's grade, and the task brief specifically called it out for closest scrutiny.)* **Recommendation:** add `ThresholdsPanel.test.tsx` covering: an invalid band order blocking save with the alert shown; a valid save invalidating both query prefixes; a band value typed as `150` rendering clamped to `100`. |
| 10 | 🟡 Medium | `server/scorecard/fleet.test.ts` | ~L145-155 | The "caps calibrated uplift at one letter and never lowers" test only exercises the *upward* direction (fixed D → calibrated A, capped to C). No test proves calibrated bands can't pull a grade *below* its fixed value — `applyGrade`'s `Math.max(calibratedRank, fixedRank)` clamp is what A5 depends on for the "never lowers" half, and it's currently unverified in that direction (e.g., someone flips `max`→`min` in a refactor — nothing would catch it). **Recommendation:** add a case with a very-high-scoring calibration fleet (bands ≈ 99) plus one session scoring lower (fixed grade B); assert `applyGrade` still returns `"B"`, not a lower letter. |
| 11 | 🟡 Medium | `server/scorecard/fleet.test.ts` | ~L271 | A test titled "...filters by project/model/branch/host" only sets `filters: { project: [...] }` in its body. `matchesFilters`'s `model`/`branch`/`host` branches (`fleet.ts:161-169`) are never exercised anywhere in the diff — a regression breaking model/branch/host filtering on the Biggest Lever route would pass every existing test. **Recommendation:** extend the test (or add sibling cases) asserting exclusion on each of the other three filter dimensions. |
| 12 | 💭 Low | `client/src/pages/dashboard/BiggestLeverCard.test.tsx` | ~L93-104 | Only the `"prefix-bust"` `KIND_LABEL` mapping is asserted in RTL; the other three kinds only appear in Storybook. |
| 13 | 💭 Low | `client/src/pages/session-detail/Scorecard.tsx` | ~L132-140 | The hash-triggered focus-on-mount effect (R6/#3 deep-link behavior) has no test coverage anywhere (RTL or Storybook). |
| 14 | 💭 Low | `server/routes/scorecard.test.ts` | — | Neither route's 500 catch-block path is exercised. |

---

## `server/store/store.ts`'s `listScorecardCores()` — consolidated finding (performance + async-patterns + error-handling)

Three checks independently converged on the same code path from different angles; consolidated here per the dedup rule rather than repeated three times.

| # | Severity | File | Line | Issue |
|---|----------|------|------|-------|
| 15 | 🟠 High | `server/store/store.ts:826-843` (`listScorecardCores`); called from `server/routes/scorecard.ts:94` (single-session route, for calibration only) and `:145` (biggest-lever route, its entire data source) | — | **Full-fleet, whole-history `structuredClone` on every request, for a purpose that mostly doesn't need it.** `GET /api/sessions/:id/scorecard` calls `listScorecardCores()` — which deep-clones *every* session's full `CacheScorecardCore`, including its entire `writes: CacheCreationEntry[]` ledger and a `sessionMeta` object — purely to extract each core's `hygieneScore` (one number) for percentile calibration. With N sessions × M writes/session, that's O(N×M) allocation on a route that only needs O(N) scalars. This isn't a one-time cost per page view either: `client/src/ws.ts` invalidates the shared `["scorecard", …]` prefix on every `session-updated` message (~300–500ms debounce), so with Session Detail or Dashboard mounted during active use, this can re-run on every debounce flush. **Compounding:** within one single-session request, `getScorecardCore(sessionId)` (line 85) already clones that session's core once, and the fleet loop at line 94 clones the *same* session's core again — pure waste. **Is the clone even needed?** `getScorecardCore`/`listScorecardCores` are the *only* Store read accessors that `structuredClone`; `listSessions()`, `listTurns()`, and `listCalls()` in the same file all return live/shallow references with no cloning (matching the file's own header note that "Store does no aggregation itself"). Nothing downstream (`fleet.ts`'s `resolveBands`/`applyGrade`/`selectBiggestLever`) mutates a core or its entries — `priceWasteEntry` constructs new objects. The clone appears defensive, not load-bearing, and that reasoning isn't documented anywhere. **Event-loop impact:** this is synchronous work with no yield point — while it's clocking, no other request, WS flush, or ingest tick can progress. **Blast radius:** `listScorecardCores()` has no per-session try/catch, unlike two other places in the *same file* (`buildSearchSnapshot`, the health rollup) that explicitly isolate a corrupt session's `recompute()` failure so it can't blank a fleet-wide read. **I checked whether this is a new-to-this-PR regression:** it isn't — `listSessions()`/`listTurns()` share the identical lack of isolation, and are already called unguarded from `routes/metrics.ts`, `routes/cache-lab.ts`, `routes/sessions.ts`, and `routes/export.ts` today. So the "one bad session breaks everything" risk is a pre-existing, cross-cutting Store characteristic, not something #124 introduces — but this PR is the first to make the *fleet-wide clone cost* this heavy, and the Biggest Lever route is a brand-new surface where the *entire* payload depends on this one call succeeding for every session. **Recommendation:** (a) add a lighter accessor, e.g. `listScorecardScores(): Array<{ sessionId, mainThreadCalls, hygieneScore }>`, that reads scalars directly off `state.scorecardCore` without cloning `writes`/`sessionMeta`, reserving the full clone for the biggest-lever route which genuinely needs entry-level data; (b) have the single-session route's fleet loop reuse the already-cloned core for its own `sessionId` instead of re-cloning it; (c) confirm whether the clone is required at all given nothing mutates the result, and drop it if not; (d) if per-session isolation is worth adding, it's a Store-wide hardening question (also applicable to `listSessions`/`listTurns`), not scoped to this PR alone — worth a separate tracked item rather than blocking this one. |
| 16 | ⚠️ Manual | `server/ingest/benchmark.ts` | — | Grepped for `scorecard`/`biggest-lever`/`listScorecardCores` — zero matches. `bench:ingest` verifies recompute-laziness (real, confirmed) but never calls either new HTTP route, so it can't have caught the clone-cost pattern above. The PR's N2 claim should be read as scoped to recompute cost only, not route-level allocation cost. |

Also verified and **not** findings: `computeScorecard` is genuinely O(n log n) (one `partitionCacheStreams` sort dominates); `classifyCacheWrite` is O(1) per call; recompute laziness holds exactly as claimed; AbortSignal is correctly threaded from TanStack Query (not a fresh `AbortController`) in both new client components; the WS `"scorecard"` action is correctly routed through the same batching/coalescing window as the other 6 kinds.

---

## TypeScript Strictness

`npm run typecheck` passes clean. No Critical/High.

| # | Severity | File | Line | Issue |
|---|----------|------|------|-------|
| 17 | 🟡 Medium | `server/routes/scorecard.ts` | ~L120-146 | The Fastify `Querystring` generic (`{ project?: string; ... }`) is compile-time-only — no JSON schema backs it. A repeated query key (`?project=a&project=b`) would hand back a `string[]` at runtime, and `parseFilters`'s `splitFilterValue(value).split(",")` would throw a `TypeError` — caught by the route's own `try/catch` and degrading to a generic 500 instead of the 400 this is really a case of. This matches a codebase-wide convention of unchecked Fastify generics (`routes/gates.ts`, `routes/turn-inspector.ts` do the same — not a regression), but the CSV-split logic here is more exposed to it than single-value cases elsewhere. **Recommendation:** either add a minimal Fastify JSON schema, or defensively normalize (`Array.isArray(value) ? value[0] : value`) before `.split(",")`. |
| 18 | 💭 Low | `server/scorecard/fleet.ts:224`, `server/routes/scorecard.ts:96` | — | Two manual casts (`entry as CacheCreationEntry & { kind: WasteEventKind }`; `c.hygieneScore as number`) sit right after a `null`-excluding filter condition instead of using a type predicate. Both are correct today, but not compiler-verified — a later edit to the guard could silently desync the cast from reality. `hasWasteKind` in the same `routes/scorecard.ts` file is the right pattern already (a real type predicate) — worth reusing/sharing it for both spots. |

Verified sound, no issues: `exhaustiveArray`/`WASTE_EVENT_KINDS`; `SessionScorecardView`'s discriminated union (confirmed as a real distributed union via the compiler-enforced exhaustive `switch` in both `GradeBadge` and `BiggestLeverBody` — no `default`, both must return `React.JSX.Element` unconditionally); `LETTER_ORDER.indexOf` can never return `-1` (domain closed by `ScoreLetter`); array-index access in `engine.ts` (repo has no `noUncheckedIndexedAccess`, so the existing guards are extra defensiveness, not compensating for a real hole).

---

## React Patterns

No Critical/High. No hooks-rules violations, no confirmed stale closures, no stale query keys.

| # | Severity | File | Line | Issue |
|---|----------|------|------|-------|
| 19 | 🟡 Medium | `client/src/pages/session-detail/Scorecard.tsx:132-140` (same pattern verbatim in the pre-existing `ReportCardView.tsx`) | — | The hash-scroll-and-focus effect is correct *within* the component once it's mounted, but `id="cache-scorecard"` doesn't exist in the DOM until `useInView`'s `IntersectionObserver` fires — which only happens once something scrolls the placeholder into view. On a **fresh page load** at `/sessions/:id#cache-scorecard` where the section starts below the fold + outside the 200px `rootMargin` halo, the browser's native fragment-scroll finds nothing, the observer never fires, `inView` stays `false` forever, the query never runs, and the section never mounts — the deep link silently does nothing. This gap is **inherited from `ReportCardView.tsx`, not introduced by this PR** — but `BiggestLeverCard`'s "Investigate →" link and every null-turn `WasteEventView.deepLink` both produce exactly this URL, making it a newly-reachable dead end from a second, brand-new surface. Cross-references Finding #1 (R7) — this is specifically the fallback path Finding #1's recommended fix would route *more* traffic through. **Recommendation:** worth a small fleet-wide fix (check `location.hash` in the `useInView` gate itself, or force `enabled: true` when the hash matches on mount) — likely tracked separately since it also affects `ReportCard`. |

Also verified and not findings: the `biome-ignore lint/correctness/useExhaustiveDependencies` in `BiggestLeverCard.tsx`'s `useMemo` is genuinely safe (confirmed the `JSON.stringify(filters)` proxy is necessary since `filters` is always a fresh object); loading/placeholder/content height mismatches exist but are byte-for-byte the same as the pre-existing `ReportCard`/`AnomalyFeed` pattern, not a regression.

---

## Accessibility

| # | Severity | File | Line | WCAG | Issue |
|---|----------|------|------|------|-------|
| 20 | 🟠 High | `client/src/pages/session-detail/Scorecard.tsx` (`WasteEventRow`), ~L220-230 | — | 2.4.4, 4.1.2 | **Verified.** Every waste event with `turnNumber === null` gets the identical `aria-label` ("Open this session's Cache Scorecard section"), identical visible text ("View scorecard →"), and identical `href` — confirmed server-side, `fleet.ts`'s `buildDeepLink` returns the same anchor URL for *any* null turn, and `routes/scorecard.ts` runs `priceWasteEntry` over every entry in a session's event list, not just one. A session can have multiple `unattributed`/no-turn events in the same `<ul>`. A screen-reader user using a links-list (NVDA Insert+F7, VoiceOver rotor) hears the same link name repeated N times with no way to distinguish which waste event each one belongs to. **Recommendation:** key the label on something unique per event (timestamp, kind, or `eventId`). Also worth a Storybook/test case with 2+ null-turn events in one session — none currently exists. |
| 21 | 🟡 Medium | `client/src/components/GateStatusBadge.tsx:71-86`, reused at `Scorecard.tsx:82-86` | — | 1.3.1, 4.1.2 | `GateStatusBadge`'s `label` prop changes only the *visible* text; the `aria-label` computation ignores it, always emitting the generic "Score: X, Gate status: Y". `Scorecard.tsx` is the first caller to pass `label` alongside `letter` — `ReportCard` (rendered immediately before `Scorecard` on the same Session Detail page) and `Scorecard` now emit indistinguishable-by-ear announcements for two visually distinct badges. **Recommendation:** fold `label` into the `aria-label` computation. |
| 22 | 🟡 Medium | `client/src/pages/settings/ThresholdsPanel.tsx:294-300, 320-329` | — | 1.3.1 | The two new `<h3>` grouping rows ("Gate thresholds" / "Cache Scorecard thresholds") are plain `<tr><td colSpan={2}>` rows with no `<caption>`/`scope`/`role` tying them to the field rows below — screen-reader table-navigation mode won't recognize them as section headers. Extends (doesn't introduce) an existing gap in the same ungrouped table. **Recommendation:** low-effort — add a visually-hidden `<caption>` if this file is touched again. |

Verified, no findings: focus management on the section (`tabIndex={-1}` + meaningful `aria-label`, mirrors the already-reviewed `ReportCardView.tsx` pattern); no color-only signaling anywhere; contrast is AA-compliant using pre-existing project tokens; `ThresholdsPanel`'s new numeric inputs have correct `min`/`max`/`step`/label pairing; no hover-only affordance (native focus ring preserved).

---

## Error Handling (remaining, not already covered above)

| # | Severity | File | Line | Issue |
|---|----------|------|------|-------|
| 23 | 🟡 Medium | `server/routes/scorecard.ts:153` | — | The biggest-lever route's catch-all log (`app.log.error({ err }, ...)`) has no `sessionId`, unlike the `[health] skipping session ${sessionId}` precedent elsewhere in the codebase — if Finding #15's per-session isolation is ever added at the Store layer this becomes moot, but as things stand today, diagnosing "one session broke the whole dashboard card" requires bisecting the fleet by hand. |
| 24 | 💭 Low | `client/src/pages/dashboard/BiggestLeverCard.tsx:76-79` | — | Error state is static text with no retry affordance, unlike `Scorecard.tsx`'s `EmptyState` + Retry button. Minor inconsistency, not blocking. |

**Checked and excluded as a false positive:** a proposed finding that `engine.ts`'s `hitRatio` should return `null` (not `0`) on a zero denominator, matching `wasteRatio`'s sibling handling — this is explicitly, deliberately specified in ARCH-124 (lines 85, 372, 425): `hitRatio` intentionally returns `0` to match `derive-session.ts`'s existing `cacheHitPct` semantics exactly, avoiding a second hit-rate definition in the app. Not a defect.

---

## Async Patterns (remaining, not already covered above)

| # | Severity | File | Line | Issue |
|---|----------|------|------|-------|
| 25 | 🟡 Medium | `client/src/api/scorecard.ts:65-68` (`readErrorMessage`) | — | `response.json().catch(() => null)` also swallows a genuine in-flight `AbortError` (fetch ties the signal to the body-stream read, not just header resolution), not just JSON-parse failures. TanStack Query relies on recognizing `AbortError` to silently discard a cancelled `queryFn`; here, a param-change or unmount cancellation instead surfaces as a normal `ScorecardApiError`, briefly flipping the query to error state for what was just a cancellation. Asymmetric with the 2xx path, which lets aborts propagate correctly. **Recommendation:** re-throw when the caught error is an `AbortError`. |
| 26 | 💭 Low | `server/settings.ts` (`writeConfig`) | — | Pre-existing, not introduced by this PR: read-then-write with no lock means two concurrent `PUT /api/config` requests can lose one side's patch. `scorecardThresholds` just rides the same already-existing path as `budget`/`gateThresholds`/etc. No action needed for this PR specifically. |

---

## Manual Checks Required

- [ ] Run `npm run bench:ingest` and record the benchmark-log entry per `specs/claude-lens-plan.md` convention (recompute laziness is verified by inspection; the route-level clone cost from Finding #15 is not covered by this benchmark and would need a separate check if it matters).
- [ ] Run `npm run test:e2e` with the ARCH-mandated new Cypress scenarios added (Finding #2) before merging.
- [ ] Confirm with the team whether the `PUT /api/config` reachable-but-UI-unreachable threshold-discard bug (Finding #4) is worth fixing now or tracking separately, given it's not reachable through the shipped UI.

## Prioritized Action Items

### Must Fix (🔴 Critical / 🟠 High)
1. **[Finding #1]** Fix the Biggest Lever card's deep link — it must always point to `/sessions/:id#cache-scorecard`, never Turn Inspector, regardless of whether the winning event's turn resolves. Add a route-level regression test.
2. **[Finding #2]** Add the ARCH-mandated Cypress E2E scorecard scenarios (deep-link, range-selection, live-append→WS→refetch) and run `npm run test:e2e` before merge — or get explicit team sign-off to defer, since ARCH states "run before merge."
3. **[Finding #9]** Add `ThresholdsPanel.test.tsx` — this is the seam that decides every session's grade, and it currently has zero automated coverage.
4. **[Finding #15]** Add a lighter Store accessor for calibration scores (or confirm/drop the unneeded clone) so the single-session scorecard route stops deep-cloning the entire fleet's write ledgers on every request.
5. **[Finding #20]** Differentiate the `aria-label`/link text for waste events with `turnNumber === null` so multiple such events in one session aren't announced identically to screen-reader users.

### Should Address (🟡 Medium)
Findings #4 (validator/resolver silent-discard mismatch), #5 (computeScorecard size), #6 (dead `compactionsAfterCall`), #10/#11 (fleet.test.ts coverage gaps), #17 (unchecked Fastify querystring shape), #19 (deep-link-before-mount gap, likely a shared fix with ReportCard), #21/#22 (accessibility), #23 (missing sessionId in error log), #25 (AbortError swallowed).

### Nice to Have (💭 Low)
Findings #7, #8, #12, #13, #14, #18, #24, #26, plus the two doc-precision notes under Task Completion.

---
*Generated by Review — 2026-07-28 13:20*
