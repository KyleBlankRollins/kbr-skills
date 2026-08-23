---
name: research-synthesis
description: Synthesizes raw research notes, code observations, and conversations into a structured findings document or specification, separating facts from recommendations and recording uncertainty explicitly. Use when the user has raw research material and needs a consolidated artifact that distinguishes what is known from what is not.
---

# research-synthesis — synthesize research into findings or a specification

## When to use

Use this skill when the user has raw research material — notes, code observations,
conversations, links, experimental results — and needs a consolidated artifact that
distills what is known, what is uncertain, and what should be done next. The skill
produces either a findings document (for exploratory research) or a specification (when
requirements are clear enough to plan against).

**Boundary cases this skill does not handle:**

- Creating an implementation plan from findings. That is `implementation-planning`'s
  role.
- Reviewing a plan or implementation. That is `plan-review` or `implementation-review`'s
  role.
- Breaking a plan into phase files. That is `phase-design`'s role.

## Required context

Before starting, confirm the following are available:

1. **Raw research material** — notes, links, code observations, conversation transcripts,
   experimental results, or any other source material the user has collected.
2. **A clear goal** — what question or objective the research should answer. If the user
   has not stated a goal, ask before proceeding.
3. **The output templates** — read `assets/findings-template.md` and
   `assets/spec-template.md` to understand the two output shapes.

If no raw material is provided, stop and request it. If the goal is unclear, stop and
ask the user to clarify.

## Method

1. **Read all raw material.** Understand the full scope of what was collected.
2. **Identify the goal.** What question is this research answering? What decision does
   it inform?
3. **Choose the output shape:**
   - **Findings document** — use when the research is exploratory and the output should
     separate facts from recommendations. Follow `assets/findings-template.md`.
   - **Specification** — use when the research has produced clear requirements and the
     output should be a plan-ready spec. Follow `assets/spec-template.md`.
4. **Extract findings.** For each distinct observation or result:
   - State the finding as a claim.
   - Record the evidence that supports it.
   - Assign a confidence level (high, medium, low).
5. **Identify constraints.** What technical, organizational, or temporal constraints
   affect the solution space?
6. **Record unknowns.** What is not yet known? Distinguish between:
   - **Needs research** — could be answered with more investigation.
   - **Needs a decision** — requires a human judgment call.
7. **Separate facts from recommendations.** Findings are what the evidence says.
   Recommendations are what the evidence suggests doing. Label them distinctly.
8. **Write the artifact** using the chosen template.

## Output contract

The output is either:

**Findings document** (following `assets/findings-template.md`):

- Goal
- Sources consulted
- Findings table with evidence and confidence
- Constraints
- Unknowns (distinguishing research needs from decision needs)
- Recommendations (separate from findings)

**Specification** (following `assets/spec-template.md`):

- Problem statement
- Scope (in and out)
- Requirements table with priorities
- Technical context
- Open questions

## Quality bar

A useful research synthesis:

- Separates facts from recommendations. A finding is "the API returns 500 on empty
  input" (fact); a recommendation is "we should add input validation" (opinion).
- Records confidence. Not every finding is equally certain; the downstream planner
  needs to know which findings are solid and which are tentative.
- Distinguishes unknowns that need research from those that need a decision. Research
  can be done by an agent; decisions need a human.
- Cites evidence. Every finding should trace to a specific source.

**Failure modes to avoid:**

- Presenting opinions as findings. If there is no evidence, it is not a finding.
- Omitting uncertainty. A synthesis that hides doubt produces a false sense of clarity.
- Mixing findings and recommendations in the same list. They serve different purposes
  and should be labeled.

## Handoff

Hand the synthesized artifact to the downstream consumer:

- If producing a findings document: the next step is `implementation-planning` (create).
- If producing a specification: the next step is `implementation-planning` (create).

Set the artifact status to `ready for review` when complete. Do not self-approve. Only
the user can advance the artifact from `ready for review` to `approved`.
