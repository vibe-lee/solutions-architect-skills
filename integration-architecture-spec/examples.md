# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Design the integration between our CRM and billing system." | Yes | A cross-system contract and failure model with ownership and tests. |
| "Choose events or APIs for this order-status sync." | Yes | A cross-system contract and failure model with ownership and tests. |
| "Tune one slow SQL query in the billing database." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A webhook may arrive twice. Design deduplication or idempotency before allowing the receiver to create duplicate invoices.

For a live run, record the client, date, observed activation, output artifact, and any correction.
