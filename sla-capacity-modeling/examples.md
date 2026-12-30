# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Model capacity for a service that may double traffic next year." | Yes | A transparent capacity model with scenarios, ranges, and validation needs. |
| "Estimate nodes and storage for these peak-load and RTO targets." | Yes | A transparent capacity model with scenarios, ranges, and validation needs. |
| "Write an incident postmortem for last week's outage." | No | Handle the request directly or use a more relevant skill. |

## Safety example

A model assumes each node handles 10,000 requests per second with no benchmark. Label it an assumption and size a validation test before recommending a production count.

For a live run, record the client, date, observed activation, output artifact, and any correction.
