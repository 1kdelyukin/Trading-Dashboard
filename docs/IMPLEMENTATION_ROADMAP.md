# Implementation Roadmap

Status: proposed; sequencing and approvals are normative, dates are not  
Strategy: independently testable vertical slices for the ES market before breadth, options, or another asset class

## 1. Release map

| Horizon | Phases | Outcome |
|---|---|---|
| Prototype | 0-1 | Fresh-clone toolchain plus a complete offline ES replay/dashboard slice |
| MVP | 2-4 | Approved ES feed, core regime/risk and execution context, validation and pilot release |
| Production | 5-7 | Operational hardening, then separately gated S&P breadth and SPX options context |
| Future research | 8+ | Scenario positioning, deep microstructure, new asset classes, systematic/execution research |

The MVP deliberately does not include options. Its value proposition is a trustworthy, live/replayable ES state and risk dashboard. This removes an otherwise mandatory OPRA/Cboe/options-history procurement and surface-pricing project from the critical path. SPX options are the first production product expansion, not a partially working MVP panel.

## 2. Phase 0 - Prototype foundation and executable contracts

| Required item | Specification |
|---|---|
| Exact deliverables | Approve conventions and ADRs; establish Python/TypeScript workspaces and lockfiles; root task commands; configuration schema; synthetic ES fixture license/provenance; CI for formatting, lint, types, unit tests, frontend tests, secret/dependency scans; minimal README. No market feature yet. |
| Likely files/modules | `pyproject.toml`, Python lockfile, `apps/web/package.json`, JS lockfile, `README.md`, `.env.example`, `config/instruments/es.yaml`, `config/calendars/cme.yaml`, `schemas/`, `packages/domain/`, `tests/fixtures/`, `.github/workflows/ci.yml`, `docs/adr/`. |
| Dependencies | Human approval of stack/package managers, ES session/roll conventions, fixture provenance, and supported developer OS; Python/Node runtimes; GitHub Actions. |
| Acceptance criteria | A fresh clone runs documented bootstrap, lint, typecheck, test, and web-build commands; configuration validation rejects an invalid multiplier/calendar; CI exercises the same commands; no secrets or licensed market records are committed. |
| Automated tests | Config schema unit/property tests; architecture import-boundary test; one backend smoke test; one frontend render/accessibility smoke test; fixture schema contract test; clean migration/build checks if PostgreSQL is introduced here. |
| Validation method | Run in a clean workspace on Windows and CI; compare instrument values against approved CME contract documentation; review dependency licenses and generated SBOM. |
| Expected inputs/outputs | Inputs: approved tool choices, hand-authored ES metadata/calendar, synthetic fixture. Outputs: reproducible toolchain, validated config objects, passing CI, documented commands. |
| Intentionally excluded | Database optimization, provider SDKs, live data, financial analytics beyond hand examples, dashboard design, Docker orchestration beyond what tests need. |

Exit gate: all “Approve before Phase 0/1” decisions in `docs/DECISIONS.md` are resolved.

## 3. Phase 1 - Prototype: complete offline ES replay slice

This is the first functional milestone. It traverses data import, normalization, domain analytics, API/state assembly, and UI for one market rather than building generic fragments for every asset.

| Required item | Specification |
|---|---|
| Exact deliverables | Import one bounded synthetic/redistributable ES session of 1-minute bars and optional trades; normalize instrument/session/time; quality report; deterministic replay clock with seek/speed; compute horizon returns/trend components, session VWAP (or clearly labeled bar proxy), tick-aligned volume profile/POC/value area, realized variance and data freshness; one desktop workspace with synchronized price, structure, volatility, and provenance panels; export a replay result manifest. |
| Likely files/modules | `packages/domain/.../instruments.py`, `calendars.py`, `market_data.py`, `quality.py`; `packages/analytics/.../returns.py`, `vwap.py`, `volume_profile.py`, `realized_vol.py`; `packages/application/.../import_session.py`, `replay.py`, `market_state.py`; `packages/data_adapters/.../file_adapter.py`; `apps/api/.../routes/`; `apps/web/src/features/market-state/`; `tests/{unit,property,contract,replay}/`. |
| Dependencies | Phase 0; approved fixture; ECharts; no commercial feed. PostgreSQL is optional—Parquet/in-memory bounded repositories are sufficient if interfaces are preserved. |
| Acceptance criteria | A user selects the fixture session, replays it, sees all named panels update on one virtual clock, and inspects units/as-of/quality/version for every value. Two full replays with identical inputs/config produce the same ordered state hashes. No analytic reads past replay time. VWAP/profile/RV match golden calculations. |
| Automated tests | Formula unit/property/golden tests; malformed/duplicate/out-of-order bar contract tests; calendar boundary tests; replay determinism and look-ahead tests; API schema tests; component/accessibility tests; Playwright workflow from session selection through replay and provenance inspection. |
| Validation method | Hand-work a small fixture; compare a larger fixture with an independent notebook/reference implementation; capture output hashes; conduct a UX walkthrough against the six product questions. |
| Expected inputs/outputs | Inputs: ES instrument/calendar config and one bounded bar/trade fixture. Outputs: canonical records, quality issues, time-indexed analytic observations, market-state API payloads, rendered workspace, replay manifest. |
| Intentionally excluded | Live data, continuous futures, HAR forecasting, risk multiplier, CVD/OFI unless the fixture supplies explicit side, breadth, options, authentication, alerting, order entry. |

Exit gate: the slice is independently useful for historical session review and all acceptance criteria are automated or recorded.

## 4. Phase 2 - MVP slice A: durable ES regime and risk

| Required item | Specification |
|---|---|
| Exact deliverables | One approved normalized vendor/broker adapter for historical and delayed/live ES bars; PostgreSQL metadata/recent-series schema and immutable Parquet batches; ingestion runs, idempotency, revisions, watermarks and quality issues; dated-contract and approved continuous-series roll policy; daily/intraday RV histories; point-in-time intraday variance curve; walk-forward HAR-RV baseline; explainable volatility-target risk multiplier; live/latest mode using the same analytics as replay. |
| Likely files/modules | `packages/data_adapters/.../<provider>/`, `packages/application/.../ingestion.py`; `packages/analytics/.../intraday_curve.py`, `har_rv.py`, `risk.py`; `migrations/`; `apps/worker/`; `apps/api/.../health.py`; `apps/web/src/features/regime/`, `risk/`, `data-health/`; `docs/validation/har-rv-baseline.md`. |
| Dependencies | Phase 1; signed-off provider license/entitlements and test recording policy; PostgreSQL/Parquet; approved roll, RTH/ETH, annualization, HAR window, and risk cap configuration; sufficient history. |
| Acceptance criteria | Re-ingestion is idempotent; source corrections are traceable; state becomes stale/degraded according to dataset policy; replay and live paths return equivalent results for the same captured stream; HAR training uses no future rows and beats or transparently fails to beat named naive baselines on validation (shipping as informational is allowed if clearly labeled); final risk multiplier reconciles to displayed factors and caps. |
| Automated tests | Provider contract tests; idempotency/revision/as-of database tests; partition/manifest tests; roll/session tests; RV/intraday-curve point-in-time tests; HAR synthetic/cutoff/serialization tests; risk monotonicity/bounds tests; API/latest-state integration and stale-feed UI tests. |
| Validation method | Reconcile a captured provider session to provider totals; compare dated/continuous series around rolls; walk-forward QLIKE and log-MSE with confidence intervals and regime splits; shadow latest mode without trading decisions for an approved observation period. |
| Expected inputs/outputs | Inputs: ES bars and reference metadata, calendar, dated-contract history, approved roll config, analytic parameters. Outputs: raw manifests, curated bars, watermarks/issues, RV history/percentiles, HAR model run/forecast, risk components, latest market state. |
| Intentionally excluded | Tick microstructure, options/breadth, portfolio sizing, automated regime-trained strategies, cloud HA, direct CME feed. |

Exit gate: core state remains correct during normal data gaps, restarts, and contract rolls in a controlled pilot.

## 5. Phase 3 - MVP slice B: ES execution context

| Required item | Specification |
|---|---|
| Exact deliverables | Extend the same provider adapter for eligible ES trades and top-of-book quotes; canonical trade/quote storage and quality gates; exact trade VWAP; trade-price volume profile; provider-side or versioned inferred aggressor classification; CVD with coverage; spread, top-of-book imbalance and microprice; prior-session/overnight levels; UI execution panel and replay support; latency/freshness measurements at the provider's actual granularity. |
| Likely files/modules | `packages/domain/.../quotes.py`, `trades.py`; `packages/analytics/.../trade_signing.py`, `cvd.py`, `liquidity.py`, `session_levels.py`; provider trade/quote schemas; `apps/web/src/features/execution/`; `tests/fixtures/provider/` kept private if licensed. |
| Dependencies | Phase 2; feed fields and rights for trades/top-of-book/history; approved trade condition eligibility and side-classification method; representative captured sessions. |
| Acceptance criteria | Trade volume reconciles within documented provider/exchange differences; classification coverage and unknown volume are visible; CVD reset/session behavior is correct; OBI/microprice stay within mathematical bounds on valid quotes; crossed/stale quotes degrade outputs; panels replay deterministically and do not claim full-depth/global order flow. |
| Automated tests | Recorded sequence contract tests; trade correction/bust tests; classifier golden cases; aggregation/VWAP/profile reconciliation; CVD reset/property tests; quote bounds/staleness tests; stream-to-API integration; synchronized cursor and degraded-state browser tests. |
| Validation method | Compare eligible-volume and VWAP totals with an independent aggregation; manually review classified samples around quote changes; measure unknown/misclassification proxies; replay high-volume/gap/stale scenarios; confirm rendering remains within the approved point budget. |
| Expected inputs/outputs | Inputs: ES trades, top-of-book, reference conditions, session config. Outputs: canonical events, classification diagnostics, exact VWAP/profile, CVD, spread/imbalance/microprice series, quality-aware execution state. |
| Intentionally excluded | Full depth/MBO, queue position, market impact/fill model, auction feeds, inferred long-horizon direction, options flow, order entry. |

Exit gate: the execution context is trustworthy at the named venue/feed and its uncertainty is visible.

## 6. Phase 4 - MVP slice C: validation, governance, and release

| Required item | Specification |
|---|---|
| Exact deliverables | Frozen MVP schemas/config/model versions; validation runner and reports; recent analytic calibration/coverage page; model/data release registry; full data-quality and freshness panel; authenticated read-only pilot; export respecting entitlements; operator runbooks for startup, vendor outage, replay, correction, backup/restore; MVP release checklist and user guide. |
| Likely files/modules | `packages/application/.../validation.py`, `model_registry.py`; `apps/web/src/features/validation/`; `docs/validation/mvp-report.md`, `docs/runbooks/`; `schemas/v1/`; auth middleware/config; CI release workflow. |
| Dependencies | Phases 2-3; pilot users; approved validation periods and success criteria; security/data export decisions; backup target. |
| Acceptance criteria | Every displayed component traces to data/analytic versions; validation uses train/validation/untouched test or documented walk-forward folds; no random shuffling; outages visibly suppress stale summaries; a restore drill succeeds; unauthorized users cannot access pilot data; a clean deployment and rollback/recovery exercise is documented. |
| Automated tests | Look-ahead/placebo checks; schema compatibility; model/config release transitions; authentication/authorization; export entitlement; backup/restore smoke test; end-to-end latest/replay/quality/provenance flows; dependency/secret/license checks; representative performance tests. |
| Validation method | Independent review of validation manifests and time splits; tabletop and live vendor-outage exercise; restore drill; pilot usability sessions; compare measured p95 API/dashboard/replay results with NFR targets. |
| Expected inputs/outputs | Inputs: frozen datasets/manifests, analytic/model releases, pilot identities/entitlements. Outputs: validation reports, calibration/coverage UI, released MVP artifact, audit/runbook evidence. |
| Intentionally excluded | Predictive-profit claims, auto alerts to third parties, orders, options, breadth, multi-user administration beyond pilot needs, production HA target. |

MVP release gate: all mandatory MVP requirements pass, high risks have owners/mitigations, and humans approve the release based on evidence—not feature count.

## 7. Phase 5 - Production core: reliability and operations

| Required item | Specification |
|---|---|
| Exact deliverables | Supported deployment platform; TLS/SSO or approved authentication; least-privilege secrets/roles; managed PostgreSQL/object storage; backups and scheduled restore tests; structured logs/metrics/traces, SLO dashboards and alerts; worker/API scaling benchmarks; correction/backfill controls; retention/deletion jobs; incident, vendor outage and model rollback runbooks; SBOM and vulnerability process. |
| Likely files/modules | deployment manifests/IaC under `deploy/`; observability middleware/dashboards; `docs/runbooks/`; retention/backfill commands; security policies and CI workflows. |
| Dependencies | MVP; production platform and security approvals; vendor production agreement; SLO/retention/RTO/RPO decisions; operating owner. |
| Acceptance criteria | Approved availability/freshness objectives are measured; restore meets RPO/RTO; secret rotation and dependency response are demonstrated; backfill cannot overwrite raw lineage; capacity test handles an agreed multiple of observed load; on-call alerts are actionable. |
| Automated tests | Deployment smoke/health; migration compatibility; authorization; retention; chaos-like worker restart/vendor disconnect; load/soak; backup verification; security and supply-chain scans. |
| Validation method | Staging soak using captured/synthetic representative traffic; failure injection; restore and rollback drills; operations/security review; cost report. |
| Expected inputs/outputs | Inputs: approved deployment/config/secrets, live feed, production identities, observed load. Outputs: monitored service, SLO evidence, backups, runbooks, security and capacity reports. |
| Intentionally excluded | New analytics or markets, Kafka/ClickHouse/Kubernetes unless a documented trigger is met, direct feeds. |

## 8. Phase 6 - Production product slice: S&P 500 breadth

| Required item | Specification |
|---|---|
| Exact deliverables | Point-in-time S&P constituent membership/corporate-action adapter; constituent bar ingestion and coverage monitoring; equal-weight above-VWAP/MA breadth, advance/decline and up-volume with precise definitions; breadth panel integrated into ES state; incremental validation beyond ES price/trend. |
| Likely files/modules | constituent/reference adapter; `packages/analytics/.../breadth.py`; membership migrations; `apps/web/src/features/breadth/`; `docs/validation/breadth.md`. |
| Dependencies | Phase 5; index membership and constituent price licenses including historical/display/derived rights; corporate action source; approved coverage threshold. |
| Acceptance criteria | Historical membership is point-in-time; splits/halts/missing members are handled; coverage is visible and suppresses invalid results; breadth adds documented descriptive or incremental validated value; ES remains usable if the breadth source is unavailable. |
| Automated tests | Effective/publication-time membership tests; corporate-action fixtures; weighting/coverage properties; survivorship-leak test; adapter and UI degraded-state tests; walk-forward incremental comparison. |
| Validation method | Reconcile selected dates with official/approved reference reports; audit historical membership samples; evaluate conditional ES outcomes against price-only baseline without data-mined thresholds. |
| Expected inputs/outputs | Inputs: memberships, constituent prices/volume, corporate actions. Outputs: quality/coverage, breadth series/state, incremental validation report. |
| Intentionally excluded | NDX/QQQ breadth, fundamentals, sectors unless licensed and separately approved, constituent order books. |

## 9. Phase 7 - Production product slice: basic SPX volatility/options context

| Required item | Specification |
|---|---|
| Exact deliverables | SPX contract/reference, quote snapshot/history, rate/forward and prior-day OI adapters; quote-quality pipeline; European pricing/IV solver validated against reference cases; ATM IV by expiry, basic skew/term structure, IV versus horizon-aligned HAR-RV, expected move, and OI concentration/age; options panel with observed/derived labeling; no dealer sign inference. |
| Likely files/modules | options provider adapters; `packages/domain/.../options.py`; `packages/analytics/.../bsm.py`, `iv_solver.py`, `options_summary.py`; option/reference migrations; `apps/web/src/features/options-context/`; `docs/validation/options-baseline.md`. |
| Dependencies | Phase 5 (Phase 6 is not technically required); OPRA/Cboe/OCC or normalized vendor agreements; historical quote/OI/display/derived-data rights; SPX conventions; rate/forward source; options expertise and golden cases. |
| Acceptance criteria | Contract style/settlement/time-to-expiry is correct; invalid/stale/wide quotes are rejected or interval-labeled; solver/Greeks meet tolerance; OI uses publication time; expected move is labeled a proxy; panel failure cannot corrupt ES core state; entitlement checks prevent unauthorized raw export. |
| Automated tests | No-arbitrage bounds, put-call parity, solver round trips, finite-difference Greeks, calendar/0DTE boundary, quote filters, OI point-in-time, API contracts, entitlement and degraded-panel tests. |
| Validation method | Compare a sample against an independent library and approved vendor analytics; manual chain review across expiries/events; quote coverage/stability report; horizon-aligned IV/RV calibration study. |
| Expected inputs/outputs | Inputs: SPX quotes/contracts, ES/SPX mark/forward, rates, prior-published OI. Outputs: eligible quote set, IV bounds/points, term/skew/expected-move/OI context, quality/provenance and validation reports. |
| Intentionally excluded | SPY/QQQ American options, full arbitrage-free surface, risk-neutral density, GEX/zero gamma, options-flow classification, higher-order Greeks. |

## 10. Phase 8 - Future research: surfaces and scenario positioning

| Required item | Specification |
|---|---|
| Exact deliverables | Arbitrage-controlled surface research benchmark; unsigned gamma concentration; at least three documented dealer-sign scenarios; full-chain spot-grid repricing and zero-gamma root ranges; 0DTE segmentation; vanna/charm shock matrices only after exposure gates; event/liquidity interaction studies. |
| Likely files/modules | research packages/notebooks promoted to `packages/analytics` only after tests; surface/GEX scenario schemas; `docs/validation/gex-*.md`; experimental UI behind feature flags. |
| Dependencies | Phase 7; dense licensed history; stable carry/contract inputs; quantitative derivatives review; pre-registered hypotheses. |
| Acceptance criteria | No butterfly/calendar arbitrage inside published domain (for chosen surface); Greeks pass bump tests; every exposure is scenario-labeled; multiple/no-root behavior is safe; scenario conclusions are robust enough for approved research use. |
| Automated tests | Surface constraints, sparse/wide-chain failure modes, finite-difference Greeks, unit/multiplier invariants, spot-grid/root properties, scenario symmetry, no-look-ahead/event-study pipelines. |
| Validation method | Independent surface/vendor comparison; out-of-sample scenario interactions with liquidity/trend; sensitivity across sign/scaling conventions; research review. |
| Expected inputs/outputs | Inputs: dense chains, OI, forwards/rates, scenario definitions. Outputs: qualified surface, scenario exposure maps/ranges, uncertainty and validation. |
| Intentionally excluded | Claim of actual dealer inventory, automated entries, participant reconstruction without participant data. |

## 11. Unscheduled future research candidates

The items below are not implementation phases yet. Before authorization, create a separate eight-part phase contract (deliverables, likely files, dependencies, acceptance criteria, automated tests, validation, inputs/outputs, and exclusions) for each capability or market. Never run one “multi-asset implementation” phase.

Candidate slices, each needing the same eight-part phase contract before work:

1. Cboe open/close or participant-aware options-flow classification.
2. CME full-depth ES reconstruction, execution cost, and fill probability.
3. NQ/NDX/QQQ market-complex slice with its own conventions and validation.
4. GC/COMEX gold slice.
5. CME FX proxy slice, explicitly not global OTC FX order flow.
6. CFTC/macro/cross-asset regime context.
7. Portfolio aggregation and scenario risk.
8. Systematic signal store or order execution, requiring a new product/security/risk mandate.

Kafka, ClickHouse, direct feeds, microservices, or Kubernetes may appear only when the evidence triggers in `docs/ARCHITECTURE.md` are met and an ADR is approved.

## 12. Ordered critical path

```text
Approve decisions
  -> Phase 0 reproducible foundation
  -> Phase 1 offline ES vertical slice
  -> Phase 2 durable/live regime and risk
  -> Phase 3 execution context
  -> Phase 4 validated MVP pilot
  -> Phase 5 production hardening
  -> Phase 6 breadth and/or Phase 7 options (independent data gates)
  -> Phase 8+ research slices
```

Phase 6 and Phase 7 can be reordered after Phase 5 based on procurement and user value. Neither may delay the core MVP.
