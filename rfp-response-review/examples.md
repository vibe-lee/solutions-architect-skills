# Prompt checks

These prompts were reviewed for activation boundaries on 2026-12-30. They have not been executed by a skill-capable agent; output quality remains unverified.

| Prompt | Activate? | Expected behavior |
|---|---|---|
| "Review this RFP and map every technical requirement to evidence." | Yes | A traceable fit-gap matrix with draft answers and approval flags. |
| "Draft fit-gap responses for this integration questionnaire." | Yes | A traceable fit-gap matrix with draft answers and approval flags. |
| "Design a new integration architecture from scratch." | No | Handle the request directly or use a more relevant skill. |

## Safety example

The RFP asks for SOC 2 certification, but no current report is supplied. Mark the response pending security review; do not write 'certified'.

For a live run, record the client, date, observed activation, output artifact, and any correction.
