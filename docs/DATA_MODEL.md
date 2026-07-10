# Data Model

Status: proposed logical model; physical DDL belongs to implementation phases  
Initial scope: ES vertical slice, extensible to S&P breadth and SPX options

## 1. Design goals

The model must preserve what was known, when it was known, where it came from, and which convention produced each result. It optimizes for point-in-time correctness and replay before raw throughput.

Principles:

- Immutable source records and explicit revisions.
- Separate event time, receipt time, ingestion time, publication time, and trading date.
- Immutable internal identifiers; provider symbols are aliases.
- Units and currencies are schema, not tribal knowledge.
- Continuous futures and normalized analytics are derived data, not instruments.
- Raw, curated, and derived layers remain distinguishable.
- Provider-specific optional fields live at the adapter edge or in namespaced metadata, not in every domain table.

## 2. Data layers

| Layer | Purpose | Examples | Primary storage |
|---|---|---|---|
| Raw | Byte/record-faithful provider input plus receipt/provenance | response batch, stream record, source sequence, correction | Parquet/object files + ingestion manifest |
| Curated | Canonical typed records after validation and identity mapping | ES trade, quote, one-minute bar, daily OI | PostgreSQL recent/query set; Parquet history |
| Derived | Versioned analytics and model outputs | VWAP, RV, HAR forecast, quality-adjusted risk multiplier | PostgreSQL latest/query set; Parquet history |
| Presentation | API state assembled for a user/as-of request | regime panel payload | cacheable/transient; not source of record |

## 3. Common conventions

### Identity

- IDs are UUIDs or stable generated identifiers. Human/vendor symbols are never primary keys.
- `instrument_id` identifies a dated tradable contract such as a specific ES future.
- `product_id` identifies the economic product ES.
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
| `active_from`, `active_to` | timestamp | Contract/config lifecycle |

### `venue`

MIC/exchange identity, timezone, and source-specific codes. Venue is distinct from data vendor.

### `product`

| Field | Notes |
|---|---|
| `product_id`, `venue_id` | Identity |
| `asset_class` | Initially `equity_index_future` |
| `root_symbol` | Canonical root, e.g. ES |
| `name`, `currency` | Display/economic identity |
| `contract_multiplier`, `tick_size`, `tick_value` | Effective-dated if needed |

### `instrument`

| Field | Notes |
|---|---|
| `instrument_id`, `product_id` | Identity |
| `instrument_type` | future, option, index, equity, FX spot, derived series |
| `listed_at`, `last_trade_at`, `expires_at` | Contract lifecycle |
| `contract_month` | Futures identity |
| `price_scale`, `min_price_increment`, `multiplier`, `currency` | Trading conventions |
| `calendar_id` | Applicable versioned calendar |
| `status` | pending, active, expired, delisted |

### `instrument_alias`

Maps `(source_id, provider_symbol, effective interval)` to one `instrument_id`. Ambiguous mappings are ingestion errors.

### `market_calendar` and `session_template`

Versioned timezone, weekly schedule, breaks, holidays, early closes, and trading-date assignment. A generated `trading_session` records actual UTC boundaries used by calculations.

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
instrument_id, ts_event, source_sequence?, bid_price, bid_size,
ask_price, ask_size, quote_conditions[], trading_date
```

Crossed/locked/stale states are retained with quality flags and excluded according to the consuming analytic specification.

### `bar`

```text
instrument_id, interval, interval_start, interval_end, trading_date,
open, high, low, close, volume, trade_count?, vwap?,
construction_method, completeness_status
```

`construction_method` distinguishes provider bars from internally aggregated bars and identifies eligibility rules. Bars are unique by instrument, interval, start, source/method, and revision.

### `depth_event` (future)

Order/MBO or price-level/MBP changes with action, side, level/order identity, price, size, sequence. It is not an MVP table; a full-depth adapter requires its own reconstruction specification.

## 6. Options and positioning entities

These entities enter only after the options data gate.

### `option_contract`

Extends `instrument` with:

```text
underlying_instrument_id or underlying_product_id,
expiry_at, last_trade_at, strike, option_type,
exercise_style, settlement_style, settlement_time,
multiplier, deliverable, expiry_class, contract_adjustment_id?
```

AM/PM settlement and daily/weekly/monthly expiry labels are explicit. SPX and SPY contracts cannot share conventions merely because their economic exposure is related.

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

## 7. Operational and quality entities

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

Latest contiguous event time, latest received record, latest publication date, completeness estimate, and current freshness status per dataset/instrument/source.

### `configuration_release`

Immutable versioned instrument/calendar/analytic configuration plus hash, approval identity, effective time, and superseded release.

## 8. Analytic entities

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

## 9. API contract examples

Conceptual latest-state envelope:

```json
{
  "schema_version": "v1",
  "instrument_id": "...",
  "display_symbol": "ESU6",
  "trading_date": "2026-07-10",
  "ts_event": "2026-07-10T18:30:00Z",
  "as_of": "2026-07-10T18:30:01Z",
  "freshness": {"status": "fresh", "lag_ms": 1000},
  "quality": {"status": "ok", "flags": []},
  "components": [
    {
      "name": "session_vwap",
      "value": 6300.25,
      "unit": "index_points",
      "classification": "derived",
      "analytic_version": "...",
      "input_watermark": "..."
    }
  ]
}
```

The real schema will be generated and versioned. Arbitrary provider fields and secrets are prohibited.

## 10. Validation rules and invariants

- For a valid quote, `bid_price <= ask_price`; violations are retained but quality-blocked for midpoint analytics.
- For a valid bar, `low <= min(open, close) <= max(open, close) <= high`, and volume is nonnegative.
- Trade and quote sequences cannot move backward within a declared source partition without an out-of-order flag.
- Bar volume aggregated from eligible trades equals the sum of those trades within the declared tolerance/rules.
- Session VWAP lies between eligible session trade low/high when volume is positive.
- A derived record's `as_of` is not earlier than its latest permitted input and no input has publication time after `as_of`.
- OI cannot be joined as same-day live information before `published_at`.
- Continuous-series results always expose policy/version and are not returned as executable instruments.
- Re-ingesting the same immutable batch is idempotent.
- A correction changes curated latest-known queries but does not erase the original raw record.

## 11. Retention and licensing policy

Retention is provider- and agreement-specific. Before ingestion, each dataset must have a recorded policy for:

- raw and derived retention duration;
- local/cloud storage permission;
- historical replay/research permission;
- number and professional status of users/devices;
- display, export, screenshot, and redistribution rights;
- whether derived values trigger an exchange derived-data license;
- deletion/termination obligations.

Synthetic fixtures and hand-created golden cases are preferred in the repository. Licensed recordings remain in an approved private store and CI accesses them only if the agreement allows it.

## 12. Schema evolution

- External/API schemas use explicit major versions.
- Database changes use forward migrations plus a tested rollback or roll-forward recovery plan.
- Additive nullable fields are preferred; changing units/meaning creates a new field or analytic version.
- Provider schema changes fail visibly at contract validation; unknown critical fields/conditions do not pass silently.
- Backfills record source and code/config version and never masquerade as results calculated in real time.
