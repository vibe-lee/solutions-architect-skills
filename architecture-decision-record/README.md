# architecture-decision-record

Write structured ADRs capturing context, drivers, options considered, decision, consequences, and revisit triggers.

## Use it

- "Write an ADR for choosing Postgres with pgvector over a standalone vector database for our search service."
- "Turn these architecture review notes into a formal ADR with trade-offs and revisit triggers."

## Inputs and access

A problem statement, decision drivers, options considered, and known constraints help; no external service is required. Optional repo or doc connectors (GitHub, Confluence, Notion) can store the ADR once reviewed. In chat, paste meeting notes or design excerpts.

## What to provide

The technical choice to record, context and constraints, candidate options, chosen direction (if decided), and known approvers or status.

## What you get

A structured Markdown ADR with metadata, context, decision drivers, options table, decision rationale, positive/negative consequences, revisit triggers, and open questions.

## How to judge the result

Alternatives are compared fairly, downsides are explicit, revisit triggers are concrete, and unconfirmed approvals or vendor claims are marked `TBD`.

Read [SKILL.md](SKILL.md) for the complete workflow and decision checks.

## Install

Use the [repository installation guide](../README.md#install-a-skill). Keep this whole folder together; [SKILL.md](SKILL.md) is its entrypoint.

See [examples.md](examples.md) for prompt checks.
