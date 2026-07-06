# packages (`/packages`)

> NPM-style FHIR package registry and mirror. **Service group:** package.
> **Config key:** `packages` · **Enabled by default:** no · **Wiring:** class exposing an `express.Router()`.

## Purpose

The `packages` module is an **NPM-style FHIR package registry and mirror**. It
serves the FHIR package-registry API that IG tooling (the IG Publisher, `sushi`,
package managers) uses to search for and download FHIR packages, and it keeps a
local catalog + on-disk mirror fresh by periodically crawling a master feed of
package sources.

## API surface

Mounted at `/packages`. Broadly two surfaces — an npm-compatible registry API and
an HTML/status UI:

| Method | Path | Purpose |
|-|-|-|
| `GET` | `/packages/` | Home / search page (HTML). |
| `GET` | `/packages/catalog` | Package catalog. |
| `GET` | `/packages/-/v1/search` | npm-style package search. |
| `GET` | `/packages/search` | Search endpoint. |
| `GET` | `/packages/updates` | Recently updated packages. |
| `GET` | `/packages/broken` | Packages that failed to crawl. |
| `GET` | `/packages/:id` | Package metadata. |
| `GET` | `/packages/:id/:version` | A specific package version (content/tarball). |
| `GET` | `/packages/:page.html` | Rendered HTML pages. |
| `GET` | `/packages/log` | Crawl log. |
| `GET` | `/packages/status`, `/packages/stats` | Health + statistics. |
| `POST` | `/packages/crawl` | Trigger a crawl on demand. |
| `POST` | `/packages/update-package` | Push/update a single package; gated by the `x-update-token` header when `updateToken` is configured. |

## Configuration

Keys under `modules.packages`:

| Key | In template? | Notes |
|-|-|-|
| `enabled` | yes | Standard switch (template: disabled). |
| `database` | yes | SQLite file. Absolute path used as-is; relative resolved under `packages/` in the data directory. |
| `mirrorPath` | yes | Directory for the on-disk package mirror (created if missing). |
| `crawler.enabled` | yes | Whether the scheduled crawler runs. |
| `crawler.schedule` | yes | **cron** expression for the crawler. |
| `masterUrl` | **no (code-read)** | Master feed list; **defaults** to `https://fhir.github.io/ig-registry/package-feeds.json` when absent. |
| `updateToken` | no (code-read) | If set, required in `x-update-token` for `POST /update-package`. |
| `bucketPath`, `baseUrl`, `port` | no (code-read) | Optional content-bucket / URL construction knobs. |

## Data & storage

- **SQLite** (`sqlite3`) at `database` — schema (tables + indexes) is created on
  first run. Package content can be served directly from the DB.
- **On-disk mirror** at `mirrorPath` for package tarballs/content.
- Both live under the data directory (relative `database` resolves via
  `folders.filePath('packages', …)`).

## Dependencies

- **External:** `node-cron` (scheduling); HTTP (`axios`/fetch) to pull the master
  feed and upstream packages; optionally a content bucket (`bucketPath`). No Java.
- **Internal:** `library/folder-setup`, `library/logger`,
  `library/cron-utilities` (`describeCron` for the status page),
  `library/html-server` (`packages-template.html`), and `ServerStats` (registers
  a `"Package Crawler"` background task).

## Lifecycle & scheduled jobs

`constructor(stats)` → `initialize(config)`: default the `masterUrl`, open/create
the SQLite database, ensure the mirror directory, construct a `PackageCrawler`,
and — when `crawler.enabled` — start the scheduled crawl. `getStatus()` reports
DB/mirror/crawler state; `shutdown()` stops the job and closes the DB.

The one scheduled job is the **cron package crawler** (`cron.schedule(crawler.schedule)`),
which refreshes the catalog and mirror from `masterUrl`.

## Coupling / impact notes

- **Package service group** — the canonical package registry and a core piece of
  the planned terminology-vs-package split. It shares the *FHIR package* domain
  (though not code) with [`xig`](xig.md) and [`npmprojector`](npmprojector.md),
  and its packages are the same artifacts [`tx`](tx.md) resolves through
  `library/package-manager`. That shared package-manager / cache surface is the
  key seam to consider when separating the services.
- Touches shared state only via `ServerStats` (a task entry) and the data
  directory (DB + mirror). Self-contained request handling.

## Related code / further reading

- `packages/packages.js` — module class, routes, DB, crawler wiring, lifecycle.
- `packages/package-crawler.js` — the crawler.
- `packages/packages-template.html` — the web UI template.
- *(No `packages/readme.md` exists — the top-level `README.md` links to one that
  is absent; this doc supersedes that intent.)*
