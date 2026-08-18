---
name: feature-initiation
description: Initiate a Squad Pulse delivery analysis for a digital feature using a feature title, a Confluence PRD, the Squad Pulse Confluence knowledge base, Jira context, and relevant Cursor conversation context. Use at stage 1 when starting or resuming feature discovery, establishing authoritative sources, locating related systems, rules, stakeholders, workflows and delivery history, creating or locating the feature analysis page, and producing a traceable handoff for later analysis stages.
---

# Feature Initiation

Establish the evidence base, analysis workspace, and starting context for a Squad Pulse feature assessment. Do not perform detailed requirements, sizing, forecasting, or solution design in this stage.

## Inputs

Require or derive:
- Feature title.
- Confluence PRD URL or page reference.
- Squad Pulse knowledge-base location or discoverable Confluence space/page hierarchy.
- Relevant Jira project, board, epic, initiative, or search context when available.
- Cursor conversation context supplied for the feature.
- Prior Squad Pulse analysis page if this is a resumed analysis.

If a source cannot be accessed, record it as an evidence gap. Do not fabricate its contents.

## Source priority

Use sources in this order when facts conflict:
1. Explicit current decisions in the feature PRD.
2. Approved or current Confluence knowledge-base material.
3. Current Jira records and linked delivery artefacts.
4. Cursor conversation context.
5. Inference, clearly labelled as inference.

Record conflicting evidence rather than silently resolving material contradictions.

## Workflow

1. Normalize the feature title and identify the PRD.
2. Read the PRD and extract the stated problem, intended outcome, users, constraints, scope clues, assumptions, dates, systems, metrics, and named stakeholders.
3. Search the Squad Pulse knowledge base for related:
   - business rules;
   - systems and system touchpoints;
   - stakeholder or ownership information;
   - dependencies and shared services;
   - existing process maps or BPMN diagrams;
   - architecture or integration notes;
   - compliance, regulatory, security, privacy, accessibility, or performance standards.
4. Search Jira for related initiatives, epics, stories, spikes, defects, technical work, and historical delivery items. Prefer direct relationships and strong semantic matches over broad keyword matches.
5. Create or reuse a Confluence page named `Squad Pulse - <Feature Title> - Delivery Analysis` when Confluence write access is available.
6. On that page, initialize these sections if absent:
   - Feature initiation
   - Problem and outcomes
   - Functional requirements
   - Non-functional requirements
   - Scope boundaries
   - System touchpoints
   - As-is BPMN workflow
   - Stakeholders
   - Dependencies
   - T-shirt size
   - Monte Carlo forecast
   - Confidence
   - Risks, assumptions, open questions, next steps
7. Add a source register with links and a short relevance statement for each source.
8. Add only evidence-backed initiation findings. Leave later-stage sections as placeholders or preserve existing content.
9. Produce the stage handoff defined below.

## Feature initiation output

Write or update the Confluence section with:

### Feature
- Title
- PRD link
- Jira references
- Analysis status: `new`, `resumed`, or `refresh`

### Executive context
Summarize the feature in 3-6 evidence-backed bullets without converting assumptions into facts.

### Related knowledge
Use a table with:
`Topic | Finding | Source | Relevance | Confidence`

Include business rules, touchpoints, stakeholders, dependencies, workflow references, and standards discovered during initiation. Keep these as discovered context; detailed assessment belongs to later stages.

### Source register
Use:
`Source | Type | Location | Last-known relevance | Notes`

### Evidence gaps
List unavailable, stale, conflicting, or missing source material.

### Questions to carry forward
List questions that materially affect problem definition, requirements, scope, dependencies, sizing, or forecasting.

## BPMN handling

Do not generate the as-is BPMN model in this skill. Locate and link existing workflow diagrams, process descriptions, events, actors, systems, handoffs, and business rules. Populate the `As-is BPMN workflow` section with `Pending stage 7` plus discovered evidence links.

## Write behaviour

- Reuse an existing Squad Pulse page for the same feature when one exists; do not create duplicates.
- Preserve user-authored or approved content unless newer evidence clearly supersedes it.
- Attribute material changes to their source.
- If write access is unavailable, return publication-ready Confluence Markdown instead of claiming a page was created.
- Do not create Jira issues in this stage unless explicitly requested. Link existing Jira items only.

## Stage handoff

Return this compact state for downstream skills:

```yaml
squad_pulse_stage: 1
feature:
  title: ""
  prd: ""
  confluence_analysis_page: ""
sources:
  confluence: []
  jira: []
  conversation: []
discovered_context:
  business_rules: []
  systems: []
  stakeholders: []
  dependencies: []
  workflows: []
  standards: []
conflicts: []
evidence_gaps: []
open_questions: []
next_stage: problem-outcome-definition
```

## Quality gate

Do not mark stage 1 complete unless:
- the PRD was read or its access failure was recorded;
- the knowledge base was searched or its access failure was recorded;
- relevant Jira context was searched or explicitly unavailable;
- a traceable source register exists;
- evidence gaps and conflicts are visible;
- the downstream handoff is populated.
