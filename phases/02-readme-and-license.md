# Phase 02 — repo `README.md` + `LICENSE`

**Status:** ready for review
**Source:** repo plan [Repo-root artifacts to create](../IMPLEMENTATION-PLAN.md) items 2–3,
build-order step 3, and the [Open questions](../IMPLEMENTATION-PLAN.md) license item.

## Objective

Create the repo front door: a `README.md` that explains the repo and indexes its
groupings, and a `LICENSE`. This phase also **resolves the license open question**, which
until now blocked only this file.

## Prerequisite gate

Trigger: about to start phase 02 → action: read the phase index → verification: phase 01
row reads `approved`/`complete` and `CONVENTIONS.md` + `_template/` both exist → proceed
only if all true.

## Required context

- `CONVENTIONS.md` and `_template/` (so the README's install instructions match reality).
- Repo plan's _Portability model_ and _Packaging build step_ (for the install paths).
- The license data points in the repo plan: `anthropics/skills` uses Apache-2.0; the spec
  offers a per-skill `license` frontmatter field.

## Work

1. **Resolve the license.** The repo plan's own recommendation is **Apache-2.0** ("matches
   the ecosystem this repo conforms to"). Confirm this with the human unless already
   decided, then add the corresponding `LICENSE` file at the repo root.
2. Write `README.md` covering:
   - One paragraph on what the repo is and the **grouping-as-portable-unit** idea.
   - A table indexing each grouping (name, one-line purpose, link). Include
     `semiotic-engineering` and `agent-workflow`.
   - Install instructions **per path**: directory copy into `.agents/skills/`; Copilot
     from `dist/copilot/`; Claude Code via `/plugin marketplace add`.
   - The chosen license, named.
3. Where the README describes the Copilot / Claude Code install paths that do not exist
   until phase 06, phrase them as the documented install method (they describe the intended
   artifact); do not fabricate output that isn't there yet — link forward to the packaging
   phase if helpful.

## Gates

**Gate 02.1 — license decision is recorded, not deferred.**
Trigger: license section written → action: confirm a specific license is chosen → verification:
a `LICENSE` file exists at the repo root **and** `README.md` names that same license →
proceed only when both exist and agree. "We'll pick later" does not clear this gate.

**Gate 02.2 — the grouping index is complete and its links resolve.**
Trigger: index table written → action: for each grouping directory present in the repo,
confirm it has a row, and follow every link → verification: run `skill-validator`'s
link check (or equivalent) over `README.md` with **zero broken internal links**, and the
row count equals the number of grouping directories → proceed only when both hold.

**Gate 02.3 — install instructions match the real install units.**
Trigger: install section written → action: cross-check each documented path against the
repo plan's portability model → verification: all three paths are present (`.agents/skills/`
copy, Copilot from `dist/copilot/`, Claude Code marketplace) and none references a
directory the plan does not define → proceed only when all three are correct.

**Gate 02.4 — human approval recorded.**
Trigger: gates 02.1–02.3 clear → action: status `ready for review`, request review →
verification: phase-index row for phase 02 reads `approved`/`complete` → proceed only after
approval.

## Definition of done / handoff

`README.md` and `LICENSE` exist, the license question is closed, all links resolve.
Downstream phases can now reference the chosen license in per-skill `license` frontmatter,
and phase 06 will fill in the real Copilot/Claude Code artifacts the README points at.
