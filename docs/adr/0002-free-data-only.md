# ADR 0002: No-Cost Data Sources Only

Status: superseded by ADR 0005  
Date: 2026-07-10  
Decision owner: repository owner

## Context

The research document assumes a path from retail subscriptions to professional and direct feeds. The owner requires that the personal tool use only free information and sources.

## Decision

Use only zero-subscription-cost APIs/files, user-supplied exports, and synthetic/redistributable fixtures. Do not require a paid plan, exchange subscription, or paid fallback. Every source adapter must expose its actual cadence, delay, quota, cache age and limitations, and must have a CSV/offline path.

Personal use does not waive source terms. Automated access, caching, attribution, API keys, third-party series rights, and request limits must still be reviewed and respected.

## Consequences

- Daily/end-of-day data is a valid MVP mode.
- Intraday features are capability-gated and hidden when coverage is incomplete.
- CVD, OFI, order-book, reliable options, breadth and dealer-position analytics are unscheduled.
- Local caching and manual CSV import are core product features.
- A source-plan change cannot silently force a paid upgrade; the adapter degrades or is replaced.

## Supersession

The architecture now distinguishes Tier 1 data from the owner's Bybit MT5 account, Tier 2 public/delayed data and Tier 3 licensed future data. Tier 3 still requires explicit approval. See ADR 0005.

## Revisit trigger

Only an explicit owner decision to fund data may add a paid source or restore paid-data-dependent features to the roadmap.
