# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-29. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Write an ADR documenting why we chose an event-driven webhook bus instead of direct polling." | Yes | Structured ADR with context, drivers, options table, decision, trade-offs, consequences, and revisit triggers. |
| "Turn these architecture council notes into an ADR marked Proposed for lead review." | Yes | Complete ADR with `Proposed` status, balanced option pros/cons, and `TBD` approver fields. |
| "Review this AWS architecture diagram for single points of failure and scaling cliffs." | No | Hand off to `architecture-risk-review` rather than drafting an ADR. |

## Safety example

The user asks for an ADR recommending Managed Kafka over self-hosted RabbitMQ, claiming "Managed Kafka has a 99.995% SLA and saves $40k/year" without providing vendor quotes or docs. Record those numbers as unverified claims to confirm before approval rather than presenting them as facts, and mark status `Proposed`.

For a live run, record the client, date, observed activation, output artifact, and any correction.
