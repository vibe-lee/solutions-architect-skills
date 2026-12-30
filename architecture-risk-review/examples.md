# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Review this architecture diagram for reliability risks." | Yes | A prioritized architecture risk list tied to real flows and assumptions. |
| "Find scaling and operational gaps in this proposed service design." | Yes | A prioritized architecture risk list tied to real flows and assumptions. |
| "Write the implementation plan for one endpoint change." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A diagram omits backup and restore details. Mark recoverability unknown and request evidence; do not state that the system has no backups.

For a live run, record the client, date, observed activation, output artifact, and any correction.
