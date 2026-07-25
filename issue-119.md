# Issue #119 — feat: per-query instrumentation for /api/metrics (slow-query logs, Server-Timing, event-loop lag)

**Plan task:** — (unphased) · **Phase:** — (unphased) · **PR(s):** #121 · **Closed:** 2026-07-25 · [GitHub issue #119](https://github.com/foyzulkarim/claude-lens/issues/119)

Follow-up to the [#118](issue-118) event-loop incident: Fastify's `responseTime` log proved a
`/api/metrics` request took 91.5s but said nothing about *which query shape* burned the time or
*where* it went, and could not tell "this request was slow" from "this request was queued behind a
slow one." This issue adds three server-side observability signals, none of which change the
response body or any product behavior:

1. **A structured per-query log line** on `/api/metrics` naming the query shape (measures,
   dimensions, grain, range span in days, mode, compare/smoothing) and a timing breakdown
   (`inputMs`, `filterGroupMs`, `scopeMs`, `groupCount`, `bucketCount`, `computeMs`, `engineMs`,
   total) — emitted at `info`, escalated to `warn` above a ~250ms slow-query threshold. A
   `bucketCount: 13608` in a warn line would have named the #118 bug on day one.
2. **A `Server-Timing` response header** carrying the same sub-phase breakdown, so it renders per
   chart in the DevTools Network → Timing tab without server-log access.
3. **An event-loop lag monitor** (`perf_hooks.monitorEventLoopDelay`) that logs a `warn` when
   sustained p99 lag exceeds ~200ms — the direct signal for "one synchronous query starved every
   other request."

The breakdown escapes the pure `metrics()`/`metricsScatter()` engine via an **optional mutable probe
out-param** it populates in place, leaving the `Series[]`/`ScatterMetricsResult` return contract (and
every existing caller and test) untouched. All thresholds, the probe type, the log/header formatters,
and the monitor factory live in one new module, `server/observability.ts`. Zero new dependencies
(native `perf_hooks`); the monitor is flag-gated (`enableEventLoopMonitor`) so the test suite spins
no timers.

## Docs

- [Architecture](ARCH-119-metrics-query-instrumentation) — three observability signals, the probe
  out-param design, and the three-task breakdown (T1 module → T2 log+header, T3 monitor)
- [Review](CODE-REVIEW-PIPELINE-119-metrics-query-instrumentation) — pipeline review of PR #121
  (`feat/119/metrics-query-instrumentation` → `main`), with the re-review delta

## Outcome

Shipped in PR #121 (`feat/119/metrics-query-instrumentation` → `main`), all three tasks done. Every
acceptance criterion met: each `/api/metrics` request now logs one structured shape+breakdown line
(warn above threshold), responses carry a `Server-Timing` header, sustained p99 event-loop lag warns
with the measured value, thresholds are named constants in one module, and unit coverage pins the
log shape, header, and info↔warn threshold behavior. No JSON body, status code, or client change —
purely additive header + server logs. Review verdict **⚠️ PASS WITH FINDINGS** (3 High, 9 Medium,
10 Low) → **✅ PASS** after every finding was fixed in-branch; the full gate re-ran green at 1,674
tests.
