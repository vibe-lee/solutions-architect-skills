---
name: architecture-risk-review
description: Review a system architecture for reliability, scale, security, cost, and operational risks. Use when asked to assess a diagram or design before implementation or expansion.
---

# architecture-risk-review

Find material failure paths and assumptions that could change the design decision.

## Inputs

Architecture diagram or description, critical journeys, workload, data sensitivity, deployment model, NFRs, and current incidents or constraints.

## Workflow

1. Trace a critical request or data flow across components and trust boundaries.
2. Identify single points of failure, tight coupling, scaling cliffs, data consistency gaps, and operational blind spots.
3. Assess each risk by trigger, impact, likelihood or uncertainty, and existing controls.
4. Recommend a small mitigation or experiment for the highest-impact risks.
5. Report residual risks and what additional evidence would change the assessment.

## Decision checks

- Do not claim a diagram proves actual runtime behavior.
- Keep hypothetical risks separate from observed failures.
- Do not demand a complex architecture when a simpler design meets the stated NFRs.

## Safety rule

A diagram omits backup and restore details. Mark recoverability unknown and request evidence; do not state that the system has no backups.

## Output and connections

Return prioritized findings with flow, trigger, impact, evidence, mitigation, and open questions. Diagram or cloud read access is optional; pasted designs work in chat. This is a review, not a deployment authorization.
