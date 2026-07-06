# token (`/token`)

> OAuth login and API-key management. **Service group:** platform.
> **Config key:** `token` · **Enabled by default:** yes · **Wiring:** class exposing an `express.Router()`.

## Purpose

The `token` module is FHIRsmith's **identity + API-key service**. Users sign in with a
third-party **OAuth** provider (Google, Facebook, or GitHub), land on a dashboard, and
from there **create, list, and revoke API keys**. Each key carries a request allowance
and usage is tracked, so other services can gate access behind a validated key.

## API surface

Mounted at **`/token`** (class exposing an `express.Router()`). All UI routes render
via `token-template.html`.

| Method | Path | Auth | Purpose |
|-|-|-|-|
| `GET` | `/token/` | session | User dashboard (keys + usage). |
| `GET` | `/token/login` | — | Login page. |
| `POST` | `/token/logout` | session | End the session. |
| `GET` | `/token/auth/{google\|facebook\|github}` | — | Begin OAuth with the provider. |
| `GET` | `/token/auth/{google\|facebook\|github}/callback` | — | OAuth return; establishes the session. |
| `POST` | `/token/keys` | session | Create an API key. |
| `DELETE` | `/token/keys/:id` | session | Revoke an API key. |
| `GET` | `/token/api/validate/:key` | — | Validate a key. |
| `POST` | `/token/api/usage/:key` | — | Record a usage event against a key. |
| `GET` | `/token/api/stats/:key` | — | Read usage stats for a key. |

Two `express-rate-limit` limiters protect these routes — an **auth** limiter and an
**api** limiter — both using a **hard-coded 15-minute window** (see Configuration).

> **Callback route vs. `redirectUri`:** the registered callback path is
> `/token/auth/<provider>/callback`, but each provider's `callbackURL` is taken verbatim
> from that provider's configured `redirectUri`. The two must agree. The template's
> example `redirectUri` (`…/token/callback/<provider>`) is illustrative — set it to the
> real callback route for your deployment.

## Configuration

Keys under `modules.token`:

| Key | Default | Notes |
|-|-|-|
| `enabled` | — | Standard switch (template: enabled). |
| `database` | `token.db` | SQLite file path (see Data & storage). |
| `sessionSecret` | random | Session signing secret; a random 64-byte value is generated if omitted. |
| `csrfSecret` | `sessionSecret` | **Code-read, _not_ in the template.** CSRF secret; falls back to `sessionSecret` when unset. |
| `oauth.google` | — | `clientId` / `clientSecret` / `redirectUri` / `scope`. **Wired.** |
| `oauth.facebook` | — | Same shape. **Wired.** |
| `oauth.github` | — | Same shape. **Wired.** |
| `oauth.apple` | — | Present in the template but **template-only — not wired** in `token.js`. |
| `apiKeys.defaultAllowedRequests` | `50` | Request allowance stamped on a new key. |
| `apiKeys.maxKeysPerUser` | `10` | Cap on keys per user. |
| `apiKeys.keyExpiration` | `null` | Optional TTL (ms) added to a key's issue time. |
| `rateLimit.{windowMs,max}` | — | **Template-only.** The limiter windows are **hard-coded to 15 min** in code; `config.rateLimit` is not read. |

## Data & storage

Persistence is **SQLite via `sqlite3`** (async, `.verbose()`) at `database` (default
`token.db`). The schema is created on init with tables: **`users`**, **`api_keys`**,
**`usage_stats`**, and **`security_log`**. Sessions are held by `express-session`
(in-memory store).

## Dependencies

- **External:** `passport` with `passport-google-oauth20`, `passport-facebook`, and
  `passport-github2`; `express-session`; `express-rate-limit`; `sqlite3`; `crypto`.
  Network egress to the OAuth providers at sign-in.
- **Internal:** `library/html-server` (`token-template.html`), `library/logger`, and
  `ServerStats`.

## Lifecycle & scheduled jobs

`constructor(stats)` → `initialize(config)` opens the SQLite DB, creates the schema,
configures Passport strategies **only for the providers present in `oauth`**, wires
sessions, the rate limiters, and the routes, and loads the template. `shutdown()`
closes the DB; `getStatus()` reports the enabled/config summary. **No cron** — the rate
limiters are per-request middleware, not scheduled jobs.

## Coupling / impact notes

- **Platform service group.** Owns its own `sqlite3` database, so it is self-contained
  at the storage layer.
- It is the natural **gatekeeper**: keys minted here can be validated by other services
  via `GET /token/api/validate/:key`, so tightening/loosening key policy here has
  cross-module reach.
- **Config drift to watch:** `oauth.apple` and the `rateLimit` block are template-only
  (not honoured by code), while `csrfSecret` is honoured by code but absent from the
  template.

## Related code / further reading

- `token/token.js` — module class, Passport strategies, routes, SQLite schema.
- `token/token-template.html` — dashboard/login UI template.
- `token/security_guide.md` and `token/nginx_passport_setup.md` — deployment/hardening notes.
