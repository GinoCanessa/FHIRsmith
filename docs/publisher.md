# publisher (`/publisher`)

> Hosted FHIR IG Publisher build service. **Service group:** platform.
> **Config key:** `publisher` · **Enabled by default:** yes · **Wiring:** class exposing an `express.Router()`.

## Purpose

The `publisher` module is a **hosted FHIR IG Publisher service** — a multi-user
web app that queues and runs Implementation Guide builds. For each task it clones
a repository, runs `sushi` and/or the HL7 **IG Publisher** (Java), captures the
build output and QA, and publishes the result. It includes login, task
management, and admin screens for websites, users, and permissions.

## API surface

Mounted at `/publisher`:

| Method | Path | Purpose |
|-|-|-|
| `GET` | `/publisher/` | Dashboard. |
| `GET`/`POST` | `/publisher/login`, `POST /logout` | Session auth. |
| `GET` | `/publisher/tasks` | Task list. |
| `POST` | `/publisher/tasks` | Create a build task *(auth)*. |
| `POST` | `/publisher/tasks/:id/approve` · `/retry` · `/delete` | Task actions *(auth)*. |
| `GET` | `/publisher/tasks/:id/output` · `/history` · `/qa` | Build output, history, QA. |
| `GET`/`POST` | `/publisher/admin/websites` (+ `/:id/edit`) | Manage target websites *(admin)*. |
| `GET`/`POST` | `/publisher/admin/users` | Manage users *(admin)*. |
| `POST` | `/publisher/admin/permissions` | Manage per-website permissions *(admin)*. |

Auth is enforced by `requireAuth` / `requireAdmin` middleware.

## Configuration

Keys under `modules.publisher`:

| Key | In template? | Notes |
|-|-|-|
| `enabled` | yes | Standard switch (template: enabled). |
| `database` | yes | SQLite file. Absolute used as-is; relative resolved under `publisher/` in the data directory. |
| `sessionSecret` | yes | Express session secret (defaults to a placeholder — set it). |
| `workspaceRoot` | yes | Root for per-build workspaces. Absolute used as-is; relative resolved under `publisher/`. |
| `igPublisherTimeoutMinutes` | yes | Kill timeout (minutes, default `60`) for the IG Publisher process. |
| `pollInterval` | **no (code-read)** | Task-processor poll interval in ms; **defaults to `5000`**. |

## Data & storage

- **SQLite** (`sqlite3`) at `publisher/<database>` — tables include `tasks`,
  `task_logs`, `websites`, `users`, `user_website_permissions` (schema is migrated
  in-place on startup; an admin user is seeded).
- **Build workspaces** under `workspaceRoot` (`task-<id>` directories).
- A FHIRsmith-owned **`sushi` install** under `publisher/sushi` and output
  **`zips`** under `publisher/zips` in the data directory.

## Dependencies

- **External (heavy):** spawns multiple external tools via `child_process` —
  **`java`** (the HL7 IG Publisher, and a `go-publish` step), **`git`** (clone
  repos), **`npm`** (install `fsh-sushi`), **`sushi`** (FSH compile), and
  **`tar`** (read `package/package.json`). These must be present on `PATH`, and
  git/npm need network access.
- **Internal:** `library/folder-setup`, `library/logger`, `library/utilities`
  (`formatDuration`), `library/html-server`, and `ServerStats` (registers a
  `"Publisher"` background task).

## Lifecycle & scheduled jobs

`constructor(stats)` → `initialize(config)`: configure the session, open/migrate
the database (seed admin), register routes, and start the task processor.
`getStatus()` reports DB state; `shutdown()` clears the processor interval and
closes the DB.

Scheduled job: a **`setInterval` task processor** (every `pollInterval` ms,
default 5000) that claims queued build tasks and runs them. Each running build
uses its own heartbeat interval, and the IG Publisher process is killed after
`igPublisherTimeoutMinutes`.

## Coupling / impact notes

- **Platform group**, and by a wide margin the **largest external footprint** in
  FHIRsmith: it launches long-running `java`/`git`/`npm`/`sushi`/`tar` processes,
  consumes disk under `workspaceRoot`/`zips`, and depends on those tools being
  installed. Operational blast radius is high (tool availability, network, disk);
  code coupling to other modules is low.
- Storage and processes are self-contained; shared state is only `ServerStats`.

## Related code / further reading

- `publisher/publisher.js` — module class, routes, DB + migrations, task
  processor, external-tool orchestration (`runIgPublisher`, go-publish, sushi).
- `publisher/publisher-template.html` — the web UI template.
- *(No `publisher/readme.md` exists — the top-level `README.md` links to one that
  is absent; this doc supersedes that intent.)*
