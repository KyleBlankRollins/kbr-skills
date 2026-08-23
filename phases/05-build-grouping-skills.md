# Phase 05 — build the grouping skills + dogfood

**Status:** ready for review
**Source:** repo plan build-order step 6 and the _Acceptance criteria_.

## Objective

Author the actual `SKILL.md` files (and their `assets/` / `references/`) for the two
groupings, each per its own grouping plan and build order, and **dogfood at least one
grouping end to end** before declaring the conventions stable. For these
workflow-enabler skills, real use is the validation — not per-skill test scenarios.

## Prerequisite gate

Trigger: about to start phase 05 → action: read the phase index → verification: phases 00,
01, 02, **03, and 04** all read `approved`/`complete` → proceed only if all five are done.
Both grouping plans must be reconciled before their skills are written, or the skills
inherit the divergence this build order exists to prevent.

## Required context

- `CONVENTIONS.md`, `_template/`, working `skill-validator`.
- The reconciled grouping plans and their internal build orders:
  - `semiotic-engineering`: `references/sim-method.md` → `contract-format.md` +
    `glossary.md` → `se-audit/SKILL.md` → `se-design/SKILL.md` → grouping `README.md` →
    dogfood `se-audit`.
  - `agent-workflow`: first-version scope is `implementation-planning`, `plan-review`,
    `phase-design`, `phase-implementation`; then `implementation-review`; then
    `research-synthesis`.

## Work

Build **grouping by grouping**, each following its own plan's build order. Within a
grouping, build shared `references/` before the skills that read them, and each skill's
own `assets/` templates alongside it. Keep every `SKILL.md` under the line budget by moving
detail into on-demand reference files, per `CONVENTIONS.md`.

Because this is the phase with the most authored surface, treat each skill as its own
mini work order: write it, validate it, and address the concern checklist before moving to
the next.

Note on portability: where a plan resolved a runtime dependency by **inlining or
bundling a reference file** (SE's SIM method and grilling engine; agent-workflow's
avoidance of a top-level orchestrator), the built skill must contain the inlined/bundled
form — **no skill-to-skill runtime invocation**.

## Gates

**Gate 05.1 — the whole source tree validates clean.**

> **Policy tightening (recorded 2026-08-22):** the original gate text said "zero errors
> (warnings allowed)". The validator treats warnings as non-zero exits, so this is now
> tightened to **zero unapproved warnings**. Approved warnings are precisely allowlisted:
> (1) the `disable-model-invocation` harness-specific key on the two SE skills, and
> (2) parent-reference escapes targeting `../references/` in the SE grouping (the
> grouping-level shared-reference model per `CONVENTIONS.md` §4). Everything else must
> pass clean. `tools/validate-skills` enforces this allowlist. Link validation has no
> documented exception, so any link-validator warning or error fails. Phase 06 validates
> its vendored packaging output with the target-directory form
> `tools/validate-skills --strict dist/copilot`, which fails on **any** warning or error
> (including the source-level allowlisted ones) — vendored output must be
> self-contained with zero warnings.

Trigger: a grouping's skills authored → action: run `skill-validator` over the entire
source tree (it auto-discovers every skill in a multi-skill directory) → verification: exit
`0`, **zero unapproved warnings** across all skills → proceed to the next grouping/skill
only on a clean run.

**Gate 05.2 — every `SKILL.md` addresses the concern checklist (manual).**
Trigger: a `SKILL.md` written → action: check it against the six concerns from
`CONVENTIONS.md` → verification: a per-skill checklist shows each concern _addressed_
(not necessarily as a heading), with **no six-empty-heading padding** → proceed only when
every concern is addressed. This is the manual review the validator cannot do.

**Gate 05.3 — no cross-skill runtime invocation.**
Trigger: skills written → action: search each `SKILL.md` for instructions to _call/invoke_
another skill at runtime → verification: `grep -rniE "invoke|call the .* skill|run /" */SKILL.md`
surfaces no runtime cross-skill call; every shared method is present as an inlined procedure
or a bundled reference file the skill _reads_ → proceed only when the search is clean of
runtime calls.

**Gate 05.4 — `name` equals directory for every skill.**
Trigger: skills written → action: run the validator naming check across both groupings →
verification: zero naming errors reported → proceed only when clean.

**Gate 05.5 — at least one grouping is dogfooded end to end.**
Trigger: a grouping's first-version skills are built and validate clean → action: actually
run the grouping on a real task (e.g. run `se-audit` against a small real library; or run
the `agent-workflow` loop to produce a plan/phase set) → verification: a real output
artifact exists from that run, and any method gap it exposed is either fixed or recorded as
a follow-up → proceed to declaring the conventions stable only after one grouping has a real
dogfood artifact. A skill that has never been run does not clear this gate.

**Gate 05.6 — human approval recorded.**
Trigger: gates 05.1–05.5 clear → action: status `ready for review`, request review →
verification: phase-index row for phase 05 reads `approved`/`complete` → proceed only after
approval.

## Definition of done / handoff

Both groupings' first-version skills exist and validate clean, address the concern
checklist, contain no runtime cross-skill calls, and at least one grouping has been
dogfooded on a real task. **Phase 06 builds the packaging step against these real skills** —
it needs authored groupings to feed the transform.
