# Product Requirements

Status: proposed baseline revised 2026-07-10
Primary traded instrument: `BYBIT_TRADFI_NAS100_CFD`
Platform/server/symbol: Bybit TradFi via MetaTrader 5 / `Bybit-Live-6` / `NAS100` (`NAS100 Cash`)
Product boundary: single-user local information, analytics and read-only calculations; no trade execution

## 1. Product statement

Build a professional personal market-state dashboard whose native price is the exact Bybit TradFi NAS100 cash CFD the owner trades. Combine that broker-native view with explicitly mapped analytical proxies from NQ/MNQ, NDX, QQQ, options and constituents when their data tier supports the analytic. Never display a proxy or mapped level as a native Bybit observation.

The product answers:

1. What is Bybit NAS100's current bid, ask, spread, session state and feed health?
2. What do the broker-native trend, realized volatility and session levels show?
3. What do centralized futures, cash-index, ETF, options and constituent references add at their verified capability tier?
4. How does a native reference level map into current Bybit NAS100 points, with what age and confidence?
5. What information is native, delayed, mapped, inferred, stale, unavailable or under maintenance?
6. What informational entry, stop and position calculations follow from the exact Bybit contract metadata?

## 2. Users and safety boundary

The owner is the only user. The application runs locally and is read-only.

Allowed:

- symbol metadata, ticks, bars, bid/ask and optional market depth from the authenticated MT5 terminal;
- informational entry, stop, contract and position calculations;
- read-only positions/account information only behind explicit enablement;
- external analytical references and mappings.

Prohibited:

- `order_send` or any equivalent wrapper/port;
- order creation, modification or cancellation;
- automated execution;
- exposing broker/account access remotely;
- implying that an analytic is investment advice or guaranteed direction.

## 3. Instrument roles

| Instrument | Required role |
|---|---|
| `BYBIT_TRADFI_NAS100_CFD` | Primary displayed bid/ask/mid; spread; entry/stop/position calculations; Bybit session levels; exact broker health and quote semantics. |
| `CME_NQ_FRONT` | Primary all-session analytical proxy for centralized volume, VWAP, CVD, OFI, depth, liquidity and overnight structure when a qualifying tier supplies those fields. |
| `CME_MNQ_FRONT` | Secondary futures reference with separately normalized size/liquidity. |
| `NDX` | Cash-index reference and coordinate system for NDX options. |
| `QQQ` | ETF cash-session volume/activity proxy and QQQ-options underlier. |
| NQ/MNQ options | Futures-options context, never merged with NDX/QQQ options without conversion. |
| NDX options | Index-options context referenced to NDX. |
| QQQ options | ETF-options context referenced to QQQ. |
| Nasdaq-100 constituents | Breadth and weighted contribution during applicable equity sessions only. |

Vantage and TradingView are not primary price sources. Any `VANTAGE:NAS100` mapping is invalid for the target instrument.

## 4. Scope by release horizon

### Feasibility spike — next implementation phase

Connect read-only to the local authenticated Bybit MT5 terminal; discover and calibrate `NAS100`; measure metadata, ticks, bars, volumes, depth, timezone, sessions, maintenance, history and reconnect behavior; archive live bid/ask; create safe recorded fixtures; and test a preliminary synthetic cross-instrument mapping interface.

### Prototype

A complete offline replay using recorded/synthetic Bybit fixtures. It presents native bid/ask/spread, broker sessions, trend/volatility/session-level analytics, source health and mapping-classification behavior.

### MVP

- Live/read-only Bybit NAS100 ticks and bars through MT5.
- Durable bid/ask tick archive and replay.
- Exact symbol/contract metadata and informational entry/stop/position calculations.
- Broker-native trend, realized volatility, session levels and honest tick-volume/quote-pressure metrics.
- Tier 2 delayed/public NQ/NDX/settlement/macro references when approved.
- Explicit cross-instrument mapping with age/confidence/quality.
- Local source/maintenance/session health and data provenance.
- No Tier 3 dependency required for release.

### Production-quality personal version

Harden local retention, recovery, reconnect/backfill, monitoring and upgrades; add approved Tier 2 references; later add XAU then FX as separate vertical slices. Tier 3 capabilities remain gated.

### Future research

Licensed live NQ depth/trades, CVD/OFI, options surfaces/flow, GEX/vanna/charm and live constituent breadth. None is implemented or shown as available before a Tier 3 source is approved and validated.

## 5. Product requirements

| ID | Requirement | Release |
|---|---|---|
| PR-01 | Use `BYBIT_TRADFI_NAS100_CFD` as the native target instrument. | Spike |
| PR-02 | Keep every proxy instrument separately identified and role-scoped. | Spike/MVP |
| PR-03 | Present native, reference-native and mapped values with distinct semantics and visual treatment. | Prototype |
| PR-04 | Display source tier, event/as-of time, delay, age, quality and analytic/mapping version. | Prototype/MVP |
| PR-05 | Support deterministic replay using the same domain calculations as live processing. | Prototype |
| PR-06 | Degrade explicitly on stale, disconnected, maintenance or unavailable inputs. | MVP |
| PR-07 | Preserve read-only MT5 safety at compile/design/runtime/test boundaries. | All |
| PR-08 | Store all internal timestamps in UTC and render approved timezones/session states. | Spike/MVP |
| PR-09 | Provide informational contract/position calculations from exact Bybit metadata, never guessed defaults. | MVP |
| PR-10 | Add XAU then FX only after the Nasdaq vertical is validated. | Production/future |

## 6. Functional requirements

### Bybit MT5 adapter

| ID | Requirement |
|---|---|
| FR-01 | Connect only to the locally running already authenticated terminal and verify server `Bybit-Live-6`. |
| FR-02 | Discover the exact NAS100 symbol rather than assuming a source alias. |
| FR-03 | Export complete `symbol_info` metadata, including contract/tick/lot/trading properties exposed by MT5. |
| FR-04 | Read current tick and record bid, ask, mid, spread, event time and observation time. |
| FR-05 | Retrieve historical ticks and OHLC bars with requested/returned boundaries and completeness. |
| FR-06 | Determine whether tick volume and real volume are present and what they mean. |
| FR-07 | Test market-depth subscription/read only when the broker exposes it. |
| FR-08 | Measure live tick update frequency and timestamp behavior. |
| FR-09 | Calibrate broker server timezone and observe trading/maintenance gaps. |
| FR-10 | Archive live bid and ask ticks atomically to partitioned Parquet. |
| FR-11 | Reconnect safely and backfill the recoverable tick gap without duplicates. |
| FR-12 | Generate redacted/terms-safe recorded fixtures for automated tests. |
| FR-13 | Default historical MT5 bars to `bid_based_unverified` until evidence changes the classification. |
| FR-14 | Never import or call an MT5 trade/order function. |

### Sessions and time

| ID | Requirement |
|---|---|
| FR-20 | Store UTC internally and support display in `America/Toronto`, `America/New_York`, UTC and calibrated Bybit server time. |
| FR-21 | Model Asia, London, New York pre-market, New York regular cash, New York post-market, broker maintenance, exchange maintenance and closed. |
| FR-22 | Treat scheduled maintenance as an expected session state, not a feed failure. |
| FR-23 | Mark constituent breadth closed/unavailable outside its valid equity session; never carry it forward as live. |

### Cross-instrument mapping

| ID | Requirement |
|---|---|
| FR-30 | Synchronize Bybit and reference observations within an explicit tolerance before estimating a mapping. |
| FR-31 | For comparable index-point instruments, calculate `basis = bybit_mid - reference_mid` and estimate a configurable robust rolling basis. |
| FR-32 | Map a reference level as `reference_level + robust_rolling_basis`. |
| FR-33 | Reset/invalidate around NQ/MNQ rollover, stale inputs, insufficient samples and abnormal dislocations. |
| FR-34 | Map QQQ through percentage return, scaling or rolling regression; raw point offsets are prohibited. |
| FR-35 | Retain source/target instruments, native level, method/version, synchronized timestamp, coefficient, mapped level, sample/window, age, confidence and quality. |

### Analytics and presentation

| ID | Requirement |
|---|---|
| FR-40 | Calculate broker-native returns, trend, realized volatility and session levels from verified Bybit inputs. |
| FR-41 | Calculate exact trade-based VWAP/CVD/OFI only from a qualifying centralized trade/book feed; broker tick-volume proxies must use distinct names. |
| FR-42 | Calculate bid/ask spread and broker quote-pressure proxies without calling them exchange order flow. |
| FR-43 | Calculate entry distance, stop distance, point value and hypothetical/explicitly enabled position exposure from discovered symbol metadata. |
| FR-44 | Expose native Bybit, native reference and mapped values separately through versioned APIs and UI. |
| FR-45 | Display component quality and source tier independently from directional interpretation. |

## 7. Non-functional requirements

| ID | Requirement | Proposed target |
|---|---|---|
| NFR-01 Determinism | Same immutable input/config/version produces equivalent results. | Tested canonical hash/tolerance |
| NFR-02 Point-in-time correctness | No future tick, delayed publication, rollover knowledge or constituent state leaks into replay. | Zero known violations |
| NFR-03 Read-only safety | MT5 integration cannot send, create, modify or cancel an order. | Forbidden symbols/imports/ports plus runtime tests |
| NFR-04 Freshness | Each component applies a source/tier-specific stale policy. | Never one global freshness label |
| NFR-05 Tick durability | Successfully accepted live bid/ask ticks are archived atomically and recoverably. | No silent loss; gaps explicitly recorded |
| NFR-06 Reconnect | Disconnect/reconnect never duplicates records or silently skips an unreported gap. | Recorded gap/backfill result |
| NFR-07 Auditability | Native and mapped values trace to source observations and versions. | 100% state payload coverage |
| NFR-08 Security | Localhost default; secrets/account data excluded from Git/logs/browser. | CI and runtime checks |
| NFR-09 Maintenance awareness | Scheduled broker/exchange maintenance does not raise false source-failure alerts. | Calendar/observed-gap tests |
| NFR-10 Maintainability | Domain calculations do not import MT5, source SDK or web framework. | Architecture test |
| NFR-11 Accessibility | Non-color status cues, keyboard access and readable contrast. | WCAG 2.2 AA primary flows |

## 8. Data capability requirements

| Tier | Available/expected fields | Required labeling |
|---|---|---|
| Tier 1 — Bybit MT5 | Exact Bybit bid/ask, spread, current/historical ticks/bars, broker tick volume, optional real volume/depth, symbol metadata, optional read-only positions/account. | `broker_native`; never centralized volume |
| Tier 2 — public/delayed | Delayed NQ/MNQ, NDX, settlements, constituents/weights, macro. | `delayed`/publication timestamp; never live |
| Tier 3 — licensed real time | Live NQ trades/depth, options, flow, surfaces, exposures and live breadth. | `licensed_live`; unavailable until approved |

## 9. Infrastructure requirements

- Official MetaTrader 5 Python terminal adapter isolated behind a read-only port.
- Local modular monolith using SQLite for application state and partitioned Parquet/DuckDB for ticks/research.
- Raw/curated/derived layers with immutable run/partition manifests.
- Source capability registry so unavailable Tier 3 analytics cannot appear enabled.
- Mapping engine independent of source adapters and UI.
- No Kafka, ClickHouse, Kubernetes, microservices or paid CME integration for the spike/MVP.

## 10. UI requirements

- Primary price header always identifies Bybit TradFi `NAS100 Cash`, server state, bid, ask, spread and native timestamp.
- Session strip shows Asia/London/New York segment/maintenance/closed plus timezone selector.
- Every level uses one of three badges: `BYBIT NATIVE`, `REFERENCE NATIVE`, `MAPPED TO BYBIT`.
- Mapped tooltips show source level, source instrument, method, coefficient/basis, sample/window, mapping age, confidence and invalidation reason.
- Tier 2 delay and Tier 3 unavailability are visually prominent.
- Constituent breadth shows closed/unavailable outside valid sessions.
- Account/position panel is absent unless explicitly enabled.

## 11. Explicit exclusions for the current task

- Running the MT5 spike or claiming discovered values during this documentation-only revision.
- `order_send`, order creation/modification/cancellation and automated trading.
- Paid CME/OPRA/Nasdaq feeds.
- Live CME CVD/OFI/depth, live options, options flow, IV surfaces, GEX, zero gamma, vanna or charm.
- Treating Bybit tick volume as centralized NQ volume.
- Treating Tier 2 delayed values as live.
- Treating NQ/NDX/QQQ/native Bybit points as identical or silently mapped.

## 12. Source-document corrections

| Previous assumption | Correction |
|---|---|
| NQ was the provisional primary target. | Bybit TradFi NAS100 cash CFD is primary; NQ is analytical proxy. |
| “NAS” instrument was unresolved. | Server/symbol/type/canonical ID are now specified; empirical metadata still requires the spike. |
| A free public API/CSV would be the primary live source. | The authenticated Bybit MT5 terminal is Tier 1 and exact price reference. |
| Bar-only Nasdaq MVP excluded all live broker data. | MT5 provides a feasibility path for broker ticks/bid/ask; capabilities must be measured. |
| Free-only architecture had no licensed tier. | Tier 3 exists as a future gated capability, not a current dependency. |
| One source determined all analytics. | Native execution/reference and multiple analytical proxies now have separate roles and mappings. |

## 13. Baseline acceptance

This baseline authorizes planning and makes the Bybit MT5 feasibility/calibration spike the exact next implementation phase. It does not authorize trade functions or paid data integration.
