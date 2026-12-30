# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Write measurable reliability and latency requirements for this checkout system." | Yes | A testable NFR table with assumptions and validation methods. |
| "Turn these stakeholder expectations into testable NFRs." | Yes | A testable NFR table with assumptions and validation methods. |
| "Investigate the root cause of yesterday's outage." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A stakeholder requests 'zero downtime' without a budget or recovery definition. Propose measurable availability and recovery options for approval rather than declaring a guarantee.

For a live run, record the client, date, observed activation, output artifact, and any correction.
