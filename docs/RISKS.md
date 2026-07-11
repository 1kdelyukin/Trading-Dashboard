# Risks, Assumptions, and External Dependencies

Status: revised for Bybit MT5 and multi-source architecture
Scoring: likelihood (L) and impact (I) from 1 low to 5 high; priority is `L x I`

## 1. Highest-priority risks

| ID | Risk | L | I | Priority | Mitigation / gate |
|---|---|---:|---:|---:|---|
| R-01 | An order/trade function enters the MT5 integration accidentally. | 2 | 5 | 10 | No command port; forbidden-import/symbol scan; code review; read-only integration tests; no `order_send`. Despite lower likelihood, this is a zero-tolerance release blocker. |
| R-02 | Wrong terminal/server/symbol supplies data. | 3 | 5 | 15 | Verify `Bybit-Live-6`, unique `NAS100`, description and metadata; fail closed; canonical alias effective dates. |
| R-03 | Historical MT5 candles are assumed to contain ask/mid data. | 4 | 5 | 20 | Default `bid_based_unverified`; archive live bid/ask; report evidence and limits. |
| R-04 | Broker tick volume/depth is shown as centralized NQ volume/liquidity. | 4 | 5 | 20 | Capability/tier semantics; distinct analytic names; UI labels; contract tests. |
| R-05 | NQ/NDX/QQQ levels are treated as native Bybit points. | 4 | 5 | 20 | Explicit mapping engine; native/reference/mapped value classes; never silent mapping. |
| R-06 | Rolling basis is stale or discontinuous at NQ roll/dislocation. | 4 | 5 | 20 | Age/dispersion quality, roll reset, stale/dislocation invalidation, UI suppression. |
| R-07 | MT5 disconnect loses live ask history that cannot be backfilled. | 4 | 5 | 20 | Atomic archive, watermarks, reconnect/backfill test, explicit irrecoverable gaps and degraded analytics. |
| R-08 | Server timezone or maintenance is misclassified as feed failure/session activity. | 4 | 4 | 16 | Spike calibration, observed-gap evidence, versioned session/maintenance state and UTC normalization. |
| R-09 | Contract/tick value or currency semantics produce wrong position calculations. | 3 | 5 | 15 | Discover all metadata; fail closed on ambiguity; independent manual/MT5 comparison; lot step/min/max tests. |
| R-10 | Tier 2 delayed data appears live or Tier 3 panels appear available. | 3 | 5 | 15 | Capability registry, delay/publication time, disabled Tier 3 UI and end-to-end tests. |
| R-11 | Account/position data leaks into fixtures, logs or browser state. | 3 | 5 | 15 | Default disabled; field minimization, redaction, local-only access, secret/sensitive-data scans. |
| R-12 | Mapping aligns unsynchronized source timestamps and produces plausible wrong levels. | 4 | 4 | 16 | Explicit tolerance, matched sample count/latest match, clock-quality checks and invalidation. |

## 2. Engineering and analytical risks

| ID | Risk / edge case | L | I | Mitigation and validation |
|---|---|---:|---:|---|
| R-13 | Multiple MT5 installations cause wrong terminal attachment. | 3 | 4 | Explicit terminal path/identity decision; verify server/build/account mode; fail closed. |
| R-14 | MT5 terminal must be running/logged in and silently changes account/server. | 3 | 4 | Startup health, periodic identity check, transition to disconnected/blocking state. |
| R-15 | Tick timestamps have coarse resolution, duplicates or local observation lag. | 4 | 3 | Preserve raw time/flags plus observed/ingested UTC; dedupe rules; measure cadence and latency. |
| R-16 | Partitioning creates tiny files or loses the final active buffer on crash. | 3 | 4 | Measure before partition choice; atomic temp/final manifests; bounded flush; recovery/compaction tests. |
| R-17 | Historical tick request limits make a reconnect gap irrecoverable. | 4 | 4 | Report limits, bounded retries, gap record and dependent analytic degradation. |
| R-18 | Bybit market depth is absent, partial or synthetic. | 4 | 3 | Capability discovery; label `broker_depth`; no depth analytics if absent/unclear. |
| R-19 | Spread spikes/zero quotes around maintenance pollute RV/session levels. | 3 | 4 | Session/quality filtering; bid/ask validity; maintenance exclusion and raw preservation. |
| R-20 | QQQ raw-point mapping is accidentally introduced. | 2 | 4 | Schema rejection; property test; only percentage/scaling/regression methods. |
| R-21 | Robust basis hides a genuine persistent basis regime change. | 3 | 4 | Dispersion/change monitoring, confidence downgrade, refit/reset policy, native values always visible. |
| R-22 | NQ and MNQ flow is naively summed. | 3 | 4 | Separate identities/engines; unit/liquidity normalization and explicit aggregation decision. |
| R-23 | Breadth is carried forward outside equity hours. | 3 | 4 | Closed/unavailable state based on equity session; no last-value-as-live. |
| R-24 | Options from NQ, NDX and QQQ are merged. | 3 | 5 | Underlier-specific schemas/models/outputs; explicit conversion only after separate validation. |
| R-25 | SQLite/Parquet cannot sustain measured tick writes. | 2 | 4 | Spike benchmark, buffered Parquet appends/manifests; migrate only on measured trigger. |
| R-26 | Live terminal integration makes ordinary CI nondeterministic. | 3 | 3 | Recorded fixtures/fake adapter; live tests manual/marked and excluded by default. |
| R-27 | Bybit/broker contract terms or MT5 integration changes. | 3 | 4 | Adapter isolation, metadata rediscovery, schema/capability/version checks. |
| R-28 | Position calculator is interpreted as an order recommendation. | 3 | 4 | User-provided assumptions, informational labels, factor breakdown, no submit/order path. |
| R-29 | Point-in-time validation leaks delayed references or roll knowledge. | 3 | 5 | Publication/as-of fields, replay cutoffs, roll policy version and walk-forward tests. |

## 3. Data-tier risk policy

| Tier | Main risks | Controls |
|---|---|---|
| Tier 1 — Bybit MT5 | Broker-specific/synthetic volume, missing ask history, terminal dependency, account sensitivity, maintenance gaps. | Spike capability matrix, live bid/ask archive, native labels, read-only boundary, local security. |
| Tier 2 — public/delayed | Delay, unstable access, publication lag, incomplete constituent/weight history. | Delay/publication labels, terms review, point-in-time joins, graceful independence from Bybit core. |
| Tier 3 — licensed real time | Cost/terms, throughput, underlier/venue differences, complex options semantics. | Explicit approval, separate phase, source contracts, load tests and underlier-specific analytics. |

## 4. Capability-dependent features

| Feature | Minimum evidence/source | Current treatment |
|---|---|---|
| Bybit bid/ask/spread | Tier 1 live tick verified in spike | Next phase |
| Bybit RV/trend/session levels | Tier 1 ticks/bars with calibrated semantics | Prototype/MVP |
| Broker quote pressure | Tier 1 tick updates with coverage | Clearly named proxy only |
| Informational position calculation | Complete tick/point/contract/lot/currency metadata | Fail closed until verified |
| NQ VWAP/CVD/OFI/depth | Tier 3 centralized trades/book | Unavailable; delayed price is insufficient |
| NDX/QQQ/options analytics | Correct underlier-specific Tier 3 chain/reference inputs | Future gated |
| Live breadth | Live constituents/weights/prices with valid session | Future gated |
| GEX/vanna/charm | Qualified surface, OI/position scenarios and Tier 3 inputs | Future research |

## 5. External dependencies

| Dependency | Role | Risk/control |
|---|---|---|
| Local Bybit MT5 terminal | Exact native feed and metadata | Must be running/authenticated; verify server/symbol each run; no trade calls. |
| Official MetaTrader 5 Python package | Terminal bridge | Windows/terminal coupling and API/build changes; pin/test version after spike. |
| Bybit TradFi account/feed | Tier 1 broker data | Broker-specific terms/availability/semantics; owner account only; local use. |
| Public/delayed NQ/NDX sources | Tier 2 mapping context | Delay and automation/retention terms; not part of spike. |
| Licensed CME/Nasdaq/options sources | Tier 3 | Not approved or integrated; separate budget/terms/engineering decision. |
| Python/SQLite/Parquet/DuckDB/React/ECharts | Local implementation stack | Lockfiles, transitive license review, SBOM and notices at first use. |

## 6. Spike stop conditions

Stop and report rather than work around when:

- server is not `Bybit-Live-6`;
- `NAS100` cannot be uniquely identified;
- connection would require an order/trade permission or terminal/account mutation;
- required metadata cannot be retrieved safely;
- fixture/report output would expose credentials or account identifiers;
- time/volume semantics cannot be determined—the result is `unknown`, not guessed.

## 7. Review cadence

Review at every phase gate, MT5/server/build/source change, mapping version, futures roll-policy change and data incident. Priority 15+ needs an owner and evidence-backed mitigation before the affected feature ships.
