# Architecture

Status: proposed
Style: local contract-first modular monolith
Primary instrument: `BYBIT_TRADFI_NAS100_CFD`
Next phase: Bybit MT5 feasibility and calibration spike

## 1. Repository assessment

The repository began as documentation-only and still contains no production application, dependency manifest, runtime configuration, tests or development commands. The current change revises planning only. Phase 0 must establish the executable toolchain before the spike code is added.

## 2. Architectural drivers

1. The exact Bybit NAS100 CFD is the displayed/traded price coordinate.
2. Related Nasdaq instruments provide evidence but are not interchangeable.
3. Every mapped value is explicit, aged, quality-scored and reversible to its native source.
4. MT5 access is strictly read-only; the architecture has no order command port.
5. UTC event discipline and explicit broker/exchange/session maintenance are mandatory.
6. Data capabilities are tiered; unavailable fields suppress analytics rather than encouraging synthetic substitutes.
7. One local user and measured MT5/free data rates do not justify distributed infrastructure.

## 3. Recommended stack

| Layer | Choice | Rationale |
|---|---|---|
| Runtime | Python on Windows | Official MT5 terminal integration and numerical/time-series ecosystem. |
| MT5 integration | Official MetaTrader 5 Python terminal package | Connects to the locally running authenticated terminal and exposes symbol/tick/bar/depth reads. Adapter wraps reads only. |
| API/contracts | FastAPI + Pydantic | Typed local contracts, validation, OpenAPI and SSE support. |
| Numerical/data | NumPy, Polars, SciPy, statsmodels, PyArrow | Vectorized analytics, robust statistics and Parquet interoperability. Add only on first tested use. |
| Application state | SQLite | Transactional zero-service store for one local user. |
| Tick/history store | Partitioned Parquet queried by DuckDB | Append/replay/research path without a server database. Partitioning follows measured tick rate. |
| Frontend | React + TypeScript + Vite + Apache ECharts | Typed synchronized analytical UI without a commercial chart dependency. |
| Tests | pytest, Hypothesis, type/lint tools; Vitest, Testing Library, Playwright | Formula, adapter, replay, safety and UI coverage. |

No Kafka, ClickHouse, Kubernetes, microservices, direct CME feed or paid market-data service is required for the spike or MVP.

## 4. System context

```mermaid
flowchart LR
    MT5["Bybit MT5 terminal\nTier 1 native"] --> BA["Read-only Bybit adapter"]
    PUB["Public/delayed references\nTier 2"] --> RA["Reference adapters"]
    LIC["Licensed real-time sources\nTier 3 future"] -. disabled .-> LA["Licensed adapters"]
    BA --> N["Normalizer + capability/quality gates"]
    RA --> N
    LA --> N
    N --> RAW["Immutable Parquet + manifests"]
    N --> DB["SQLite local state"]
    RAW --> AE["Native analytics engines"]
    DB --> AE
    AE --> MAP["Cross-instrument mapping engine"]
    MAP --> API["Versioned local API/SSE"]
    AE --> API
    API --> UI["React/ECharts dashboard"]
    RAW --> VAL["Replay + validation"]
```

The Bybit adapter is authoritative only for the Bybit instrument. Futures/ETF/options/breadth engines consume their own native data, then the mapping engine converts selected levels into Bybit coordinates.

## 5. Instrument and engine boundaries

| Instrument/domain | Native analytics | Mapping/output rule |
|---|---|---|
| `BYBIT_TRADFI_NAS100_CFD` | Bid/ask/spread, broker bars/ticks, RV/trend, session levels, quote-pressure proxies, broker health and informational trade calculations. | No mapping needed; always native. |
| `CME_NQ_FRONT` | Futures price, centralized volume/VWAP/CVD/OFI/depth/liquidity/overnight structure when supported. | Robust rolling point basis to Bybit. Invalidate around roll/dislocation. |
| `CME_MNQ_FRONT` | Micro-futures reference with its own liquidity/volume. | Normalize units and estimate separately; do not merge raw flow with NQ. |
| `NDX` | Cash-index levels and NDX options coordinate. | Robust synchronized point basis where quality permits. |
| `QQQ` | ETF cash-session price/volume and options coordinate. | Percentage-return, scale or rolling-regression mapping; raw point offset prohibited. |
| Options | IV/skew/OI/exposure on each exact underlier. | First map native option-derived underlying level; retain model/source uncertainty. |
| Constituents | Breadth/weighted contribution in valid equity sessions. | Context signal, not a point-offset level. Closed outside applicable session. |

## 6. Modular monolith

Initial runtime components:

1. `mt5-spike`/Bybit adapter process or command for discovery and read-only capture.
2. Source/reference adapters for later Tier 2/3 inputs.
3. Normalization and capability registry.
4. Native analytics package by instrument/domain.
5. Mapping engine.
6. Local API/SSE process.
7. Static web client.
8. Replay/validation command.

Dependency direction:

```text
web -> API contracts
api -> application -> domain/analytics/mapping
commands/workers -> application -> ports
source adapters + persistence -> application ports
domain/analytics/mapping -> standard/numerical primitives only
```

Domain, analytics and mapping packages do not import MetaTrader5, FastAPI, SQLite/ORM, environment readers or React concepts.

## 7. Proposed repository structure

```text
Trading-Dashboard/
|-- AGENTS.md
|-- TASKS.md
|-- README.md
|-- pyproject.toml
|-- <python-lockfile>
|-- package.json
|-- .env.example
|-- .github/workflows/
|-- config/
|   |-- instruments/bybit_tradfi_nas100_cfd.yaml
|   |-- instruments/cme_nq_front.yaml
|   |-- sessions/
|   |-- mappings/
|   `-- analytics/
|-- apps/
|   |-- api/
|   |-- worker/
|   `-- web/
|-- packages/
|   |-- domain/
|   |-- application/
|   |-- analytics/
|   |-- mapping/
|   |-- data_adapters/
|   `-- persistence/
|-- schemas/
|-- migrations/
|-- tests/
|   |-- unit/
|   |-- property/
|   |-- contract/
|   |-- integration/
|   |-- replay/
|   |-- safety/
|   `-- fixtures/
|-- data/                       # gitignored local data root
|   |-- raw/mt5_ticks/
|   `-- manifests/
`-- docs/
    |-- adr/
    |-- validation/
    `-- BYBIT_MT5_FEASIBILITY.md
```

## 8. Bybit MT5 adapter

### Allowed interface

- initialize/connect/shutdown terminal session;
- terminal/account identity reads needed to verify server/account mode;
- symbol discovery and `symbol_info`;
- current/historical tick reads;
- OHLC bar reads;
- bid/ask/spread;
- market-depth subscribe/read/release only when exposed;
- optional read-only positions/account reads behind explicit enablement.

### Forbidden interface

There is no application command or adapter method for:

- `order_send`;
- order creation;
- order modification;
- order cancellation;
- automated execution.

The spike must fail closed when the terminal is not connected to the expected `Bybit-Live-6` server or the symbol cannot be uniquely resolved.

### Tick archive

Each accepted tick records canonical instrument, MT5 raw symbol, UTC event time, local observation/ingestion time, bid, ask, last if present, broker volume fields, flags and capture run. Append through atomic temporary-file/final-manifest semantics. Determine daily versus hourly partitions from measured tick rate and target file size; do not assume hourly partitioning before measurement.

Historical MT5 candles are classified `bid_based_unverified` until calibration proves otherwise. Live bid/ask must be archived because historical asks may not be recoverable.

## 9. Cross-instrument mapping architecture

For similar index-point instruments:

$$
b_i = P^{Bybit}_{i,mid} - P^{reference}_{i,mid}
$$

$$
\widehat b_t = robust\_estimate(\{b_i\}_{i\in W_t})
$$

$$
L^{Bybit,mapped}_t = L^{reference}_t + \widehat b_t.
$$

The engine requires synchronized matched samples, configurable window/minimum count, robust estimator, latest matched time, mapping age, dispersion and quality. It invalidates for stale input, insufficient matches, configured dislocation, session incompatibility and NQ/MNQ roll windows.

QQQ mappings implement named percentage, affine scaling or rolling regression models with out-of-sample validation. A QQQ raw-point offset is rejected by schema validation.

Mapping output is immutable/auditable and includes source/target IDs, native source level/time, method/version/parameters, coefficient/basis, mapped level/time, window/sample count, mapping age, confidence, quality and invalidation reason.

## 10. Time and sessions

- Store event, observation and ingestion timestamps as timezone-aware UTC.
- Preserve raw MT5 timestamps and calibrated server-offset evidence.
- Render `America/Toronto`, `America/New_York`, UTC and Bybit server time.
- Version session states: Asia, London, New York pre-market, New York regular cash, New York post-market, broker maintenance, exchange maintenance and closed.
- A scheduled maintenance interval changes health to `maintenance`, not `failed`.
- Constituent breadth is `closed` or `unavailable` outside valid equity sessions and never carried forward as live.

## 11. Data capability registry

Every dataset/analytic declares required fields and minimum tier. Runtime capability resolution produces `available`, `degraded`, `delayed`, `maintenance`, `closed`, `stale`, `disabled` or `unavailable`.

- Tier 1 broker tick volume cannot satisfy a centralized-volume requirement.
- Tier 2 delayed NQ cannot satisfy live CVD/OFI/depth.
- Tier 3 UI panels remain disabled until a configured approved source passes health and contract tests.

## 12. Storage

- SQLite: instruments, aliases, relationships, sessions, capabilities, capture/ingestion runs, watermarks, mapping/model definitions, recent state, settings and quality issues.
- Parquet: immutable ticks, bars, curated series, mappings and validation datasets.
- DuckDB: batch queries/replay/research over Parquet.
- No account number, API secret or unredacted sensitive account payload enters Git, fixtures, logs or browser state.

## 13. API/UI contracts

Initial resources:

- `/v1/instruments` and `/v1/instrument-relationships`
- `/v1/sessions`
- `/v1/series/{instrument}`
- `/v1/mappings`
- `/v1/state/latest`
- `/v1/capabilities`
- `/v1/quality/issues`
- `/v1/replays`
- `/health/live`, `/health/ready`, `/health/data`

All values include `value_class` (`native`, `mapped`, `inferred`, `scenario`), source/target, tier, units, as-of, age/freshness, quality and version.

## 14. Testing and validation

- Static/architecture test that forbidden MT5 trade functions are not referenced.
- Fake/recorded MT5 adapter contract tests without terminal state changes.
- Live feasibility checks run manually against the authenticated terminal and only read state.
- Symbol/server identity and fail-closed tests.
- Tick ordering/deduplication/archive/reconnect/backfill tests.
- Timestamp/server-offset/DST/session/maintenance tests.
- Bid/ask/bar/volume/depth capability tests.
- Mapping property/synthetic tests, rollover/dislocation/stale invalidation and QQQ method rejection.
- Replay determinism and no-look-ahead.
- UI native/reference/mapped and tier/session state tests.

## 15. Deployment and evolution

Prototype/MVP runs on the Windows workstation with the MT5 terminal already authenticated, local Python processes, SQLite and Parquet. It binds to localhost and works in replay when MT5 is closed.

Replace SQLite, introduce a message bus, specialized store, direct feed or distributed deployment only after representative measured evidence and an ADR. A Tier 3 source is a product/data approval, not an automatic infrastructure trigger.

## 16. Development commands

No commands exist yet. The foundation phase must establish and CI-test a cross-platform interface for bootstrap, lint, typecheck, tests, the MT5 feasibility command, replay, local development and validation. The live feasibility command must require an explicit flag and visibly state `READ ONLY` before connecting.
