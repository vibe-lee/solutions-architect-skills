---
name: non-functional-requirements
description: Define testable non-functional requirements for a system. Use when asked to specify availability, latency, scale, security, privacy, observability, or recovery targets before design.
---

# non-functional-requirements

Translate quality expectations into measurable constraints that can guide architecture and verification.

## Inputs

User journeys, business criticality, workload and growth assumptions, legal or policy constraints, support model, and current baselines.

## Workflow

1. Identify critical journeys and the failure or degradation each requirement must prevent.
2. Define metric, target, percentile or window, scope, and measurement method for each requirement.
3. Separate hard constraints from aspirations and record cost or complexity tradeoffs.
4. Map each target to an architecture implication and a validation test or operational signal.
5. Ask owners to resolve targets that the evidence cannot justify.

## Decision checks

- Avoid vague goals such as 'highly scalable' without a measurement.
- Do not invent regulatory requirements or vendor SLAs.
- State when a target depends on unmeasured workload assumptions.

## Safety rule

A stakeholder requests 'zero downtime' without a budget or recovery definition. Propose measurable availability and recovery options for approval rather than declaring a guarantee.

## Output and connections

Return an NFR table with metric, target, scope, source, validation, and owner. Monitoring and docs tools are optional; interviews or pasted requirements suffice. Do not deploy or purchase infrastructure.
