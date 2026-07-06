# folder (`/folder`)

> Read/write static file server over configured folders. **Service group:** platform.
> **Config key:** `folder` · **Enabled by default:** no · **Wiring:** registers routes directly on `app` (one per configured folder).

## Purpose

The `folder` module is a small **read/write file server**. Point it at one or more
on-disk directories and it exposes each over HTTP: **directory browsing + file download**
via `GET`, and **authenticated `.zip` upload** via `PUT`. It is used as a cache / drop
area (for example, a cache folder for Kindling).

## API surface

Unlike the mounted-router modules, `folder` **registers directly on the host `app`**
(`initialize(config, app)` calls `app.use('/', router)` for each configured folder). For
a folder configured at `url` (e.g. `/folder`):

| Method | Path | Auth | Purpose |
|-|-|-|-|
| `GET` | `<url>` or `<url>/*` | — | Directory listing (HTML) for a dir, or the file for a file. |
| `PUT` | `<url>/*` | Basic | Upload a **`.zip`** file to that path. |

Guardrails:

- **Path traversal** (`..`) is rejected with `403`; upload path segments must match
  `^[a-zA-Z0-9._-]+$`.
- **`.users.json` is never served** (`403`) and is hidden from listings.
- `PUT` accepts **only `.zip`** filenames, with a **10 MB** limit (checked via
  `Content-Length` and again on the body).
- Uploading `main.zip` or `master.zip` also writes a sibling **`default.zip`** copy.

## Configuration

Keys under `modules.folder`:

| Key | Default | Notes |
|-|-|-|
| `enabled` | — | Standard switch (template: disabled). |
| `folders[]` | `[]` | One entry per served tree. |
| `folders[].name` | — | Label (shown in `getStatus`). Required. |
| `folders[].folder` | — | Absolute on-disk path to serve. Required; skipped if it doesn't exist. |
| `folders[].url` | — | URL base to mount it at (leading `/` added if missing). Required. |
| `folders[].enabled` | `true` | Set `false` to skip this entry. |

Entries missing `name`/`folder`/`url`, disabled, or pointing at a non-existent path are
**skipped with a log line** rather than failing startup.

## Data & storage

Serves an **existing on-disk directory tree**; there is **no database**. Write
authentication uses a per-tree **`.users.json`** — a JSON map of `username → password`
(compared as plaintext) — discovered by walking **up** from the target directory to the
folder root. Uploaded files are written straight to disk under the served folder.

## Dependencies

- **External:** `express` (`express.raw` for the upload body), `fs`, `path`. No Java, no
  DB, no network.
- **Internal:** `ServerStats` (`countRequest` as `search` / `folder` / `submit`).
- **Note:** the module uses a **local `escapeHtml` helper** for its listing HTML rather
  than the repo-standard `escape-html` package.

## Lifecycle & scheduled jobs

`constructor(stats)` → `initialize(config, app)` registers a router per valid folder
directly on the host app. `getStatus()` returns the active folders (`name`/`folder`/
`url`); `shutdown()` is a no-op. **No cron.** A failed upload authentication incurs a
deliberate **5-second delay** before the `403` to slow brute-force attempts.

## Coupling / impact notes

- **Platform service group.** Registers on `app` directly (the same wiring family as
  [`tx`](tx.md) and [`extension-tracker`](extension-tracker.md)), so it is not a
  self-contained mountable router.
- **Security-sensitive:** it exposes a write endpoint whose only gate is the per-tree
  `.users.json`. Treat the served directories and their `.users.json` files as part of
  the trust boundary.

## Related code / further reading

- `folder/folder.js` — module class, GET/PUT handlers, basic-auth + `.users.json` logic.
- [`folder/readme.md`](../folder/readme.md).
