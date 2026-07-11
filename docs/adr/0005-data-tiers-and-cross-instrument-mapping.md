# ADR 0005: Data Tiers and Cross-Instrument Mapping

Status: accepted  
Date: 2026-07-10  
Decision owner: repository owner

## Context

The Bybit cash CFD is the execution/price coordinate, while centralized futures, cash index, ETF, options and constituents provide different analytical evidence. Their prices, timestamps, sessions, volume and liquidity are not identical.

## Decision

Adopt three capability tiers:

- Tier 1: Bybit MT5 native broker data.
- Tier 2: public/delayed reference data.
- Tier 3: licensed live futures/options/breadth data, future and separately approved.

`CME_NQ_FRONT` is the primary all-session analytical proxy; NDX is the cash-index/options reference; QQQ is the ETF cash-session/options reference; constituents supply session-valid breadth.

Comparable index-point levels map into Bybit coordinates through synchronized robust rolling basis. QQQ uses percentage/scaling/rolling-regression mapping, never raw point offset. Native, reference-native and mapped values remain semantically distinct and mappings expose age, coefficient, confidence and quality.

## Consequences

- Bybit tick volume is never centralized volume.
- Tier 2 delayed data is never live.
- CVD/OFI/depth/options/GEX/live breadth remain unavailable until their minimum tier is active.
- Futures rollover, staleness and abnormal dislocation invalidate mapping.
- The Bybit-native core remains available when reference sources fail.

## Revisit trigger

Revisit when a Tier 3 source is proposed, mapping validation shows unacceptable error, or the primary/reference instruments change materially.
