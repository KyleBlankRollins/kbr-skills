---
name: phase-design
description: Breaks an approved implementation plan into numbered phase files with prerequisites, file-level work, gates, and handoff notes, and seeds a phase index. Use when an implementation plan is approved and needs to be decomposed into executable increments.
---

# phase-design — break a plan into phase files

## When to use

Use this skill when an implementation plan has been approved and needs to be broken
into independently executable phase files. Each phase file is a work order written for
an AI builder agent: hand one file to a fresh agent and it has everything it needs to
complete that phase without the planning conversation.

**Boundary cases this skill does not handle:**

- Creating or revising an implementation plan. That is `implementation-planning`'s role.
- Reviewing a plan. That is `plan-review`'s role.
- Implementing a phase. That is `phase-implementation`'s role.

## Required context

Before starting, confirm the following are available:

1. **An approved implementation plan.** Its status must be `approved`. If the plan is
   `draft` or `ready for review`, stop and request that it be reviewed and approved
   first.
2. **The phase template** — read `assets/phase-template.md` for the required output
   shape.
3. **The phase index template** — read `assets/phase-index-template.md` for the index
   shape.
4. **The gates reference** — read `references/gates.md` for the gate pattern used in
   phase files.

If the plan is not `approved`, stop and do not proceed. Phase design requires an
approved plan.

## Method

1. **Read the implementation plan.** Understand the full scope, phases or skills
   defined, dependencies, and validation criteria.
2. **Read the templates and reference.** Understand the phase file shape, the index
   shape, and the gate pattern.
3. **Decompose the plan into phases.** Each phase should:
   - Produce one clear outcome
   - Be independently executable by a fresh agent
   - Have explicit prerequisites (gates from earlier phases)
   - Name the files to create or modify
   - Define gates with concrete verification steps
   - Specify the handoff to the next phase
4. **Number the phases** (`00-`, `01-`, etc.) in execution order. The first phase has
   no prerequisite gate beyond the approved plan.
5. **Write each phase file** using `assets/phase-template.md`. Each file contains:
   - Objective
   - Prerequisite gate (what must be true before this phase begins)
   - Required context (minimum files and access)
   - Work (file-level steps)
   - Gates (blocking checkpoints with concrete verification)
   - Definition of done / handoff
6. **Create the phase index** using `assets/phase-index-template.md`. List all phases
   with their status set to `not started`.
7. **Place the phase files and index** in a dedicated directory named after the project
   or plan.

## Output contract

The output is:

1. **Numbered phase files** — one per phase, following `assets/phase-template.md`,
   placed in a dedicated directory.
2. **A phase index** — following `assets/phase-index-template.md`, listing all phases
   with their status.

Each phase file must be self-contained: a fresh agent can read it and execute the phase
without the prior conversation or the implementation plan.

## Quality bar

Well-designed phase files:

- Are independently executable. No phase requires context from a prior phase's
  conversation.
- Have concrete gates. Every gate names a verification step that produces evidence.
- Name specific files to create or modify. "Create `src/api/handler.go`" is specific;
  "implement the API layer" is not.
- Define the handoff artifact. The next phase knows what it will receive.

**Failure modes to avoid:**

- Writing phases that depend on conversation history. Every prerequisite must be in a
  file.
- Omitting gates. A phase without gates cannot be validated.
- Creating phases that are too large to execute in one agent context. If a phase
  requires multiple context wipes, it should be split.

## Handoff

Hand the phase directory (phase files + index) to the downstream consumer:

- `phase-implementation` consumes a phase file as its work order.
- The phase index is the project state artifact — the single place a fresh agent looks
  to learn which phase is next and what has been reviewed.

Set the phase index status for each phase to `not started`. Do not self-approve any
phase. Status is advanced by the human or by the implementing/reviewing skill.
