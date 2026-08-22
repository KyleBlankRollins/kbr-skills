# Phase 04 — reconcile `agent-workflow/` plan + resolve its name

**Status:** ready for review
**Source:** repo plan build-order step 5, the _Known groupings_ note, and the
[Open questions](../IMPLEMENTATION-PLAN.md) grouping-name item.

## Objective

Reconcile the `agent-workflow/` grouping plan against the finalized conventions and
**resolve the grouping's name**, which is an open question the repo plan says must be
decided before the directory is finalized. The agent-workflow plan already defers to
`CONVENTIONS.md`, so this is mostly confirming layout and frontmatter match — plus closing
the name.

## Prerequisite gate

Trigger: about to start phase 04 → action: read the phase index → verification: phase 00,
01, 02 rows read `approved`/`complete` → proceed only if all true. (Phase 03 is not a hard
prerequisite — the two groupings are independent — but both must be reconciled before phase
05.)

## Required context

- `CONVENTIONS.md`, `_template/`, working `skill-validator`.
- [`../agent-workflow/IMPLEMENTATION-PLAN.md`](../agent-workflow/IMPLEMENTATION-PLAN.md).
- The repo plan's note that this grouping must state what it encodes beyond
  `obra/superpowers`: the multi-model role split and the artifact-status handoff contract.

## Work

1. **Resolve the name.** The directory is a working name; alternatives are `dev-workflow`
   and `build-loop`. Get the human's decision and record it. If the name changes, rename the
   directory and update every reference to it (the repo plan's layout/table, the grouping
   plan's own header and internal links).
2. Compare the grouping's declared directory layout (six skills, each with its `assets/`
   and, for `phase-design`/`phase-implementation`, `references/`) against the required spine
   in `CONVENTIONS.md`/`_template/`. Record and reconcile deviations explicitly.
3. Confirm the two workflow-specific contract points are consistent with `CONVENTIONS.md`
   and not silently redefining it: the input-status precondition and the finding-ID /
   disposition-table conventions.
4. Confirm the plan states its differentiation from `obra/superpowers` (multi-model role
   split; artifact-status handoff), per the repo plan.
5. Do not collapse or expand the six-skill set or rewrite its method here; that is the
   grouping's own concern. This phase is layout/frontmatter/name reconciliation only.

## Gates

**Gate 04.1 — the name is decided and applied everywhere.**
Trigger: name chosen → action: if the name changed, grep the repo for the old name →
verification: `grep -rn "<old-name>" .` (excluding `.git`) returns **zero** hits outside
historical/plan-narrative context, and the directory on disk matches the chosen name →
proceed only when the grep is clean. If the name is unchanged, record that decision
explicitly; an unrecorded name is a failed gate.

**Gate 04.2 — every layout deviation is reconciled in writing.**
Trigger: layout compared → action: produce a deviation list (grouping layout vs. spine) →
verification: each item marked resolved with the edit made; zero unresolved items → proceed
only when empty of open items.

**Gate 04.3 — workflow-specific contract points don't redefine the shared contract.**
Trigger: contract points reviewed → action: diff the input-status and finding-ID rules in
the grouping plan against `CONVENTIONS.md` → verification: they _extend_ the shared contract
(add specifics) rather than contradict it; any conflict is raised as a repo-level question →
proceed only when there is no contradiction.

**Gate 04.4 — differentiation from prior art is stated.**
Trigger: plan reviewed → action: locate the passage describing what this grouping encodes
beyond `obra/superpowers` → verification: the plan explicitly names both the multi-model
role split and the artifact-status handoff contract → proceed only when both are present.

**Gate 04.5 — human approval recorded.**
Trigger: gates 04.1–04.4 clear → action: status `ready for review`, request review →
verification: phase-index row for phase 04 reads `approved`/`complete` → proceed only after
approval.

## Definition of done / handoff

The `agent-workflow` grouping plan conforms to the conventions, its name is settled and
applied consistently, and its differentiation is stated. **Phase 05 builds both groupings'
skill files.**
