# Architecture and Product Decisions

Status values: `proposed`, `approved`, `rejected`, `superseded`. Decisions marked approved reflect direct owner instructions. Each material change also has an ADR.

## 1. Decision log

| ID | Decision | Status | Rationale / consequence | Approval |
|---|---|---|---|---|
| D-001 | `BYBIT_TRADFI_NAS100_CFD` on MT5 server `Bybit-Live-6`, symbol `NAS100`, description `NAS100 Cash`, is the primary traded and price-reference instrument. | approved | Removes provisional NQ/Vantage assumptions. Bybit bid/ask drives displayed price, spread, broker levels and informational trade calculations. | 2026-07-10 |
| D-002 | Product remains single-user, local-first and read-only; no order routing or automated execution. | approved | Information and calculations only. | 2026-07-10 |
| D-003 | Use a Python analytics/API backend and React/TypeScript/ECharts frontend. | proposed | Strong numerical ecosystem and controlled analytical UI. | Before foundation |
| D-004 | Use a contract-first modular monolith, not microservices. | proposed | Smallest architecture with enforceable boundaries. | Before foundation |
| D-005 | Use SQLite for local application state and Parquet + DuckDB for immutable tick/bar history and research. | proposed | Fits one local user; partitioned Parquet is required for live bid/ask archive. | Before spike storage |
| D-006 | The prior “free-only single-source” architecture is superseded by data capability tiers. | superseded | Tier 1 is the owner's Bybit MT5 account, Tier 2 is public/delayed, Tier 3 is licensed real-time future capability. Tier 3 still requires explicit purchase/integration approval. | Superseded 2026-07-10 |
| D-007 | The first application milestone is a Bybit MT5 feasibility/calibration spike, followed by a Bybit-native NAS100 vertical slice. | approved | Exact broker semantics must be measured before product analytics. | 2026-07-10 |
| D-008 | Use REST plus Server-Sent Events initially; use WebSockets only if measured bidirectional/transport needs justify them. | proposed | Read-mostly local updates. | Before UI stream |
| D-009 | Observed native values, mapped values, inferred values and scenarios are distinct classifications; direction, confidence and quality remain separate. | approved | Prevents proxy levels from appearing broker-native. | 2026-07-10 |
| D-010 | No opaque setup score in the MVP. | proposed | Avoids false precision and correlated double counting. | Before UI |
| D-011 | Intraday sampling and RV cadence are source-specific and determined by the MT5 spike. | proposed | Do not assume one-minute history, full tick retention or candle semantics. | Spike exit |
| D-012 | Dated NQ/MNQ contracts are canonical CME instruments; `CME_NQ_FRONT` and `CME_MNQ_FRONT` are derived front-month references with explicit roll policy. | approved | Futures references remain distinct from the Bybit cash CFD. | 2026-07-10 |
| D-013 | Kafka, ClickHouse, Kubernetes, direct feeds and microservices require measured triggers and separate approval. | approved | Avoid premature infrastructure. | 2026-07-10 |
| D-014 | Apache ECharts is the baseline visualization library. | proposed | Avoids commercial chart dependency and supports analytical panels. | Before UI |
| D-015 | Predictive value uses point-in-time walk-forward validation and naive baselines. | proposed | Separates correctness from evidence. | Before model release |
| D-016 | Local access needs no application login; positions/account reads require explicit enablement. | approved | Single user, but account information is more sensitive than market data. | 2026-07-10 |
| D-017 | Market build order remains Nasdaq-100, then XAU, then selected FX pairs. | approved | Matches owner priorities. | 2026-07-10 |
| D-018 | Use official MetaTrader 5 Python terminal integration against the locally running authenticated Bybit terminal. | approved | Exact broker feed is available through the user's terminal. Integration is read-only. | 2026-07-10 |
| D-019 | `CME_NQ_FRONT` is the primary all-session analytical proxy; NDX, QQQ and constituents have narrower defined roles. | approved | Centralized futures volume/flow must not be attributed to the CFD. | 2026-07-10 |
| D-020 | Cross-instrument analytics use explicit, quality-aware mappings. Similar index-point instruments use synchronized robust rolling basis; QQQ uses return/scaling/regression mappings. | approved | Native and mapped levels must never be confused. | 2026-07-10 |
| D-021 | Store timestamps in UTC and expose Toronto, New York, UTC and calibrated Bybit server time; explicitly model Asia, London, New York segments, maintenance and closed states. | approved | Matches the owner's trading sessions and avoids false outage alerts. | 2026-07-10 |
| D-022 | Tier 1 broker tick volume is never labeled centralized volume; Tier 2 is never labeled live; Tier 3 analytics are unavailable until an approved licensed source exists. | approved | Capability truth is a product requirement. | 2026-07-10 |

## 2. Instrument role decisions

| Canonical instrument | Role |
|---|---|
| `BYBIT_TRADFI_NAS100_CFD` | Primary displayed bid/ask/mid, spread, entry/stop/position calculations, Bybit session levels and broker-feed health. |
| `CME_NQ_FRONT` | Primary all-session analytical proxy for centralized volume, CVD, VWAP, OFI, depth, liquidity and overnight structure—but only at the capability tier actually available. |
| `CME_MNQ_FRONT` | Secondary/micro-futures reference; never merged with NQ without unit and liquidity normalization. |
| `NDX` | Cash index and NDX-options strike/level reference. |
| `QQQ` | ETF cash-session volume/activity proxy and QQQ-options underlier. |
| NQ/MNQ options | Futures-options context tied to their futures underliers. |
| NDX options | Cash-index options context tied to NDX. |
| QQQ options | ETF-options context tied to QQQ. |
| Nasdaq-100 constituents | Breadth and weighted contribution during applicable equity sessions only. |

## 3. Data capability tiers

| Tier | Policy |
|---|---|
| Tier 1 — Bybit MT5 | Exact Bybit NAS100 bid/ask, spread, ticks/bars, broker tick volume, realized volatility, trends, broker session levels, quote-pressure proxies, informational contract/position calculations, and depth only if observed. |
| Tier 2 — public/delayed | Delayed NQ/MNQ, NDX values, official settlements, public constituent/weight data and macro series. Always display delay/publication state. |
| Tier 3 — licensed real time | Live NQ trades/depth/CVD/OFI, live NQ/NDX/QQQ options, flow, surfaces, GEX, vanna/charm and live breadth. Architectural only until separately approved and integrated. |

## 4. Human approvals still required

1. Approve the Python/React/ECharts/SQLite/Parquet/DuckDB stack.
2. Select Python/package manager/type checker, Node package manager and task runner.
3. Approve whether read-only positions and account information are enabled during/after the spike; default is disabled.
4. Approve local archive retention, partitioning, backup location and maximum disk budget.
5. After the spike, approve discovered Bybit server timezone, candle semantics, session/maintenance calendar, history limits and volume/depth capabilities.
6. Approve analytical thresholds and risk/position calculation assumptions after exact contract metadata is known.
7. Approve any Tier 3 source before purchase, credentials, integration or feature activation.

## 5. Unresolved architectural decisions

### A-001 — Bybit terminal discovery

Resolve terminal executable/path selection if auto-discovery finds multiple MT5 terminals. The spike must verify it is connected to `Bybit-Live-6` and must fail closed on a different server.

### A-002 — Toolchain

Select supported runtimes, Python lock tool/type checker, Node package manager and cross-platform command runner after a clean Windows bootstrap test.

### A-003 — Persistence access layer

Choose a thin SQLite access layer or SQLAlchemy after spike schemas and append patterns are benchmarked. Domain models remain persistence-independent.

### A-004 — Tick archive partitions and retention

Proposed initial partitioning is `source/instrument/date/hour` only if file-size measurements justify hourly partitions; otherwise use daily files. Establish atomic write/compaction, checksum, retention and recovery policy from measured tick rate.

### A-005 — Live update transport

SSE is proposed. Confirm update cadence and UI benchmark after MT5 tick-frequency measurement.

### A-006 — Account/position data

Default disabled. If enabled, define the minimum fields, masking/logging policy and whether calculations operate on current positions or a user-entered hypothetical position. No write/trade functions enter the port.

### A-007 — Futures front-month policy

Define NQ/MNQ roll trigger, roll timestamp, adjustment and mapping invalidation before a CME reference adapter is implemented.

### A-008 — Session and server-time calibration

The spike must infer/verify Bybit server offset and observe maintenance gaps. Human approval converts the evidence into versioned session configuration.

### A-009 — Correction/backfill policy

Decide whether late MT5 tick backfills revise derived outputs and how recorded live bid/ask differs from terminal historical retrieval.

### A-010 — Cross-instrument mapping parameters

Approve synchronization tolerance, lookback, minimum matched sample, robust estimator, stale age, dislocation threshold, rollover invalidation and confidence classification after synthetic and recorded-data tests.

## 6. Decisions explicitly deferred

- Paid/real-time CME, Nasdaq, OPRA or options provider.
- Surface parameterization, options-flow classifier and GEX dealer-sign scenarios.
- Full-depth direct-feed storage/reconstruction.
- Event bus, specialized analytical database, orchestration platform and service extraction.
- XAU and FX exact instruments until the Nasdaq vertical is validated.
- Any order creation, modification, cancellation or execution capability; these are excluded, not merely deferred.

## 7. Decision process

When a decision changes, record owner/date/context/alternatives/consequences/revisit trigger in `docs/adr/`, update all normative documents and add contract tests. Never activate a data capability above the source's verified tier.
