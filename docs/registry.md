# registry (`/tx-reg`)

> Terminology-server registry / crawler. **Service group:** terminology.
> **Config key:** `registry` · **Enabled by default:** yes · **Wiring:** class exposing an `express.Router()`.

## Purpose

The registry module is a **directory of terminology servers**. It periodically
crawls a master list (the HL7/FHIR "tx-servers" registry) of public terminology
servers, records which FHIR versions each one supports and which CodeSystems and
ValueSets each can authoritatively resolve, and answers the question *"which
terminology server should I use for this code system / value set?"*.

It is a lightweight discovery/resolution layer — it does **not** perform
terminology operations itself (that is [`tx`](tx.md)); it points callers at a
server that can.

## API surface

Mounted at `/tx-reg`. The router exposes:

| Method | Path | Purpose |
|-|-|-|
| `GET` | `/tx-reg/` | HTML landing page: current registry contents + status. |
| `GET` | `/tx-reg/resolve` | Resolve a CodeSystem or ValueSet to the server(s) that can handle it. Takes a FHIR version, the `system`/`valueSet` URL, an `authoritativeOnly` flag, and an optional `usage` context; returns matching server entries. |
| `GET` | `/tx-reg/log` | The crawl log (what the last crawl found / errored on). |

Resolution logic lives in `registry/api.js` (`resolveCodeSystem`,
`resolveValueSet`), ported from the original Pascal implementation.

## Configuration

Keys under `modules.registry` (defaults shown; all optional):

| Key | Default | Notes |
|-|-|-|
| `enabled` | — | Standard on/off switch (template ships it enabled). |
| `masterUrl` | `https://fhir.github.io/ig-registry/tx-servers.json` | The master registry JSON that is crawled. |
| `crawlInterval` | *(none)* | **Minutes** between crawls. Only when `> 0` is a periodic crawl started; otherwise the registry is loaded once from disk and never refreshed automatically. |
| `timeout` | `30000` | Per-request HTTP timeout (ms) for the crawler. |
| `userAgent` | `FHIRRegistryServer/1.0` | `User-Agent` sent while crawling. |
| `apiKeys` | `{}` | Map of named API keys used when crawling servers that require one. |

## Data & storage

The registry keeps its model **in memory** and persists it as a **JSON file** —
`registry/registry-data.json` under the data directory
(`folders.ensureFilePath('registry', 'registry-data.json')`). On startup it loads
this file (so the last-known registry is available before the first crawl
completes) and rewrites it after each successful crawl.

> **No SQLite.** Unlike most persistence modules, registry uses a plain JSON
> snapshot, not a database.

## Dependencies

- **External:** `axios` for crawling the master URL and the individual servers'
  metadata. No Java, no spawned processes.
- **Internal:** `library/folder-setup` (data paths), `library/logger`, and the
  shared `ServerStats` instance.

## Lifecycle & scheduled jobs

`constructor(stats)` → `initialize(config)` builds a `RegistryCrawler`, loads the
persisted `registry-data.json`, and — when `crawlInterval > 0` — starts a
`setInterval` periodic crawl. `getStatus()` reports the last crawl time and the
next scheduled scan. `shutdown()` clears the crawl interval.

The single scheduled job is the **periodic crawl** (`setInterval`, every
`crawlInterval` minutes) that refreshes the model from `masterUrl` and re-persists
the JSON snapshot.

## Coupling / impact notes

- **Terminology service group.** Conceptually paired with [`tx`](tx.md): registry
  *finds* a server, `tx` *is* a server. They share no code or storage, so they
  can move independently.
- Touches shared state only via `ServerStats` (for status reporting) and the data
  directory (its JSON snapshot). Low blast radius: a change here affects
  discovery/resolution responses but no terminology results.
- Reaches out to the public internet (the master registry and the servers it
  lists); network/allow-list posture is relevant when deploying.

## Related code / further reading

- `registry/registry.js` — module class, lifecycle, routes, persistence.
- `registry/crawler.js` — the crawler (`axios`, timeouts, API keys).
- `registry/model.js` — the in-memory registry model.
- `registry/api.js` — resolve + HTML rendering helpers.
- `registry/test-runner.js`, `registry/registry-template.html`.
- Further reading: [`registry/readme.md`](../registry/readme.md).
