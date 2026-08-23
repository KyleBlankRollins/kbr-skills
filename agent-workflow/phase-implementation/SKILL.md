---
name: phase-implementation
description: Executes a bounded work order — either a phase file from phase-design or a set of accepted implementation-review findings — making scoped changes, running relevant gates, and recording validation evidence and finding dispositions. Use when a phase is ready to implement or when implementation-review findings need remediation.
---

# phase-implementation — execute a phase or remediate review findings

## When to use

Use this skill when a phase file is ready to be implemented, or when an
implementation review has produced findings that need remediation. The skill accepts
two work order shapes: a phase file (from `phase-design`) or a set of accepted review
findings (from `implementation-review`).

**Boundary cases this skill does not handle:**

- Designing phases from a plan. That is `phase-design`'s role.
- Reviewing implemented work. That is `implementation-review`'s role.
- Creating or revising implementation plans. That is `implementation-planning`'s role.

## Required context

Before starting, confirm the following are available:

1. **A work order** — either:
   - A phase file (from `phase-design`) with its prerequisite gate cleared, or
   - An implementation review with accepted findings (status `changes requested`) and
     the repository at the state the review assessed.
2. **The repository** — read-write access to the project being implemented.
3. **The disposition table template** — read `assets/disposition-table-template.md` if
   remediating review findings.
4. **The validation evidence reference** — read `references/validation-evidence.md` for
   how to record gate results.

If the work order's prerequisite gate is not cleared, stop and do not proceed. If
remediating, confirm that the review's status is `changes requested` — if it is
`approved`, there is nothing to remediate.

## Method

### Executing a phase work order

1. **Read the phase file.** Understand the objective, required context, work steps,
   gates, and handoff.
2. **Verify the prerequisite gate.** Confirm that the prerequisite gate named in the
   phase file is cleared. If not, stop and report the blocked status.
3. **Gather required context.** Ensure all files and access named in "Required context"
   are available.
4. **Execute the work steps.** Follow the file-level steps in order. For each step:
   - Make the specified changes.
   - Record any deviations from the phase file's instructions.
5. **Run the gates.** For each gate in the phase file:
   - Perform the verification step.
   - Record the result (pass/fail) and the evidence.
   - If a gate fails, stop and report. Do not proceed past a failed gate.
6. **Record validation evidence.** Using `references/validation-evidence.md`, write a
   validation record documenting each gate's result and evidence.
7. **Update the phase index.** If a phase index exists, update the row for this phase:
   - Set gate result to `pass` or `fail`.
   - Link to the validation record.

### Remediating review findings

1. **Read the implementation review.** Understand each finding, its severity, and its
   reference to specific code or artifacts.
2. **Read the disposition table template** from `assets/disposition-table-template.md`.
3. **For each accepted finding (IR-###):**
   - Make the scoped change to address the finding.
   - Do not modify code outside the finding's scope unless necessary to resolve it.
   - Record the disposition (accepted) and the action taken.
4. **For each declined finding:**
   - Record the disposition (declined) and the rationale.
   - Do not make changes for declined findings.
5. **Run the relevant gates.** Re-run the gates from the original phase that are
   affected by the changes. Record results and evidence.
6. **Write the disposition table.** Every finding from the review must appear in the
   table.
7. **Update the phase index.** Record the remediation in the phase's row.

## Output contract

The output depends on the work order:

**Phase execution:**

- Implemented changes in the repository
- A validation record (per `references/validation-evidence.md`) documenting each gate's
  result and evidence
- Updated phase index row (gate result, link to validation record)

**Remediation:**

- Changes addressing accepted findings
- A disposition table keyed to the review's finding IDs
- Updated validation record for re-run gates
- Updated phase index row

## Quality bar

A well-executed phase:

- Follows the phase file's instructions exactly. Deviations are recorded, not hidden.
- Runs every gate. No gate is skipped or assumed to pass.
- Records concrete evidence for each gate. "Gate passed" is not evidence; a test log
  or file existence check is.
- Does not expand scope. The phase file defines the boundary; work outside that
  boundary is a deviation.

**Failure modes to avoid:**

- Skipping gates because "the change is small."
- Making changes outside the work order's scope.
- Remediating without a disposition table. Every finding must be accounted for.
- Self-approving the phase. Set status to `ready for review` when gates pass.

## Handoff

Hand the completed work to the downstream consumer:

- If executing a phase: set the phase status to `ready for review`. The next step is
  `implementation-review` with `scope: phase`.
- If remediating: set the phase status to `ready for review`. The next step is another
  `implementation-review` cycle or project-level review if all phases are complete.

Do not self-approve. Only the reviewer (or the user) can advance the phase from
`ready for review` to `approved` or `changes requested`.
