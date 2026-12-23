# Claude Lens — Issue Archive

Finished-issue artifacts — requirements, architecture, and code-review docs — land here once their
issue closes and its working copy is retired from `specs/`. Layout convention:
`docs/wiki-structure.md` in the main repo. Each issue gets one hub page below; its documents hang
off the hub, not off this index. Issues are grouped by phase (mirrored from `docs/claude-lens-plan.md`
— ✓ done / ◐ in progress) and sorted by issue number within each group; issues with no plan-task ID
land under Unphased.

## Phase 0 — Spec closure & repo prep ✓ done

- [Issue-007 #P0-2 — Move V1 app into legacy/](issue-007)
- [Issue-008 #P0-3 — Synthetic JSONL fixtures](issue-008)
- [Issue-009 #P0-4 — npm name check](issue-009)
- [Issue-011 #P0-6 — GitHub project scaffolding](issue-011)
- [Issue-012 #P0-7 — Data inventory (observed-field evidence)](issue-012)
- [Issue-065 #P0-8 — Harden closed-issue wiki archive convention](issue-065)

## Phase 1 — Bootstrapping ✓ done

- [Issue-013 #P1-1 — Scaffold three-root TS package](issue-013)
- [Issue-014 #P1-2 — Dev & build toolchain](issue-014)
- [Issue-015 #P1-3 — CI](issue-015)
- [Issue-016 #P1-4 — Storybook setup](issue-016)
- [Issue-017 #P1-5 — Linting + formatting](issue-017)
- [Issue-066 #P1-6 — Wiki-archive maintenance: backfill issue-013 PR(s) field; archive #8/#18](issue-066)

## Phase 2 — Data engine ✓ done

- [Issue-018 #P2-1 — Shared contracts](issue-018)
- [Issue-019 #P2-2 — Transcript parser + dedupe](issue-019)
- [Issue-020 #P2-3 — Discovery + polling](issue-020)
- [Issue-021 #P2-4 — Tailer](issue-021)
- [Issue-022 #P2-5 — Warm-start cache](issue-022)
- [Issue-023 #P2-6 — Store + derivations](issue-023)
- [Issue-024 #P2-7 — Boot & memory validation on real data](issue-024)
- [Issue-025 #P2-8 — Metrics engine: measures, dimensions, grain](issue-025)
- [Issue-026 #P2-9 — Distributions + smoothing + compare](issue-026)
- [Issue-027 #P2-10 — `POST /api/metrics` route](issue-027)

## Phase 3 — Steel thread ✓ done

- [Issue-028 #P3-1 — Fastify assembly + WS invalidation bus](issue-028)
- [Issue-029 #P3-2 — React shell](issue-029)
- [Issue-030 #P3-3 — Global filter bar + URL sync](issue-030)
- [Issue-031 #P3-4 — Chart layer + one live chart](issue-031)
- [Issue-032 #P3-5 — Cypress setup + steel-thread smoke spec](issue-032)

## Phase 4 — Pages & features ◐ in progress

- [Issue-033 #P4-1 — Shared dashboard primitives](issue-033)
- [Issue-034 #P4-2 — Dashboard page](issue-034)
- [Issue-035 #P4-3 — Search index + prompt search](issue-035)
- [Issue-036 #P4-4 — Sessions page](issue-036)
- [Issue-037 #P4-5 — Session Detail page](issue-037)
- [Issue-038 #P4-6 — Turn Inspector page](issue-038)
- [Issue-039 #P4-7 — Projects page](issue-039)
- [Issue-040 #P4-8 — Models page](issue-040)
- [Issue-041 #P4-9 — Cache Lab page](issue-041)
- [Issue-042 #P4-10 — Trends, Calendar & Budget page](issue-042)
- [Issue-043 #P4-11 — Gates engine](issue-043)
- [Issue-044 #P4-12 — Report Card UI + gate feeds](issue-044)
- [Issue-045 #P4-13 — Premium tier: C/B/L parsers + upgrades](issue-045)
- [Issue-046 #P4-14 — Data Health page + `/api/health`](issue-046)
- [Issue-047 #P4-15 — Settings page + config/local-store](issue-047)
- [Issue-048 #P4-16 — Explore page](issue-048)
- [Issue-049 #P4-17 — Export](issue-049)
- [Issue-050 #P4-18 — Cross-page E2E flows (Cypress)](issue-050)
- [Issue-084 #P4-19 — Accessible time-series charts](issue-084)

## Phase 5 — Finalize & publish ◐ in progress

- [Issue-051 #P5-1 — Performance pass](issue-051)
- [Issue-052 #P5-2 — Package hygiene + npx cold-start](issue-052)
- [Issue-053 #P5-3 — Docs](issue-053)
- [Issue-054 #P5-4 — Publish v0.1.0](issue-054)

## Phase 6 — Comprehension, differentiation & distribution ◐ in progress

- [Issue-129 #P6-1 — Release cut with premium-tier C/B/L parsers (#109)](issue-129)

## Unphased

- [Issue-085 — chore: parallel worktree execution infrastructure](issue-085)
- [Issue-090 — bug: replace placeholder model context-window limits with verified values](issue-090)
- [Issue-094 — bug: ECharts legend silently dropped in shared Chart wrapper](issue-094)
- [Issue-098 #P4-20 — Dashboard live-update flicker fix (ad-hoc)](issue-098)
- [Issue-112 #P4-21 — Producer side of the premium cost-capture tier (ad-hoc)](issue-112)
- [Issue-113 — bug: Sessions page - Prompt search index failed to build](issue-113)
- [Issue-118 — bug: wide-range /api/metrics queries pin the event loop for 15–90s](issue-118)
- [Issue-119 — feat: per-query instrumentation for /api/metrics (slow-query logs, Server-Timing, event-loop lag)](issue-119)
- [Issue-122 — bug: Dashboard tokens-mode chart contradicts the Total-tokens tile (plots uncached input only)](issue-122)
- [Issue-124 — feat: cache scorecard — per-session hygiene grade + Biggest Lever dashboard card](issue-124)
- [Issue-126 — feat: explain Report Card / Cache Scorecard jargon via info modals](issue-126)
- [Issue-150 — bug: computed cost is $0 or stale because the pricing table does not match current models](issue-150)
