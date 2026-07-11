# Bybit MT5 Feasibility and Calibration Report

Status: planned — spike not executed
Primary target: `BYBIT_TRADFI_NAS100_CFD`
Expected terminal server: `Bybit-Live-6`
Expected MT5 symbol/description: `NAS100` / `NAS100 Cash`

> This file is the required report template for Phase 0A. Blank or `TBD after measurement` fields are deliberately not claims. Populate only from read-only observations against the owner's locally running authenticated Bybit MT5 terminal.

## 1. Executive result

| Item | Observed result | Evidence |
|---|---|---|
| Terminal connection | TBD after measurement | |
| Server identity equals `Bybit-Live-6` | TBD | |
| Exact symbol uniquely discovered | TBD | |
| Safe read-only spike outcome | TBD | |
| Recommended capability classification | TBD | |
| Blocking findings | TBD | |

## 2. Safety attestation

- [ ] No `order_send` call or wrapper exists.
- [ ] No order creation, modification or cancellation function exists.
- [ ] No automated-execution port/interface exists.
- [ ] Live test changed no order, position, account or terminal state.
- [ ] Account/position reads remained disabled, or explicit owner approval/evidence is recorded.
- [ ] Fixtures/logs/report contain no credential, account number or sensitive identifier.

## 3. Terminal identity

| Field | Observed value | Evidence/time |
|---|---|---|
| Terminal path/build | TBD | |
| Company/name | TBD | |
| Server | TBD; must equal `Bybit-Live-6` | |
| Connected state | TBD | |
| Account mode where discoverable | TBD/redacted | |
| Terminal timezone behavior | TBD | |

## 4. Symbol discovery and metadata

| Field | Observed value | Notes/evidence |
|---|---|---|
| Canonical ID | `BYBIT_TRADFI_NAS100_CFD` | Required target |
| MT5 symbol | Expected `NAS100`; verify | |
| Display description | Expected `NAS100 Cash`; verify | |
| Instrument type | Expected cash CFD; verify | |
| Contract size | TBD | |
| Point | TBD | |
| Trade tick size | TBD | |
| Tick value / profit / loss variants | TBD | |
| Digits | TBD | |
| Minimum lot | TBD | |
| Maximum lot | TBD | |
| Lot step | TBD | |
| Base/profit/margin currency | TBD | |
| Calculation mode | TBD | |
| Trade/order/filling modes | TBD; report only, do not trade | |
| Trading/session metadata | TBD | |
| Full `symbol_info` evidence artifact/hash | TBD | Raw artifact stays local/redacted |

## 5. Current bid/ask behavior

| Metric | Observed result | Window/evidence |
|---|---|---|
| Current bid | TBD | |
| Current ask | TBD | |
| Spread points/bps | TBD | |
| Timestamp resolution | TBD | |
| Tick flags/last field behavior | TBD | |
| Zero/crossed/stale quote behavior | TBD | |
| Tick update frequency distribution | TBD | Include sample size/session |
| Observation latency caveat | TBD | |

## 6. Historical ticks

| Item | Observed result | Evidence |
|---|---|---|
| Earliest accessible tick | TBD | |
| Request/return time boundaries | TBD | |
| Maximum practical request window | TBD | |
| Bid history | TBD | |
| Ask history | TBD | |
| Last-price history | TBD | |
| Duplicate/out-of-order behavior | TBD | |
| Tick flags/volume fields | TBD | |
| History gaps/limits | TBD | |

## 7. Historical bars

| Item | Observed result | Evidence |
|---|---|---|
| Supported timeframes tested | TBD | |
| Earliest/latest accessible bar | TBD | |
| Requested vs returned bounds | TBD | |
| Candle price semantics | Default `bid_based_unverified`; validate | |
| Tick volume availability/meaning | TBD | Never call centralized volume |
| Real volume availability/meaning | TBD | |
| Spread field availability | TBD | |
| Missing/duplicate bars | TBD | |
| History limits | TBD | |

## 8. Market depth

| Item | Observed result | Evidence |
|---|---|---|
| Subscription succeeds read-only | TBD | |
| Levels/sides/sizes exposed | TBD | |
| Update cadence | TBD | |
| Semantics known | TBD | Always label broker depth |
| Capability decision | `available`, `degraded`, `unknown` or `unavailable` | |

## 9. Server time, sessions and maintenance

| Item | Observed result | Evidence |
|---|---|---|
| Server offset relative to UTC | TBD | Include observation dates/DST caveat |
| America/Toronto rendering | TBD | |
| America/New_York rendering | TBD | |
| Asia session behavior | TBD | |
| London session behavior | TBD | |
| New York pre-market | TBD | |
| New York regular cash | TBD | |
| New York post-market | TBD | |
| Broker maintenance gaps | TBD | Expected, not failure |
| Exchange maintenance/closed | TBD | |
| Proposed versioned calendar | TBD | Requires owner approval |

## 10. Live tick archive

| Item | Observed result | Evidence |
|---|---|---|
| Capture duration/session | TBD | |
| Accepted tick count | TBD | |
| Schema version | TBD | |
| Partition policy/resulting sizes | TBD | Measure before selecting hourly/daily |
| Atomic manifest/checksum | TBD | |
| DuckDB readback | TBD | |
| Gap/duplicate counts | TBD | |
| Disk rate estimate | TBD bytes/day | |
| Retention recommendation | TBD | |

## 11. Reconnect and backfill

| Item | Observed result | Evidence |
|---|---|---|
| Disconnect method (non-mutating) | TBD | |
| Reconnect time | TBD | |
| Gap detected | TBD | |
| Historical backfill available | TBD | |
| Deduplication result | TBD | |
| Irrecoverable gap handling | TBD | |
| State transition behavior | TBD | disconnected/maintenance/stale/recovered |

## 12. Recorded fixtures and tests

| Artifact/test | Result/path | Redaction/provenance |
|---|---|---|
| Symbol metadata fixture | TBD | |
| Current tick fixture | TBD | |
| Historical ticks fixture | TBD | |
| Bars fixture | TBD | |
| Depth fixture or unavailable case | TBD | |
| Reconnect sequence fixture | TBD | |
| Safety tests | TBD | |
| Contract/archive tests | TBD | |
| Commands and versions | TBD | |

## 13. Preliminary mapping interface

No paid/live CME source is integrated in this spike. Record only synthetic-test results:

| Test | Expected | Result |
|---|---|---|
| Robust point-basis recovery | Recover known median basis | TBD |
| Outlier resistance | Basis stable within tolerance | TBD |
| Stale input | Mapping unavailable | TBD |
| Insufficient synchronized samples | Mapping unavailable | TBD |
| Abnormal dislocation | Mapping invalidated | TBD |
| NQ rollover | Basis reset/invalidated | TBD |
| QQQ raw point offset | Schema/test rejection | TBD |
| QQQ scaling/regression synthetic recovery | Recover known parameters | TBD |

## 14. Capability matrix

| Feature | Bybit Tier 1 observed status | Honest product treatment |
|---|---|---|
| Native bid/ask/spread | TBD | |
| Live/historical ticks | TBD | |
| Historical bars | TBD | |
| Broker tick volume | TBD | Broker-only label |
| Real volume | TBD | |
| Broker market depth | TBD | Broker-depth label only |
| RV/trend/session levels | TBD | Depends on history/semantics |
| Broker quote pressure | TBD | Proxy name only |
| Contract/position calculations | TBD | Fail closed on incomplete metadata |
| Read-only positions/account | Disabled by default / TBD if approved | Sensitive/local |

## 15. Features requiring other instruments or tiers

| Feature | Required source/instrument |
|---|---|
| Centralized futures volume/VWAP | Qualifying NQ/MNQ trades |
| True futures CVD/OFI/depth/liquidity | Tier 3 live NQ/MNQ trades/book |
| Cash index reference | NDX |
| ETF volume/activity | QQQ |
| NQ/MNQ options | Their exact futures/options data |
| NDX options | NDX chain/reference |
| QQQ options | QQQ chain/reference |
| Live breadth | Point-in-time constituents/weights/live prices |
| IV surfaces/GEX/vanna/charm | Qualified Tier 3 options/reference/OI inputs and scenario model |

## 16. Final recommendation and owner sign-off

| Decision | Recommendation/evidence | Owner approval |
|---|---|---|
| Proceed to offline prototype | TBD | |
| Approved symbol metadata/config | TBD | |
| Approved server timezone/calendar | TBD | |
| Approved candle/volume semantics | TBD | |
| Approved retention/partition policy | TBD | |
| Approved account/position read setting | Default disabled / TBD | |
| Known blockers/deferred capabilities | TBD | |
