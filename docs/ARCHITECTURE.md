# Architecture

Status: proposed  
Architecture style: contract-first modular monolith  
Initial vertical: offline/replayable ES market state

## 1. Repository assessment

At the time of this architecture pass, the repository contains only:

- `.git/`
- `docs/product-research.md`

There was no source tree, dependency manifest, lockfile, runtime configuration, environment template, database migration, CI workflow, test suite, build script, or documented development command. There was also no pre-existing `AGENTS.md` or `TASKS.md`. The Git history contains two documentation commits and the working branch is `main` tracking `origin/main`.

Consequences:

- There is no legacy implementation or compatibility requirement.
- No dependency, test, or development command can yet be claimed to work.
- The bootstrap phase must prove fresh-clone commands and commit lockfiles before feature work.
- The research report is input to requirements, not an executable specification.

## 2. Architectural drivers

1. Point-in-time correctness and auditability matter more than sub-second latency in the first releases.
2. The same calculation code must serve batch validation, historical replay, and latest-state APIs.
3. Vendor schemas and licenses must not leak into domain calculations or UI contracts.
4. One ES slice must be complete before another market is introduced.
5. Data quality and provenance are part of the product, not an operations afterthought.
6. The design must remain small enough for local development and a single deployment while preserving boundaries that can be extracted only if measured load requires it.

## 3. Recommended technology stack

| Layer | Choice | Rationale |
|---|---|---|
| Language/runtime | Python for ingestion, domain analytics, API, and research | The analytic workload is numerical and time-series oriented; one language prevents formula drift between research and service code. |
| API | FastAPI + Pydantic | Typed HTTP/SSE contracts, OpenAPI generation, validation, and straightforward async I/O without imposing a distributed architecture. |
| Numerical/data | NumPy, Polars, SciPy, statsmodels, PyArrow | Mature numerical primitives, efficient columnar transforms, statistical baselines, and direct Parquet interoperability. Dependencies should be added only when their first use is tested. |
| Transaction/query store | PostgreSQL | Reliable metadata, migrations, constraints, window queries, JSON metadata, backups, and a well-understood operational path at MVP volume. Use native partitioning only after measurement. |
| Immutable/research storage | Parquet files queried with DuckDB | Cheap, portable, replayable columnar history and direct research queries without a second server. |
| Frontend | React + TypeScript + Vite | A typed, testable client with enough control for synchronized analytical panels and a long production runway. |
| Visualization | Apache ECharts | One permissively licensed analytical chart library can cover candlesticks, heatmaps, lines, scatter, and custom overlays. This avoids a commercial chart dependency in the baseline. |
| Tests | pytest, Hypothesis, mypy/pyright, Ruff; Vitest, Testing Library, Playwright | Unit/property/numerical/contract coverage in Python and component/accessibility/end-to-end coverage in the browser. Select one Python type checker during bootstrap. |
| Packaging | `pyproject.toml` with a committed lockfile; `package.json` with a committed lockfile | Reproducible development and CI. The specific Python package manager and JS package manager require human approval. |
| Local services | Docker Compose for PostgreSQL only; native backend/frontend processes | Reproducible infrastructure without requiring all development or tests to run in containers. |
| CI | GitHub Actions | Natural fit for the hosted repository; exact workflow is a bootstrap deliverable. |

Do not pin versions in architecture prose. Lockfiles and automated dependency updates are the executable version policy.

### Why this stack is preferable to alternatives in the research

- **Plotly Dash:** excellent for a disposable quant prototype, but it couples UI state and Python callbacks and is less suitable for a dense, synchronized, independently tested professional client. FastAPI plus React costs slightly more initially and avoids a later shell rewrite.
- **TradingView Advanced Charts:** strong chart ergonomics, but the library is access-controlled and non-redistributable in public repositories; its documented usage constraints can conflict with private or paid environments. It is not a safe baseline dependency.
- **Lightweight Charts:** capable and open source, but requires TradingView attribution. It remains an optional replacement for the price panel if ECharts candlestick ergonomics prove inadequate.
- **Highcharts:** polished, but commercial use generally introduces a license/procurement dependency.
- **D3:** maximal flexibility with maximal custom engineering. Use it only for a visualization ECharts cannot express.
- **Kafka + ClickHouse:** justified by sustained event throughput, retention, fan-out, and query measurements, not by a long-term architecture diagram. PostgreSQL plus Parquet covers the initial workload with fewer failure modes.
- **QuestDB/Timescale-style specialization:** potentially useful after real query/ingest profiling, but unnecessary before native PostgreSQL behavior is measured.
- **Microservices/Kubernetes:** add deployment, tracing, network, and consistency cost before the system has independent scaling domains or a large operating team.

Official licensing checks used for this recommendation include the [TradingView Advanced Charts access guidance](https://www.tradingview.com/charting-library-docs/latest/getting_started/quick-start/) and [Lightweight Charts attribution guidance](https://tradingview.github.io/lightweight-charts/docs/next). Legal/procurement approval is still required.

## 4. System context and boundaries

```mermaid
flowchart LR
    S["Approved data source or frozen fixture"] --> A["Provider adapter"]
    A --> N["Normalizer and quality gates"]
    N --> R["Immutable raw/curated Parquet"]
    N --> P["PostgreSQL curated/query data"]
    R --> E["Domain analytics engine"]
    P --> E
    E --> P
    P --> API["Versioned read API and replay control"]
    API --> UI["React/ECharts dashboard"]
    E --> V["Validation/report runner"]
    Q["Calendar, instrument and model configuration"] --> N
    Q --> E
```

The application does not place orders. External data sources are untrusted at the boundary. The UI does not receive vendor credentials or unrestricted raw licensed data.

## 5. Modular monolith

The monorepo should contain separable modules but initially deploy only a few processes:

1. `ingest` command/worker: fetch or read data, write immutable raw batches, normalize, and persist watermarks/quality issues.
2. `analytics` command/worker: calculate deterministic outputs from bounded as-of inputs.
3. `api` process: serve read/query endpoints, latest state, and replay control. It does not calculate vendor-specific analytics in request handlers.
4. `web` static client: fetch versioned contracts and render panels.
5. `validate` command: run walk-forward evaluation and produce reports.

They share a repository and schema but communicate through explicit domain/application interfaces. A process boundary is not automatically a service boundary.

### Module dependency rule

```text
web -> API contracts
api -> application -> domain
workers -> application -> domain
adapters -> application ports + provider SDKs
infrastructure -> application ports + database/files
domain -> Python standard library + approved numerical primitives only
```

`domain` must not import FastAPI, SQLAlchemy, a provider SDK, React concepts, or environment-variable readers. Provider payloads must not be returned from APIs.

## 6. Proposed repository structure

```text
Trading-Dashboard/
|-- AGENTS.md
|-- TASKS.md
|-- README.md
|-- pyproject.toml
|-- <python-lockfile>
|-- package.json                 # optional root orchestration only
|-- compose.yaml
|-- .env.example
|-- .github/workflows/
|-- config/
|   |-- instruments/
|   |-- calendars/
|   `-- analytics/
|-- apps/
|   |-- api/
|   |   `-- src/trading_dashboard_api/
|   |-- worker/
|   |   `-- src/trading_dashboard_worker/
|   `-- web/
|       |-- src/
|       `-- tests/
|-- packages/
|   |-- domain/src/trading_dashboard_domain/
|   |-- application/src/trading_dashboard_application/
|   |-- data_adapters/src/trading_dashboard_adapters/
|   `-- analytics/src/trading_dashboard_analytics/
|-- migrations/
|-- schemas/                     # versioned external/API data contracts
|-- tests/
|   |-- unit/
|   |-- property/
|   |-- contract/
|   |-- integration/
|   |-- replay/
|   `-- fixtures/                # synthetic or redistributable only
|-- notebooks/                   # exploration; never production definitions
|-- scripts/                     # thin wrappers, no business logic
`-- docs/
    |-- adr/
    `-- validation/
```

This is a target structure, not authorization to create empty scaffolding before Phase 0.

## 7. Core components

| Component | Responsibility | Must not do |
|---|---|---|
| Instrument/calendar registry | Canonical identifiers, contract metadata, sessions, roll rules, time zones | Guess missing conventions from a ticker string |
| Provider adapter | Authenticate, fetch/stream, translate transport failures, retain source metadata | Embed analytic formulas |
| Normalizer | Validate schema/units, deduplicate, order, classify quality, emit canonical records | Invent missing ticks or silently repair prices |
| Storage gateway | Atomic/idempotent batches, queries by event/as-of time, lineage and watermarks | Hide corrections or overwrite raw history |
| Analytics engine | Pure/bounded calculations with explicit configuration and quality results | Fetch from vendors or use wall-clock time implicitly |
| Model registry | Model/config versions, training windows, metrics, release status | Promote models automatically based only on one metric |
| Replay coordinator | Virtual clock, ordered records, checkpoints, deterministic emissions | Read records after replay time |
| API | Authorization, query/application orchestration, contract serialization, caching headers | Contain vendor parsing or mathematical definitions |
| Web client | State visualization, synchronized time selection, provenance and quality | Recalculate canonical financial analytics in JavaScript |

## 8. Time, identity, and correction architecture

Every record distinguishes:

- `ts_event`: when the exchange/source says the event occurred;
- `ts_received`: when available, when the vendor/client received it;
- `ts_ingested`: when this system persisted it;
- `as_of`: latest permissible information used for a derived output;
- `published_at`: publication time for lagged reference data such as OI;
- `trading_date`: session label under the instrument calendar, not UTC date.

Canonical instrument IDs are immutable. Aliases map dated provider symbols to those IDs. Continuous futures are derived series with named roll and adjustment policies; they are never confused with executable contracts.

Raw records are append-only. Corrections create a new revision/tombstone relationship. Curated queries can select the latest known revision as of a requested observation time.

## 9. API and update model

Use REST for bounded resources and historical series. Use Server-Sent Events for latest-state/replay updates unless bidirectional requirements justify WebSockets. Replay control uses ordinary authenticated commands; replay data still streams through the same state contract.

Initial API resources:

- `/v1/instruments` and `/v1/sessions`
- `/v1/series/bars`
- `/v1/analytics/series`
- `/v1/state/latest`
- `/v1/quality/issues`
- `/v1/replays` and `/v1/replays/{id}/events`
- `/health/live`, `/health/ready`, and `/health/data`

Payloads include schema version, units, source class, event interval, as-of time, freshness status, quality status, and analytic version. Pagination and maximum windows are mandatory for time-series endpoints.

## 10. Storage design

- PostgreSQL stores instrument/calendar metadata, ingestion runs, curated recent query data, analytic snapshots, model runs, quality issues, and user/application state.
- Parquet stores immutable source batches, curated historical series, and validation datasets, partitioned by dataset/instrument/trading date after measuring file sizes.
- DuckDB is an embedded query engine used by batch/research tools over Parquet; it is not a network production dependency.
- Large licensed payloads are not committed to Git, embedded in browser assets, or copied into test fixtures.

Do not dual-write ad hoc from domain code. The application layer owns a unit of work and emits an ingestion/model run record that makes partial failure visible.

## 11. Quality, testing, and validation architecture

Test layers:

- Pure unit tests for formulas and calendar/roll behavior.
- Property tests for invariants, units, monotonicity, bounds, and degenerate data.
- Golden numerical tests against hand-worked examples or an independent implementation.
- Provider contract tests from redacted/licensed recordings, kept outside the public repository if required.
- Database integration tests for idempotency, revisions, as-of queries, and migrations.
- Replay tests proving deterministic output and absence of look-ahead.
- Frontend component/accessibility tests and Playwright workflows.
- Load tests using synthetic data at approved target rates.
- Walk-forward model validation separate from software correctness.

No notebook output can become a production analytic until its formula, units, quality behavior, and tests exist in the analytics package.

## 12. Security and data governance

- Keep secrets in environment/secret-store integrations and out of Git, logs, fixtures, URLs, and browser payloads.
- Use least-privilege, read-only market-data credentials where possible.
- Authenticate production access and enforce source entitlements at export/API boundaries.
- Record who/what released an analytic/model configuration.
- Pin and audit dependencies; create an SBOM for production artifacts.
- Redact vendor credentials and restricted sample data from issue reports and CI artifacts.
- Apply provider-required attribution and notices in the product and distribution package.

## 13. Deployment path

### Prototype

Local Python processes and Vite dev server; fixture/Parquet data; PostgreSQL optional until the persistence slice. No cloud dependency.

### MVP pilot

One host or small managed environment with API/worker/web and managed PostgreSQL/object storage. Reverse proxy/TLS, authentication, backups, and basic metrics. A single failure domain is acceptable for a controlled pilot if documented.

### Production

Container images, separate API and worker scaling on a simple container platform, managed PostgreSQL, object storage, secret manager, dashboards/alerts, restore drills, and blue/green or rolling deployments. Kubernetes is not assumed.

## 14. Evidence-based evolution triggers

| Candidate change | Trigger; all relevant evidence must exist |
|---|---|
| Add Redis/cache | Database/cache profiling shows repeated hot reads cannot meet approved latency, or coordination semantics are required. |
| Add a time-series extension/store | Native PostgreSQL partitions/indexes fail measured retention/query/ingest objectives after tuning. |
| Add Kafka/event bus | Durable replay/fan-out is required by multiple independently deployed consumers and database/outbox throughput is insufficient. |
| Add ClickHouse | Retained event volume and concurrent analytical scans exceed approved PostgreSQL/Parquet objectives with a representative benchmark. |
| Split a microservice | A module has an independent ownership/release/scaling or isolation need that outweighs distributed-system cost. |
| Use Kubernetes | Multiple services/teams and availability/scaling requirements justify a cluster control plane. |
| Implement direct feeds | Normalized vendor latency/fidelity is measured as the limiting factor and exchange licensing plus specialist operations are funded. |

Architecture changes require a decision record with baseline measurements, alternatives, migration/rollback plan, and operating owner.

## 15. Development commands

No development commands currently exist. Phase 0 must establish and verify a small stable interface, proposed as:

```text
make bootstrap     # or an approved cross-platform task runner equivalent
make lint
make typecheck
make test
make test-e2e
make dev
make validate
```

Because the primary developer environment is Windows, a Python-based cross-platform task runner may be preferable to GNU Make. The chosen commands must be documented in `README.md` and exercised in CI; this section is a required interface, not a claim that the commands currently work.
