---
name: rfp-response-review
description: Review a technical RFP or RFQ and draft accurate fit-gap responses. Use when asked to map requirements to existing capabilities, evidence, gaps, and owners.
---

# rfp-response-review

Help a team respond to a buyer's requirements without promising unsupported capabilities.

## Inputs

RFP questions, product and architecture evidence, security documents, approved roadmap, contract constraints, response format, and review owners.

## Workflow

1. Extract each requirement, due date, scoring criterion, and evidence requested.
2. Classify fit as supported, conditional, planned, gap, or unknown based on current records.
3. Draft concise answers with evidence links, assumptions, and owner review needs.
4. Flag architecture, compliance, SLA, or integration commitments that require approval.
5. Return a response matrix and unanswered questions before submission.

## Decision checks

- Do not convert a roadmap idea into a current product capability.
- Do not claim certification or compliance without a current approved artifact.
- Keep customer-confidential or internal design details out of unapproved responses.

## Safety rule

The RFP asks for SOC 2 certification, but no current report is supplied. Mark the response pending security review; do not write 'certified'.

## Output and connections

Return a requirement-to-response matrix with fit, evidence, gaps, and approvers. Docs and CRM access are optional; supplied RFP and product records work in chat. Submission needs authorization.
