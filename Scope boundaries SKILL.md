---
name: scope-boundaries
description: Define and validate delivery scope boundaries for a Squad Pulse feature using the PRD, prior requirement analysis, Confluence knowledge-base context, Jira evidence and Cursor conversation context. Use at stage 5 after functional and non-functional requirements to establish in-scope and out-of-scope capabilities, MVP versus later slices, exclusions, constraints, assumptions, interfaces, migration or operational boundaries, and unresolved scope decisions. Use to detect scope creep and requirement-scope contradictions and update the feature's Confluence delivery-analysis page with a traceable scope baseline for later touchpoint, BPMN, dependency, sizing and forecasting stages.
---

# Scope Boundaries

Create an explicit, testable delivery boundary. Scope should describe what this initiative will and will not deliver, not merely restate the solution.

## Inputs

Use:
- Feature title and PRD.
- Stage-1 through stage-4 handoffs when available.
- Functional and non-functional requirement catalogues.
- Confluence knowledge-base rules, systems, workflows, stakeholders, dependencies and standards.
- Related Jira initiatives, epics, stories and historical delivery items.
- Cursor conversation context.
- Existing Squad Pulse analysis page.

## Workflow

1. Extract explicit scope statements, exclusions, phases, constraints and assumptions from the PRD.
2. Map every confirmed functional requirement and material NFR to a scope disposition.
3. Identify implicit scope created by business rules, shared workflows, data changes, integration behaviour, operational readiness, compliance needs, or migration requirements.
4. Separate:
   - in scope now;
   - out of scope;
   - future/later phase;
   - conditional scope awaiting decision;
   - discovery-only work needed before commitment.
5. Identify delivery boundaries across channels, personas, geographies, systems, process start/end points, data, environments, operational support, migration, and rollout where relevant.
6. Detect contradictions such as an accepted requirement whose enabling system or process is declared out of scope.
7. Identify scope assumptions and constraints. Do not treat assumptions as agreed scope.
8. Define an MVP or first-delivery slice only when supported by outcomes and requirement priority. Do not remove mandatory regulatory, security, accessibility, or critical operational work merely to create a smaller MVP.
9. Update the `Scope boundaries` section on the Confluence analysis page.
10. Carry system, workflow, stakeholder, and dependency implications into later stages without completing those analyses prematurely.
11. Produce the stage handoff.

## Scope taxonomy

Use these disposition values:
- `in-scope`
- `out-of-scope`
- `later`
- `conditional`
- `discovery`

For each material scope item, record a rationale and source.

## Scope format

Use:

`Scope item | Disposition | Requirement/NFR links | Boundary | Rationale | Source | Decision owner | Status`

Use `Status` values such as `confirmed`, `proposed`, `conflicting`, or `tbd`.

## Boundary dimensions

Assess only dimensions relevant to the feature:
- Users/personas.
- Customer or colleague channels.
- Business process start and end points.
- Capabilities and functions.
- Systems and integrations.
- Data objects and history/migration.
- Markets, regions, brands or legal entities.
- Devices, browsers or platforms.
- Operational support and service management.
- Rollout, migration, cutover or coexistence.
- Reporting, analytics and audit.
- Compliance or policy boundaries.

## MVP handling

When proposing an MVP/first slice:
1. Anchor it to the highest-value outcome.
2. Include the minimum coherent end-to-end capability, not isolated components.
3. Preserve mandatory business rules and mandated NFRs.
4. Identify deferred functionality explicitly.
5. Identify temporary/manual workarounds and their operational impact.
6. Mark the MVP as `proposed` unless the source evidence shows it is approved.

## Confluence output

Update the analysis page with:

### In scope
Confirmed and proposed items, with traceability.

### Out of scope
Explicit exclusions with rationale.

### Later/future scope
Deferred capabilities and known prerequisites.

### Conditional/discovery scope
Items awaiting decisions or investigation.

### MVP / first delivery slice
Only when evidence supports one.

### Constraints
Technical, business, timing, policy, platform, operational, or delivery constraints.

### Assumptions
State assumptions separately and indicate the consequence if wrong.

### Scope contradictions
Show conflicts between scope, requirements, rules, outcomes, NFRs, or source documents.

### Boundary implications for later analysis
List likely systems, workflow segments, stakeholders, dependencies, and delivery risks to examine in stages 6-13.

## Boundary with later stages

- Do not perform detailed system touchpoint mapping; prepare stage-6 inputs.
- Do not create BPMN; define the process boundary and workflow evidence for stage 7.
- Do not finalize stakeholder or dependency assessments; carry clues forward.
- Do not size or forecast yet.

## Stage handoff

```yaml
squad_pulse_stage: 5
scope:
  in_scope: []
  out_of_scope: []
  later: []
  conditional: []
  discovery: []
  mvp_first_slice: []
constraints: []
assumptions: []
scope_conflicts: []
process_boundary:
  start: ""
  end: ""
system_boundary_clues: []
stakeholder_clues: []
dependency_clues: []
risks_clues: []
open_decisions: []
evidence_gaps: []
next_stage: system-touchpoints
```

## Quality gate

Do not mark stage 5 complete unless:
- every confirmed functional requirement and material NFR has a scope disposition or a visible unresolved decision;
- in-scope and out-of-scope statements are explicit;
- assumptions are separated from decisions;
- scope contradictions are surfaced;
- an MVP, if proposed, remains outcome-oriented and preserves mandatory requirements;
- process and system boundary clues are ready for stage 6 and stage 7.
