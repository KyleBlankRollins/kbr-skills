# Gates — reference for phase design

## Table of contents

- [Purpose](#purpose)
- [Gate structure](#gate-structure)
- [Common gate patterns](#common-gate-patterns)
- [Writing effective gates](#writing-effective-gates)

## Purpose

This reference documents the gate pattern used throughout the repository's phase files.
It is read by `phase-design` when creating phase files, and by `phase-implementation`
when executing them. Gates are blocking conditions — the next action is impossible until
the gate's condition is satisfied and its evidence is in hand.

This pattern follows the approach described in
[_Rules and Gates_](https://blog.fsck.com/2026/04/07/rules-and-gates/).

## Gate structure

Every gate follows this form:

> **Trigger → required action → verification (a concrete artifact) → proceed only after clearing.**

The verification step always names a concrete, unanswerable check — a command whose
exit code you can read, a file that either exists or does not, a link that resolves or
does not — never a soft self-assessment. The test for a well-formed gate is that it
asks _"Do I have the artifact?"_ (unanswerable by rationalization), not _"Did I do a
good job?"_ (easily rationalized).

## Common gate patterns

### Validation gate

```
**Gate X.Y — [name].**
Trigger: [event that triggers the gate] → action: run [validator/tool] over [target] →
verification: exit 0, [specific condition] → proceed only on a clean run.
```

### Artifact existence gate

```
**Gate X.Z — [name].**
Trigger: [artifact] produced → action: verify [artifact] exists and contains [required
fields] → verification: [artifact] is present and [condition] → proceed only when
verified.
```

### Human approval gate

```
**Gate X.W — [name].**
Trigger: [artifact] ready for review → action: request human review → verification:
status reads `approved` or `complete` → proceed only after approval.
```

## Writing effective gates

1. **Name the evidence.** Every gate must produce or check a concrete artifact. If the
   gate passes, there is something you can point to.
2. **Make it blocking.** A gate that can be deferred is not a gate. If the next step
   can proceed without the gate clearing, the gate is not blocking and should be
   removed or rephrased.
3. **Prefer automated checks.** Where a tool can verify the condition, use it. Reserve
   human gates for decisions that require judgment.
4. **One condition per gate.** A gate that checks two unrelated conditions should be
   split into two gates. Each gate has exactly one verification.
5. **No self-assessment.** "Verify the code is correct" is not a gate — it is a rule.
   "Run the test suite and confirm all tests pass" is a gate.
