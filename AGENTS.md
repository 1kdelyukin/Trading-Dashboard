# Repository Instructions for Coding Agents

This file applies to the entire repository. More specific `AGENTS.md` files may narrow instructions inside a subtree but may not weaken data licensing, point-in-time correctness, or safety rules here.

## Current repository state

This repository is in architecture/planning mode. The approved documentation baseline is being reviewed; no production application exists. Do not implement application code until the human approval gate at the top of `TASKS.md` is resolved or the user explicitly authorizes a named phase.

Read before changing the system:

1. `docs/PRODUCT_REQUIREMENTS.md`
2. `docs/ARCHITECTURE.md`
3. `docs/DATA_MODEL.md`
4. `docs/ANALYTICS_SPEC.md`
5. `docs/IMPLEMENTATION_ROADMAP.md`
6. `docs/DECISIONS.md`
7. `docs/RISKS.md`
8. `TASKS.md`

`docs/product-research.md` is research input, not normative implementation authority. If it conflicts with the files above, stop and surface the conflict. Do not silently broaden scope.

## Delivery order and scope

- Complete one Nasdaq-100 vertical slice before adding gold/XAU, then selected FX pairs. Follow that owner-approved order.
- Follow phase entry/exit gates. Do not pull a future phase dependency into an earlier phase for convenience.
- The product is a single-user, local-first, read-only information/research tool. Informational contract, entry, stop, position, and explicitly enabled read-only account calculations are allowed. Do not add order routing, automated execution, public hosting, multi-user administration, or personalized recommendations.
- Do not introduce Kafka, ClickHouse, Redis as mandatory infrastructure, microservices, Kubernetes, full-depth/direct-feed handlers, or a specialized time-series database without an approved ADR and measured trigger from `docs/ARCHITECTURE.md`.
- Prefer the smallest reversible change that completes the authorized vertical slice.
- Current delivery may use Tier 1 data from the owner's authenticated Bybit MT5 terminal and Tier 2 public/delayed sources. Tier 3 licensed real-time sources are architectural placeholders only and require an explicit owner decision before integration or purchase.
- Never implement CVD/OFI/order-book analytics from bar data. Never implement GEX, dealer inventory, options flow, vanna/charm, or higher-order Greek presentation as an MVP shortcut.

## Architecture boundaries

- Keep domain analytics independent from FastAPI, database/ORM, source SDKs, environment loading, and UI code.
- Source adapters translate external schemas into canonical contracts. Source-specific fields must not leak into domain APIs or web payloads.
- Application services orchestrate ports, transactions, and as-of cutoffs. API handlers remain thin.
- The web client renders canonical server analytics; it must not maintain a second financial formula implementation except display-only transforms.
- Notebooks are exploratory. Promote logic into the analytics package with definitions, units, quality behavior, and tests before application use.
- `BYBIT_TRADFI_NAS100_CFD` is the primary traded, displayed, spread, position-calculation, session-level, and health instrument. `CME_NQ_FRONT`, `CME_MNQ_FRONT`, `NDX`, `QQQ`, their options, and Nasdaq-100 constituents are distinct analytical references. Never silently substitute or merge them.
- Cross-instrument levels must pass through an explicit versioned mapping. Preserve source and target instruments, source level, method, synchronized mapping timestamp, basis/scaling coefficient, mapped level, age, confidence, and quality.
- Similar index-point instruments may use a robust synchronized rolling basis. QQQ must use percentage/scaling/regression mapping, never a raw point offset.

## Market-data and time rules

- Treat all external data as untrusted and subject to source terms until documented otherwise. Personal use does not waive API, attribution, caching, automation, or third-party data restrictions.
- Never commit API keys, private schemas, or terms-restricted examples. Use synthetic or explicitly redistributable fixtures in Git.
- Do not scrape websites unless automated access is explicitly permitted. Respect free-tier request limits and expose actual cadence, delay, quota, cache age and last successful refresh.
- Daily/end-of-day is a valid mode. Hide unsupported intraday analytics rather than filling, resampling, or inferring unavailable data.
- Retain source, event time, receipt time when available, ingestion time, publication time when relevant, source sequence/revision, and trading date.
- Do not use UTC calendar date as a futures trading date.
- Never forward-fill missing market data silently. Emit null/unavailable/degraded according to the analytic quality policy.
- Never use same-day OI, membership, event actuals, corrections, or revised data before their recorded publication/observation time.
- Raw records are append-only. Corrections and backfills create traceable revisions/manifests.
- Enforce units, multipliers, ticks, currencies, session boundaries, expiry/settlement, and roll policies in typed configuration and tests.
- Store timestamps in UTC and support America/Toronto, America/New_York, UTC, and discovered Bybit server-time display. Model Asia, London, New York pre-market, New York regular cash, New York post-market, broker maintenance, exchange maintenance, and closed states. Scheduled maintenance is not a data failure.
- Treat historical MT5 candles as bid-based until independently verified. Archive live bid and ask ticks because historical ask data may be unavailable later. Broker tick volume is not centralized exchange volume.

## Bybit MT5 safety boundary

- Use only the official MetaTrader 5 Python terminal integration against the locally running, already authenticated `Bybit-Live-6` terminal.
- The adapter is read-only. Never call, wrap, mock as an application port, expose, or add tests that invoke `order_send`, order creation, order modification, order cancellation, or automated execution.
- Allowed reads are symbol metadata, current/historical ticks, OHLC bars, bid/ask, and market depth only when exposed. Positions/account information require an explicit feature flag and remain read-only.
- Connection/reconnect tests must not change terminal, account, order, or position state.

## Analytics rules

- `docs/ANALYTICS_SPEC.md` is normative for formulas and semantics. A changed formula, sampling rule, threshold, unit, eligibility rule, or missing-data policy requires a new analytic/config version and documentation update.
- Every analytic result carries as-of/input watermark, definition/version, parameters, units, horizon/session, warm-up, and quality.
- Distinguish observed, derived, inferred, and scenario values.
- Keep direction, confidence, and data quality separate. Do not add an opaque composite score.
- Test formulas with hand-worked golden cases, properties/invariants, degenerate inputs, session/roll boundaries, and an implementation independent from the production code.
- Software correctness is not predictive validity. Do not claim edge from passing unit tests or in-sample results.
- Research validation uses chronological train/validation/test or walk-forward splits, naive baselines, point-in-time datasets, and a research ledger. Never randomly shuffle time-series observations for model evaluation.
- Do not optimize thresholds on the untouched test period. Record every tested variant relevant to a claim.

## Required testing by change type

- Domain/formula: unit + property + golden numerical tests.
- Calendar/reference/roll: boundary, DST/holiday/early-close, multiplier/tick, and dated-contract tests.
- Source adapter: schema contract, duplicate/out-of-order, correction, stale/missing, quota/rate-limit/backoff, cache/CSV equivalence, reconnect and terms-safe recording tests. The MT5 adapter additionally needs symbol discovery, bid/ask archive, server-time calibration, maintenance-gap, tick-backfill, volume-semantics, depth-capability, and read-only safety tests.
- Persistence: migration, constraints, idempotency, revision, as-of, transaction failure, and backup/restore impact.
- Replay/stream: deterministic order/state, virtual clock, seek/checkpoint, no-look-ahead, disconnect/restart.
- API: generated schema/compatibility, bounds/pagination, loopback binding, freshness/quota/cache/quality and error contracts.
- UI: component, accessibility, synchronized time, loading/empty/stale/error, provenance inspection, and end-to-end workflow.
- Model/research: cutoff and serialization tests plus walk-forward statistical validation; keep this separate from CI unit-test claims.

Do not weaken or delete a failing test to make a change pass unless the approved behavior changed and the specification/ADR is updated in the same change.

## Development commands

No executable development commands or manifests existed when this file was created. Phase 0 must establish, document in `README.md`, and exercise in CI a stable cross-platform interface for:

```text
bootstrap
format/check
lint
typecheck
unit/property/contract/integration tests
frontend component and end-to-end tests
development server/workers
validation runner
```

After Phase 0, use only the documented commands. Do not invent an alternative toolchain in a feature change. Keep lockfiles committed and update them intentionally.

## Change discipline

- Inspect the worktree before editing and preserve unrelated/user changes.
- Map each change to a requirement, roadmap phase, and `TASKS.md` item.
- Update docs/contracts/tests with behavior changes in the same pull request.
- Use migrations for durable schema changes; do not mutate an existing released migration.
- Add dependencies only at first tested use. Record license/security implications and avoid duplicate libraries for the same job.
- Keep scripts thin; business logic belongs in typed packages.
- Use structured logs without secrets or terms-restricted payloads. Add run/trace IDs and relevant dataset/model versions.
- Avoid speculative abstractions, empty modules, and future-market placeholders that are not required by the active slice.
- Do not use source research's time-sensitive source prices/plans as facts. Verify current primary terms.

## Decisions and escalation

Create or update an ADR when a change affects market scope, product/execution boundary, source, source terms, canonical identity/time/session/roll conventions, analytic meaning, API compatibility, storage topology, deployment/security, or the introduction of infrastructure listed as deferred.

Stop and request human direction when:

- an approval in `docs/DECISIONS.md` is unresolved and materially affects the work;
- required data rights or fixture provenance are unclear;
- two normative documents conflict;
- a change would add any order function, personalized advice, public/remote access, an unapproved Tier 3 source, a market out of the approved Nasdaq -> XAU -> FX order, or a distributed infrastructure component;
- validation cannot be point-in-time or the result would need a misleading label;
- a destructive migration or irreversible data operation is proposed.

When reporting completion, lead with the working outcome, list exact tests/validation run, disclose anything not run, link changed files, and state remaining approval/data risks. Never claim production readiness before the relevant phase exit gate is met.
