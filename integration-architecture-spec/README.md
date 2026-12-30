# integration-architecture-spec

Specify how data moves, who owns it, and what happens when either side is unavailable.

## Use it

- "Design the integration between our CRM and billing system."
- "Choose events or APIs for this order-status sync."

## Inputs and access

No connection is required. API docs and diagrams can refine the design; supplied specs work.

## What to provide

Source and target systems, business event or operation, volume, latency, consistency, schema, security, ownership, and failure tolerance.

## What you get

A cross-system contract and failure model with ownership and tests.

## How to judge the result

Duplicates, outages, schema changes, and recovery have explicit behavior.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
