# Copilot Instructions for FHIRsmith

## Project Overview

FHIRsmith is a modular Node.js (CommonJS) server providing tools for the FHIR healthcare interoperability ecosystem. It runs on Express 5 and requires Node.js ≥24. Java 17+ is also required for the FHIR validator and some tests.

## Build, Test, and Lint

```bash
npm install
npm test                              # run all tests (Jest)
npm run test -- --testPathPattern=cs/cs-snomed  # run a single test file by pattern
npm run test:shl                      # run tests for the SHL module
npm run test:vcl                      # same pattern for vcl, xig, packages, token
npm run test:ci                       # CI mode with coverage + JUnit reporter
npm run lint                          # ESLint (eslint:recommended)
npm run lint:fix                      # auto-fix lint issues
npm run dev                           # start with nodemon (hot reload)
```

Tests run single-threaded (`maxWorkers: 1`) with a 10-minute timeout. Some tests require a `data/` directory at the repo root (created automatically by `folder-setup.js`). The test setup in `tests/setup.js` mocks `node-cron` globally and exposes `global.TestUtils` helpers.

## Architecture

### Module System

The server is a plugin host. Each feature is a **module** in its own top-level directory:

| Module | Dir | Route | Pattern |
|---|---|---|---|
| SHL (SMART Health Links) | `shl/` | `/shl` | Class with `express.Router()` |
| VCL (ValueSet Compose Language) | `vcl/` | `/VCL` | Class with `express.Router()` |
| XIG (IG Analytics) | `xig/` | `/xig` | Singleton with exported `router` |
| Packages (NPM registry) | `packages/` | `/packages` | Class with `express.Router()` |
| Registry (TX server registry) | `registry/` | `/tx-reg` | Class with `express.Router()` |
| Publisher | `publisher/` | `/publisher` | Class with `express.Router()` |
| Token (OAuth/API keys) | `token/` | `/token` | Class with `express.Router()` |
| NpmProjector | `npmprojector/` | configurable | Class with `express.Router()` |
| TX (Terminology Server) | `tx/` | multiple endpoints | Registers routes directly on `app` |

**Module lifecycle**: Each module class takes a `ServerStats` instance in its constructor, implements `async initialize(config)`, exposes a `router`, and optionally implements `shutdown()` and `getStatus()`. Modules are enabled/disabled via `config.json` under `modules.<name>.enabled`.

### Code vs Data Separation

Runtime data (databases, logs, caches) lives in a **data directory**, never in the repo tree. Location is determined by `FHIRSMITH_DATA_DIR` env var or defaults to `./data`. All file paths go through the `library/folder-setup.js` singleton (`folders.dataDir()`, `folders.subDir()`, `folders.filePath()`).

### Shared Library (`library/`)

- `folder-setup.js` — Singleton for all data directory paths. Use `folders.filePath(...)` and `folders.subDir(...)`.
- `logger.js` — Winston-based singleton logger. Get child loggers with `Logger.getInstance().child({ module: 'name' })`.
- `html-server.js` — Singleton HTML template engine using `[%placeholder%]` syntax. Each module has a `*-template.html`.
- `utilities.js` — Static `Utilities` object with helpers like `noString()`, `existsInList()`, `parseIntOrDefault()`.
- `version-utilities.js` — FHIR version parsing (semver, FHIR release codes like r4/r5).
- `package-manager.js` — NPM-style FHIR package resolution and loading.
- `i18nsupport.js` + `languages.js` — i18n using Java-style `.properties` files in `translations/`.

### TX Module (Terminology Server) — `tx/`

The largest module. Key internal structure:
- `library.js` — `Library` class loads terminology content from a YAML config (`tx.fhir.org.yml`). Creates `OperationContext` per request.
- `workers/` — One worker per FHIR operation: `expand.js`, `validate.js`, `lookup.js`, `translate.js`, `subsumes.js`, `search.js`, `read.js`, etc.
- `cs/` — CodeSystem providers (SNOMED, LOINC, RxNorm, ICD, UCUM, etc.), each in `cs-<name>.js`.
- `vs/` — ValueSet providers (`vs-package.js`, `vs-vsac.js`).
- `cm/` — ConceptMap providers.
- `xversion/` — Cross-FHIR-version converters (`xv-*.js`), all data stored internally as R5 and converted on the way out.
- `xml/` — XML serializers for FHIR resource types.
- `html/` — Liquid templates for the TX web UI.

## Key Conventions

- **CommonJS everywhere** — `require()`/`module.exports`, no ES modules.
- **Express 5** — The server uses Express 5.x (not 4.x). Be aware of routing differences.
- **Logging** — Use `Logger.getInstance().child({ module: 'modulename' })`, never raw `console.log` in production code.
- **Security headers** — Every module sets up its own security middleware (`X-Content-Type-Options`, `X-Frame-Options`, CSP, etc.) in a `setupSecurityMiddleware()` method.
- **HTML escaping** — Use the `escape-html` package (imported as `escape`) for all user-facing output. Template content uses `[%placeholder%]` markers.
- **SQLite for persistence** — Modules that need databases use `sqlite3` with callback-style API. Tests use `:memory:` databases.
- **Test file location** — Tests mirror the module structure under `tests/` (e.g., `tests/tx/`, `tests/shl/`, `tests/cs/`). Files end in `.test.js`.
- **Test utilities** — `tests/utils/test-utils.js` provides `TestUtils` class with helpers for temp dirs, test configs, and mock databases. `tests/test-utilities.js` provides `TestUtilities` for loading language definitions and translations.
- **HTTP mocking** — Tests use `nock` for HTTP mocking and `supertest` for Express route testing.
- **Config-driven** — Module behavior is controlled by `config.json` (use `config-template.json` as reference). Never hardcode paths or connection strings.
- **FHIR versioning** — Internal data model is R5. Cross-version support converts to/from R4, R3 via `tx/xversion/xv-*.js` converters.
