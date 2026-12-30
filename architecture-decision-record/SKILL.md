---
name: architecture-decision-record
description: Write structured Architecture Decision Records (ADRs) capturing context, decision drivers, options considered, chosen decision, consequences, and revisit triggers. Use when asked to document a technical choice, record why an architecture option was picked over alternatives, or standardize ADR reviews.
---

# Architecture decision record

Capture significant technical decisions in a concise, durable record so future teams understand what was chosen, why, and when to reconsider.

## Inputs

Use the decision statement, business and technical context, decision drivers (cost, scale, security, team skills, timeline), candidate options with pros/cons, chosen option, approvers, and status (`Proposed`, `Accepted`, `Deprecated`, `Superseded`). Ask only for critical missing items (problem statement or options being weighed); mark unknown metadata as `TBD`.

## Workflow

1. Assign an ADR header: ID/number (if supplied, else `ADR-TBD`), title, status, date, decision owners, and related specs or ADRs.
2. Describe the context and problem statement neutrally, separating hard constraints from preferences.
3. List prioritized decision drivers (for example: operational burden, latency target, compliance boundary, migration effort).
4. Compare at least two realistic options (including "do nothing" or "defer" when relevant) with consistent criteria and key trade-offs.
5. State the decision clearly in one or two sentences, followed by the concrete rationale linking back to the decision drivers.
6. Document positive, negative, and neutral consequences (including new operational risks, migration work, and follow-up actions).
7. Define explicit revisit triggers (thresholds, dates, or events such as traffic growth, contract renewal, or policy change) that warrant superseding the ADR.

## Decision checks

- Ensure rejected options are represented fairly with their real strengths, not straw-man drawbacks.
- Confirm negative consequences and accepted debt are listed alongside benefits.
- Verify status reflects reality (`Proposed` until approvers explicitly accept it).

## Safety rule

Do not invent vendor SLAs, pricing figures, compliance certifications, or stakeholder approvals. Clearly label assumed capacity inputs or unverified benchmarks as `Assumed` and mark missing approvers or effective dates as `TBD`.

## Output and connections

Return a ready-to-commit Markdown ADR with header metadata, context, drivers, options comparison table, decision and rationale, consequences, revisit triggers, and open questions. No external service is required. Optional doc or repo tools (GitHub, Confluence, Notion) can store accepted ADRs after review. In plain chat, work from pasted notes or meeting summaries.
