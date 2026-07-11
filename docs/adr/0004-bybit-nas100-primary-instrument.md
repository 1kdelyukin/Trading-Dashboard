# ADR 0004: Bybit TradFi NAS100 CFD Is the Primary Instrument

Status: accepted  
Date: 2026-07-10  
Decision owner: repository owner

## Context

The prior plan used NQ as a provisional target because the exact NAS instrument was unknown. The owner identified the actual instrument: Bybit TradFi through MetaTrader 5, server `Bybit-Live-6`, symbol `NAS100`, description `NAS100 Cash`, cash CFD.

## Decision

Use canonical identifier `BYBIT_TRADFI_NAS100_CFD` as primary displayed/traded price, spread, broker session, health and informational position-calculation instrument. Use the official MT5 Python terminal integration against the already authenticated local terminal in read-only mode.

Vantage/`VANTAGE:NAS100` and TradingView are not primary data sources. NQ/MNQ, NDX, QQQ, options and constituents remain separately identified analytical references.

The application has no `order_send`, order creation, modification, cancellation or execution port.

## Consequences

- The next implementation phase is the Bybit MT5 feasibility/calibration spike.
- Contract, tick, lot, candle, volume, depth, timezone, session and history semantics are discovered rather than assumed.
- Live bid/ask ticks are archived because historical ask availability is uncertain.
- Read-only account/position data is disabled by default and needs explicit approval.

## Revisit trigger

Revisit only if the owner changes the primary broker/server/symbol or Bybit materially changes the instrument/feed.
