# Phase 03 — reconcile `semiotic-engineering/` to the conventions

**Status:** not started
**Source:** repo plan build-order step 4 and the *Grouping plans and repo conventions
diverging silently* risk.

## Objective

Bring the existing `semiotic-engineering/` grouping plan into conformance with the
finalized `CONVENTIONS.md` — **reconcile layout and frontmatter, do not rewrite its
method.** This grouping's plan predates the repo conventions; the goal is to prove the
conventions fit a real, already-planned grouping without forcing a method rewrite.

## Prerequisite gate

Trigger: about to start phase 03 → action: read the phase index → verification: phase 00,
01, and 02 rows all read `approved`/`complete` → proceed only if all three are done. The
conventions and the validator must both exist before reconciliation is meaningful.

## Required context

- `CONVENTIONS.md`, `_template/`, and the working `skill-validator` (phases 00–01).
- [`../semiotic-engineering/IMPLEMENTATION-PLAN.md`](../semiotic-engineering/IMPLEMENTATION-PLAN.md)
  — the grouping plan being reconciled.

## Work

This phase reconciles the **plan document and directory layout**, not the skill bodies
(those are built in phase 05). Specifically:

1. Compare the grouping's declared layout (`references/sim-method.md`,
   `references/glossary.md`, `references/contract-format.md`, `se-audit/SKILL.md`,
   `se-design/SKILL.md`) against the required spine in `CONVENTIONS.md` and `_template/`.
   Record any deviation and reconcile it **explicitly** in the plan — the risk this phase
   exists to prevent is a quiet exception the next author copies.
2. Confirm the grouping's frontmatter intentions match the contract: `name` equals
   directory, description rules, and that `disable-model-invocation` (used by both SE
   skills) is documented as harness-specific per `CONVENTIONS.md`.
3. Confirm the grouping's shared-`references/` model matches the repo's resolved decision
   (grouping-level `references/` as the DRY source; vendoring handled by the build). The SE
   plan's own open question on this should be closed by pointing at the repo decision.
4. Do **not** change the SE method (the SIM engine, the three finding types, the scope
   fence). If a convention appears to force a method change, that is a repo-level conflict:
   stop and raise it against `CONVENTIONS.md` rather than editing the method.

## Gates

**Gate 03.1 — every layout deviation is reconciled in writing.**
Trigger: layout compared → action: produce a deviation list (grouping layout vs. spine) →
verification: each item on the list is marked resolved with the specific edit made, and the
list has zero unresolved items → proceed only when the list is empty of open items. An
undocumented deviation is a failed gate.

**Gate 03.2 — no method rewrite occurred.**
Trigger: reconciliation edits made → action: `git diff` the SE plan → verification: the
diff touches layout/frontmatter/references-model wording only; the SIM method, finding
types, and scope-fence sections are unchanged → proceed only when the diff contains no
method edits. If the diff shows a method change, revert it and raise a repo-level conflict.

**Gate 03.3 — frontmatter intentions are spec-conformant.**
Trigger: frontmatter reviewed → action: check each planned skill's `name`/`description`
intent against `CONVENTIONS.md` and confirm `disable-model-invocation` is flagged
harness-specific → verification: a checklist shows both skills conform and the harness-specific
key is documented as such → proceed only when the checklist is fully checked.

**Gate 03.4 — human approval recorded.**
Trigger: gates 03.1–03.3 clear → action: status `ready for review`, request review →
verification: phase-index row for phase 03 reads `approved`/`complete` → proceed only after
approval.

## Definition of done / handoff

`semiotic-engineering/IMPLEMENTATION-PLAN.md` conforms to the repo conventions in layout,
frontmatter, and references model, with its method intact and every deviation documented.
**Phase 05 builds this grouping's actual skill files** against the reconciled plan.
