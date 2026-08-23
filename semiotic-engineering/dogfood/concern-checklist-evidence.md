# Gate 05.2 — per-skill concern checklist evidence

This file records the manual verification that each authored `SKILL.md` addresses the
six concerns from `CONVENTIONS.md` without padded empty headings.

## Verification method

For each skill, read the `SKILL.md` and confirm:

1. **When to use** — identifies the triggering task and boundary cases
2. **Required context** — states minimum artifacts, access, and what to do when missing
3. **Method** — gives a short, repeatable procedure with meaningful decisions and checks
4. **Output contract** — specifies the required artifact shape and validation evidence
5. **Quality bar** — defines what makes the result actionable and calls out failure modes
6. **Handoff** — identifies the downstream consumer and required preconditions

## Semiotic Engineering grouping

### se-audit

| Concern          | Addressed? | Evidence                                                                                                                                         |
| ---------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| When to use      | Yes        | "## When to use" section describes communicability review trigger and lists boundary cases (usability, CD, security audits)                      |
| Required context | Yes        | "## Required context" lists target artifact, optional contract, and shared references with paths; names stop condition                           |
| Method           | Yes        | "## Method" gives 5-step procedure: establish persona, read oracle, run inspection loop, apply hard rules, produce report                        |
| Output contract  | Yes        | "## Output contract" specifies Markdown findings report with required fields (title, status, artifact, persona, oracle, findings table, summary) |
| Quality bar      | Yes        | "## Quality bar" lists 5 criteria and 3 failure modes; names every sign, stays in scope, distinguishes finding types                             |
| Handoff          | Yes        | "## Handoff" names downstream consumer (se-design or user), sets status to `ready for review`, prohibits self-approval                           |

**No six-empty-heading padding:** Each section contains substantive content. The concern
checklist is addressed through the natural section structure, not as a rigid template.

### se-design

| Concern          | Addressed? | Evidence                                                                                                                                        |
| ---------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| When to use      | Yes        | "## When to use" describes design interview trigger and lists boundary cases (auditing, UX research, implementation)                            |
| Required context | Yes        | "## Required context" lists designer, target project, and shared references with paths; names stop condition                                    |
| Method           | Yes        | "## Method" gives 6-step procedure: read template, model as tree, work in rounds, seed frontier, find facts, done when frontier empty           |
| Output contract  | Yes        | "## Output contract" specifies filled communicability contract with 5 required fields                                                           |
| Quality bar      | Yes        | "## Quality bar" lists 4 criteria and 3 failure modes; testable meta-message, concrete persona, explicit ambiguities, no implementation details |
| Handoff          | Yes        | "## Handoff" names downstream consumer (se-audit), sets status to `draft`, prohibits self-approval                                              |

**No six-empty-heading padding:** Each section contains substantive content. The grilling
engine is inlined in the method, not deferred to an external reference.

## Agent Workflow grouping

### implementation-planning

| Concern          | Addressed? | Evidence                                                                                                                                |
| ---------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| When to use      | Yes        | "## When to use" describes create/revise triggers and lists boundary cases (review, phase design, implementation, synthesis)            |
| Required context | Yes        | "## Required context" lists source artifact, output template, and disposition template; names stop condition for draft status           |
| Method           | Yes        | "## Method" gives separate procedures for creating (7 steps) and revising (5 steps) with disposition table requirement                  |
| Output contract  | Yes        | "## Output contract" specifies implementation plan with 5 required fields; disposition table for revisions                              |
| Quality bar      | Yes        | "## Quality bar" lists 4 criteria and 3 failure modes; clear scope, concrete prerequisites, independent phases, open questions recorded |
| Handoff          | Yes        | "## Handoff" names downstream consumer (plan-review or phase-design), sets status to `ready for review`, prohibits self-approval        |

### plan-review

| Concern          | Addressed? | Evidence                                                                                                                              |
| ---------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| When to use      | Yes        | "## When to use" describes plan review trigger and lists boundary cases (implementation review, plan creation, phase design)          |
| Required context | Yes        | "## Required context" lists implementation plan, source artifact, and review template; names stop condition for draft status          |
| Method           | Yes        | "## Method" gives 9-step procedure: read source, read plan, create findings per gap type, check each area, write review               |
| Output contract  | Yes        | "## Output contract" specifies plan review with 4 required fields; stable finding IDs required                                        |
| Quality bar      | Yes        | "## Quality bar" lists 4 criteria and 3 failure modes; stable IDs, specific references, distinct types, severity assigned             |
| Handoff          | Yes        | "## Handoff" names downstream consumer (implementation-planning revision), sets status to `ready for review`, prohibits self-approval |

### phase-design

| Concern          | Addressed? | Evidence                                                                                                                            |
| ---------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| When to use      | Yes        | "## When to use" describes phase design trigger and lists boundary cases (plan creation, plan review, implementation)               |
| Required context | Yes        | "## Required context" lists approved plan, templates, and gates reference; names stop condition for non-approved plan               |
| Method           | Yes        | "## Method" gives 7-step procedure: read plan, read templates, decompose, number phases, write files, create index, place directory |
| Output contract  | Yes        | "## Output contract" specifies numbered phase files and phase index; each phase file must be self-contained                         |
| Quality bar      | Yes        | "## Quality bar" lists 4 criteria and 3 failure modes; independently executable, concrete gates, specific files, defined handoff    |
| Handoff          | Yes        | "## Handoff" names downstream consumer (phase-implementation), sets index status to `not started`, prohibits self-approval          |

### phase-implementation

| Concern          | Addressed? | Evidence                                                                                                                         |
| ---------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------- |
| When to use      | Yes        | "## When to use" describes phase execution and remediation triggers; lists boundary cases (phase design, review, planning)       |
| Required context | Yes        | "## Required context" lists work order (phase file or review), repository, templates; names stop condition for uncleared gates   |
| Method           | Yes        | "## Method" gives separate procedures for execution (7 steps) and remediation (7 steps) with validation evidence recording       |
| Output contract  | Yes        | "## Output contract" specifies implemented changes, validation record, disposition table, and updated phase index                |
| Quality bar      | Yes        | "## Quality bar" lists 4 criteria and 4 failure modes; exact instructions, every gate run, concrete evidence, no scope expansion |
| Handoff          | Yes        | "## Handoff" names downstream consumer (implementation-review), sets status to `ready for review`, prohibits self-approval       |

### implementation-review

| Concern          | Addressed? | Evidence                                                                                                                                    |
| ---------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| When to use      | Yes        | "## When to use" describes phase/project review triggers; lists boundary cases (plan review, implementation, planning)                      |
| Required context | Yes        | "## Required context" lists work to review, requirements, template, and explicit scope parameter; names stop condition                      |
| Method           | Yes        | "## Method" gives 6-step procedure: read requirements, read validation, inspect changes, create findings, run gates, write review           |
| Output contract  | Yes        | "## Output contract" specifies implementation review with 4 required fields; stable finding IDs required                                    |
| Quality bar      | Yes        | "## Quality bar" lists 5 criteria and 4 failure modes; stable IDs, specific file:line references, distinct types, severity, no silent fixes |
| Handoff          | Yes        | "## Handoff" names downstream consumer (phase-implementation remediation), sets status to `ready for review`, prohibits self-approval       |

### research-synthesis

| Concern          | Addressed? | Evidence                                                                                                                                                                                            |
| ---------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| When to use      | Yes        | "## When to use" describes research synthesis trigger and lists boundary cases (planning, review, phase design)                                                                                     |
| Required context | Yes        | "## Required context" lists raw material, clear goal, and output templates; names stop condition for missing input                                                                                  |
| Method           | Yes        | "## Method" gives 8-step procedure: read material, identify goal, choose output shape, extract findings, identify constraints, record unknowns, separate facts from recommendations, write artifact |
| Output contract  | Yes        | "## Output contract" specifies two output shapes (findings document or specification) with required fields for each                                                                                 |
| Quality bar      | Yes        | "## Quality bar" lists 4 criteria and 3 failure modes; facts vs recommendations, confidence levels, unknowns distinguished, evidence cited                                                          |
| Handoff          | Yes        | "## Handoff" names downstream consumer (implementation-planning), sets status to `ready for review`, prohibits self-approval                                                                        |

## Summary

All 8 authored skills address all six concerns with substantive content. No skill uses
six-empty-heading padding — each section contains meaningful instructions, criteria, or
boundaries specific to that skill's role.
