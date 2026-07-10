# Architecture and Product Decisions

Status values: `proposed`, `approved`, `rejected`, `superseded`. Only a human product/technical owner may change a proposed decision to approved.

## 1. Decision log

| ID | Decision | Status | Rationale | Approval needed by |
|---|---|---|---|---|
| D-001 | Build the first vertical slice for dated ES futures and treat the broader S&P 500 complex as later supporting context. | proposed | Centralized market, strong liquidity, coherent price/volume/volatility slice, and fewer inputs than starting with SPX options. | Before Phase 0 |
| D-002 | Product is read-only decision support/research; order routing, broker credentials, and autonomous trading are out of scope. | proposed | Reduces security, regulatory, execution, and account-risk scope; matches evidence quality. | Before Phase 0 |
| D-003 | Use a Python analytics/API backend and React/TypeScript/ECharts frontend. | proposed | Strong numerical ecosystem plus production-grade synchronized UX without commercial chart dependency. | Before Phase 0 |
| D-004 | Use a contract-first modular monolith, not microservices. | proposed | Smallest deployable architecture with enforceable module seams; no measured independent scaling need. | Before Phase 0 |
| D-005 | Use PostgreSQL for metadata/recent query data and Parquet + DuckDB for immutable history/research. | proposed | Covers MVP durability/replay/query needs without an event bus or analytical server. | Before Phase 2 |
| D-006 | Prototype from synthetic/redistributable fixtures; vendor selection is an adapter/procurement gate, not embedded in domain design. | proposed | Keeps Phase 1 testable without commercial data and prevents lock-in. | Before Phase 0/1 |
| D-007 | Ship ES regime/risk and execution context as the MVP; defer breadth and SPX options to separately gated production slices. | proposed | The research MVP is too broad and options data/surface work would dominate critical path. | Before Phase 1 |
| D-008 | Use REST plus Server-Sent Events initially; adopt WebSockets only for demonstrated bidirectional/transport needs. | proposed | Latest-state and replay updates are server-to-client; SSE is operationally simpler. | Before Phase 1 API |
| D-009 | Observed, derived, inferred, and scenario values are distinct data classifications, with direction/confidence/quality separate. | proposed | Prevents GEX/flow/quality from being misrepresented and supports auditability. | Before Phase 1 UI |
| D-010 | No opaque setup score in the MVP. | proposed | Unvalidated weights and correlated components create false precision. | Before Phase 1 UI |
| D-011 | Use 5-minute returns as the initial RV estimator from retained 1-minute bars; separate RTH/ETH/overnight. | proposed | Balances noise and responsiveness; still requires validation for ES and exact session definition. | Before Phase 2 |
| D-012 | Continuous futures are derived, versioned series; dated contracts remain canonical and executable. | proposed | Prevents roll artifacts and identity ambiguity. | Before multi-contract history |
| D-013 | Production does not require Kafka, ClickHouse, Kubernetes, or direct exchange feeds until documented load/fidelity triggers are met. | proposed | Avoids premature operational complexity. | Now; revisit by ADR |
| D-014 | Apache ECharts is the baseline visualization library; do not include TradingView Advanced Charts or Highcharts in the public baseline. | proposed | ECharts covers required panels under a permissive license; alternatives have access, redistribution, attribution, or commercial constraints. | Before Phase 0 |
| D-015 | Predictive value is validated with walk-forward time splits and naive baselines; random shuffling and feature-count release gates are prohibited. | proposed | Enforces temporal validity and separates software correctness from research evidence. | Before Phase 2 |

## 2. Human approvals required now

The following choices materially change scope, cost, or implementation and must be explicitly approved before application work:

1. **Market and product boundary:** approve ES as first market and read-only decision support.
2. **MVP scope:** approve deferring S&P breadth and SPX options until after the validated ES MVP.
3. **Stack:** approve Python/FastAPI/Pydantic/Polars-oriented backend, React/TypeScript/Vite/ECharts frontend, PostgreSQL and Parquet/DuckDB.
4. **Package/developer tooling:** select Python version/package manager/type checker and Node package manager/task runner, with Windows support and lockfiles.
5. **Data procurement budget and use case:** research-only vs internal display vs commercial product; professional user count; live vs delayed; historical depth; export/derived-data rights.
6. **ES conventions:** primary session, RTH/ETH split, trading-date calendar, dated-contract selection, roll trigger, back-adjustment, and price source.
7. **Analytics policy:** RV sampling, HAR training/refit windows, risk target/floor/caps, profile bin/value-area rules, freshness/coverage thresholds.
8. **Deployment/security:** local-only prototype, pilot hosting location, identity provider, data residency, retention, RPO/RTO, and production SLO.
9. **Validation claims:** whether MVP analytics are descriptive only or may present statistically validated directional associations.

## 3. Unresolved architectural decisions

### A-001 - Market-data provider

Options include a broker/user feed, normalized vendor, or CME API. Evaluate exact ES bar/trade/top-of-book coverage, historical access, timestamps, corrections, conditions, replay rights, professional fees, display/derived rights, SDK stability, and rate limits. No default vendor is selected by this document.

Decision evidence: representative sample/schema, contract and fee schedule, throughput test, correction examples, entitlement/export matrix, and provider exit plan.

### A-002 - Python and JavaScript toolchain

Select supported runtimes, Python dependency/lock tool, type checker, Node package manager, and cross-platform command runner. Avoid mixing multiple tools that solve the same role.

Decision evidence: clean Windows + CI bootstrap time, lock reproducibility, workspace support, vulnerability/SBOM integration, and team familiarity.

### A-003 - ORM/query layer

Choose SQLAlchemy or a thinner PostgreSQL access layer after the first schemas/queries are sketched. Domain objects must remain persistence-independent either way.

Decision evidence: migration tooling, bulk ingestion behavior, typed query ergonomics, as-of query clarity, and test isolation.

### A-004 - Prototype persistence timing

Phase 1 may use bounded Parquet/in-memory repositories and introduce PostgreSQL in Phase 2, or bootstrap PostgreSQL earlier if the team values end-to-end persistence more than faster initial feedback.

Recommendation: keep Phase 1 repository interfaces, use Parquet/in-memory, and add PostgreSQL when ingestion runs/revisions become functional requirements.

### A-005 - Live update transport

SSE is proposed. Confirm proxy/browser support and target update cadence after a representative UI benchmark. WebSockets are justified only by bidirectional or connection-level requirements.

### A-006 - Authentication and user model

The offline prototype needs none. The MVP pilot must decide single-user local access versus authenticated multi-user access and enforce feed entitlements accordingly.

### A-007 - Continuous futures policy

Decide volume/open-interest/calendar roll trigger, execution roll timestamp, gap adjustment, and whether analytics use dated contracts, unadjusted continuation, or adjusted history. Different analytics may need different series; all must be named.

### A-008 - Session definition

Decide CME trading session boundaries, RTH window, maintenance break handling, holiday/early-close source, and whether overnight levels use prior settlement or a configured Globex segment.

### A-009 - Data correction/backfill policy

Decide whether latest UI state recalculates on source corrections, how past released validation reports are versioned, and when backfills may update derived partitions. Raw history remains immutable in all alternatives.

### A-010 - Breadth and options order after production hardening

Phase 6 breadth and Phase 7 SPX options are technically independent. Choose based on licensed data availability, user value, and validation cost after the core MVP.

## 4. Decisions explicitly deferred

- Choice of no-arbitrage surface parameterization (SVI vs constrained spline).
- Dealer-sign scenarios and zero-gamma root presentation.
- Options-flow classifier and complex-order source.
- Full-depth storage/reconstruction design.
- Event bus, specialized analytical database, orchestration platform, and service extraction.
- Additional market order (NQ, gold, FX, silver).
- Portfolio/account model and order execution.

These are not implementation blockers for the approved ES roadmap and should not be decided speculatively.

## 5. Decision process

When a proposed decision is approved or changed:

1. Record owner, date, context, alternatives, evidence, consequences, and rollback/revisit trigger in `docs/adr/NNNN-title.md`.
2. Update this log and the affected requirements, data model, analytics spec, roadmap, risks, and tasks in the same change.
3. Add or update automated contract tests where the decision changes observable behavior.
4. Do not use a dependency or data source while its license/entitlement decision remains unresolved.
