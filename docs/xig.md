# xig (`/xig`)

> Implementation-Guide analytics ("cross-IG") browser. **Service group:** package.
> **Config key:** `xig` · **Enabled by default:** no · **Wiring:** singleton exposing an exported `router`.

## Purpose

The `xig` module ("cross-IG") is an **analytics browser over all published FHIR
Implementation Guides**. It serves a searchable/browsable view of every resource
across the ecosystem's IGs from a **prebuilt analytics database** (`xig.db`) that
is produced externally and downloaded — `xig` is a read-only consumer of it.

## API surface

Mounted at `/xig` (singleton with an exported `router`):

| Method | Path | Purpose |
|-|-|-|
| `GET` | `/xig/` | Browse / search the IG analytics. |
| `GET` | `/xig/:packagePid/:resourceType/:resourceId` | View a specific resource. |
| `GET` | `/xig/resource/:packagePid/:resourceType/:resourceId` | Resource detail (alternate route). |
| `GET` | `/xig/stats` | Aggregate statistics. |
| `GET` | `/xig/status` | Health / DB info (this is the module's status surface — there is no `getStatus()` method). |
| `GET` | `/xig/cache` | Cache diagnostics. |
| `POST` | `/xig/update` | Trigger a database refresh. |

## Configuration

Keys under `modules.xig` — deliberately minimal:

| Key | Default | Notes |
|-|-|-|
| `enabled` | — | Standard switch (template: disabled). |
| `autoUpdate` | enabled | Daily auto-download of `xig.db`. Only `autoUpdate: false` disables it (`xigConfig?.autoUpdate !== false`). |

There is **no configurable DB path** — the database location is fixed under the
data directory (see below).

## Data & storage

A single **read-only SQLite** database at `xig/xig.db` in the data directory
(`folders.filePath('xig', 'xig.db')`), opened with `sqlite3.OPEN_READONLY`. It is
downloaded from `http://fhir.org/guides/stats/xig.db`. If the file is absent at
startup, an initial download is scheduled (~5 s later); thereafter the daily cron
refreshes it.

## Dependencies

- **External:** `node-cron` (daily schedule); HTTP download of `xig.db`;
  `sqlite3`. No Java.
- **Internal:** `library/folder-setup`, `library/logger`,
  `library/cron-utilities` (`describeCron`), `library/html-server`
  (`xig-template.html`), and `ServerStats` (registers an `"XIG Download"` task).

## Lifecycle & scheduled jobs

Unlike the class-based modules, `xig` is a **singleton**: the host calls
`initializeXigModule(stats, config)` and mounts the module's exported `router`.
Initialization loads the template, opens the read-only DB, triggers an initial
download if the DB is missing, and — unless `autoUpdate === false` — registers the
daily cron. The module exports `shutdown()` (closes the DB) and
`getDatabaseInfo()` (backs `/xig/status`); it intentionally has **no
`getStatus()`**.

Scheduled job: **daily database auto-update at `0 2 * * *`** (02:00) when
`autoUpdate` is on.

## Coupling / impact notes

- **Package service group**, and a clean split candidate: it is read-only over an
  externally produced database, shares no storage with other modules, and is
  wired as a singleton rather than a per-instance class. Its only shared state is
  the `ServerStats` task entry.
- Because the analytics DB is built elsewhere, `xig`'s correctness depends on that
  external pipeline, not on other FHIRsmith modules.

## Related code / further reading

- `xig/xig.js` — singleton module: DB open/download, routes, cron, exports.
- `xig/xig-template.html` — the web UI template.
- *(No `xig/readme.md` exists — the top-level `README.md` links to one that is
  absent; this doc supersedes that intent.)*
