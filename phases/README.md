# kbr-skills — repository build phases

Executable phase files that break
[`../IMPLEMENTATION-PLAN.md`](../IMPLEMENTATION-PLAN.md) into discrete, independently
implementable increments. Each phase is a **work order written for an AI builder
agent**: hand one file to a fresh agent and it has everything it needs to complete that
phase without the planning conversation.

Phases are numbered and executed in order. A phase does not begin until the previous
phase's exit gates have all cleared (its prerequisite gate names them explicitly). The
phase index below is the project state artifact — the single place a fresh agent looks
to learn which phase is next and what has been reviewed.

## Phase index (state artifact)

Update the row for a phase when you finish it. `Gate result` is `pass` only when every
gate in that phase file has cleared with the concrete evidence the gate names.

| Phase                                                                       | Status           | Review link | Gate result |
| --------------------------------------------------------------------------- | ---------------- | ----------- | ----------- |
| [00 — conventions](00-conventions.md)                                       | complete         | —           | —           |
| [01 — template & validator](01-template-and-validator.md)                   | approved         | —           | pass        |
| [02 — README & license](02-readme-and-license.md)                           | approved         | —           | —           |
| [03 — reconcile semiotic-engineering](03-reconcile-semiotic-engineering.md) | approved         | —           | —           |
| [04 — reconcile agent-workflow](04-reconcile-agent-workflow.md)             | approved         | —           | —           |
| [05 — build grouping skills](05-build-grouping-skills.md)                   | ready for review | —           | —           |
| [06 — packaging build step](06-packaging-build-step.md)                     | not started      | —           | —           |

Status values: `not started` → `in progress` → `ready for review` → `changes requested`
/ `approved` → `complete`. Status is advanced by the human, not the builder agent (see
the artifact contract in [`../agent-workflow/IMPLEMENTATION-PLAN.md`](../agent-workflow/IMPLEMENTATION-PLAN.md)).

## How to read a phase file

Every phase file has the same shape:

- **Objective** — the one outcome this phase produces.
- **Prerequisite gate** — the earlier phases whose gates must already be `pass`. This is
  itself a gate: if a prerequisite is unmet, stop and do not start.
- **Required context** — the minimum files and access the agent needs to begin.
- **Work** — the file-level steps to perform.
- **Gates** — the blocking checkpoints (see below). A phase is not done until all of its
  gates clear.
- **Definition of done / handoff** — what the next phase consumes.

## Gates, not rules

These phases use **gates** rather than rules, following
[_Rules and Gates_](https://blog.fsck.com/2026/04/07/rules-and-gates/). A rule is an
instruction an agent can rationalize around ("I'll verify it later"); a gate is a
blocking condition — the next action is impossible until the gate's condition is
satisfied and its evidence is in hand.

Every gate in these files is written in one form:

> **Trigger → required action → verification (a concrete artifact) → proceed only after clearing.**

The verification step always names a concrete, unanswerable check — a command whose exit
code you can read, a file that either exists or does not, a link that resolves or does
not — never a soft self-assessment. The test for a well-formed gate is that it asks _"Do
I have the artifact?"_ (unanswerable by rationalization), not _"Did I do a good job?"_
(easily rationalized). If you cannot produce the named evidence, the gate has **not**
cleared, regardless of how confident the work feels.

When a gate requires a human decision (for example, choosing a license), the gate does
not clear until the decision is **recorded in the named file** — an intention to decide
later is not a cleared gate.
