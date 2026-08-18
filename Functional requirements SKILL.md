---
name: functional-requirements
description: Elicit, structure and validate functional requirements for a Squad Pulse feature and translate them into traceable epics, user stories, acceptance criteria and linked business rules. Use at stage 3 after problem-and-outcome definition when the PRD, Squad Pulse Confluence knowledge base, Jira context, Cursor conversation context, and prior stage handoffs are available. Use to identify actors, behaviours, decisions, data, exceptions and rule-driven requirements, detect requirement gaps, update the Confluence analysis page, and prepare a Jira-ready backlog without inventing missing behaviour.
---

# Functional Requirements

Define what the product, process, and connected systems must do to achieve the agreed outcomes. Preserve traceability from source evidence to requirement to backlog item.

## Inputs

Use:
- Feature title and PRD.
- Stage-1 and stage-2 handoffs when available.
- Existing Squad Pulse analysis page.
- Confluence knowledge-base business rules, workflows, touchpoints, ownership, and dependency information.
- Related Jira issues and historical implementation patterns.
- Cursor conversation context.

## Workflow

1. Identify actors and triggering events.
2. Extract explicit functional requirements from the PRD.
3. Search the knowledge base for applicable business rules and existing process behaviour.
4. Inspect related Jira items for previously implemented behaviour, exceptions, shared components, and recurring requirement patterns. Treat historical implementation as evidence, not automatically as current policy.
5. Model required behaviour across:
   - happy path;
   - alternate paths;
   - validation and decision rules;
   - error and exception handling;
   - permissions and role behaviour;
   - data capture, update and retrieval;
   - notifications and communications;
   - integrations and handoffs;
   - audit or operational actions where functionally required.
6. Assign stable requirement IDs: `FR-001`, `FR-002`, etc.
7. Link every requirement to one or more outcomes and source references.
8. Identify contradictions, duplicates, ambiguous terms, missing decisions, and implied requirements.
9. Group requirements into coherent epics or capability slices.
10. Derive user stories only when the behaviour is sufficiently understood.
11. Write testable acceptance criteria. Prefer Given/When/Then for behavioural rules; use concise bullet criteria where that is clearer.
12. Update the `Functional requirements` section of the Confluence analysis page.
13. Prepare Jira-ready epics and stories. Create or update Jira issues only when write access is available and the operating mode authorizes backlog writes; otherwise output proposed Jira items.
14. Produce the stage handoff.

## Requirement format

Use:

`ID | Requirement | Actor | Trigger | Outcome link | Business rule | Source | Status`

`Status` should be one of `confirmed`, `derived`, `proposed`, `conflicting`, or `tbd`.

A derived requirement must state the evidence and inference used to derive it.

## Business rules

Create a related business-rules table:

`Rule ID | Rule | Applies to | Source | Existing/New | Clarification needed`

Reuse authoritative business-rule identifiers from the knowledge base where available. Do not silently rewrite an existing rule. If the feature requires a rule change, state the current rule and the proposed change separately.

## Epic and story decomposition

Prefer vertical, outcome-oriented slices over technical component epics when practical.

For each epic, provide:
- Epic title.
- Outcome or problem addressed.
- In-scope capability.
- Key requirements.
- Known dependencies or touchpoints to validate later.
- Definition-of-done clues.

For each story, provide:
- Story title.
- User story statement when a genuine user/actor exists.
- Linked requirement IDs.
- Acceptance criteria.
- Business-rule links.
- Open questions.

Do not force the `As a / I want / so that` format for system, operational, compliance, or enabler work when another story form is clearer.

## Confluence output

Update the analysis page with:

### Functional requirement catalogue
The requirement table.

### Related business rules
The business-rule table with source links.

### Behaviour and exception notes
Summarize important alternate flows, permissions, validation, failure modes, and handoffs.

### Proposed epics and user stories
Show the backlog decomposition and traceability.

### Requirement gaps and decisions needed
List missing behaviours and decision owners when known.

### Traceability
Use:
`Outcome | Requirement IDs | Epic/Story | Evidence`

## Boundary with later stages

- Capture system touchpoint clues but leave detailed touchpoint analysis to stage 6.
- Capture workflow steps but leave BPMN construction to stage 7.
- Capture dependency clues but leave dependency scoring/assessment to stage 9.
- Do not estimate size in this skill.

## Stage handoff

```yaml
squad_pulse_stage: 3
functional_requirements:
  - id: FR-001
    requirement: ""
    actor: ""
    trigger: ""
    outcome_links: []
    business_rule_links: []
    sources: []
    status: confirmed
business_rules: []
epics: []
stories: []
system_touchpoint_clues: []
workflow_clues: []
dependency_clues: []
open_decisions: []
evidence_gaps: []
next_stage: non-functional-requirements
```

## Quality gate

Do not mark stage 3 complete unless:
- requirements describe observable behaviour rather than vague aspirations;
- important alternate/error paths have been considered;
- business rules are linked where applicable;
- requirements trace to outcomes and evidence;
- stories trace to requirements;
- unknown behaviour is visible instead of invented;
- later-stage clues are preserved in the handoff.
