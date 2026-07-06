# tx (`/tx/r5`, `/tx/r4`, `/tx/r3`)

> FHIR terminology server. **Service group:** terminology.
> **Config key:** `tx` · **Enabled by default:** no · **Wiring:** router per configured endpoint, registered directly on `app`.

## Purpose

The `tx` module is a **FHIR terminology server**. It answers the standard FHIR
terminology operations — expand a ValueSet, validate a code, look up a concept,
test subsumption, translate via a ConceptMap, compute closures — over a large
built-in library of code systems (SNOMED CT, LOINC, RxNorm, NDC, UNII, CPT,
OMOP, UCUM, plus many small "internal" systems) and value sets.

A single `tx` instance serves **multiple FHIR versions** at once (e.g. R5, R4,
R3) from one content library. Internally every resource is held as **R5** and
converted to the endpoint's FHIR version on the way out (and incoming request
bodies are converted to R5 on the way in) via the converters in `tx/xversion/`.

This is the largest module and the primary terminology data plane; [`registry`](registry.md)
is its discovery counterpart.

## API surface

`tx` registers **one Express router per configured endpoint directly on the
app** (not a single mount point). With the template's `endpoints[]` that means
`/tx/r5`, `/tx/r4`, and `/tx/r3`, each serving the same operations for its FHIR
version.

Each endpoint exposes the FHIR terminology operations at both **type level** and
**instance level** (`/:id/…`), in `GET` and `POST` forms:

| Resource | Operations |
|-|-|
| `CodeSystem` | `$lookup`, `$subsumes`, `$validate-code`, `$batch-validate-code` |
| `ValueSet` | `$expand`, `$validate-code`, `$batch-validate-code`, `$compare` |
| `ConceptMap` | `$translate`, `$closure` |
| *(server)* | `GET /metadata` — CapabilityStatement / TerminologyCapabilities |

Responses negotiate JSON vs XML (`application/fhir+json`,
`application/fhir+xml`) and render an HTML UI for browsers. This is a high-level
map, not an exhaustive per-parameter FHIR reference — see `tx/README.md` and the
`tx/workers/` implementations for operation details.

## Configuration

Keys under `modules.tx`:

**Required**

| Key | Notes |
|-|-|
| `librarySource` | Path to the YAML library manifest (see *Data & storage*). Missing → `initialize` throws. |
| `endpoints[]` | Non-empty array of `{ path, fhirVersion, context }`. Each element becomes a mounted router. Empty/missing → throws. |

**Optional (consumed, with defaults)**

| Key | Default | Notes |
|-|-|-|
| `enabled` | — | Standard switch (template ships it disabled). |
| `cacheTimeout` | `30` | Resource-cache entry timeout, in **minutes**. |
| `expansionCacheSize` | `1000` | Max entries in the per-endpoint expansion cache. |
| `expansionCacheMemoryThreshold` | `0` | MB threshold that enables the memory-pressure eviction job. `0` disables it. |

**Optional metadata / advanced keys — code-read but _not_ in
`config-template.json`:** `baseUrl`, `softwareName` (default `FHIRsmith`),
`name`, `title`, `description`, `contactUrl`, `contact`, `releaseDate`, `host`
(default `localhost`), `vsacCfg` (VSAC credentials), `consoleErrors`,
`telnetErrors`. These feed the CapabilityStatement and logging.

## Data & storage

`librarySource` is a **YAML manifest** (see `tx/tx.fhir.org.yml` for the shape):
a `base.url` content host plus a `sources:` list. Sources include internal
tables (`internal:lang`, `country`, `currency`, …), `ucum:` essence XML, SQLite
code-system databases (`loinc:…​.db`, `rxnorm:…​.db`, `ndc:…​.db`, `unii:…​.db`,
`cpt:…​.db`, `omop:…​.db`), SNOMED `.cache` editions, `npm:` FHIR packages, and
`internal:vsac`.

Content is fetched from the base URL and cached on disk under
`terminology-cache/` (`folders.subDir('terminology-cache')`):

- **Per-CodeSystem SQLite** (`sqlite3`) for LOINC, RxNorm, NDC, UNII, CPT, OMOP.
- **SNOMED** editions as `.cache` files.
- **VSAC** value sets cached at `terminology-cache/vsac/vsac-valuesets.db`.
- Package-derived value sets / concept maps as `.valuesets.db` / `.conceptmaps.db`
  inside each resolved package folder.

Per endpoint there are also two **in-memory** caches: an expansion cache and a
resource cache (both pruned on a timer; see below).

## Dependencies

- **External:**
  - **Java** — `bin/validator_cli.jar` (via `folders.ensureFilePath('bin/validator_cli.jar')`)
    is driven by the terminology test-runner (`tx/tests/`) to execute the HL7
    terminology-service test suite in the validator's server mode; some code-system
    importers also rely on a Java step ("needs re-importing by java").
  - The content host in `librarySource` (`base.url`, e.g. Google Cloud Storage)
    for downloading databases/caches.
  - **VSAC** (UMLS) when `vsacCfg` is supplied.
- **Internal:** heavy use of `library/` — `folder-setup`, `logger`,
  `version-utilities` (FHIR version handling), `package-manager` (npm FHIR
  packages — **shared with the package services**), `html-server`, `utilities`,
  `html`, `regex-utilities`. It registers itself in `ServerStats.cachingModules`
  and adds the `"Client Cache"` / `"Expansion Cache"` background-task entries.

## Lifecycle & scheduled jobs

`constructor(stats)` pushes `this` into `stats.cachingModules` (so cache metrics
roll up to the status pages). `initialize(config, app)` validates
`librarySource` + `endpoints[]`, builds the `Library`, and calls `setupEndpoint`
for each endpoint — which mounts a router on `app` at the endpoint path.

Per endpoint, three interval timers are held in `this.timers`:

| Job | Interval | Notes |
|-|-|-|
| CodeSystem list refresh | **60 s** | `provider.updateCodeSystemList()`; keeps the served CodeSystem list current. |
| Resource-cache prune | **5 min** | Evicts entries older than `cacheTimeout` minutes. |
| Expansion-cache memory check | **5 min** | Only when `expansionCacheMemoryThreshold > 0`; evicts the oldest half under memory pressure. |

`getStatus()` summarizes endpoints/caches; `shutdown()` `clearInterval`s every
timer in `this.timers`.

## Coupling / impact notes

- **Registers directly on `app`** (multiple routers), so it is not isolated
  behind one mount path — endpoint/versioning changes ripple across every `/tx/*`
  route.
- **Shares `ServerStats`** as a *caching module*: its expansion/client-cache
  counts drive the server-wide status/metrics pages. Removing or renaming those
  hooks changes the overview telemetry.
- **Shares `library/package-manager`** (npm FHIR package resolution) and the FHIR
  npm cache with the **package services** ([`packages`](packages.md),
  [`npmprojector`](npmprojector.md)). This overlap is directly relevant to the
  planned terminology-vs-package split: the package-manager/terminology-cache
  boundary is the seam to untangle.
- Internal **R5** data model with `tx/xversion/` converters at the request/response
  boundary — any new FHIR version is added there, not in the operation workers.
- Highest blast radius of any module: the `Library` and `OperationContext` are
  shared by all endpoints and all operations.

## Related code / further reading

- Entry & core: `tx/tx.js`, `tx/library.js`, `tx/operation-context.js`,
  `tx/provider.js`, `tx/params.js`, `tx/usage-tracker.js`, `tx/tx-html.js`,
  `tx/problems.js`; sample manifest `tx/tx.fhir.org.yml`.
- Operation workers (`tx/workers/`): `expand`, `validate`, `lookup`, `subsumes`,
  `translate`, `closure`, `compare`, `batch-validate`, `search`, `read`,
  `metadata` (+ `worker.js`, `operations.js`, `cache-control.js`).
- CodeSystem providers (`tx/cs/`): `cs-snomed`, `cs-loinc`, `cs-rxnorm`, `cs-ndc`,
  `cs-unii`, `cs-cpt`, `cs-omop`, `cs-ucum`, plus internal systems (`cs-lang`,
  `cs-country`, `cs-currency`, `cs-areacode`, `cs-mimetypes`, `cs-usstates`,
  `cs-uri`, `cs-hgvs`, …).
- ValueSet providers (`tx/vs/`): `vs-package`, `vs-vsac`, `vs-database`.
- ConceptMap providers (`tx/cm/`): `cm-package`, `cm-database`.
- Cross-version converters (`tx/xversion/`, `xv-*`), XML serializers (`tx/xml/`),
  Liquid HTML UI (`tx/html/`), importers (`tx/importers/`), SNOMED (`tx/sct/`),
  OCL (`tx/ocl/`).
- Further reading: [`tx/README.md`](../tx/README.md), [`tx/mcp.md`](../tx/mcp.md).
