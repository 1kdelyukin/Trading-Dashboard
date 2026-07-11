# ADR 0003: Single-User, Local, Information-Only Product

Status: accepted  
Date: 2026-07-10  
Decision owner: repository owner

## Context

The long-term research discusses alerts, execution workflows, systematic signal storage, and institutional operations. The owner is the only intended user and does not want the tool to place trades.

## Decision

Build a local-first, single-user information and research tool. It may read market data from the owner's already authenticated local MT5 terminal and calculate informational entry, stop, contract and position values. Optional positions/account reads require explicit enablement. It has no order routing, autonomous execution, public hosting, or multi-user administration. Local services bind to loopback by default and require no application login.

## Consequences

- Authentication, SSO, public TLS, user roles and cloud high availability are outside current scope.
- API keys remain protected local secrets even though there is one user.
- Risk and position outputs are informational calculations with explicit assumptions and never create an order.
- Remote access or trade placement requires a new product, security, and risk decision before implementation.

## Revisit trigger

Revisit if the owner requests remote/public access, another user, alerts sent to third parties, or any order/execution capability. Read-only local MT5 market-data connectivity is governed by ADR 0004.
