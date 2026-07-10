# Product Requirements

Status: proposed baseline for human approval  
Source: `docs/product-research.md`  
Initial market: S&P 500 futures/index ecosystem, centered on ES  
Product boundary: decision support and research; no order routing or autonomous trading

## 1. Product statement

Build a professional quantitative market-state dashboard that explains the current regime, participation, volatility, liquidity, and risk for one market at a time. The product must show evidence and data quality separately from directional interpretation. It must not present estimated dealer inventory, inferred trade intent, or expected-move ranges as observed facts.

The smallest useful first product is an ES-focused, replayable dashboard. It consumes timestamped market data, computes a documented set of analytics, renders their state and freshness, and reproduces the same result in offline replay. The architecture may later add the rest of the S&P 500 complex and other asset classes through adapters, not through parallel first implementations.

## 2. Users and decisions

Primary users are a quantitative discretionary trader and a quant researcher. A production operations user is secondary.

The dashboard must answer, in order:

1. Is the market trending, ranging, or dislocated?
2. How unusual is realized volatility for this instrument, session, and time of day?
3. Where are accepted value and relevant session levels?
4. Do participation and accessible order flow confirm the move?
5. What data is stale, missing, inferred, or low-confidence?
6. What risk multiplier is justified by forecast volatility and liquidity?

It is not a trade recommendation engine. Any long/neutral/short presentation is an explainable summary of components, never a claim of expected profit.

## 3. Scope by release horizon

### Prototype

A local, offline ES vertical slice using licensed, user-supplied, or synthetic fixtures. It loads a bounded historical session, normalizes it, calculates price/trend/VWAP/volume-profile/realized-volatility analytics, and renders one replayable market-state screen with provenance and freshness.

### MVP

One market, ES futures:

- ES price bars, trades, and top-of-book when the approved feed provides them.
- Session and calendar correctness, including futures trading date and roll mapping.
- Multi-horizon trend, session/anchored VWAP, volume profile, realized volatility, intraday volatility curve, HAR-RV forecast, and an explainable risk multiplier.
- CVD, spread, and basic order-flow imbalance only when trade/quote fields pass quality gates.
- S&P 500 breadth and basic SPX options context are explicitly deferred to separately licensed production slices.
- Replay, data-quality status, analytic provenance, and walk-forward validation.
- Read-only dashboard; no brokerage credentials, orders, portfolios, or alerts sent to third parties.

### Production version

The MVP analytics with a supported live vendor adapter, operational monitoring, authentication, tested recovery, correction handling, entitlements, reproducible model releases, and measured service objectives. After core hardening, separately gated production slices may add S&P 500 breadth and basic SPX volatility/options context. Production remains a modular monolith until measured load requires another topology.

### Future research

Other asset classes; arbitrage-controlled volatility surfaces; scenario-based GEX; 0DTE segmentation; classified options flow; vanna/charm scenarios; COT and macro regimes; full-depth books; execution models; portfolio aggregation; and participant/inventory reconstruction. Each requires a separate evidence and data-licensing gate.

## 4. Product requirements

| ID | Requirement | Release |
|---|---|---|
| PR-01 | Deliver a complete, independently useful vertical slice for ES before adding a second market. | Prototype |
| PR-02 | Present regime, structure, volatility, participation, and risk in a fixed decision order. | MVP |
| PR-03 | Display source, event time, as-of time, calculation version, freshness, and confidence for every analytic family. | Prototype/MVP |
| PR-04 | Support deterministic historical replay using the same domain calculations as live mode. | Prototype |
| PR-05 | Keep observed values, derived values, inferred values, and scenario values visually and semantically distinct. | MVP |
| PR-06 | Permit a vendor to be replaced without changing domain analytics or UI contracts. | MVP |
| PR-07 | Provide evidence-backed validation and simple baselines before a signal can affect the risk or setup summary. | MVP |
| PR-08 | Degrade explicitly when inputs are stale or missing; never silently carry forward a market state. | MVP |
| PR-09 | Make every composite contribution inspectable and keep confidence separate from direction. | MVP |
| PR-10 | Add asset classes only through an approved market convention, data contract, test corpus, and validation report. | Production/future |

## 5. Functional requirements

### Data and replay

| ID | Requirement |
|---|---|
| FR-01 | Import bounded ES bar/trade/quote fixtures with declared schema, timezone, venue, units, and license provenance. |
| FR-02 | Normalize provider symbols to immutable internal instrument identifiers and dated futures contracts. |
| FR-03 | Assign each event both an exchange event time and a system observation/as-of time; preserve provider sequence and correction metadata when available. |
| FR-04 | Detect duplicate, out-of-order, missing, crossed, locked, impossible, and stale observations. |
| FR-05 | Replay a selected session at controllable speed and seek to a timestamp without using future records. |
| FR-06 | Persist raw immutable inputs separately from curated bars and derived analytics. |

### Analytics

| ID | Requirement |
|---|---|
| FR-10 | Calculate multi-horizon returns/trend using explicit bar close and session conventions. |
| FR-11 | Calculate session VWAP and named anchored VWAPs from eligible trade or bar volume. |
| FR-12 | Calculate a configurable, deterministic volume profile with value area and high/low-volume nodes. |
| FR-13 | Calculate realized variance/volatility over documented sampling intervals without mixing overnight and regular-session returns. |
| FR-14 | Compare intraday realized variance with a historical time-of-day baseline. |
| FR-15 | Train and evaluate a HAR-RV baseline with point-in-time inputs and walk-forward splits. |
| FR-16 | Calculate an explainable volatility-target risk multiplier with configured caps and quality overrides. |
| FR-17 | Calculate CVD/OFI/spread only from fields that support the stated method and label classification uncertainty. |
| FR-18 | When options data is approved, calculate forward-consistent IV, basic term/skew measures, expected move, and OI concentration with quote-quality filters. |
| FR-19 | Store analytic definition, parameters, input watermark, code/model version, and output quality status. |

### API and presentation

| ID | Requirement |
|---|---|
| FR-20 | Expose versioned read APIs for instruments, sessions, bars, analytic series, latest state, quality issues, and replay control. |
| FR-21 | Render price/structure, regime/volatility, participation/liquidity, risk, and quality/provenance panels on one desktop screen. |
| FR-22 | Synchronize cursor/time selection across panels and prevent panes from mixing incompatible as-of times without a warning. |
| FR-23 | Show units, session, horizon, update cadence, source, and observed/derived/inferred/scenario class in tooltips or detail views. |
| FR-24 | Allow a user to inspect why a state or risk multiplier changed. |
| FR-25 | Export a reproducible validation report and machine-readable analytic data for a bounded interval, subject to data entitlements. |

### Validation and operations

| ID | Requirement |
|---|---|
| FR-30 | Compare analytics against frozen golden fixtures and independent reference calculations. |
| FR-31 | Evaluate forecasts with walk-forward splits and regime-separated metrics; random time-series shuffling is prohibited. |
| FR-32 | Record ingestion and model runs, failures, row counts, watermarks, and quality summaries. |
| FR-33 | Surface data lag and last successful calculation in the UI and health endpoints. |
| FR-34 | Prevent a feed, analytic, or chart feature from shipping until its redistribution and display rights are documented. |

## 6. Non-functional requirements

Targets below are proposed; production service levels require approval after vendor selection and load measurement.

| ID | Requirement | Proposed target |
|---|---|---|
| NFR-01 Determinism | Same immutable inputs, configuration, and model version produce equivalent outputs. | Exact for discrete outputs; documented tolerance for floating point |
| NFR-02 Point-in-time correctness | No analytic may consume an event, publication, OI figure, constituent list, or model unavailable at its as-of time. | Zero known look-ahead violations |
| NFR-03 Freshness | The UI exposes freshness; stale status suppresses affected summaries. | Configured per dataset, not one global limit |
| NFR-04 Performance | Bounded API/UI performance at MVP scale. | p95 API under 300 ms for cached/latest state; initial dashboard under 2 s on target workstation |
| NFR-05 Replay | A normal ES session replays deterministically from local curated data. | At least 20x wall-clock without skipped analytic states on reference hardware |
| NFR-06 Availability | Production target after hardening. | 99.5% during configured monitored session, excluding approved vendor outages |
| NFR-07 Auditability | Every displayed value traces to source watermark and analytic version. | 100% of state payloads |
| NFR-08 Security | Secrets are not stored in source or browser bundles; least privilege and authenticated production access. | Secret scanning and access tests in CI |
| NFR-09 Observability | Structured logs, metrics, run IDs, lag, error counts, and quality counts. | Required before live pilot |
| NFR-10 Maintainability | Domain calculations do not import vendor or web frameworks. | Enforced by architecture tests |
| NFR-11 Accessibility | Keyboard navigation, non-color status cues, readable contrast, and reduced-motion support. | WCAG 2.2 AA for primary workflows |
| NFR-12 Portability | Local development and CI use documented commands and pinned lockfiles. | Fresh-clone bootstrap test |

## 7. Mathematical analytics requirements

The normative formulas, units, quality gates, and test invariants are in `docs/ANALYTICS_SPEC.md`. Required MVP families are:

- log returns and multi-horizon trend;
- VWAP and deterministic volume profile;
- realized variance/volatility and time-of-day normalization;
- HAR-RV forecast and forecast evaluation;
- volatility-target risk multiplier;
- CVD/basic OFI and liquidity, if qualifying tick/quote data exists;
- basic IV/skew/term/expected-move/OI context, if licensed options data exists.

GEX, zero gamma, vanna, charm, higher-order Greeks, trade-intent classification, and risk-neutral density are research features, not MVP requirements.

## 8. Data requirements

| Dataset | Minimum fields | Cadence | MVP status |
|---|---|---|---|
| ES reference data | venue, product, contract, multiplier, tick size/value, currency, expiry, trading hours, timezone | on change | Required |
| ES bars | event interval, OHLC, volume, trade count if available, contract | 1 minute plus daily | Required |
| ES trades | event time, price, size, sequence, conditions/aggressor if supplied | event | Required for trade-based execution analytics; otherwise excluded |
| ES top of book | event time, bid/ask price and size, sequence, conditions | event or snapshot | Conditional MVP |
| Trading calendar | session open/close/breaks, holidays, early closes, trading date | maintained | Required |
| Historical RV training | point-in-time intraday bars over an approved history | daily append | Required for HAR/intraday baselines |
| S&P constituents | effective dates, symbol mapping, corporate actions, prices/volume | intraday/daily | Production Phase 6 |
| SPX option quotes | event time, bid/ask, strike, expiry, call/put, style, settlement, multiplier | snapshot/intraday | Production Phase 7 |
| Option OI | contract, effective/publication dates, OI, source | daily | Production Phase 7 |
| Rates/dividends/forwards | curve as-of time and applicable carry inputs | daily/intraday | Required only with options slice |
| Macro events | event time, timezone, expected/actual/revision, source | scheduled/as released | Future unless a licensed source is approved |

No provider-derived Greek is ground truth. If stored, it must retain provider methodology/version and remain distinguishable from internal calculations.

## 9. Infrastructure requirements

- A versioned monorepo with backend, frontend, domain, adapter, migration, and test boundaries.
- A modular monolith: separate runtime processes are allowed, but one deployable codebase and database are the default.
- PostgreSQL for application metadata and curated query data; Parquet for immutable/replayable analytical files; DuckDB for local research over Parquet.
- No Kafka, ClickHouse, Kubernetes, microservices, or direct-feed handler in prototype/MVP.
- Idempotent ingestion, schema migrations, provider watermarks, correction policy, backups, and restore tests before production.
- Provider adapters behind ports; synthetic and frozen fixtures are first-class adapters.
- Containerized local dependencies may use Docker Compose, but core tests must run without a cluster.
- CI gates for lint, types, unit/property/contract/integration tests, frontend tests, secret scanning, dependency audit, and docs links.

## 10. UI requirements

The MVP is one responsive desktop workspace, not four disconnected screens:

- Top state strip: instrument/contract, session, event countdown if available, regime, forecast volatility, risk multiplier, and data health.
- Price and structure: candles, session/anchored VWAP, profile levels, prior-session/overnight levels.
- Regime and volatility: horizon trend, RV percentile, intraday RV versus baseline, HAR forecast.
- Participation and liquidity: volume state and CVD/OFI/spread when supported. A separately licensed production extension may add breadth.
- Options context: absent from the MVP and added only in its gated production slice.
- Validation and provenance drawer: freshness, quality issues, analytic definition/version, recent calibration, and excluded components.

State changes take visual priority over raw values. Direction, confidence, and data quality use separate encodings. Red/green cannot be the only distinction. All timestamps show timezone and trading date.

## 11. Explicit exclusions

Prototype and MVP exclude:

- order entry, broker connectivity, auto-trading, portfolio accounting, and individualized advice;
- multi-asset navigation or partial implementations for NQ, FX, metals, or silver;
- S&P breadth and SPX/options data or analytics;
- direct OPRA/CME binary feed handling and full-depth reconstruction;
- Kafka, ClickHouse, Redis as a required dependency, Kubernetes, and microservices;
- public claims of actual dealer position, exact gamma flip, or option trade intent;
- scenario GEX, vanna/charm, higher-order Greek dashboards, unusual-options scanners, max pain, social sentiment, and opaque composite scores;
- neural volatility surfaces and online/reinforcement learning;
- mobile-first layouts and third-party notification integrations.

## 12. Ambiguities and inconsistencies in the source research

| Finding | Resolution in this specification |
|---|---|
| “Dashboard” alternates between discretionary display, systematic signal store, and execution workflow. | MVP is read-only discretionary/research decision support; execution is out of scope. |
| Stage 1 lists ten large components across price, breadth, microstructure, options, and risk but gives no market or data entitlement gate. | Split into independently releasable ES/S&P slices with explicit data gates. |
| The document recommends Kafka/ClickHouse for a “serious” build while also describing a retail prototype. | Modular monolith, PostgreSQL, and Parquet until measured triggers justify change. |
| It calls dealer gamma “highest” operational priority but only Tier 3 by evidence/build priority. | Evidence/build priority governs MVP; GEX is future research. |
| “Real time” ranges from 100 ms to five minutes and includes daily/weekly publications. | Freshness is dataset-specific and every value carries as-of/publication metadata. |
| RV notation alternates between summed realized variance and annualized mean squared returns without fixing sampling/session constants. | The analytics spec defines separate variance and annualized-volatility outputs with units. |
| CVD/OFI is proposed without committing to trade direction or book fields. | Compute only when the approved data supports a named method; otherwise omit. |
| Breadth is called core but is not meaningful for non-index assets. | It belongs to the later S&P context slice, not the generic core. |
| The MVP is described as both four screens and a single-monitor layout. | One workspace with synchronized panels and a provenance drawer. |
| Setup-score weights, labels, risk caps, anchors, profile bins, trend horizons, and regime thresholds are unspecified. | Treat as versioned configuration requiring validation and human approval. |
| The report mixes SPX, SPY, ES and a continuous futures series without a canonical mapping/roll policy. | ES is the primary instrument; mappings and roll adjustments are explicit data-model entities. |
| Several citations appear as unresolved internal citation tokens, and visible text may have encoding artifacts in some readers. | Do not treat unsupported statements or prices as procurement facts; verify primary sources before implementation. |

## 13. Requirements unsuitable for an MVP or dependent on commercial data

The following are intentionally deferred because they are too broad, costly, or weakly identifiable:

- full OPRA processing, full-depth CME MDP, TotalView/NOII, and direct exchange feeds;
- reliable historical NBBO, complex-order flags, open/close/participant classification, and inventory reconstruction;
- fitted no-arbitrage multi-expiry surfaces and intraday higher-order Greeks;
- options flow inference and any “dealer” label based only on public OI;
- all-market coverage for NDX/NQ, OTC FX proxies, gold, and silver;
- execution-cost/fill models, portfolio VaR/ES, automated strategy signals, and external alerts.

These capabilities require commercial feeds or agreements from CME, OPRA, Cboe/OCC, an index provider, or normalized vendors. Procurement must confirm historical rights, display rights, derived-data rights, professional/non-professional status, user/device fees, storage, cloud use, and redistribution before implementation.

## 14. Acceptance of this baseline

This document becomes the product baseline when the approvals listed in `docs/DECISIONS.md` are recorded. Changes to scope, market, execution boundary, or data rights require a decision record and corresponding roadmap/test updates.
