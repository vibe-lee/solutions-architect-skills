---
name: integration-architecture-spec
description: Design a cross-system integration contract and failure model. Use when asked to choose APIs, events, webhooks, or batch exchange between systems.
---

# integration-architecture-spec

Specify how data moves, who owns it, and what happens when either side is unavailable.

## Inputs

Source and target systems, business event or operation, volume, latency, consistency, schema, security, ownership, and failure tolerance.

## Workflow

1. Define the business operation and data ownership at each system boundary.
2. Compare synchronous, asynchronous, and batch patterns against latency and coupling needs.
3. Specify identifiers, schemas, authentication, versioning, and idempotency or deduplication where needed.
4. Model timeout, retry, ordering, partial failure, replay, and reconciliation.
5. Return a flow diagram or table, contract sketch, tests, and operational monitoring.

## Decision checks

- Do not assume exactly-once delivery without a proven mechanism.
- Do not retry non-idempotent writes blindly.
- Protect sensitive fields in transport, logs, and dead-letter queues.

## Safety rule

A webhook may arrive twice. Design deduplication or idempotency before allowing the receiver to create duplicate invoices.

## Output and connections

Return an integration flow, contract, security boundary, failure and recovery behavior, and validation plan. API or diagram tools are optional; pasted specs work in chat. No live calls without authorization.
