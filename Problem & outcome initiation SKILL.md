---
name: problem-outcome-definition
description: Define and validate the business problem, affected users, desired outcomes, success measures and baseline for a Squad Pulse feature. Use at stage 2 after feature initiation when a PRD, Confluence knowledge-base evidence, Jira context, Cursor conversation context, and preferably the stage-1 handoff are available. Use to separate problem from proposed solution, expose weak or missing outcome measures, and update the feature's Confluence delivery-analysis page with a traceable problem-and-outcomes section.
---

# Problem and Outcome Definition

Convert feature context into a testable problem statement and measurable outcomes. Challenge solution-first wording and unsupported benefits.

## Inputs

Use:
- Feature title and PRD.
- Stage-1 handoff when available.
- Squad Pulse Confluence knowledge base.
- Related Jira artefacts and historical issues.
- Cursor conversation context.
- Existing analysis page.

Do not discard unresolved evidence gaps from stage 1.

## Workflow

1. Re-read the PRD sections that describe the problem, target users, opportunity, goals, metrics, constraints, and proposed solution.
2. Trace relevant business rules, workflows, stakeholders, incidents, defects, service pain points, or historical Jira items that support the problem.
3. Separate four concepts:
   - observed problem;
   - root cause or causal hypothesis;
   - proposed solution;
   - desired business/user outcome.
4. Identify affected personas, teams, channels, process steps, systems, and moments in the customer or colleague journey.
5. Write a problem statement using evidence rather than feature language.
6. Define outcomes as observable changes, not shipped capabilities.
7. For each outcome, identify a measure, current baseline if known, target if approved, measurement method, and owner if known.
8. Distinguish approved targets from proposed targets. Never invent target values.
9. Identify counter-metrics or guardrails where achieving the outcome could degrade another important measure.
10. Update the `Problem and outcomes` section of the existing Squad Pulse Confluence page.
11. Produce the stage handoff.

## Problem statement standard

Prefer this form:

`<Affected user/group> experiences <observable problem> when <context>, causing <business/user impact>. Evidence: <sources>.`

Add a root-cause hypothesis separately when causality is not proven.

Reject problem statements that are merely absence-of-solution statements such as "users cannot use feature X" unless the actual user or business problem is also established.

## Outcome standard

Use a table:

`Outcome | Type | Measure | Baseline | Target | Measurement method | Owner | Evidence status`

Allowed `Type` values include business, customer, colleague, operational, risk, compliance, or technical-enabler.

Use `TBD` where evidence is missing. Label unapproved values `Proposed`, never `Committed`.

## Confluence output

Update the feature analysis page with:

### Problem statement
One concise primary problem statement plus supporting evidence.

### Affected users and contexts
Use a table:
`User/persona | Context | Pain point | Evidence`

### Root-cause hypotheses
List hypotheses separately from established facts.

### Desired outcomes and measures
Use the outcome table above.

### Guardrails
Identify measures that should not regress.

### Evidence and rationale
Link the PRD, KB pages, Jira records, workflow evidence, and relevant historical items.

### Gaps and questions
Focus on missing baselines, unclear ownership, ambiguous outcomes, conflicting objectives, or unvalidated causal assumptions.

## Boundary with later stages

- Do not decompose epics or user stories here; that belongs to functional requirements.
- Do not define detailed NFR thresholds here; carry outcome-related performance or compliance needs forward.
- Do not make final scope decisions here; identify scope implications only.
- Do not generate BPMN; capture process evidence for stage 7.

## Stage handoff

```yaml
squad_pulse_stage: 2
problem:
  statement: ""
  evidence: []
  affected_users: []
  root_cause_hypotheses: []
outcomes:
  - outcome: ""
    type: ""
    measure: ""
    baseline: "TBD"
    target: "TBD"
    target_status: "approved|proposed|tbd"
    measurement_method: ""
    owner: ""
guardrails: []
scope_implications: []
requirement_clues: []
nfr_clues: []
evidence_gaps: []
open_questions: []
next_stage: functional-requirements
```

## Quality gate

Do not mark stage 2 complete unless:
- the problem is distinct from the proposed solution;
- affected users or groups are identified where evidence permits;
- every claimed problem and outcome is traceable to evidence or labelled as hypothesis;
- outcomes are measurable or explicitly flagged as not yet measurable;
- unsupported targets are not presented as commitments;
- unresolved questions are carried forward.
