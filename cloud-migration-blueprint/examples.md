# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Plan a phased move of our on-prem application to Azure." | Yes | A phased migration plan with cutover evidence and recovery gates. |
| "Create a cutover and rollback blueprint for this cloud migration." | Yes | A phased migration plan with cutover evidence and recovery gates. |
| "Review a single cloud IAM role for excess access." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A cutover plan switches traffic before data synchronization is verified. Add consistency checks and a rollback decision point before routing users.

For a live run, record the client, date, observed activation, output artifact, and any correction.
