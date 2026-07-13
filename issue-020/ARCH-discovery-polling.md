# Architecture: Discovery + polling (#P2-3)

> **Date:** 2026-07-13
> **Phase:** 2 of 5 (System Architecture)
> **Requirements source:** `specs/issues/P2-3-discovery-polling.md` (GitHub #20); architecture §4 (classification, L-file location), §5.1–5.2 (discovery, polling)
> **Type:** feature

## Architecture Summary

P2-3 delivers file **discovery** and the two-speed **poller** as standalone, fully-tested modules under `server/ingest/`. Discovery is a stateless `fast-glob` snapshot that classifies each file T/C/B/L by its dot-separated name and checks the L-file (`cost-log.jsonl`) explicitly at `~/.claude/` (outside the projects glob). The poller owns a `FileRegistry` (`Map<absPath, RegisteredFile>`, keyed by absolute path — where overlapping-root dedupe happens) and runs two timers: a fast `fs.stat` loop (2–5s) that fires `onFileChanged` on growth, and a slow re-discovery loop (~30s) that fires `onFileAdded`/`onFileRemoved`. Consumers reach the pipeline through an injected `IngestEvents` callback seam; the tailer (#P2-4) will subscribe to those events and extend `RegisteredFile` with a byte `offset`. Per the decisions log, the actual wiring of discovery→poller→tailer→parser→store into app boot belongs to **#P2-7** — so P2-3 ships inert, with no change to the running server.

## Inferred Requirements (if Mode B / no REQ)

_Not applicable — requirements come from issue #20 and architecture §4/§5. Acceptance criteria (verbatim from the issue) are traced in the Decisions Log below as AC1–AC4:_

| ID  | Acceptance criterion (from #20)                                                                 |
|-----|------------------------------------------------------------------------------------------------|
| AC1 | Unit tests for classification; a file created after boot is picked up within one slow-loop interval |
| AC2 | A session whose source file is deleted is removed from the store on the next discovery pass     |
| AC3 | Overlapping scan roots do not create duplicate sessions (dedupe by absolute file path)          |
| AC4 | App boots cleanly when a configured scan root does not exist or contains no `.jsonl` files       |

## High-Level Structure

```
                 ScanConfig { roots[{path,label?}], claudeDir, fast/slowIntervalMs }
                          │
   ┌──────────────────────▼───────────────────────┐
   │  discovery.ts  (stateless)                    │
   │   classifyFilename(name) -> FileClass  (pure) │
   │   discover(config) -> DiscoveredFile[]        │
   │     • fast-glob **/*.jsonl per root           │
   │     • path.resolve + dedupe by abspath        │
   │     • explicit stat of claudeDir/cost-log.jsonl│
   └──────────────────────┬───────────────────────┘
                          │ snapshot
   ┌──────────────────────▼───────────────────────┐
   │  poller.ts   owns FileRegistry Map<abspath,RF>│
   │   slow loop ~30s: discover() -> reconcile()   │──► onFileAdded / onFileRemoved
   │   fast loop 2–5s: fs.stat registered files    │──► onFileChanged
   │   start()/stop(); runDiscovery()/pollOnce()   │        (IngestEvents seam)
   └───────────────────────────────────────────────┘
                          │
         (subscribed later by #P2-4 tailer → #P2-6 store, wired in #P2-7)
```

Everything here is **new** code under `server/ingest/`. Nothing existing is modified. The modules are not imported by `server/app.ts` boot — that assembly is #P2-7.

## Tech Choices

| Area              | Decision                                              | Alternatives Considered              | Rationale                                                                 |
|-------------------|-------------------------------------------------------|--------------------------------------|---------------------------------------------------------------------------|
| File discovery    | `fast-glob ^3.3.3` (`**/*.jsonl` per root)            | `fs.readdir` recursion; `glob`       | Already a pinned dep (arch §2); handles nested project slugs; fast        |
| Change detection  | Polling (`fs.stat`, 2–5s fast / ~30s slow)            | `chokidar` / `fs.watch`              | Arch §5.2 rejects watchers — polling has zero platform quirks, sub-second reaction not needed |
| Consumer seam     | Injected callback interface `IngestEvents`            | Node `EventEmitter`; delta returns   | Simplest typed contract; poller still owns the loop; testable with spies; enhanceable later |
| Registry identity | `Map<absolutePath, RegisteredFile>`                   | Keyed by sessionId; stateless diff   | Absolute path is the dedupe key for overlapping roots (AC3) and the future tailer offset key |

## Patterns & Conventions

- **Pure core, effectful shell** — `classifyFilename` is pure (mirrors the parser's `parseTranscriptLine` style); `discover`/poller do the fs I/O. Keeps the classification table trivially unit-testable.
- **Caller-owned state, injected collaborators** — follows the parser convention where the caller owns the `Set<string>` seen-set; here the poller takes `(config, events)` and owns the registry. No module-level singletons.
- **ESM / NodeNext imports** — `"type": "module"`, strict TS; relative source imports carry `.js` extensions (e.g. `import { classifyFilename } from "./discovery.js"`), matching `parse-transcript.ts`.
- **Never throw out of the loop** — fs errors (`ENOENT`, glob failures) are caught per-file/per-root and skipped; a malformed environment degrades to empty state (arch §5.4's "count, never throw" ethos applied to discovery).
- **Colocated vitest tests** — `*.test.ts` next to source; fixtures under `test/fixtures/`; per-test scratch dirs via `fs.mkdtemp` for premium/L cases.

## Data Models

### FileClass (classification result)

**Purpose:** the typed outcome of `classifyFilename`, carrying the tier class and (for T/C/B) the session it belongs to.

**Key fields:**
| Field    | Type / Constraint                                                                 | Notes                                              |
|----------|-----------------------------------------------------------------------------------|----------------------------------------------------|
| `kind`   | `"transcript" \| "cost" \| "turn-boundaries" \| "cost-log" \| "unknown"`          | T / C / B / L / unrecognized                       |
| `sessionId` | `string` (present for transcript/cost/turn-boundaries only)                    | filename with the recognized suffix stripped        |

**Classification rules (order matters):**
- exact `cost-log.jsonl` → `{kind:"cost-log"}` (**L**)
- `*.turn-boundaries.jsonl` → `{kind:"turn-boundaries", sessionId}` (**B**)
- `*.cost.jsonl` → `{kind:"cost", sessionId}` (**C**)
- `*.jsonl` (anything else ending `.jsonl`) → `{kind:"transcript", sessionId}` (**T**)
- otherwise → `{kind:"unknown"}`
- Dot-separated only: `<uuid>_cost.jsonl` is **not** premium — it falls through to `transcript` on the `<uuid>_cost` stem (arch §4: "Do not use underscore forms").

### RegisteredFile (registry entry)

**Purpose:** a tracked file in the poller's `FileRegistry`, holding enough state to detect growth.

**Key fields:**
| Field       | Type / Constraint          | Notes                                                       |
|-------------|----------------------------|-------------------------------------------------------------|
| `path`      | `string`, absolute, unique | Map key; the AC3 dedupe identity                            |
| `class`     | `FileClass["kind"]`        | T/C/B/L                                                     |
| `sessionId` | `string?`                  | absent for the L-file                                       |
| `root`      | `string`                   | which scan root it was discovered under                    |
| `label`     | `string?`                  | root label → future host dimension                         |
| `size`      | `number`                   | last observed byte size (growth detection)                 |
| `mtime`     | `number`                   | last observed mtime ms (growth detection)                  |
| _(offset)_  | _added by #P2-4_           | byte offset for incremental tailing — reserved, not set here |

**Lifecycle:** registered on first discovery (`onFileAdded`) → `size`/`mtime` updated on each fast-loop change (`onFileChanged`) → deleted from registry when absent from a slow-loop snapshot (`onFileRemoved`).

## API Contracts / Interfaces

### discovery.ts

**Boundary:** internal module (pure classify + fs snapshot). Imported by `poller.ts` and, later, #P2-7.

**Operations:**
| Op                 | Signature                                             | Purpose                                  | Errors / Returns                                    |
|--------------------|------------------------------------------------------|------------------------------------------|-----------------------------------------------------|
| `classifyFilename` | `(name: string) => FileClass`                        | Name → tier class (pure)                 | Never throws; unrecognized → `{kind:"unknown"}`     |
| `discover`         | `(config: ScanConfig) => Promise<DiscoveredFile[]>`  | Glob roots + explicit L check → snapshot | Missing/empty root → `[]`; catches glob/stat errors  |
| `resolveScanConfig`| `(cli: {roots?: string[]}) => ScanConfig`            | CLI/defaults → config                    | Defaults roots `[~/.claude/projects]`, claudeDir `~/.claude` |

`DiscoveredFile = { path: string; class: FileClass["kind"]; sessionId?: string; root: string; label?: string }`

### poller.ts

**Boundary:** internal module; owns the registry and the timer loop; pushes to the `IngestEvents` seam.

**Operations:**
| Op              | Signature                                     | Purpose                                            | Errors / Returns                     |
|-----------------|-----------------------------------------------|----------------------------------------------------|--------------------------------------|
| constructor     | `new Poller(config: ScanConfig, events: IngestEvents)` | Wire config + callbacks                     | —                                    |
| `start`         | `() => void`                                  | Begin fast + slow timers (after an initial discovery) | —                                 |
| `stop`          | `() => void`                                  | Clear both timers                                  | Idempotent                           |
| `runDiscovery`  | `() => Promise<void>`                         | One slow pass (discover → reconcile) — deterministic test hook | Emits added/removed       |
| `pollOnce`      | `() => Promise<void>`                         | One fast pass (stat registered files) — deterministic test hook | Emits changed; swallows ENOENT |

`IngestEvents = { onFileAdded?(f: RegisteredFile): void; onFileChanged?(f: RegisteredFile): void; onFileRemoved?(f: RegisteredFile): void }`

**Auth requirements:** none — in-process local filesystem, decoupled from HTTP (arch §5 intro).

## Module Boundaries

| Module / Package            | Responsibility                                             | Allowed Dependencies                          |
|-----------------------------|------------------------------------------------------------|-----------------------------------------------|
| `server/ingest/discovery.ts`| Classify filenames; produce a deduped discovery snapshot   | `fast-glob`, `node:path`, `node:fs`, `node:os`|
| `server/ingest/poller.ts`   | Own `FileRegistry`; run the two-speed loop; emit events    | `./discovery.js`, `node:fs`                   |
| _(consumers)_               | Subscribe to `IngestEvents` (tailer #P2-4 → store #P2-6)   | wired by #P2-7; not imported here             |

Boundary rule preserved (arch §3): `ingest/` is the only module that writes the store; `routes/` never touch the filesystem. P2-3 adds no route and no store write — it only defines the seam.

## Cross-Cutting Concerns

- **Errors:** every fs boundary (`fast-glob`, `fs.stat`, the explicit L-file stat) is wrapped; `ENOENT` and glob failures degrade to empty/skip, never propagate. A missing or empty root yields `[]` (AC4). Removal is reported via `onFileRemoved` on the next slow pass, not by throwing.
- **Logging & metrics:** minimal. Malformed *content* is out of scope (parser's job); discovery only tracks file presence. A per-file error counter for tail/parse surfaces later on the Data Health page (#P2-6+), not here.
- **Auth / authz:** none — local, in-process, no HTTP surface.
- **Performance:** fast loop is O(files) `stat` calls every 2–5s and never reads file bodies (a 10M-line file costs one `stat`); `fast-glob` runs only on the ~30s slow loop. Suits hundreds of session files single-threaded (arch §5.7).
- **Security:** scan roots are user-supplied local paths; no traversal concern. No secrets, no network.
- **Migrations / rollout:** none. Modules are inert until #P2-7 wires them, so shipping P2-3 cannot regress the running app; "rollback" = the code is simply unreferenced.

## Out of Scope

- Byte-offset tailing / incremental reads (#P2-4) — P2-3 only reports that a file changed.
- Store writes, session derivation, prune-from-store (#P2-6) — P2-3 emits `onFileRemoved`; the store acts on it later.
- Warm-start cache (#P2-5).
- WS invalidation emission + full boot assembly (#P2-7).
- Parsing file *contents* (#P2-2, already done) — discovery classifies by name only.
