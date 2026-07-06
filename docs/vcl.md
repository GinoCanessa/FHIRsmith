# vcl (`/VCL`)

> ValueSet Compose Language parser → FHIR ValueSet. **Service group:** platform.
> **Config key:** `vcl` · **Enabled by default:** no · **Wiring:** class exposing an `express.Router()`.

## Purpose

The `vcl` module is a **stateless compiler**: it turns a **ValueSet Compose Language
(VCL)** expression into a FHIR **ValueSet** resource. VCL is a compact text syntax for
expressing a ValueSet's `compose` (include/exclude of code system concepts and
filters); this module parses one expression and returns the equivalent ValueSet as
JSON. It holds no state and talks to no external service — it is pure
request → parse → response.

## API surface

Mounted at **`/VCL`** (class exposing an `express.Router()`).

| Method | Path | Purpose |
|-|-|-|
| `GET` | `/VCL/?vcl=<expression>` | Parse the VCL expression and return the generated FHIR `ValueSet` (JSON). |

Behaviour details:

- A leading `http://fhir.org/VCL/` prefix on the expression is stripped before parsing.
- Success → `200` with the ValueSet JSON (an `id` is assigned by `parseVCLAndSetId`).
- Invalid syntax / parse failure → `400` (`VCLParseException` includes the character
  `position` when known).
- Unexpected failure → `500`.
- **Input hardening:** the `vcl` parameter is required and capped at **10 000
  characters**, restricted to a VCL character allowlist, and rejected if it matches
  script/injection patterns. Array-valued query params (parameter pollution) and
  unknown params are rejected with `400`.

## Configuration

Keys under `modules.vcl`:

| Key | Default | Notes |
|-|-|-|
| `enabled` | — | Standard on/off switch. Template ships it **disabled**. |

No other configuration is read — the parser is fully self-contained.

## Data & storage

**None.** The module is purely computational: no database, no files, no cache, no data
directory usage.

## Dependencies

- **External:** none — no Java, no network, no DB.
- **Internal:** `vcl/vcl-parser.js` (`parseVCLAndSetId`, `validateVCLExpression`,
  `VCLParseException`), `library/logger`, and `ServerStats` (via
  `stats.countRequest('vcl', …)`).

## Lifecycle & scheduled jobs

`constructor(stats)` builds the router, installs the security-headers middleware, and
wires the single route. `initialize(config)` simply stores the config. `shutdown()` is
a no-op (nothing to release) and `getStatus()` returns `{ enabled: true }`. **No cron
or background work.**

## Coupling / impact notes

- **Platform service group.** Stateless and self-contained, so it is trivially
  relocatable.
- Conceptually overlaps [`tx`](tx.md) (both emit FHIR `ValueSet` resources), but shares
  **no code or state** with it — VCL only builds the `compose`, it does not expand.
- Every request is metered through the shared `ServerStats` as `vcl`.

## Related code / further reading

- `vcl/vcl.js` — module class, route, input validation, security middleware.
- `vcl/vcl-parser.js` — the VCL grammar/compiler that produces the ValueSet.
