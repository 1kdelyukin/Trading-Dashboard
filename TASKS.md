# Delivery Tasks

This backlog mirrors `docs/IMPLEMENTATION_ROADMAP.md`. The next implementation phase is Phase 0A, the read-only Bybit MT5 feasibility/calibration spike. This planning revision does not run that spike.

## Owner decisions recorded

- [x] Primary platform is Bybit TradFi through MetaTrader 5.
- [x] Expected server is `Bybit-Live-6`.
- [x] Exact MT5 symbol/description is `NAS100` / `NAS100 Cash`.
- [x] Canonical identifier is `BYBIT_TRADFI_NAS100_CFD`.
- [x] Bybit is the displayed/traded price reference; Vantage and TradingView are not primary sources.
- [x] NQ/MNQ, NDX, QQQ, options and constituents are distinct analytical proxies.
- [x] Tool is single-user, local and read-only with no automated execution.
- [x] Market sequence remains Nasdaq, XAU, then FX.

## Remaining approvals before/during Phase 0A

- [ ] Approve Python/MT5/Pydantic/SQLite/Parquet/DuckDB toolchain details and lock/test commands.
- [ ] Approve whether read-only positions/account metadata may be inspected; default disabled.
- [ ] Approve local capture directory, initial disk budget and backup location.
- [ ] Confirm the correct local MT5 terminal when more than one terminal is discovered.
- [ ] After evidence exists, approve server timezone, candle/volume semantics, session/maintenance configuration and history limits.

## Phase 0A — Bybit MT5 feasibility and calibration spike (next)

### Foundation and safety

- [ ] Create minimal Python workspace, lockfile, README and verified commands.
- [ ] Add an explicit live integration-test marker/flag and `READ ONLY` startup notice.
- [ ] Add architecture/static safety rule forbidding `order_send`, order creation/modification/cancellation and trade-command ports.
- [ ] Add gitignored local data root and fixture redaction policy.

### Terminal and symbol discovery

- [ ] Connect through official MetaTrader 5 Python integration to the locally running authenticated terminal.
- [ ] Verify server is `Bybit-Live-6`; fail closed otherwise.
- [ ] Discover the exact `NAS100` symbol uniquely and map it to `BYBIT_TRADFI_NAS100_CFD`.
- [ ] Export complete `symbol_info` metadata and a stable hash/raw evidence reference.
- [ ] Record contract size, point/tick size, digits, min/max/step lot, currencies, calculation/account mode and trading properties when exposed.

### Market-data calibration

- [ ] Record current bid, ask, mid, spread and timestamps.
- [ ] Retrieve historical ticks with requested/returned bounds and limits.
- [ ] Retrieve historical bars across representative timeframes with bounds and completeness.
- [ ] Classify historical candle price semantics; retain `bid_based_unverified` unless proven.
- [ ] Determine tick-volume and real-volume field availability/semantics.
- [ ] Test read-only market-depth availability and classify it as broker depth only.
- [ ] Measure tick-update frequency and gap distribution over representative sessions.
- [ ] Calibrate Bybit server time against UTC and record terminal/build evidence.
- [ ] Identify Asia/London/New York session behavior, broker maintenance and exchange maintenance gaps.

### Archive, reconnect and fixtures

- [ ] Archive live bid and ask ticks to atomic partitioned Parquet with manifests.
- [ ] Measure file/tick rates before deciding daily versus hourly partitions.
- [ ] Test controlled disconnect/reconnect without terminal state changes.
- [ ] Backfill recoverable tick gaps; report irrecoverable gaps and deduplicate.
- [ ] Independently query captured Parquet with DuckDB.
- [ ] Create redacted recorded fixtures for ordinary CI.

### Mapping interface

- [ ] Add canonical instrument relationships for Bybit, NQ, MNQ, NDX and QQQ.
- [ ] Add mapping definition/result contracts with source/target/method/time/coefficient/age/confidence/quality.
- [ ] Implement synthetic robust rolling-basis tests for comparable index-point instruments.
- [ ] Implement stale, insufficient-sample, dislocation and futures-roll invalidation tests.
- [ ] Implement percentage/scaling/rolling-regression mapping contract for QQQ.
- [ ] Reject a raw QQQ point-offset method.
- [ ] Do not connect a paid or live CME source.

### Report and gate

- [ ] Complete `docs/BYBIT_MT5_FEASIBILITY.md` with observed evidence.
- [ ] Separate available Bybit-native features from features requiring NQ/NDX/QQQ/options/constituents.
- [ ] Run all unit/contract/safety/integration tests and record commands/results.
- [ ] Obtain owner acceptance of findings before Phase 1.

## Phase 1 — offline Bybit-native prototype

- [ ] Normalize/replay recorded bid/ask ticks and bars deterministically.
- [ ] Implement native spread, trend, RV, session levels and broker quote-pressure proxies.
- [ ] Implement informational entry/stop/position calculations using discovered metadata.
- [ ] Add session/timezone classification including maintenance.
- [ ] Build native/reference/mapped semantic API and UI shell.
- [ ] Add formula/property/replay/UI/accessibility/end-to-end tests.

## Phase 2 — live read-only Bybit MVP

- [ ] Implement durable long-running capture/reconnect/backfill and archive watermarks.
- [ ] Add latest Bybit state, health, sessions and native analytics.
- [ ] Add optional read-only position/account panel only if approved.
- [ ] Add cached/offline replay and backup/restore.
- [ ] Complete multi-session shadow capture and terminal/UI reconciliation.

## Phase 3 — Tier 2 references and mapping

- [ ] Approve public/delayed NQ/MNQ and NDX/settlement sources and terms.
- [ ] Implement canonical front-month resolver and roll policy.
- [ ] Implement synchronized robust NQ/NDX basis mapping to Bybit.
- [ ] Implement approved QQQ scaling/regression mapping if data supports it.
- [ ] Display reference-native and mapped levels with delay/age/confidence/quality.
- [ ] Validate mapping error/stability by session and rollover.

## Phase 4 — validated local MVP

- [ ] Freeze/version schemas, analytics, mappings and capabilities.
- [ ] Complete point-in-time validation/coverage reports.
- [ ] Add source capability/quality UI and operational runbooks.
- [ ] Package local release and complete outage/maintenance/roll/restore drills.

## Phase 5 — production-quality personal version

- [ ] Add reliable local startup, retention/compaction, backups, logs and health.
- [ ] Add safe upgrades/rollback, dependency/SBOM process and capacity tests.
- [ ] Complete multi-day soak across trading and maintenance sessions.

## Phase 6 — XAU vertical slice

- [ ] Discover exact Bybit MT5 XAU symbol/metadata with an equivalent read-only feasibility gate.
- [ ] Add native XAU analytics, references/mappings and gold-specific tests.
- [ ] Preserve Nasdaq regressions and no centralized-volume mislabeling.

## Phase 7 — FX vertical slice

- [ ] Select pairs and discover exact Bybit MT5 symbols/metadata.
- [ ] Add bid/ask, rollover, timezone/weekend and broker/reference mapping semantics.
- [ ] Preserve prior-market regressions and avoid global-FX order-flow claims.

## Tier 3 future gates

- [ ] Do not implement live NQ CVD/OFI/depth without an approved licensed source.
- [ ] Do not implement live NQ/MNQ, NDX or QQQ options without source/underlier-specific contracts.
- [ ] Do not implement IV surfaces/GEX/vanna/charm before options quality and scenario gates.
- [ ] Do not show constituent breadth as live without point-in-time live constituent data.

## Definition of done

A task is done only when requirements/decision/phase are linked; schemas/docs/tests change together; native/mapped/tier/session semantics are explicit; numerical work has independent validation; safety checks prove no trade function; source/account secrets are absent; documented commands pass; and unsupported capabilities remain unavailable rather than inferred.
