# extension-tracker (`/ext-tracker`)

> Tracks FHIR extension usage. **Service group:** platform.
> **Config key:** `ext-tracker` (note: differs from the `extension-tracker` directory name) · **Enabled by default:** yes · **Wiring:** registers routes directly on `app`.

## Purpose

The `extension-tracker` module **collects and reports FHIR extension & profile usage
across packages**. Tools submit usage data (which extensions/profiles a package uses and
where), and the module aggregates it into browsable HTML analytics — by extension, by
profile, and by package.

> **Naming gotcha:** the directory and this doc are named `extension-tracker`, but the
> **config key and route base are `ext-tracker`**. The module is wired from
> `config.modules['ext-tracker']`, and its template is registered under the name
> `ext-tracker`.

## API surface

Registers directly on the host `app` (`initialize(config, app)` → `app.use('/', router)`).
Route base is `config.url`, default **`/ext-tracker`**.

| Method | Path | Purpose |
|-|-|-|
| `POST` | `<url>` | Submit extension-usage data (JSON, 5 MB limit). |
| `GET` | `<url>` | Home / summary. |
| `GET` | `<url>/extensions` | Extensions view. |
| `GET` | `<url>/extensions/packages` | Extensions grouped by package. |
| `GET` | `<url>/profiles` | Profiles view. |
| `GET` | `<url>/usage` | Aggregated usage. |
| `GET` | `<url>/usage/packages` | Usage grouped by package. |
| `GET` | `<url>/package/:pkg` | Per-package detail. |

## Configuration

Keys under `modules.ext-tracker`:

| Key | Default | Notes |
|-|-|-|
| `enabled` | — | Standard switch (template: enabled). |
| `database` | see notes | `better-sqlite3` file path. |
| `url` | `/ext-tracker` | Route base. |
| `folder` | — | **Code-read fallback, _not_ in the template.** When `database` is unset, the DB path becomes `<folder>/extension-tracker.db` (and `folder` defaults to `.`). |

DB path resolution: `database` if set, else `path.join(folder || '.', 'extension-tracker.db')`.

## Data & storage

Persistence is **`better-sqlite3`** (synchronous driver) with **WAL journal mode** and
`foreign_keys = ON`. The schema (a `packages` table plus related usage tables) is created
on init, and prepared statements are compiled up front. **This is the only module using
`better-sqlite3`** — every other SQLite-backed module uses the async `sqlite3` driver.

## Dependencies

- **External:** `better-sqlite3`, `express` (`express.json`), `escape-html`. No Java, no
  network.
- **Internal:** `library/html-server` (the `ext-tracker` template,
  `extension-tracker-template.html`), `package.json` (for the version string), and
  `ServerStats`.

## Lifecycle & scheduled jobs

`constructor(stats)` → `initialize(config, app)` opens the DB, sets the WAL /
foreign-keys pragmas, builds the schema and prepared statements, loads the template, and
registers the routes on the host app. `getStatus()` reports the package count / config;
`shutdown()` closes the DB. **No cron** — data arrives via `POST` submissions.

## Coupling / impact notes

- **Platform service group.** Registers on `app` directly (same wiring family as
  [`tx`](tx.md) and [`folder`](folder.md)).
- **Distinct storage driver.** Its `better-sqlite3` dependency stands apart from the
  rest of the codebase's `sqlite3`; keep that in mind for build/native-module concerns.
- **The `ext-tracker` (config/route) vs `extension-tracker` (dir/doc) mismatch** is the
  main footgun when configuring or grepping for this module.

## Related code / further reading

- `extension-tracker/extension-tracker.js` — module class, schema, routes, lifecycle.
- `extension-tracker/extension-tracker-template.html` — analytics UI template.
- [`extension-tracker/readme.md`](../extension-tracker/readme.md).
