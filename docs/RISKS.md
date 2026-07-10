# Risks, Assumptions, and External Dependencies

Status: initial risk register  
Scoring: likelihood (L) and impact (I) from 1 low to 5 high; priority is `L x I`. Scores are planning aids, not probabilities.

## 1. Highest-priority risks

| ID | Risk | L | I | Priority | Mitigation / release gate | Owner |
|---|---|---:|---:|---:|---|---|
| R-01 | Look-ahead from future bars, OI publication, revised records, constituent membership, roll selection, or model training contaminates replay/validation. | 4 | 5 | 20 | Bitemporal fields, immutable manifests, as-of queries, replay cutoff tests, point-in-time validation review. | Quant/data |
| R-02 | Market-data contract does not permit intended storage, derived display, screenshots, exports, cloud processing, or number/type of users. | 4 | 5 | 20 | Written entitlement matrix and legal/procurement sign-off before adapter work or pilot. | Product/legal |
| R-03 | ES session, calendar, multiplier, roll, or continuous-adjustment mistakes create plausible but wrong analytics. | 4 | 5 | 20 | Versioned reference config, exchange-source review, boundary/roll golden fixtures, dated-contract canonical identity. | Data/quant |
| R-04 | Dashboard users interpret inferred flow, expected move, or future GEX as observed fact/prediction. | 4 | 5 | 20 | Semantic classifications, separate confidence/quality, labels/tooltips, no GEX in MVP, user acceptance tests. | Product/UX |
| R-05 | Historical/live vendor timestamps, corrections, conditions, or granularity do not support claimed CVD/OFI/freshness. | 4 | 4 | 16 | Representative schema/recording evaluation; conditional feature gate; unknown coverage; provider contract tests. | Data |
| R-06 | Research scope expands to all assets/options/microservices before one useful slice ships. | 4 | 4 | 16 | Phase gates, ES-only MVP, tasks mapped to requirements, ADR for scope changes. | Product/architect |
| R-07 | HAR or threshold tuning overfits history and is presented as actionable edge. | 3 | 5 | 15 | Naive baselines, walk-forward/untouched test, research ledger, parameter stability, descriptive labeling. | Quant |
| R-08 | Vendor outage or stale feed leaves convincing stale state on screen. | 3 | 5 | 15 | Dataset-specific watermarks, hard stale states, component suppression, outage simulation and runbook. | Data/ops |
| R-09 | Licensed data leaks into Git, CI artifacts, exports, browser payloads, or logs. | 3 | 5 | 15 | Synthetic public fixtures, private recording store, entitlement-aware export, secret/data scanning, access logs. | Security/data |
| R-10 | Source research is treated as verified procurement/technical truth despite broken citation tokens, time-sensitive pricing, and mixed evidence levels. | 4 | 3 | 12 | Primary-source verification per dependency; evidence ledger; do not copy prices into budgets. | Architect/product |

## 2. Full risk register

| ID | Risk / edge case | L | I | Mitigation and validation |
|---|---|---:|---:|---|
| R-11 | Bar-only VWAP/profile is mistaken for tick-accurate structure. | 3 | 3 | Name proxy explicitly; replace/reconcile in trade-data slice. |
| R-12 | Microstructure noise makes 1-minute RV unstable; missing bars bias 5-minute sampling. | 3 | 4 | Start with documented 5-minute estimator; completeness thresholds; compare sampling grids. |
| R-13 | RTH/ETH and overnight variance are accidentally mixed. | 3 | 4 | Separate analytic IDs and calendar tests; never infer session from UTC date. |
| R-14 | Contract rolls create false returns and HAR regime changes. | 4 | 4 | Dated contracts canonical; named roll/adjustment policies; exclude/flag roll returns; sensitivity report. |
| R-15 | Trade signing misclassifies executions around stale/crossed quotes. | 4 | 3 | Prefer provider side; version classifier; unknown volume; recorded sequence review; no universal direction claim. |
| R-16 | Top-of-book imbalance is labeled OFI or representative of the full book. | 3 | 3 | Distinct analytic names/definitions and venue/sampling labels. |
| R-17 | Browser point volume or synchronized charts miss UI latency targets. | 3 | 3 | Server aggregation, viewport/window limits, ECharts canvas benchmark, performance budgets. |
| R-18 | PostgreSQL becomes inefficient for unbounded raw ticks. | 2 | 4 | Raw history in Parquet; bounded recent SQL; partition/index/load test; specialized store only on trigger. |
| R-19 | Parquet small-file growth degrades replay/research. | 3 | 3 | Atomic batch manifest, target file-size policy, compaction job after measurement. |
| R-20 | API schema changes silently break the web client or replay artifacts. | 3 | 4 | Generated versioned schemas, contract tests, compatibility policy. |
| R-21 | Floating-point/platform differences break exact hash claims. | 2 | 3 | Canonical serialization/rounding for hashes; numeric tolerances; lock runtimes; distinguish bitwise vs tolerance determinism. |
| R-22 | Time-zone database/calendar changes alter historical results. | 2 | 4 | Version/pin calendar releases; store UTC boundaries used; golden DST/holiday tests. |
| R-23 | Data backfill overwrites the historical “known at time” view. | 3 | 5 | Immutable raw revisions, observation/publication time, bitemporal queries, backfill manifest. |
| R-24 | Broad dependencies create supply-chain/license/security burden. | 3 | 3 | Add dependencies on first tested use, lock/audit/SBOM, prefer standard library/domain isolation. |
| R-25 | Production cost is underestimated despite small architecture. | 3 | 4 | Vendor/license/storage/egress/user fee budget before Phase 2 and again before production. |
| R-26 | Accessibility and color-only states are deferred in a dense trading UI. | 3 | 3 | Component accessibility tests, contrast/non-color tokens, keyboard workflow in Phase 1. |
| R-27 | Formula/config changes invalidate historical comparisons without visible version change. | 3 | 5 | Immutable analytic/parameter/config versions and release registry. |
| R-28 | Risk multiplier is interpreted as account-level sizing advice. | 3 | 5 | Label as dimensionless volatility scaling; no contract conversion/account data; show factors/caps. |
| R-29 | User-selected anchors or event annotations introduce hindsight in research. | 3 | 4 | Record creation/knowledge time; separate exploratory anchors from predeclared signals. |
| R-30 | SPX options quote sparsity, carry, settlement, and OI age produce false precision. | 4 | 5 | Phase 7 gates, IV intervals, quote filters, model/calendar reference tests, explicit OI publication time. |
| R-31 | Public OI-based GEX is marketed as dealer inventory. | 4 | 5 | Research-only scenarios, unsigned map, multiple sign cases, uncertainty labels, human review. |
| R-32 | Options trade intent cannot be inferred reliably from consolidated prints. | 4 | 4 | Defer; require quote synchronization/complex-order/open-close data; coverage/confidence; no standalone signal. |
| R-33 | Breadth has survivorship/corporate-action and missing-constituent bias. | 4 | 4 | Point-in-time membership, effective/publication time, corporate actions, coverage threshold. |
| R-34 | Direct exchange or full-depth scope requires specialist operations and throughput not budgeted. | 3 | 5 | Explicit future phase and load/fidelity ADR trigger; normalized feed baseline. |
| R-35 | Financial/regulatory characterization changes if alerts, personalization, brokerage, or order execution are added. | 2 | 5 | Read-only boundary; legal/security review and new requirements before scope change. |

## 3. Ambiguity and scope risks from the research document

| Research issue | Why risky | Treatment |
|---|---|---|
| Multi-asset universe is described before a canonical market/convention exists. | Encourages shallow adapters and incomparable thresholds. | ES-only vertical through MVP; one phase per later market. |
| “Real time” is used for tick, 100 ms, 1 s, 30 s, 5 min, daily, and weekly data. | Creates impossible freshness expectations and misleading joins. | Dataset-specific cadence, watermark, as-of and stale policy. |
| Operational ranking puts gamma high while evidence ranking puts OI-based GEX low. | Feature priority can be chosen to fit preference. | Evidence/build hierarchy controls roadmap; gamma is research-only. |
| Options, breadth, full-depth flow, macro events, and validation are all called MVP. | Implies several independent commercial feeds and a 14-20 week institutional build. | MVP narrowed to ES regime/risk/execution context. |
| Stack recommendation assumes Kafka/ClickHouse without quantified load. | Premature distributed-system cost. | PostgreSQL/Parquet; documented extraction triggers. |
| Four-screen MVP conflicts with a single-monitor operating layout. | UI work may optimize navigation rather than decision sequence. | One synchronized workspace with drawers/details. |
| Exact strategy/setup weights and universal thresholds are missing. | Teams may choose arbitrary values and overfit. | No opaque score; versioned point-in-time normalization and approvals. |
| Continuous ES, ES execution, SPX options, SPY options, and index breadth are discussed as one market without identity rules. | Unit, settlement, roll, and time mismatches. | Explicit product/instrument/series mappings and separate production slices. |

## 4. External data dependencies and licensing risks

This is an engineering risk summary, not legal advice. Terms, fee schedules, and product names change; procurement must verify the agreement in force on the approval date.

| Dependency | Potential use | Availability/licensing risk | Required action |
|---|---|---|---|
| CME market data or normalized CME vendor | ES bars, trades, top-of-book; later full depth/options | Subscriber professional status, per-user/device fees, historical use, display, cloud/non-display and derived-data rights can differ. CME states market information is proprietary and separately licenses some derived/distributed uses. | Obtain written entitlement matrix and cost quote for prototype, pilot, and production; review [CME Information License guidance](https://www.cmegroup.com/content/dam/cmegroup/market-data/files/information-license-agreement-ila-guide.pdf) and current agreements. |
| OPRA | Consolidated U.S. option quotes/trades for SPX/SPY/QQQ | Very high data volume; professional/device fees; redistribution/display limitations; aggressor and complete intent are not supplied. | Not needed for MVP. For Phase 7, verify vendor pass-through terms, historical NBBO, conditions/corrections, storage, display, derived analytics, and export. Review [OPRA](https://www.opraplan.com/). |
| Cboe DataShop/LiveVol/Hanweck/Open-Close | Options history/analytics/participant and open-close summaries | Commercial procurement, venue coverage limits, product-specific storage/display/derived terms; not whole-market inventory. | Separate business case and sample validation before options-flow or benchmark claims. |
| OCC/reference data | Official option OI and contract information | OI is lagged; data redistribution and automated historical access may be constrained. | Record position date and publication time; verify usage/display/archive rights. |
| S&P Dow Jones Indices / S&P 500 membership | Historical breadth membership and index data | Index names, levels, constituents, and historical membership can carry separate licensing; CME guidance notes some SPDJI information needs separate agreements. | Legal/procurement approval before Phase 6; do not assume an equity quote feed grants index constituent rights. |
| Constituent equity feed (e.g. SIP/Nasdaq/vendor) | Breadth prices/volume | Professional fees, delayed/live distinction, display/non-display, user/device counts, corporate-action rights. | Evaluate coverage and historical point-in-time membership/corporate actions; implement coverage gate. |
| Rates, dividends, corporate actions | Options forward/carry and historical adjustments | “Free” website display rarely implies programmatic redistribution rights; methodologies/revisions vary. | Select an approved machine-readable source with publication timestamps and archive rights. |
| Economic calendar/news | Event countdown and event studies | Many calendars prohibit scraping/redistribution and revisions must be point-in-time. | Keep out of MVP; procure/API-license before use. |
| Broker feed | Low-cost ES access or trading integration | Terms may restrict caching, non-display analytics, multiple users, and use outside broker UI; streaming granularity may be insufficient. | Read API/data agreement, test timestamps/corrections/rate limits, never infer order-routing authorization. |
| Databento/ThetaData/dxFeed/Intrinio/other vendor | Normalized market data | Coverage and plans change; base subscription may exclude exchange/professional fees or redistribution. Vendor Greeks/conditions are methodologies, not truth. | Run an RFP-style schema/license/cost evaluation; avoid hard-coding a vendor into domain/API. |

The pricing examples dated July 2026 in `docs/product-research.md` are discovery leads only. They must not be used as a budget or evidence that the desired rights are included.

## 5. Software and visualization licensing

| Dependency/category | Baseline position | Risk/control |
|---|---|---|
| Python/FastAPI/Pydantic/NumPy/Polars/SciPy/statsmodels/PyArrow | Candidate open-source dependencies; exact versions/licenses recorded by lockfile/SBOM. | Verify transitive licenses and notices when selected; do not list unused libraries. |
| PostgreSQL/DuckDB | Candidate open-source storage/query components. | Verify distribution/container images and extensions separately; avoid assuming an extension shares PostgreSQL's license. |
| React/Vite/Apache ECharts | Candidate frontend stack; ECharts is chosen to avoid commercial chart procurement. | Retain notices and review all plugins/themes independently. |
| TradingView Advanced Charts | Excluded from baseline. Official docs state it is access-controlled and non-redistributable in public repositories; availability also depends on implementation context. | Would require separate approval, access, repository handling, and product-use review. Do not vendor it into this repository. |
| Lightweight Charts | Optional only. Official docs require TradingView creator attribution/notice and link. | If adopted, implement attribution and notice review; do not hide attribution without legal review. |
| Highcharts | Excluded from baseline because commercial/internal business use may require a paid license. | Procurement/legal gate before any adoption. |
| Example code, notebooks, AI-generated snippets | Unknown provenance can contaminate production. | Implement from specifications, track source/license, run code/license review; do not copy vendor examples wholesale. |

## 6. Commercial-data-dependent features

| Feature | Why commercial/unavailable data is likely | Roadmap treatment |
|---|---|---|
| Live ES trades/top-of-book and reliable history | Exchange entitlement or broker/vendor agreement | MVP Phases 2-3 after procurement |
| Point-in-time S&P breadth | Historical membership, corporate actions, and broad equity prices | Production Phase 6 |
| Historical intraday SPX IV/skew/term/OI | OPRA/options history plus reference/carry/OI | Production Phase 7 |
| Reliable options flow | Historical NBBO, trades/conditions, complex-order/open-close/participant information | Future only |
| Dealer inventory/GEX ground truth | Public OI lacks position side; participant/inventory data is proprietary/incomplete | Scenario research only unless richer data is procured |
| Full-depth ES OFI and execution models | CME MDP depth/MBO, reconstruction, storage and specialist engineering | Future after measured need |
| OTC FX global options/order flow | No single consolidated public book; exchange/broker sources are partial proxies | Never label global; separate future proxy study |

## 7. Risk review cadence

- Review at each phase entry and exit, vendor/contract change, model release, and production incident.
- A risk with priority 15+ requires an owner and evidence-backed mitigation before the affected release.
- Accepted risks record approver, expiry/review date, and user-facing disclosure where relevant.
- A mitigated risk remains in the register with links to tests, runbooks, contracts, or validation evidence.
