# shl (`/shl`)

> SMART Health Links issuer/host (incl. Verifiable Health Links). **Service group:** platform.
> **Config key:** `shl` · **Enabled by default:** no · **Wiring:** class exposing an `express.Router()`.

## Purpose

The `shl` module issues and hosts **SMART Health Links (SHLs)** — password-
protected, expiring links that bundle FHIR content for sharing. It creates SHLs,
stores their file payloads, serves the SHL manifest/file-retrieval endpoints that
SHL clients call, optionally produces **Verifiable Health Links (VHL)** and
**COSE-signs** them, and can **validate** FHIR content through an embedded FHIR
Validator.

## API surface

Mounted at `/shl`:

| Method | Path | Purpose |
|-|-|-|
| `POST` | `/shl/create` | Create a new SHL (requires the master `password`; takes `vhl`, `days`). Returns a UUID. |
| `POST` | `/shl/upload` | Attach file payloads to an SHL (`uuid` + per-SHL `pword` + `files`). |
| `GET`/`POST` | `/shl/access/:uuid` | SHL manifest access for clients; logs access and applies VHL processing when the SHL is a VHL. |
| `GET` | `/shl/file/:fileId` | Download a stored file (access logged). |
| `POST` | `/shl/sign` | COSE-sign a URL using the configured EC key (`certificates.kid`, `vhl.issuer`). |
| `POST` | `/shl/validate` | Validate a FHIR resource via the embedded validator. |
| `GET` | `/shl/validate/status` | Validator running/initialized state. |
| `POST` | `/shl/validate/loadig` | Load an IG (`packageId`, `version`) into the validator. |

## Configuration

Keys under `modules.shl`:

| Key | Notes |
|-|-|
| `enabled` | Standard switch (template: disabled). |
| `database` | SQLite file, resolved under `shl/` in the data directory. |
| `password` | Master password required by `POST /create`. |
| `certificates.certFile` / `.keyFile` | Certificate + EC private key files, resolved under `shl/` in the data directory (used for COSE signing). |
| `certificates.kid` | Key ID emitted in signatures. |
| `vhl.issuer` | Issuer claim for Verifiable Health Links. |
| `cleanup.schedule` | **cron** expression for pruning expired SHL entries. |
| `validator.enabled` | Whether to start the embedded FHIR Validator. |
| `validator.version` / `.txServer` / `.txLog` / `.port` / `.packages` / `.timeout` | Validator settings — FHIR version, terminology server URL, log path, the port the validator listens on, IGs to preload (`packages` → `igs`), and startup timeout. |

## Data & storage

- **SQLite** (`sqlite3`) at `shl/<database>` in the data directory, with tables
  `SHL`, `SHLFiles`, and `SHLViews` (the last logs access).
- **Certificate files** (`certFile`, `keyFile`) under `shl/` in the data
  directory, loaded at startup for COSE signing (EC keys only).
- The **FHIR Validator jar** at `bin/validator_cli.jar` in the data directory.

## Dependencies

- **External:** a **Java FHIR Validator sub-process** — `fhir-validator-wrapper`
  driving `validator_cli.jar`, started on `validator.port` when
  `validator.enabled`; the terminology server it points at (`validator.txServer`,
  e.g. `http://tx.fhir.org/r4`); `node-cron`.
- **Internal:** `library/folder-setup`, `library/logger`, `library/html-server`,
  `ServerStats`, and the optional `shl/vhl.js` processor (loaded only if present —
  VHL support degrades gracefully when it's missing).

## Lifecycle & scheduled jobs

`constructor(stats)` → `initialize(config)`: open/create the database, start the
FHIR Validator when `validator.enabled`, and schedule the cleanup cron.
`getStatus()` reports database, cleanup-job, and validator state. `shutdown()`
stops the validator sub-process and closes the DB.

Scheduled job: the **cron cleanup** (`cron.schedule(cleanup.schedule)`) deleting
expired SHL rows.

## Coupling / impact notes

- **Platform group**, but one of the two heaviest external-dependency modules
  (with [`publisher`](publisher.md)): it launches and supervises a **Java
  sub-process bound to a port** and talks to an external terminology server.
  Deployments must provision Java, the validator jar, and that port.
- Storage is self-contained (its own DB + certificate files); shared state is only
  the `ServerStats` instance. Low code coupling to other modules.

## Related code / further reading

- `shl/shl.js` — module class, routes, DB, validator + cleanup lifecycle, COSE signing.
- `shl/vhl.js` — optional Verifiable Health Link processing.
- Further reading: [`shl/readme.md`](../shl/readme.md).
