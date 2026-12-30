---
name: cloud-migration-blueprint
description: Plan a phased migration of an application or data platform to cloud infrastructure. Use when asked for discovery, target architecture, cutover, validation, rollback, and cost guardrails.
---

# cloud-migration-blueprint

Build a migration path that keeps dependencies and service continuity visible.

## Inputs

Current system inventory, dependencies, data volume, target cloud and services, compliance constraints, availability targets, timeline, and migration budget.

## Workflow

1. Inventory workloads, data, integrations, identities, and hidden operational dependencies.
2. Define target architecture and migration strategy per component, with reasons and assumptions.
3. Sequence pilot, data movement, synchronization, testing, cutover, and post-cutover checks.
4. Plan rollback or recovery for each phase, including data divergence and DNS or traffic changes.
5. Estimate cost drivers and define stop conditions before production cutover.

## Decision checks

- Do not assume a rollback is possible after irreversible data writes.
- Verify target-region, data residency, and provider capabilities from current sources.
- Keep credentials and customer data out of architecture examples.

## Safety rule

A cutover plan switches traffic before data synchronization is verified. Add consistency checks and a rollback decision point before routing users.

## Output and connections

Return a phased migration blueprint with dependency map, target design, cutover gates, recovery plan, and cost assumptions. Cloud and diagram tools are optional; supplied inventory works in chat. Do not perform migration without authorization.
