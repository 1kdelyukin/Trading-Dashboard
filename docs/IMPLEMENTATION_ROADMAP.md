# Implementation Roadmap

Status: proposed; instrument/data architecture revised 2026-07-10
Primary instrument: `BYBIT_TRADFI_NAS100_CFD`
Exact next implementation phase: Phase 0A — Bybit MT5 feasibility and calibration spike

## 1. Release map

| Horizon | Phases | Outcome |
|---|---|---|
| Feasibility | 0A | Measured, read-only Bybit MT5 capabilities, archived bid/ask fixtures and preliminary mapping contract |
| Prototype | 1 | Complete offline/replayable Bybit-native NAS100 slice |
| MVP | 2-4 | Live Bybit-native analytics, Tier 2 reference mapping, validation and local release |
| Production-quality personal version | 5-7 | Operational hardening, then XAU and FX slices |
| Future Tier 3 research | Unscheduled | Licensed live CME/options/breadth capabilities after explicit approval |

## 2. Phase 0A — Bybit MT5 feasibility and calibration spike

This replaces any Vantage feasibility task. It is the exact next implementation phase.

| Required item | Specification |
|---|---|
| Exact deliverables | Establish minimal Python workspace/lock/test commands; connect read-only to the locally running authenticated MT5 terminal; verify server `Bybit-Live-6`; discover exact NAS100 symbol; export complete `symbol_info`; capture current bid/ask; retrieve historical ticks/bars with boundaries; determine tick/real volume fields; test depth availability; measure tick frequency; calibrate server timezone; identify sessions/maintenance gaps; archive live bid/ask to partitioned Parquet; test reconnect/backfill; create redacted recorded fixtures; produce `docs/BYBIT_MT5_FEASIBILITY.md`; implement only a preliminary mapping domain interface with synthetic basis/regression tests. |
| Likely files/modules | `pyproject.toml`, lockfile, `README.md`, `.env.example`; `config/instruments/bybit_tradfi_nas100_cfd.yaml`; `packages/domain/{instruments,capabilities,mapping}.py`; `packages/data_adapters/mt5/{client,discovery,capture}.py`; `packages/persistence/parquet_ticks.py`; `apps/worker/mt5_feasibility.py`; `tests/{unit,contract,integration,safety,fixtures}/`; gitignored `data/raw/mt5_ticks/`; `docs/BYBIT_MT5_FEASIBILITY.md`; ADRs. |
| Dependencies | Windows workstation; locally installed/running/authenticated official MT5 terminal; expected server `Bybit-Live-6`; official MetaTrader 5 Python package; owner approval for optional account/position reads (default disabled); sufficient disk space; no CME source. |
| Acceptance criteria | Unique `NAS100` discovery maps to `BYBIT_TRADFI_NAS100_CFD`; report records every requested metadata/capability or an evidence-backed unavailable result; live bid and ask archive/reload losslessly; event timestamps normalize to UTC; measured server offset and maintenance evidence are explicit; reconnect produces no duplicates and reports/backfills recoverable gap; fixtures contain no account identifier/secret; safety checks show no order/trade function is referenced; synthetic mapping recovers known basis/scaling and rejects stale/roll/dislocation/QQQ raw offset. |
| Automated tests | Forbidden-symbol/import scan for `order_send` and order methods; fake/recorded MT5 contract tests; server/symbol fail-closed; metadata serialization; tick dedupe/order; Parquet atomic write/read/schema/partition; reconnect/backfill state machine; timestamp/offset/session classification; volume/depth capability classification; mapping property/golden/stale/roll/dislocation tests; fixture redaction. Live terminal checks are marked manual/integration and never run in ordinary CI. |
| Validation method | Compare discovered metadata/current bid/ask with the visible Bybit MT5 terminal; compare historical request/return bounds; run timed tick capture to measure cadence/gaps; observe terminal/server time concurrently with UTC; inspect planned maintenance windows over an adequate observation period; simulate disconnect/reconnect; independently read Parquet with DuckDB; review report with owner. |
| Expected inputs/outputs | Inputs: authenticated local terminal and explicit read-only spike config. Outputs: discovered symbol metadata JSON/hash, current/captured ticks, history/depth/volume/time/session/reconnect evidence, partition manifests, redacted fixtures, preliminary mapping API/tests, completed feasibility report and capability matrix. |
| Intentionally excluded | Dashboard UI, paid/live CME source, NQ/NDX/QQQ integration, GEX/options, live futures CVD/OFI/depth, breadth, order functions, automated trading, production service. |

Exit gate: the owner accepts `docs/BYBIT_MT5_FEASIBILITY.md`, exact metadata, capability tier and session/time findings. Unknowns remain unavailable—not guessed.

## 3. Phase 1 — Prototype: offline Bybit-native NAS100 replay

| Required item | Specification |
|---|---|
| Exact deliverables | Normalize recorded Bybit bid/ask ticks and bid-based/unverified bars; deterministic replay; native spread, trend, realized volatility, broker session levels, tick-volume/quote-pressure proxies and feed health; informational entry/stop/position calculator from discovered metadata; native/reference/mapped semantic UI shell using synthetic reference fixtures; timezone/session selector and provenance. |
| Likely files/modules | Domain tick/bar/session/contract-calculation types; analytics `bybit_price.py`, `trend.py`, `realized_vol.py`, `session_levels.py`, `quote_pressure.py`, `position_calculator.py`; replay application/API; React/ECharts market-state UI; tests/replay fixtures. |
| Dependencies | Accepted Phase 0A report/fixtures; approved contract metadata, candle/volume semantics and session configuration; approved stack/frontend tooling. |
| Acceptance criteria | Replay never reads future ticks; bid/ask/spread match fixture; every analytic names price/volume semantics; maintenance is not failure; lots round using discovered step/min/max; unavailable monetary calculation fails closed; native and synthetic mapped values are visually distinct; no terminal required for replay. |
| Automated tests | Formula/property/golden tests; tick/bar/session/maintenance boundaries; replay determinism/look-ahead; contract/tick/lot/currency calculation cases; API schema; UI loading/stale/maintenance/native/mapped/accessibility; end-to-end replay. |
| Validation method | Independent hand calculations and fixture comparison; owner workflow review across Asia/London/New York states; compare position examples with MT5/manual read-only calculations. |
| Expected inputs/outputs | Inputs: accepted recorded/synthetic Bybit fixtures and config. Outputs: canonical replay series, native analytics, informational position results, state API and one offline dashboard workspace. |
| Intentionally excluded | Live terminal connection in UI, Tier 2/3 real sources, centralized flow claims, options, breadth and orders. |

## 4. Phase 2 — MVP slice A: live read-only Bybit native state

| Required item | Specification |
|---|---|
| Exact deliverables | Long-running read-only MT5 capture; atomic tick/bar archive and watermarks; reconnect/backfill; latest Bybit bid/ask/spread and broker health; live native analytics; explicit session/maintenance states; optional read-only position/account panel only if approved; cached/offline replay fallback. |
| Likely files/modules | MT5 worker/adapters; SQLite capture/health manifests; Parquet writer/compactor; application refresh/reconnect; API `/state`, `/capabilities`, `/sessions`; UI native header/health/session/position feature. |
| Dependencies | Phase 1; stable Phase 0A capability findings; retention/disk/backup settings; explicit account-read decision. |
| Acceptance criteria | Fail closed on wrong server/symbol; capture survives normal disconnect/restart without unreported loss/duplicates; last good state remains accessible but becomes stale; scheduled maintenance is correct; current UI bid/ask matches terminal within measured observation latency; no order API exists. |
| Automated tests | Capture/reconnect/backfill/compaction/idempotency; stale/maintenance/closed state; server/symbol change; disk/write failure; account feature flag/redaction; API/SSE contracts; browser live-to-offline recovery; safety scan. |
| Validation method | Multi-session shadow capture across the owner's trading windows; terminal/UI spot reconciliation; forced disconnect/restart; archive completeness/size report; backup/restore drill. |
| Expected inputs/outputs | Inputs: live Bybit MT5 Tier 1 reads. Outputs: durable native ticks/bars, current state, broker-native analytics, capability/health/session state and optional redacted account/position calculations. |
| Intentionally excluded | Any trade action, Tier 3 analytics, paid data, reference mapping from a real NQ/NDX/QQQ source. |

## 5. Phase 3 — MVP slice B: Tier 2 references and mapping

| Required item | Specification |
|---|---|
| Exact deliverables | Approved delayed/public adapters for NQ/MNQ and NDX/settlements as available; canonical `CME_NQ_FRONT`, `CME_MNQ_FRONT`, `NDX`, `QQQ` identities; front-month roll policy; synchronized observations; robust rolling NQ/NDX basis mapping; QQQ percentage/scaling/regression method if data exists; mapping age/confidence/quality/invalidation; UI native reference and mapped level panels. |
| Likely files/modules | Reference adapters/config; front-month resolver; `packages/mapping/{basis,regression,quality}.py`; mapping SQLite/Parquet schemas; APIs/UI mapping panels; `docs/validation/cross-instrument-mapping.md`. |
| Dependencies | Phase 2; approved Tier 2 sources/terms/delay; NQ/MNQ roll policy; synchronization/mapping parameter approval; sufficient overlapping samples. |
| Acceptance criteria | Tier 2 is never labeled live; source-native levels remain queryable; mapped values include full provenance and invalidate correctly; NQ roll resets basis; QQQ raw point offset is impossible; Bybit native operation continues if references fail. |
| Automated tests | Source-delay/publication contracts; front-month/roll; clock synchronization; robust estimator/outliers; stale/insufficient/dislocation/maintenance invalidation; QQQ regression/percentage and raw-offset rejection; UI three-way native/reference/mapped states. |
| Validation method | Overlap study by Asia/London/New York session; mapping error/dispersion/age distribution; rollover event replay; manual source/target/mapped examples; owner review. |
| Expected inputs/outputs | Inputs: Bybit Tier 1 plus approved Tier 2 reference observations. Outputs: reference-native series, mapping observations, mapped Bybit levels, quality/confidence and validation report. |
| Intentionally excluded | Live CME flow/depth, options, GEX, live breadth and paid sources. |

## 6. Phase 4 — MVP slice C: validation and local release

| Required item | Specification |
|---|---|
| Exact deliverables | Freeze schemas/config/analytics/mapping versions; point-in-time validation and coverage reports; source capability/quality UI; backup/restore; startup/terminal outage/maintenance/roll/mapping/model rollback runbooks; package local release and user guide. |
| Likely files/modules | Validation/model/mapping registry; docs/validation; runbooks; schemas/v1; backup/restore; local package/release workflow. |
| Dependencies | Phases 2-3; approved claims/thresholds; backup target; release toolchain. |
| Acceptance criteria | Every displayed value traces to native source or mapping; Tier/age/session status is correct; restore succeeds; release runs locally without trade permissions; current spike/validation limitations are documented. |
| Automated tests | Look-ahead/placebo; schema compatibility; release transitions; backup/restore; localhost/security; end-to-end terminal disconnect/replay/reference failure/mapping invalidation; performance/accessibility/safety. |
| Validation method | Independent manifest/time review; outage/maintenance/roll drills; owner usability review; p95 local performance and disk-growth report. |
| Expected inputs/outputs | Inputs: frozen Tier 1/2 datasets and releases. Outputs: validated local MVP, reports, backups, runbooks and audit evidence. |
| Intentionally excluded | Public/multi-user deployment, order execution and Tier 3 features. |

## 7. Phase 5 — Production-quality personal version

| Required item | Specification |
|---|---|
| Exact deliverables | Reliable local auto-start/capture; OS secret handling; retention/compaction; scheduled backups/restore checks; logs/health; safe upgrades/rollback; dependency/SBOM process; capacity benchmark. |
| Likely files/modules | `deploy/local/`, service/startup scripts, observability, retention/backup commands, migrations, runbooks, release CI. |
| Dependencies | MVP; approved startup, retention, disk and recovery objectives. |
| Acceptance criteria | Restart/update retains cache/config; secrets/account identifiers do not leak; last-good archive survives failure; resource use is bounded. |
| Automated tests | Install/startup/migration/secret/retention/compaction/restart/soak/backup/upgrade/rollback scans. |
| Validation method | Multi-day soak across sessions/maintenance; failure and recovery drills; resource and archive growth report. |
| Expected inputs/outputs | Inputs: MVP and local OS facilities. Outputs: dependable personal installation and operational evidence. |
| Intentionally excluded | Cloud/HA, public network, multiple users, distributed infrastructure and Tier 3 unless separately approved. |

## 8. Phase 6 — Gold/XAU vertical slice

| Required item | Specification |
|---|---|
| Exact deliverables | Confirm exact Bybit/MT5 XAU symbol and contract metadata; run an equivalent read-only feasibility; add gold sessions/mappings; reuse eligible native analytics/UI; add gold-specific proxy/data caveats and validation. |
| Likely files/modules | XAU config/adapter fixtures, feasibility/validation report, parameter sets, market selector and regression tests. |
| Dependencies | Phase 5; owner symbol; terminal availability; approved references. |
| Acceptance criteria | Broker gold and GC/XAU references remain distinct; metadata is discovered; no spot-volume/centralized-flow mislabel; Nasdaq remains unchanged. |
| Automated tests | Instrument/session/source/mapping/volume semantics plus Nasdaq regressions. |
| Validation method | Terminal/reference sample reconciliation and owner workflow review. |
| Expected inputs/outputs | Inputs: exact XAU instrument and Tier 1/2 sources. Outputs: validated XAU vertical slice. |
| Intentionally excluded | Gold options/order flow without Tier 3. |

## 9. Phase 7 — FX vertical slice

| Required item | Specification |
|---|---|
| Exact deliverables | Select pairs and exact Bybit/MT5 symbols; run read-only feasibility per symbol family; model bid/ask/rollover/24x5 sessions; reuse eligible analytics/UI; validate broker/reference differences. |
| Likely files/modules | FX config/calendars/fixtures/validation, pair parameter sets and selector. |
| Dependencies | Phase 6 or explicit reorder after Phase 5; owner pairs; terminal/source capability. |
| Acceptance criteria | Pair/base/quote and broker semantics are explicit; no global-FX flow claim; prior markets regressions pass. |
| Automated tests | Pair parsing, inverse-rate, timezone/DST/weekend, source divergence and prior-market regressions. |
| Validation method | Terminal/reference comparisons and per-pair walk-forward volatility validation. |
| Expected inputs/outputs | Inputs: selected pairs and sources. Outputs: validated FX vertical slices. |
| Intentionally excluded | Global OTC order flow and automated execution. |

## 10. Unscheduled Tier 3 phases

Each needs its own eight-part phase contract and explicit approval:

1. Licensed live NQ trades/depth for true futures CVD/OFI/liquidity.
2. Live NQ/MNQ, NDX and QQQ options.
3. Surface/IV/skew/OI and then scenario GEX/vanna/charm.
4. Live point-in-time Nasdaq constituent breadth.

## 11. Critical path

```text
Phase 0A Bybit MT5 feasibility/calibration (next)
  -> Phase 1 offline Bybit-native prototype
  -> Phase 2 live read-only Bybit state
  -> Phase 3 Tier 2 references + mapping
  -> Phase 4 validated local MVP
  -> Phase 5 hardening
  -> Phase 6 XAU
  -> Phase 7 FX
  -> separately approved Tier 3 research
```
