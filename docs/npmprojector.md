# npmprojector (`/npmprojector`)

> Projects a FHIR NPM package as a browsable/queryable FHIR endpoint. **Service group:** package.
> **Config key:** `npmprojector` · **Enabled by default:** yes · **Wiring:** class exposing an `express.Router()` at a configurable `basePath`.

## Purpose

The `npmprojector` module **projects a single FHIR NPM package as a live FHIR REST
endpoint**. Point it at a package folder and it exposes that package's conformance
resources (StructureDefinitions, ValueSets, SearchParameters, …) via read, search,
and `metadata` — effectively a lightweight read-only FHIR server for one package,
useful for tooling and testing.

## API surface

Mounted at a **configurable `basePath`** (default `/npmprojector`; the template
sets `/fhir`). The base path is resolved by the static `NpmProjectorModule.getBasePath(config)`.

| Method | Path | Purpose |
|-|-|-|
| `GET` | `<basePath>/` | Module info / configured types (JSON). |
| `GET` | `<basePath>/metadata` | CapabilityStatement for the projected package. |
| `GET` | `<basePath>/_stats` | Index statistics. |
| `POST` | `<basePath>/_reload` | Force a re-index of the package. |
| `GET` | `<basePath>/:resourceType/:id` | Read a resource by type + id. |
| `GET` | `<basePath>/:resourceType` | Search a resource type (supports the indexed search parameters). |

## Configuration

Keys under `modules.npmprojector`:

| Key | Default | Notes |
|-|-|-|
| `enabled` | — | Standard switch (template: enabled). |
| `npmPath` | — | **Required.** Path to the FHIR npm package to project; missing → `initialize` throws. |
| `fhirVersion` | `r4` | One of `r4`, `r5`, `stu3`, `dstu2`; selects the FHIRPath model. Unknown → throws. |
| `basePath` | `/npmprojector` | Mount path. **The template overrides this to `/fhir`.** |
| `resourceTypes` | `null` (all) | Optional allow-list of resource types to index. |
| `searchParametersPath` | `null` | Optional path to additional SearchParameter definitions. |
| `debounceMs` | `500` | Debounce for the file watcher's re-index. |

## Data & storage

**No database.** The module reads the package at `npmPath`, builds an **in-memory
index** (`indexer.js`), and keeps it current with a **file watcher**
(`watcher.js`) that re-indexes on change (debounced by `debounceMs`). Nothing is
persisted under the data directory.

## Dependencies

- **External:** per-version FHIRPath models (loaded by `fhirVersion`); filesystem
  watch on the package folder. No Java, no network, no DB.
- **Internal:** `library/logger`, the module's own `indexer.js` / `watcher.js`,
  and `ServerStats`.

> Note: the generated CapabilityStatement currently reports `fhirVersion:
> '4.0.1'` regardless of the configured `fhirVersion` — a known quirk worth
> flagging to callers relying on `/metadata`.

## Lifecycle & scheduled jobs

`constructor(stats)` → `initialize(config)`: validate `npmPath`, load the FHIR
model for `fhirVersion`, build the indexer, and start a `PackageWatcher` on the
package folder. `getStatus()` reports the index/config; `shutdown()` stops the
watcher.

No cron. The only ongoing activity is the **debounced file watcher**, which
re-indexes when the package changes (also triggerable via `POST /_reload`).

## Coupling / impact notes

- **Package service group.** Like [`packages`](packages.md) and [`xig`](xig.md) it
  lives in the FHIR-package domain, and its package-reading overlaps conceptually
  with `library/package-manager` (used by [`tx`](tx.md) and `packages`). It holds
  no persistent storage, so it is loosely coupled — a good candidate to move with
  the package services.
- **Naming caveat:** the code default `basePath` is `/npmprojector`, but the
  shipped template mounts it at `/fhir`. Whichever is configured is echoed back by
  `getBasePath()` and used by the host at mount time.

## Related code / further reading

- `npmprojector/npmprojector.js` — module class, routes, lifecycle, CapabilityStatement.
- `npmprojector/indexer.js` — the in-memory FHIR index (read/search).
- `npmprojector/watcher.js` — the debounced package file watcher.
- Further reading: [`npmprojector/readme.md`](../npmprojector/readme.md).
