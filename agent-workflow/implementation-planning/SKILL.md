---
name: implementation-planning
description: Translates research findings or a specification into a structured implementation plan with scope, phases, validation criteria, and open questions. Use when the user has a findings document or specification and needs an implementation plan. Also use when revising an existing plan against review findings.
---

# implementation-planning — create or revise an implementation plan

## When to use

Use this skill when the user has a findings document, specification, or high-level
direction and needs an implementation plan that turns it into real work. Also use when
an existing plan has been reviewed and the user needs to revise it against the review
findings.

**Boundary cases this skill does not handle:**

- Reviewing a plan. That is `plan-review`'s role.
- Breaking a plan into phase files. That is `phase-design`'s role.
- Implementing a phase. That is `phase-implementation`'s role.
- Synthesizing raw research into findings. That is `research-synthesis`'s role.

## Required context

Before starting, confirm the following are available:

1. **A source artifact** — either:
   - A findings document or specification (for creating a new plan), or
   - An existing implementation plan plus its plan review with finding IDs (for
     revising).
2. **The output template** — read `assets/implementation-plan-template.md` for the
   required output shape.
3. **The disposition table template** — read `assets/disposition-table-template.md` if
   revising (to record finding dispositions).

If the source artifact is missing or its status is `draft`, stop and request the
prerequisite artifact before proceeding.

## Method

### Creating a new plan

1. **Read the source artifact.** Understand the scope, constraints, and desired
   outcomes. Identify what is decided and what remains open.
2. **Define the scope.** State what this plan covers and what it explicitly does not
   cover. Scope boundaries prevent drift during implementation.
3. **Identify prerequisites.** List the artifacts, access, and decisions required
   before execution can begin.
4. **Break the work into phases or skills.** Each phase should be independently
   executable. For each, record:
   - A descriptive name
   - What it produces
   - Its dependencies on other phases
5. **Define validation criteria.** For each phase, state how its output will be
   validated. Name specific checks, tools, or gates.
6. **Record open questions.** List decisions that are not yet resolved, their impact,
   and a proposed answer.
7. **Write the plan** using `assets/implementation-plan-template.md`.

### Revising an existing plan

1. **Read the existing plan and its review.** Understand the current state and the
   findings.
2. **Read the disposition table template** from `assets/disposition-table-template.md`.
3. **For each finding ID in the review:**
   - Assess whether the finding is valid.
   - If accepted, update the plan to address it.
   - If declined, record the rationale.
   - Record the disposition in the disposition table.
4. **Preserve approved scope.** Do not modify sections that were not flagged by
   findings unless the change is necessary to resolve a finding.
5. **Update the plan status** to `ready for review` when all findings have a recorded
   disposition and the plan reflects the accepted changes.

## Output contract

The output is an implementation plan following `assets/implementation-plan-template.md`,
containing:

- Scope (what is covered and what is excluded)
- Prerequisites
- Phases or skills with descriptions and dependencies
- Validation criteria
- Open questions

If revising, also produce a disposition table keyed to the review's finding IDs, with
each finding marked `accepted` or `declined` and a rationale.

## Quality bar

A useful implementation plan:

- Has a clear scope boundary. It is specific about what it does and does not cover.
- Names concrete prerequisites. "Access to the repository" is concrete; "team
  alignment" is not.
- Breaks work into independently executable phases. No phase depends on another
  phase's output within the same plan without that dependency being explicit.
- Records open questions rather than assuming answers.

**Failure modes to avoid:**

- Writing a plan that is too vague to execute. Each phase should have a clear output.
- Omitting validation criteria. A phase without a validation gate is not reviewable.
- Revising without a disposition table. Every finding must be accounted for.

## Handoff

Hand the implementation plan to the downstream consumer:

- If creating: set status to `ready for review`. The next step is `plan-review`.
- If revising: set status to `ready for review` with the disposition table attached.
  The next step is another `plan-review` cycle or `phase-design` if the plan is
  approved.

Do not self-approve. Only the user (or a reviewer) can advance the plan from
`ready for review` to `approved`.
