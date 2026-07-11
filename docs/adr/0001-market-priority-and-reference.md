# ADR 0001: Market Priority and Provisional Nasdaq Reference

Status: superseded by ADR 0004  
Date: 2026-07-10  
Decision owner: repository owner

## Context

The original architecture selected ES as the first vertical slice. The owner clarified that the actual trading priority is Nasdaq first, gold/XAU second, and FX third. “NAS” is not yet mapped to an exact instrument and may refer to NQ/MNQ futures, NDX, a NAS100 CFD, or a broker-specific symbol.

## Decision

Build the first vertical slice for the Nasdaq-100 market. Use dated NQ futures as the provisional standardized reference for architecture and conventions, but do not silently equate NQ, NDX, QQQ, or a NAS100 CFD. Confirm the exact traded instrument before Phase 0 configuration is accepted.

After the Nasdaq MVP and local hardening, implement one gold/XAU vertical slice, then selected FX pairs.

## Consequences

- ES/S&P-specific production slices are removed from the scheduled roadmap.
- Instrument relationships and source/broker mappings are first-class data.
- Each market has independent calendars, sessions, source semantics, parameters, tests, and validation.
- The exact NAS, XAU, and FX broker symbols remain owner inputs, not implementation guesses.

## Supersession

The owner subsequently identified the exact traded instrument as Bybit TradFi `NAS100 Cash` through MT5. NQ is now an analytical proxy, not the primary target. See ADR 0004.

## Revisit trigger

Revisit if the owner changes market priority or confirms a primary instrument whose data/session requirements invalidate NQ as a useful reference.
