# Data Model

Status: proposed logical model; physical DDL belongs to implementation phases  
Initial scope: Bybit TradFi NAS100 cash CFD as primary instrument with explicit Nasdaq analytical proxies

## 1. Design goals

The model must preserve what was known, when it was known, where it came from, and which convention produced each result. It optimizes for point-in-time correctness and replay before raw throughput.

Principles:

- Immutable source records and explicit revisions.
- Separate event time, receipt time, ingestion time, publication time, and trading date.
- Immutable internal identifiers; source/broker symbols are aliases.
- Units and currencies are schema, not tribal knowledge.
- Continuous futures and normalized analytics are derived data, not instruments.
- Raw, curated, and derived layers remain distinguishable.
- Provider-specific optional fields live at the adapter edge or in namespaced metadata, not in every domain table.

## 2. Data layers

| Layer | Purpose | Examples | Primary storage |
|---|---|---|---|
| Raw | Byte/record-faithful provider input plus receipt/provenance | response batch, stream record, source sequence, correction | Parquet/object files + ingestion manifest |
| Curated | Canonical typed records after validation and identity mapping | Nasdaq daily/intraday bar, later XAU or FX bar | SQLite recent/query set; Parquet history |
| Derived | Versioned analytics and model outputs | VWAP, RV, HAR forecast, quality-adjusted risk multiplier | SQLite latest/query set; Parquet history |
| Presentation | API state assembled for a user/as-of request | regime panel payload | cacheable/transient; not source of record |

## 3. Common conventions

### Identity

- IDs are UUIDs or stable generated identifiers. Human/source symbols are never primary keys.
- `instrument_id` identifies one exact source/traded instrument. The primary stable identifier is `BYBIT_TRADFI_NAS100_CFD`; NQ, MNQ, NDX and QQQ use different identifiers.
- `product_id` identifies the economic market family, initially Nasdaq-100, without asserting that linked instruments have identical prices or sessions.
- `series_id` identifies a derived continuous series and its roll/adjustment policy.
- Option contracts have their own `instrument_id` plus option-specific fields.

### Time

- Timestamps are timezone-aware UTC in storage and ISO 8601 UTC in APIs.
- `trading_date` is a date assigned by the versioned market calendar.
- Intervals are half-open `[start, end)` unless an upstream publication explicitly differs.
- `as_of` on a derived record is the maximum information time permitted, not calculation wall-clock time.
- `effective_from`/`effective_to` model bitemporal reference membership; `published_at` controls when that knowledge became usable.

### Numbers and units

- Prices use fixed-precision decimal in durable canonical storage; numerical arrays may use float64 during calculation with tested tolerances.
- Sizes are integer contracts/shares unless source semantics require decimal.
- Volatility API values are decimals (`0.20`, not `20`) and carry an annualization basis.
- Rates are decimals and specify compounding/day-count convention.
- Money carries currency; notional metrics state per-point, per-1%, or absolute units.
- Missing is `null` plus a quality reason; never zero or forward-fill by default.

### Provenance columns

Curated and derived records include, directly or through a run manifest:

```text
source_id, source_record_id/source_sequence, ingestion_run_id,
schema_version, revision, ts_event, ts_received?, ts_ingested,
as_of/published_at?, quality_status, quality_flags[]
```

Derived records additionally identify `analytic_definition_id`, `analytic_version`, `parameter_set_id`, `input_watermark`, and `model_run_id` when applicable.

## 4. Reference entities

### `data_source`

| Field | Type/convention | Notes |
|---|---|---|
| `source_id` | ID | Immutable |
| `name` | text | Provider/exchange/fixture name |
| `source_class` | enum | `exchange`, `vendor`, `broker`, `public`, `fixture`, `synthetic` |
| `license_ref` | text | Link/id for approved agreement; no secrets |
| `entitlement_scope` | structured metadata | display/export/storage restrictions |
| `capability_tier` | enum | `tier1_broker`, `tier2_public_delayed`, `tier3_licensed_live`, `fixture`, `synthetic` |
| `terms_checked_at` | timestamp | Free terms can change and require periodic review |
| `quota_policy` | structured metadata | Request limits, reset cadence, and backoff policy |
| `active_from`, `active_to` | timestamp | Contract/config lifecycle |

### `venue`

MIC/exchange identity, timezone, and source-specific codes. Venue is distinct from data vendor.

### `product`

| Field | Notes |
|---|---|
| `product_id`, `venue_id` | Identity |
| `asset_class` | `equity_index_cfd` for the primary product; exact classes for futures/index/ETF/options references |
| `root_symbol` | Native root, e.g. `NAS100`, `NQ`, `MNQ`, `NDX`, `QQQ` |
| `name`, `currency` | Display/economic identity |
| `contract_multiplier`, `tick_size`, `tick_value` | Effective-dated if needed |

### `instrument`

| Field | Notes |
|---|---|
| `instrument_id`, `product_id` | Identity |
| `instrument_type` | future, option, index, equity, broker CFD, commodity spot, FX spot, derived series |
| `listed_at`, `last_trade_at`, `expires_at` | Contract lifecycle |
| `contract_month` | Futures identity |
| `price_scale`, `min_price_increment`, `multiplier`, `currency` | Trading conventions |
| `calendar_id` | Applicable versioned calendar |
| `status` | pending, active, expired, delisted |

### `instrument_alias`

Maps `(source_id, provider_symbol, server?, effective interval)` to one `instrument_id`. `Bybit-Live-6` + `NAS100` maps to `BYBIT_TRADFI_NAS100_CFD`. Any `VANTAGE:NAS100` alias is not a valid alias for this target. NQ, MNQ, NDX, QQQ and Bybit NAS100 never collapse to one identifier.

### `instrument_relationship`

Links, without equating, a traded/broker instrument to a reference or proxy:

```text
from_instrument_id, to_instrument_id, relationship_type,
effective_from, effective_to, session_overlap, price_transform?, notes
```

Initial relationship types include `primary_broker_instrument`, `futures_analytical_proxy_for`, `cash_index_reference_for`, `etf_proxy_for`, `option_underlier_for`, and `constituent_of`. Any price transform or basis adjustment is a separate versioned mapping definition/observation.

### `broker_instrument_spec`

Discovered, effective-dated MT5 metadata:

```text
instrument_id, server, mt5_symbol, display_description,
contract_size, point, trade_tick_size, trade_tick_value?, digits,
volume_min, volume_max, volume_step, currency_base?, currency_profit?,
currency_margin?, trade_calc_mode?, filling_mode?, order_mode?,
session_metadata?, discovered_at, terminal_build?, raw_symbol_info_hash
```

Unknown fields remain null. No guessed contract/lot default may drive calculations.

### `market_calendar` and `session_template`

Versioned timezone, weekly schedule, breaks, holidays, early closes, and trading-date assignment. A generated `trading_session` records actual UTC boundaries and state: `asia`, `london`, `new_york_pre`, `new_york_regular`, `new_york_post`, `broker_maintenance`, `exchange_maintenance`, or `closed`. Preserve calibrated Bybit server-time offset evidence.

### `continuous_series_policy`

Names the input contracts, roll trigger, roll timestamp, adjustment method (`none`, `difference`, `ratio`), and version. The prototype may display a dated contract; multi-contract trend/HAR must declare a policy before use.

## 5. Market event entities

### `trade`

Natural dedupe key is provider/source identity plus source record/sequence and revision, never timestamp alone.

```text
instrument_id, ts_event, ts_received?, source_sequence?,
price, size, trade_id?, aggressor_side?, aggressor_method?,
conditions[], correction_action?, corrects_record_id?, trading_date
```

`aggressor_side` may be `buy`, `sell`, `unknown`; `aggressor_method` states `provider`, `quote_test`, `tick_rule`, or another versioned classifier. Unknown trades do not silently enter signed-flow metrics.

### `quote_top`

```text
instrument_id, ts_event, ts_observed, source_sequence?,
bid_price, bid_size?, ask_price, ask_size?, last_price?,
broker_tick_volume?, broker_real_volume?, flags[], trading_date,
capture_run_id, server_time_raw?
```

For Bybit, bid and ask are archived live. Crossed/locked/stale states are retained with quality flags. Broker volume fields retain native names/semantics and never imply centralized exchange volume.

### `bar`

```text
instrument_id, interval, interval_start, interval_end, trading_date,
open, high, low, close, volume, trade_count?, vwap?,
construction_method, price_semantics, volume_semantics,
completeness_status
```

`construction_method` distinguishes MT5/provider bars from internally aggregated bars and identifies eligibility rules. MT5 historical candles default to `price_semantics=bid_based_unverified`. Bars are unique by instrument, interval, start, source/method, and revision.

### `depth_snapshot`

Source-scoped bid/ask levels, prices, sizes, observation time and depth capability. Bybit depth is populated only if the MT5 terminal actually exposes it and is labeled `broker_depth`; it never satisfies a CME centralized-depth requirement.

## 6. Options and positioning entities

These entities are Tier 3 future research and enter only after an approved licensed options-data gate.

### `option_contract`

Extends `instrument` with:

```text
underlying_instrument_id or underlying_product_id,
expiry_at, last_trade_at, strike, option_type,
exercise_style, settlement_style, settlement_time,
multiplier, deliverable, expiry_class, contract_adjustment_id?
```

Exercise, settlement, and expiry labels are explicit. Options and underlier proxies cannot share conventions merely because their economic exposure is related.

### `option_quote`

```text
option_instrument_id, ts_event, bid_price, bid_size,
ask_price, ask_size, exchange?, nbbo_status?, underlying_mark_id?,
quote_conditions[], source_sequence?
```

Internally calculated IV/Greeks are separate derived records. Provider Greeks may be stored in `provider_analytic` with methodology/source fields.

### `open_interest`

```text
instrument_id, position_date, published_at, open_interest,
preliminary_status, revision, source_id
```

`position_date` is the state measured by clearing; `published_at` is when the system may first use it. `oi_change` is derived from two compatible observations.

### `curve_observation`

Rates/dividend/forward inputs with curve name, tenor/date, value, units, day count, compounding, effective time, publication time, and source. A pricing run references an immutable curve snapshot.

### `constituent_membership`

```text
index_product_id, constituent_instrument_id,
effective_from, effective_to, published_at,
weight?, weight_as_of?, source_id
```

Historical breadth queries select membership both effective and known at the evaluation time.

### `positioning_observation` (future)

CFTC market code, report type, position date, publication time, participant category, long/short/spreading values, units, and revision.

## 7. Mapping, capability, and optional account entities

### `mapping_definition`

```text
mapping_definition_id, source_instrument_id, target_instrument_id,
method, version, synchronization_tolerance, lookback,
minimum_matched_samples, robust_estimator?, stale_after,
dislocation_threshold?, rollover_policy?, parameters,
effective_from, effective_to, approval_status
```

Allowed method families include `robust_point_basis`, `percentage_return`, `affine_scaling`, and `rolling_regression`. A mapping with source `QQQ` and method `raw_point_offset` is invalid.

### `mapping_observation`

```text
mapping_observation_id, mapping_definition_id,
source_instrument_id, target_instrument_id,
source_level, source_level_type, source_ts,
target_mid_at_mapping, target_ts, synchronized_at,
coefficient_or_basis, mapped_level, calculated_at,
window_start, window_end, matched_sample_count,
dispersion?, age_ms, confidence, quality_status,
quality_flags[], invalidation_reason?, input_watermark
```

Native source level, coefficient and mapped result remain separately queryable. An invalid mapping never supplies `mapped_level` as a current usable value.

### `data_capability`

```text
source_id, instrument_id, capability,
tier, status, verified_at, fields_available,
cadence, observed_delay, history_start?, history_end?,
volume_semantics?, depth_semantics?, limitations[], evidence_ref
```

Capabilities include native bid/ask, ticks, bars, broker tick volume, real volume, broker depth, centralized trades, centralized depth, options quotes, OI, and point-in-time constituent breadth.

### `source_health_interval`

```text
source_id, instrument_id, interval_start, interval_end,
state, session_state, expected_cadence?, observed_cadence?,
last_event_at?, gap_classification, evidence_ref?
```

`state` distinguishes healthy, delayed, stale, disconnected, maintenance, closed and unavailable. Scheduled maintenance is not a failure.

### `account_snapshot` and `position_snapshot` (optional, sensitive)

Read-only snapshots exist only when explicitly enabled. Store the smallest fields needed for informational calculations, attach capture time/account-mode metadata, and never include credentials. Redact account identifiers in fixtures/logs. These entities have no write/order relationship.

## 8. Operational and quality entities

### `capture_run` and `tick_partition_manifest`

```text
capture_run_id, terminal_identity_hash, server, instrument_id,
started_at, completed_at?, status, first_event_at?, last_event_at?,
ticks_observed, ticks_accepted, duplicates, gaps, reconnects,
schema_version, code_version, error_summary?

partition_id, capture_run_id, instrument_id, partition_key,
temporary_uri?, final_uri, first_event_at, last_event_at,
row_count, min_bid, max_ask, checksum, committed_at,
compaction_generation?, quality_status, gap_refs[]
```

A manifest becomes visible only after the Parquet file is atomically committed. Partition policy is selected from measured tick/file rates.

### `ingestion_run`

```text
ingestion_run_id, source_id, dataset, requested_window,
started_at, completed_at, status, source_watermark,
records_read, inserted, duplicate, corrected, rejected,
raw_manifest_uri, schema_version, error_summary
```

### `quality_issue`

```text
quality_issue_id, dataset, instrument_id?, interval,
rule_id, severity, status, first_seen, last_seen,
affected_count, sample_record_refs[], resolution?
```

Severity levels: `info`, `degraded`, `blocking`. Blocking input prevents dependent state publication; degraded input publishes only when the analytic defines that behavior.

### `dataset_watermark`

Latest contiguous event time, latest received record, latest publication date, completeness estimate, current freshness status, observed delay, last successful refresh, cache age, and quota status per dataset/instrument/source.

### `configuration_release`

Immutable versioned instrument/calendar/analytic configuration plus hash, approval identity, effective time, and superseded release.

## 9. Analytic entities

### `analytic_definition`

Stable name, semantic description, formula/spec reference, output schema/units, required inputs, quality policy, and owner.

### `parameter_set`

Immutable typed parameter JSON plus hash, training/selection rationale, approval state, and applicable instrument/session scope.

### `analytic_observation`

Logical long-form record:

```text
instrument_id/product_id, analytic_definition_id, analytic_version,
parameter_set_id, ts_event or interval, trading_date, horizon,
value_numeric/value_json, unit, as_of, calculated_at,
input_watermark, quality_status, quality_flags[], model_run_id?
```

High-volume series may use typed physical tables/Parquet schemas rather than one generic SQL EAV table. The logical fields above remain mandatory.

### `model_run`

```text
model_run_id, model_definition, code_version, parameter_set_id,
training_as_of, training_window, validation_window?, test_window?,
input_manifest, random_seed?, started_at, completed_at, status,
metrics, artifact_uri, release_status
```

### `market_state_snapshot`

An API-oriented, auditable snapshot referencing—not duplicating without lineage—the component observations:

```text
instrument_id, ts_event, as_of, state_schema_version,
trend_refs, volatility_refs, structure_refs, flow_refs,
risk_ref, direction?, confidence?, quality_status,
explanation_components[]
```

Direction, confidence, and quality are distinct fields. No opaque scalar is sufficient.

## 10. API contract examples

Conceptual latest-state envelope:

```json
{
  "schema_version": "v1",
  "instrument_id": "BYBIT_TRADFI_NAS100_CFD",
  "display_symbol": "NAS100",
  "display_description": "NAS100 Cash",
  "source": "Bybit TradFi MT5",
  "server": "Bybit-Live-6",
  "trading_date": "2026-07-10",
  "ts_event": "2026-07-10T18:30:00Z",
  "as_of": "2026-07-10T18:30:01Z",
  "freshness": {"status": "fresh", "lag_ms": 1000},
  "quality": {"status": "ok", "flags": []},
  "components": [
    {
      "name": "native_mid",
      "value": 21500.25,
      "unit": "index_points",
      "classification": "native",
      "capability_tier": "tier1_broker",
      "analytic_version": "...",
      "input_watermark": "..."
    }
  ]
}
```

The real schema will be generated and versioned. Arbitrary provider fields and secrets are prohibited.

## 11. Validation rules and invariants

- For a valid quote, `bid_price <= ask_price`; violations are retained but quality-blocked for midpoint analytics.
- `BYBIT_TRADFI_NAS100_CFD` records must originate from the verified `Bybit-Live-6` + `NAS100` alias effective at capture time.
- Historical MT5 bars remain `bid_based_unverified` until a versioned evidence decision changes them.
- Broker tick volume never satisfies a centralized-volume capability.
- For a valid bar, `low <= min(open, close) <= max(open, close) <= high`, and volume is nonnegative.
- Trade and quote sequences cannot move backward within a declared source partition without an out-of-order flag.
- Bar volume aggregated from eligible trades equals the sum of those trades within the declared tolerance/rules.
- Session VWAP lies between eligible session trade low/high when volume is positive.
- A derived record's `as_of` is not earlier than its latest permitted input and no input has publication time after `as_of`.
- OI cannot be joined as same-day live information before `published_at`.
- Continuous-series results always expose policy/version and are not returned as executable instruments.
- A valid mapping has distinct source/target instruments, synchronized inputs, a non-stale coefficient, sufficient samples and no active rollover/dislocation invalidation.
- QQQ mappings cannot use raw point offsets.
- Breadth state outside applicable equity sessions is `closed` or `unavailable`, never fresh carried-forward.
- `broker_maintenance` and `exchange_maintenance` health intervals are not classified as source failures.
- Re-ingesting the same immutable batch is idempotent.
- A correction changes curated latest-known queries but does not erase the original raw record.

## 12. Retention and source-terms policy

Retention is source- and terms-specific. Before ingestion, each dataset must have a recorded policy for:

- raw and derived retention duration;
- local/cloud storage permission;
- historical replay/research permission;
- number and professional status of users/devices;
- display, export, screenshot, and redistribution rights;
- attribution, API-key, automation, cache, and third-party series restrictions;
- deletion/termination obligations.

Synthetic fixtures and hand-created golden cases are preferred in the repository. Source recordings with restrictive terms remain in a local private store and CI accesses them only when permitted.

## 13. Schema evolution

- External/API schemas use explicit major versions.
- Database changes use forward migrations plus a tested rollback or roll-forward recovery plan.
- Additive nullable fields are preferred; changing units/meaning creates a new field or analytic version.
- Provider schema changes fail visibly at contract validation; unknown critical fields/conditions do not pass silently.
- Backfills record source and code/config version and never masquerade as results calculated in real time.
