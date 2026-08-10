# Phase 01 — `_template/` skeleton + `skill-validator` wiring

**Status:** approved
**Source:** repo plan [Repository layout](../IMPLEMENTATION-PLAN.md),
[Validation and conformance](../IMPLEMENTATION-PLAN.md), and build-order step 2.

## Objective

Encode `CONVENTIONS.md` as a runnable starting point (`_template/`) and wire
`skill-validator` into pre-commit so conformance is checked automatically from the first
authored skill onward. After this phase, every later phase can rely on the validator as a
gate mechanism.

## Prerequisite gate

Trigger: about to start phase 01 → action: read the phase index → verification: phase 00
row reads `approved` or `complete` and `CONVENTIONS.md` exists at the repo root →
proceed only if both true. If `CONVENTIONS.md` is missing, stop and return to phase 00.

## Required context

- `CONVENTIONS.md` (from phase 00) — the template must embody it.
- Repo plan's _Repository layout_ block for the required grouping spine.
- `skill-validator` docs (https://github.com/agent-ecosystem/skill-validator), including
  its pre-commit hooks.

## Work

1. Create the `_template/` grouping skeleton with the required spine:
   ```
   _template/
     IMPLEMENTATION-PLAN.md   # a fill-in grouping plan stub that defers to ../CONVENTIONS.md
     README.md                # grouping README stub
     references/.gitkeep
     example-skill/
       SKILL.md               # a minimal spec-conforming skill embodying the concern checklist
   ```
   `example-skill/SKILL.md` must have `name: example-skill` (equal to its directory) and a
   well-formed description, and must _address_ the six concerns without padding into six
   empty headings.
2. Install `skill-validator` as a dev-time dependency and add its pre-commit hook(s) so a
   commit touching any `SKILL.md` runs the validator on the source tree.
3. Configure validator thresholds per the repo plan: **spec/structure/link/budget checks
   are errors; the content-quality style metrics are warnings only** (imperative language,
   code-block ratios, information density) until a real grouping calibrates them.
4. Document the dev setup (install command + how the hook runs) briefly in the template's
   README or a short `CONTRIBUTING`-style note, since the validator is a dev dependency and
   must not leak into skill bodies.

## Gates

**Gate 01.1 — the template validates clean.**
Trigger: `_template/` created → action: run `skill-validator` against `_template/` →
verification: the command exits `0` with **zero errors** (warnings permitted) → proceed
only on a zero-error run. Paste/keep the validator output as the evidence.

**Gate 01.2 — `name` equals directory, checked by the tool, not by eye.**
Trigger: `example-skill/SKILL.md` written → action: run the validator's naming check →
verification: validator reports no naming error for `example-skill` → proceed only when
clean. (Manual inspection does not satisfy this gate; the tool's result does.)

**Gate 01.3 — the pre-commit hook actually fires and can fail.**
Trigger: hook installed → action: temporarily introduce a deliberate spec violation in
`example-skill/SKILL.md` (e.g. blank the `description`) and attempt a commit → verification:
the commit is **blocked** by the validator hook; then revert the violation and confirm the
commit succeeds → proceed only after observing both the block and the subsequent pass. A
hook that does not block on a known-bad input has not cleared this gate.

**Gate 01.4 — errors-vs-warnings split is configured as specified.**
Trigger: thresholds configured → action: inspect the validator config → verification: the
config shows spec/structure/link/budget as error-level and the content-style metrics as
warning-level → proceed only when the split matches the repo plan.

**Gate 01.5 — human approval recorded.**
Trigger: gates 01.1–01.4 clear → action: set status `ready for review`, request review →
verification: phase-index row for phase 01 reads `approved`/`complete` → proceed to phase 02
only after approval. **Result:** approved by human review on 2026-08-09.

## Validation evidence

- Gate 01.1: `skill-validator check _template` exited `0`; one skill validated with no
  errors or warnings.
- Gate 01.2: the validator reported `name: "example-skill" (valid)` for
  `_template/example-skill`.
- Gate 01.3: `pre-commit run skill-validator --files _template/example-skill/SKILL.md`
  exited `1` after `description` was blanked and reported `description is required`; the
  restored skill passed the same hook.
- Gate 01.4: `tools/validate-skills` runs `validate structure --strict` and
  `validate links` as blocking checks, then runs `analyze content` under an explicit
  warnings-only policy.

## Definition of done / handoff

`_template/` exists and validates clean, the pre-commit hook demonstrably blocks bad
commits, and the error/warning split is configured. **Every subsequent phase** now uses
"run `skill-validator`, zero errors" as a concrete gate artifact, and a new grouping can be
started by copying `_template/`.
