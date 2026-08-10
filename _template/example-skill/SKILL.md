---
name: example-skill
description: Demonstrates the repository's portable skill shape when an author needs a concise starting point for a new grouping skill and its validation handoff.
---

# Example Skill

Use this skill as a starting point when creating a grouping skill. It is an example,
not a runtime dependency for other skills.

## Before starting

Read the grouping plan and `CONVENTIONS.md`. If either is missing or still `draft`,
stop and request the prerequisite artifact before producing a skill.

## Method

1. State the task trigger and the boundary cases this skill does not handle.
2. Gather only the input artifacts named by the grouping plan and check that they are
   complete enough to use.
3. Apply the skill's repeatable procedure, recording decisions that affect the result.
4. Validate the result against the output contract and run the narrowest relevant check.

## Output and quality

Return the artifact shape promised by the grouping plan, including its status, sources,
assumptions, acceptance criteria, and validation evidence when those fields apply. A
useful result is specific, portable, and actionable; do not invent missing context,
hide failed checks, or replace the requested artifact with general advice.

## Handoff

Hand the validated artifact to the downstream consumer named by the grouping plan only
when its prerequisites and acceptance criteria are satisfied. Otherwise, report the
blocked status, missing input, and next required action.
