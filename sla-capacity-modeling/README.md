# sla-capacity-modeling

Build a transparent model that can be revised when workload and cost assumptions change.

## Use it

- "Model capacity for a service that may double traffic next year."
- "Estimate nodes and storage for these peak-load and RTO targets."

## Inputs and access

No connection is required. Monitoring and pricing data improve estimates; pasted benchmarks work.

## What to provide

Traffic profile, request and job mix, peak factor, latency targets, resource benchmarks, data growth, failure domains, RTO and RPO needs, and budget.

## What you get

A transparent capacity model with scenarios, ranges, and validation needs.

## How to judge the result

The result can be recomputed from stated inputs and does not hide uncertainty.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
