---
name: example-skill
description: Structural template for a new grouping skill — shows the required shape, concern checklist, and section pattern. Copy this directory and rename it to create a new skill within a grouping.
---

# Example Skill — structural template

This is a **structural template**, not a runnable skill. It exists to show the
required shape every skill in this repository follows. Copy this directory, rename
it to your skill's name (must match the `name` frontmatter field), and replace the
content below with your skill's actual method.

A new skill does not inherit this template as a dependency; it is a copy-to-start
artifact only.

## When to use (template placeholder)

Replace this section with the skill's triggering surface. State what the skill does,
when to use it, and the boundary cases it does not handle. Use the description field
in frontmatter as the primary trigger; expand here only if the frontmatter cannot
carry it.

## Required context (template placeholder)

Replace this section with the minimum artifacts and access needed to begin. If the
required context is not available, stop and request it.

## Method (template placeholder)

Replace this section with the skill's repeatable procedure. Keep it concise; move
detail to reference files loaded on demand.

## Output contract (template placeholder)

Replace this section with the artifact shape the skill produces — the required
headings, decision records, or validation evidence.

## Quality bar (template placeholder)

Replace this section with what makes the output actionable, and the failure modes to
avoid.

## Handoff (template placeholder)

Replace this section with the downstream consumer of the artifact and the
preconditions for handoff.
