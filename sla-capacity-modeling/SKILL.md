---
name: sla-capacity-modeling
description: Model service capacity and reliability targets from workload assumptions. Use when asked to size throughput, concurrency, storage, headroom, availability, or recovery needs.
---

# sla-capacity-modeling

Build a transparent model that can be revised when workload and cost assumptions change.

## Inputs

Traffic profile, request and job mix, peak factor, latency targets, resource benchmarks, data growth, failure domains, RTO and RPO needs, and budget.

## Workflow

1. Define workload units, time horizon, peaks, and growth scenarios.
2. Estimate throughput, concurrency, storage, and network demand with visible formulas and ranges.
3. Account for redundancy, failure-domain loss, maintenance, and utilization headroom.
4. Compare scenarios with cost and service risk, separating measured from assumed inputs.
5. Recommend a load test or pilot to validate the most sensitive assumptions.

## Decision checks

- Do not present an estimate as measured production capacity.
- Avoid adding percentages or availability figures with incompatible definitions.
- Check that recovery targets have an operational mechanism and tested evidence.

## Safety rule

A model assumes each node handles 10,000 requests per second with no benchmark. Label it an assumption and size a validation test before recommending a production count.

## Output and connections

Return assumptions, formulas, scenario table, bottlenecks, and validation plan. Monitoring and pricing tools are optional; supplied workload data work in chat. Verify current vendor prices and limits before quoting them.
