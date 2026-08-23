# Phase 03 — reconcile `semiotic-engineering/` to the conventions

**Status:** approved
**Source:** repo plan build-order step 4 and the _Grouping plans and repo conventions
diverging silently_ risk.

## Objective

Reconcile the `semiotic-engineering/` grouping directory against the finalized
`CONVENTIONS.md`. The grouping plan predates the repo-level conventions; its layout,
frontmatter, and reference structure must be brought into alignment without rewriting
the method these skills already encode.

## Prerequisite gate

Trigger: about to start phase 03 → action: read the phase index → verification: phases 00,
01, and 02 all read `approved`/`complete` → proceed only if all three are done.

## Required context

- `CONVENTIONS.md` (the finalized contract)
- `_template/` (the expected grouping shape, for comparison)
- The existing `semiotic-engineering/` directory — its plan, skills, and references
- The [`references/glossary.md`](semiotic-engineering/references/glossary.md) and
  [`references/contract-format.md`](semiotic-engineering/references/contract-format.md)
  from the working plan

## Work

1. **Read the existing grouping** — its `IMPLEMENTATION-PLAN.md`, `README.md`,
   `se-audit/SKILL.md`, `se-design/SKILL.md`, and the shared references.
2. **Compare against `CONVENTIONS.md`** — check each dimension: frontmatter (name,
   description, required fields), directory layout, reference placement, asset
   placement, naming conventions, and the concern checklist.
3. **Reconcile each difference** — for each gap found, either fix it (if it's a
   formatting or structural issue) or document it as a deliberate exception (if it's a
   method constraint that the conventions should accommodate).
4. **Validate** — run `skill-validator` over the grouping and confirm zero unapproved
   warnings.

## Gates

**Gate 03.1 — every SKILL.md frontmatter matches CONVENTIONS.md.**
Trigger: reconciliation done → action: check each `name` equals its directory name,
description is present and max 1024 chars, all required fields present → verification:
nothing to fix, or a committed diff showing the fix.

**Gate 03.2 — the concern checklist is addressed in every skill.**
Trigger: before marking done → action: manual check against the six concerns from
CONVENTIONS.md → verification: every concern is addressed in each SKILL.md, without
six-heading-padding boilerplate.

**Gate 03.3 — the grouping validates clean.**
Trigger: after all edits → action: run `skill-validator` over the grouping →
verification: exit 0, zero unapproved warnings.

**Gate 03.4 — human approval recorded.**
Trigger: gates 03.1–03.3 clear → action: status `ready for review`, request review →
verification: phase-index row for phase 03 reads `approved`/`complete` → proceed only
after approval.

## Definition of done / handoff

The `semiotic-engineering/` directory conforms to `CONVENTIONS.md` without losing its
method. The next phase reconciles the `agent-workflow/` grouping against the same
conventions.
