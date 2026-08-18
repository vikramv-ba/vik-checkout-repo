---
name: non-functional-requirements
description: Identify, evidence, structure and validate non-functional requirements for a Squad Pulse digital feature, including performance, Core Web Vitals, availability, resilience, scalability, accessibility, security, privacy, observability, supportability, data, compliance and regulatory considerations. Use at stage 4 after functional requirements when the PRD, Confluence standards and knowledge base, Jira context, Cursor conversation context, and prior handoffs are available. Use to distinguish mandated standards from proposed targets, expose missing NFRs, and update the Confluence delivery-analysis page with measurable acceptance criteria.
---

# Non-Functional Requirements

Define measurable quality attributes and constraints needed for safe, operable, compliant digital delivery. Do not invent thresholds or legal obligations.

## Inputs

Use:
- PRD and prior Squad Pulse handoffs.
- Functional requirement catalogue and proposed backlog.
- Confluence knowledge base, engineering standards, architecture guidance, security/privacy policies, accessibility guidance, operational standards, and regulatory/compliance material.
- Related Jira items, incidents, defects, performance work, or platform constraints.
- Cursor conversation context.

## Workflow

1. Determine which quality domains are relevant to the feature.
2. Search authoritative Confluence sources for existing standards, service objectives, policies, regulatory obligations, and platform constraints.
3. Review functional requirements for behaviours that imply NFRs, including high-volume paths, customer-facing journeys, sensitive data, critical operations, integrations, or irreversible actions.
4. Inspect related Jira history for known performance, reliability, accessibility, security, operational, or compliance issues.
5. Create stable IDs: `NFR-001`, `NFR-002`, etc.
6. Define each NFR as a measurable criterion with a context and method of verification.
7. Distinguish:
   - `mandated`: directly required by an authoritative standard, policy, regulation, or approved architecture;
   - `approved`: feature/program target explicitly approved;
   - `proposed`: sensible target requiring approval;
   - `tbd`: requirement area identified but threshold or obligation unresolved.
8. Link each NFR to its source, relevant functional requirements, affected journey/system, and verification approach.
9. Update the `Non-functional requirements` section on the Confluence analysis page.
10. Produce the stage handoff.

## NFR domains

Assess relevance for:
- Performance and latency.
- Core Web Vitals for applicable web experiences.
- Capacity, throughput and scalability.
- Availability and service continuity.
- Resilience, retries, recovery and graceful degradation.
- Accessibility.
- Security.
- Privacy and data handling.
- Auditability and traceability.
- Observability, logging, monitoring and alerting.
- Maintainability and supportability.
- Compatibility and supported devices/browsers/platforms.
- Localization or internationalization when applicable.
- Data retention, integrity, quality and lifecycle.
- Regulatory and compliance obligations.
- Disaster recovery or business continuity when relevant.

Do not include every domain by default. Mark irrelevant domains with a short rationale only when useful.

## Performance and Core Web Vitals

For web-facing experiences:
- Look for organization-approved Core Web Vitals and frontend performance standards in Confluence first.
- Record the metric, percentile or population, target, measurement surface, and test/monitoring method.
- Do not hard-code generic public thresholds as organization commitments.
- If no internal target exists, record the requirement as `proposed` or `tbd` and cite the source used for any recommendation.

For APIs or backend services, define measurable latency, throughput, concurrency, payload, timeout, batch-window, or processing-time requirements only when supported by evidence or clearly labelled as proposals.

## Compliance and regulatory handling

- Search authoritative internal policy and compliance sources.
- Identify the obligation, affected behaviour/data/process, evidence source, owner when known, and required validation.
- Do not infer legal applicability solely from feature wording.
- When applicability is uncertain, create an explicit compliance question or review action.
- Do not present this skill's analysis as legal advice.

## NFR format

Use:

`ID | Domain | Requirement | Measure/Target | Status | Applies to | Verification | Source | Owner`

A good NFR states both the quality condition and how it can be verified.

## Confluence output

Update the analysis page with:

### NFR catalogue
The NFR table.

### Performance and Core Web Vitals
Show applicable measures, target status, and verification approach.

### Accessibility
List applicable standards and validation expectations from authoritative sources.

### Security, privacy and data
List relevant controls, constraints, and unresolved reviews.

### Compliance and regulatory considerations
List obligations or candidate obligations with evidence and ownership.

### Operational readiness
Capture availability, resilience, monitoring, alerting, support, and recovery expectations where applicable.

### Gaps and approvals required
Highlight missing thresholds, unknown applicability, absent owners, and proposed values awaiting approval.

## Boundary with later stages

- Capture affected systems but leave detailed system-touchpoint analysis to stage 6.
- Capture NFR-driven dependencies but leave dependency assessment to stage 9.
- Do not estimate effort in this skill.

## Stage handoff

```yaml
squad_pulse_stage: 4
non_functional_requirements:
  - id: NFR-001
    domain: ""
    requirement: ""
    measure_target: ""
    status: mandated|approved|proposed|tbd
    applies_to: []
    verification: ""
    sources: []
    owner: ""
compliance_considerations: []
performance_considerations: []
core_web_vitals: []
security_privacy_considerations: []
operational_considerations: []
system_touchpoint_clues: []
dependency_clues: []
approvals_required: []
evidence_gaps: []
next_stage: scope-boundaries
```

## Quality gate

Do not mark stage 4 complete unless:
- applicable NFR domains were deliberately assessed;
- NFRs are measurable or explicitly marked `tbd`;
- target provenance is visible;
- mandated, approved, proposed, and unknown requirements are not conflated;
- Core Web Vitals are addressed for applicable web experiences;
- compliance/regulatory applicability is sourced or explicitly unresolved;
- verification methods are defined where possible.
