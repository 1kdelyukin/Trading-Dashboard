# Delivery Tasks

This backlog is ordered by dependency and mirrors `docs/IMPLEMENTATION_ROADMAP.md`. A checked documentation task is not approval to begin application code. Human approval gates appear before implementation tasks.

## Current architecture pass

- [x] Inventory repository, Git history, dependencies, configuration, tests, and development commands.
- [x] Classify the product research into product, functional, non-functional, mathematical, data, infrastructure, UI, decision, dependency, and risk requirements.
- [x] Define an ES-first scope and independently testable roadmap.
- [x] Document architecture, data model, analytics, decisions, risks, and future agent rules.
- [ ] Human review and approval of the document baseline.

## Approval gate - before application work

- [ ] Approve ES as the first market and dated ES contracts as canonical inputs (D-001).
- [ ] Approve read-only decision support with no orders/broker credentials (D-002).
- [ ] Approve the proposed MVP boundary: ES regime/risk/execution; breadth and SPX options later (D-007).
- [ ] Approve Python + React/TypeScript + ECharts and modular-monolith architecture (D-003, D-004, D-014).
- [ ] Select Python runtime/package manager/type checker, Node runtime/package manager, and cross-platform task runner (A-002).
- [ ] Approve ES calendar, RTH/ETH, trading-date, roll/adjustment, multiplier/tick, and source conventions (A-007, A-008).
- [ ] Approve prototype fixture provenance and repository/CI redistribution rights (D-006).
- [ ] Name product, quantitative, data, security, legal/procurement, and operational owners.

## Phase 0 - reproducible foundation

- [ ] Create root README with supported OS/runtime prerequisites and verified command interface.
- [ ] Create Python workspace/package layout and committed lockfile.
- [ ] Create React/TypeScript/Vite web workspace and committed lockfile.
- [ ] Add one cross-platform task interface for bootstrap, lint, typecheck, test, web build, end-to-end test, dev, and validate.
- [ ] Add versioned config schemas and approved ES instrument/calendar fixtures.
- [ ] Add versioned API/external schema directory.
- [ ] Add synthetic/redistributable fixture with provenance notice and schema manifest.
- [ ] Add architecture import-boundary enforcement.
- [ ] Add CI using the same documented commands.
- [ ] Add formatting, lint, type, unit, component, secret, dependency, and license/SBOM gates.
- [ ] Prove fresh-clone bootstrap on Windows and CI.
- [ ] Record approved decisions as ADRs.

Phase 0 done when every acceptance criterion in the roadmap is evidenced and no live/provider dependency is needed.

## Phase 1 - offline ES vertical slice

- [ ] Implement canonical instrument, session/calendar, bar, trade, quality, and provenance domain types.
- [ ] Implement file/fixture adapter and strict normalization with duplicate/out-of-order/missing-data reporting.
- [ ] Implement pure horizon-return/trend components with warm-up and session boundaries.
- [ ] Implement session VWAP or explicitly named bar proxy with golden/property tests.
- [ ] Implement deterministic tick-aligned volume profile, POC, and value area.
- [ ] Implement realized variance/volatility with explicit units and session sampling.
- [ ] Implement virtual replay clock, seek/speed, checkpoints, input cutoff, and deterministic state hashes.
- [ ] Implement versioned state/series/quality/replay API contracts.
- [ ] Build one ECharts workspace for price/structure, trend/volatility, and provenance/quality.
- [ ] Synchronize panel cursor/time and expose units, as-of, source class, version, and quality.
- [ ] Add hand-worked and independent-reference numerical validation.
- [ ] Add API, component/accessibility, and Playwright replay workflows.
- [ ] Run the Phase 1 UX/acceptance review and record evidence.

## Procurement gate - before Phase 2

- [ ] Define research, pilot, and production user/device/professional status.
- [ ] Define live/delayed/history/granularity requirements for ES bars, trades, and top-of-book.
- [ ] Evaluate at least two feasible sources with real schemas/samples.
- [ ] Document timestamps, sequences, conditions, corrections/busts, historical coverage, and rate limits.
- [ ] Obtain written storage, cloud, display, non-display, derived-data, screenshot/export, and termination rights.
- [ ] Approve total vendor/exchange/user/device/storage/egress cost.
- [ ] Approve whether licensed recordings may be used in private CI.
- [ ] Select provider and document fallback/exit plan (A-001).

## Phase 2 - durable ES regime and risk

- [ ] Add approved provider adapter behind existing ports and provider contract tests.
- [ ] Add immutable raw Parquet manifests and idempotent/revision-aware ingestion runs.
- [ ] Add PostgreSQL migrations for reference, curated recent data, watermarks, quality, analytics, and model runs.
- [ ] Implement as-of queries and correction/backfill policy (A-009).
- [ ] Implement approved dated/continuous futures mapping and roll tests.
- [ ] Build daily RV history and point-in-time intraday variance curve.
- [ ] Implement and serialize HAR-RV baseline with naive comparisons and walk-forward runner.
- [ ] Implement explainable volatility-target risk multiplier with caps and quality factor.
- [ ] Add latest mode, dataset-specific freshness, data-health endpoint, and stale-state UI suppression.
- [ ] Prove captured-stream equivalence between replay and latest calculation paths.
- [ ] Shadow the system through normal sessions, gaps, restart, correction, and roll cases.

## Phase 3 - ES execution context

- [ ] Approve trade condition eligibility, quote quality/staleness, and aggressor method.
- [ ] Normalize trades and top-of-book with revisions, sequences, and source-specific conditions.
- [ ] Reconcile trade volume and exact trade VWAP/profile against an independent aggregation.
- [ ] Implement signed CVD with buy/sell/unknown volume and classification coverage.
- [ ] Implement relative spread, top-of-book imbalance, and microprice with bounds/quality tests.
- [ ] Implement prior-session and overnight level definitions.
- [ ] Add replay/live execution panel and synchronized inspection.
- [ ] Validate high-volume, stale/crossed, out-of-order, disconnect, correction, and session reset scenarios.
- [ ] Benchmark approved stream and browser point rates.

## Phase 4 - MVP validation and pilot

- [ ] Freeze/version MVP schemas, analytic definitions, parameters, and model releases.
- [ ] Add validation runner, manifests, naive baselines, regime splits, and untouched-test evidence.
- [ ] Add calibration/coverage/provenance UI and export entitlement checks.
- [ ] Decide and implement pilot authentication/authorization and user entitlements (A-006).
- [ ] Add vendor-outage, startup/restart, correction/backfill, backup/restore, and model rollback runbooks.
- [ ] Run look-ahead/placebo, schema compatibility, performance, security, accessibility, and end-to-end release suites.
- [ ] Run backup restore and deployment recovery drill.
- [ ] Conduct pilot user workflow review against the six product questions.
- [ ] Review all risks scored 15+ and record mitigation/acceptance.
- [ ] Obtain human MVP release approval.

## Phase 5 - production hardening

- [ ] Approve platform, identity provider, retention, data residency, SLO, RPO/RTO, and operating owner.
- [ ] Add production deployment/IaC, TLS, secrets, least privilege, managed database/object storage.
- [ ] Add structured telemetry, data-lag dashboards, SLOs, actionable alerts, and cost monitoring.
- [ ] Add capacity/soak, failure injection, migration, retention, backup, restore, and rollback automation.
- [ ] Establish SBOM/vulnerability/dependency update and incident processes.
- [ ] Complete staging soak and operational/security readiness review.

## Phase 6 - S&P breadth (separate data gate)

- [ ] Procure point-in-time constituent membership, corporate actions, and constituent price/volume rights.
- [ ] Implement reference/price adapters and historical effective/publication-time membership.
- [ ] Implement coverage-aware equal-weight breadth, advance/decline, and up-volume definitions.
- [ ] Add split/halt/missing/survivorship tests and source reconciliation.
- [ ] Validate incremental value beyond ES price/trend and ship a failure-isolated panel.

## Phase 7 - basic SPX options context (separate data gate)

- [ ] Procure historical/live SPX quote, reference, rate/forward, OI, display/derived/export rights.
- [ ] Approve SPX expiry/session/settlement/time-to-expiry and quote-eligibility conventions.
- [ ] Implement option/reference/OI/curve canonical data and point-in-time publication semantics.
- [ ] Implement and independently validate European pricer, bracketed IV solver, and basic Greeks.
- [ ] Implement ATM IV, basic term/skew, expected-move proxy, IV-HAR comparison, and OI concentration/age.
- [ ] Add quality/entitlement/failure isolation and options validation report.
- [ ] Keep dealer sign, GEX, options flow, vanna/charm, and risk-neutral density excluded.

## Future research backlog

- [ ] Pre-register and evaluate arbitrage-controlled surface alternatives.
- [ ] Evaluate unsigned gamma before any signed dealer scenario.
- [ ] Define/test multiple dealer-sign scenarios and full-grid zero-gamma ranges.
- [ ] Evaluate 0DTE segmentation and vanna/charm only after surface/exposure gates.
- [ ] Evaluate participant/open-close options data and complex-order classification.
- [ ] Benchmark full-depth ES reconstruction and execution modeling before direct-feed architecture.
- [ ] Define a separate vertical-slice plan for each next market; proposed candidates are NQ, GC, then CME FX proxy.
- [ ] Reassess Kafka, ClickHouse, service extraction, or Kubernetes only against measured architecture triggers.

## Definition of done for every task

A task is done only when:

- its requirement and decision references are clear;
- implementation, configuration, schema, docs, and migration effects are included;
- automated tests cover happy path, boundary, bad/stale/missing inputs, and relevant point-in-time behavior;
- numerical work has an independent validation method and units/tolerances;
- data/license implications are documented and approved;
- observability and user-facing quality behavior are included;
- documented commands pass from a clean state;
- no out-of-scope production code or licensed fixture was introduced.
