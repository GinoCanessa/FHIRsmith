# FHIRsmith module documentation

This directory is the canonical, developer-facing map of FHIRsmith: what each
module does, how it is wired into the server, what configuration it reads, what
it stores, and what it is coupled to. It exists so maintainers can reason about
the **impact of software changes** before making them — most immediately the
planned separation of the package services from the terminology services.

These docs are **hand-authored from the current code and `config-template.json`**,
not auto-generated and not aspirational. Each module has its own file; this page
is the overview and the index.

> **Scope note.** This set is purely additive. It does not modify the top-level
> `README.md` or any existing per-module `readme.md`. Where a module already has
> a readme, its doc here links to it as *further reading* rather than replacing
> it.

## Server as a plugin host

FHIRsmith is a single Node.js process (CommonJS, Express 5, Node ≥ 24) that acts
as a **host for independent feature modules**. The entry point is
[`server.js`](../server.js); its `initializeModules()` function walks the enabled
modules in `config.json` and wires each one into the shared Express `app`.

Only modules with `modules.<key>.enabled === true` are constructed and mounted;
everything else is skipped. A module that throws during initialization aborts
startup (the error is logged and re-thrown).

### Three wiring patterns

Modules attach to the HTTP surface in one of three ways. Knowing which pattern a
module uses tells you how its routes are mounted and how much of the app it can
see.

| Pattern | How it mounts | Modules |
|-|-|-|
| **Class exposing a `router`** | `new Module(stats)` → `await initialize(config)` → `app.use('<route>', module.router)` | `shl`, `vcl`, `packages`, `registry`, `publisher`, `token`, `npmprojector` |
| **Singleton exposing a `router`** | `await module.initializeXigModule(stats, config)` → `app.use('/xig', module.router)` | `xig` |
| **Registers directly on `app`** | `new Module(stats)` → `await initialize(config, app)` (the module mounts its own routes/endpoints) | `tx`, `folder`, `extension-tracker` |

The direct-on-`app` pattern is used by modules that need to register **multiple**
route trees at configurable paths (`tx` mounts one router per configured FHIR
endpoint; `folder` mounts one per configured folder; `extension-tracker` mounts
at a configurable `url`).

### Module lifecycle

The common shape of a module is:

```text
constructor(stats)                 // receive the shared ServerStats instance
await initialize(config[, app])    // async setup: open DBs, load data, build routers,
                                   //   start timers/cron; `app` passed only to the
                                   //   "registers directly on app" modules
router  /  routes on app           // the HTTP surface
getStatus()                        // optional: health/status summary (most modules)
shutdown()                         // optional: close DBs, clear timers, stop children
```

- `stats` is a single [`ServerStats`](../stats.js) instance shared by every
  module (see below).
- `initialize` is `async` and receives that module's config slice
  (`config.modules.<key>`). The three "registers directly on `app`" modules also
  receive the Express `app`.
- `getStatus()` and `shutdown()` are conventions, not enforced by an interface,
  and a few modules deviate (e.g. `xig` has no `getStatus()` — health is exposed
  via its `/xig/status` route instead).

### `ServerStats` — the shared telemetry object

[`stats.js`](../stats.js) defines `ServerStats`, constructed once in
`initializeModules()` and handed to every module. It:

- samples process metrics (heap, requests/min, turnaround time, event-loop
  delay) every 10 minutes and keeps a rolling 24-hour `history`;
- aggregates cache metrics from modules that register themselves in
  `cachingModules` (chiefly `tx`);
- tracks named background tasks (`addTask` / `task` / `taskDone` / `taskError`)
  and renders them for the status pages.

Because it is shared, `ServerStats` is the main piece of cross-module state; a
module that reports cache or task metrics is coupled to it.

## Configuration model

Runtime configuration is a single `config.json` at the repo root, modelled on
[`config-template.json`](../config-template.json) (copy the template and fill it
in). The shape is:

```jsonc
{
  "server": { "port": 3000, "cors": { ... }, "trustProxy": true },
  "modules": {
    "<key>": { "enabled": true|false, ...module-specific keys... }
  }
}
```

- **`server.port`** — HTTP port (overridden by the `PORT` env var; default
  `3000`). The server listens on **HTTP only**; TLS is expected to be terminated
  by a reverse proxy (`trust proxy` is on by default so `X-Forwarded-*` is
  honoured).
- **`server.cors`** — a single app-level CORS policy applied to every module.
  Modules must **not** set their own `Access-Control-*` headers.
- **`modules.<key>.enabled`** — the on/off switch each module is gated behind.

> **Naming caveat — `ext-tracker` vs `extension-tracker`.** The config key is
> `ext-tracker` but the module directory and its doc are `extension-tracker`. The
> host reads `config.modules['ext-tracker']`. Doc filenames follow the directory
> names; this one intentionally differs from its config key.

Two rules this documentation follows about config keys, and that readers should
keep in mind:

1. **Document what the code actually reads, not just the template.** Some
   template keys are never consumed (e.g. `token.apple`, `token.rateLimit`), and
   some keys the code reads are absent from the template (e.g.
   `packages.masterUrl`, `publisher.pollInterval`, `token.csrfSecret`,
   `extension-tracker.folder`). Each module doc marks its keys as **consumed**,
   **template-only**, or **code-read (not in template)**.
2. **`config-template.json` contains `//` comments** (it is JSONC). A plain
   `JSON.parse`/`require` will throw — strip comments first if you parse it.

## Data-directory convention

No module writes runtime data into the source tree. All databases, caches, logs,
and mirrors live under a single **data directory**, resolved once by
[`library/folder-setup.js`](../library/folder-setup.js):

- location = `FHIRSMITH_DATA_DIR` if set, otherwise `./data`;
- modules obtain paths through the `folders` singleton — `folders.dataDir()`,
  `folders.subDir(name)`, `folders.filePath(...)` — rather than hard-coding
  paths.

A module's relative `database` / `mirrorPath` / etc. config values are resolved
under this directory (absolute paths are used as-is).

### Two SQLite libraries are in use

Most persistence modules use **`sqlite3`** (node-sqlite3, async/callback API):
`shl`, `packages`, `xig`, `token`, `publisher`. **`extension-tracker` uses
`better-sqlite3`** (synchronous API, WAL mode). Don't assume a single DB layer
across modules. `registry` persists to a **JSON file**, not SQLite at all.

## Shared `library/`

Cross-cutting helpers live in [`library/`](../library). One line each:

| File | Purpose |
|-|-|
| [`folder-setup.js`](../library/folder-setup.js) | Singleton resolving the data directory and all paths under it (`dataDir()`, `subDir()`, `filePath()`). |
| [`logger.js`](../library/logger.js) | Buffered, daily-rotating logger. Get child loggers with `Logger.getInstance().child({ module: 'name' })` — never `console.log` in production code. |
| [`html-server.js`](../library/html-server.js) | Singleton HTML template engine using `[%placeholder%]` markers; each module ships a `*-template.html`. |
| [`utilities.js`](../library/utilities.js) | Static `Utilities` helpers (`noString`, `existsInList`, `parseIntOrDefault`, `formatDuration`, …). |
| [`version-utilities.js`](../library/version-utilities.js) | FHIR version handling (semver + FHIR release codes like r3/r4/r5); a port of the Java `VersionUtilities`. |
| [`package-manager.js`](../library/package-manager.js) | FHIR NPM-style package resolution, fetching, and caching. |
| [`i18nsupport.js`](../library/i18nsupport.js) + [`languages.js`](../library/languages.js) | i18n from Java-style `.properties` files, plus BCP-47 language-tag parsing/matching. |
| [`html.js`](../library/html.js) | An XHTML node model/builder (`XhtmlNode`) with escaping, for building markup in code. |
| [`regex-utilities.js`](../library/regex-utilities.js) | RE2JS-backed regex helpers (linear-time, ReDoS-safe matching). |
| [`folder-content-loader.js`](../library/folder-content-loader.js) | Loads JSON FHIR terminology resources from a folder, synthesizing a package layout so the package providers can be reused. |
| [`cron-utilities.js`](../library/cron-utilities.js) | Turns a 5-field cron expression into a human-readable summary (for status pages). |

## Module index

Eleven modules, grouped by **service group** to tee up the planned
terminology-vs-package split. "Wiring" is the mount pattern from above; "Storage"
is the primary persistence.

| Doc | Config key | Route(s) | Wiring | Service group | Storage |
|-|-|-|-|-|-|
| [`tx.md`](tx.md) | `tx` | `/tx/r5`, `/tx/r4`, `/tx/r3` (config `endpoints[]`) | router per endpoint on `app` | **terminology** | YAML library + per-CodeSystem SQLite + terminology cache; Java tooling |
| [`registry.md`](registry.md) | `registry` | `/tx-reg` | class `router` | **terminology** | in-memory model persisted as JSON (`registry/registry-data.json`); **no SQLite** |
| [`packages.md`](packages.md) | `packages` | `/packages` | class `router` | **package** | SQLite + on-disk mirror; cron crawler |
| [`xig.md`](xig.md) | `xig` | `/xig` | singleton `router` | **package** | read-only SQLite XIG DB; daily cron auto-update |
| [`npmprojector.md`](npmprojector.md) | `npmprojector` | configurable `basePath` (default `/npmprojector`; template `/fhir`) | class `router` | **package** | reads a FHIR npm package; in-memory index; file watcher |
| [`publisher.md`](publisher.md) | `publisher` | `/publisher` | class `router` | platform | SQLite + build workspaces; spawns `java`/`git`/`npm`/`sushi`/`tar` |
| [`shl.md`](shl.md) | `shl` | `/shl` | class `router` | platform | SQLite + certificate files; cron cleanup; Java validator sub-process |
| [`token.md`](token.md) | `token` | `/token` | class `router` | platform | SQLite; OAuth (google/facebook/github) |
| [`vcl.md`](vcl.md) | `vcl` | `/VCL` | class `router` | platform | stateless (parser only) |
| [`folder.md`](folder.md) | `folder` | per-folder `url` (e.g. `/folder`) | registers on `app` | platform | read/write file server over configured folders |
| [`extension-tracker.md`](extension-tracker.md) | `ext-tracker` | `/ext-tracker` (config `url`) | registers on `app` | platform | **better-sqlite3** DB (WAL) |

**Service groups:** *terminology* (`tx`, `registry`) and *package* (`packages`,
`xig`, `npmprojector`) are called out explicitly because separating them into an
independently deployable service is the motivating follow-up. *platform* covers
the remaining general-purpose modules.

## Documentation conventions

Every module doc follows the same template so they can be scanned and compared
side by side. New modules should add a doc using this skeleton and a row in the
index above.

```markdown
# <Module> (`<route>`)

> One-line purpose. **Service group:** terminology | package | platform.
> **Config key:** `<key>` · **Enabled by default:** yes/no · **Wiring:** <pattern>.

## Purpose
<What it does in operator/caller terms.>

## API surface
<Routes/endpoints it exposes and notable request/response shapes. High level —
not an exhaustive per-endpoint reference.>

## Configuration
<`config.json` keys under `modules.<key>`, defaults, required vs optional. Mark
each key consumed / template-only / code-read (not in template).>

## Data & storage
<Databases, caches, files, and where they live under the data directory.>

## Dependencies
<External (Java, external services, spawned processes) and internal (shared
`library/`, other modules).>

## Lifecycle & scheduled jobs
<constructor(stats) → initialize(config[, app]) → router/app registration →
getStatus()/shutdown(); any cron/interval jobs and their schedules.>

## Coupling / impact notes
<What shared state and other modules it touches; blast radius of changes.>

## Related code / further reading
<Primary source files + any existing readme (linked, not modified).>
```

When quoting code, use CommonJS (`require`/`module.exports`); describe logging as
`Logger.getInstance().child({ module })`; and note `escape-html` for user-facing
output where relevant.
