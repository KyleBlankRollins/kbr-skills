# Communicability Audit: `_template/example-skill`

**Status:** ready for review
**Date:** 2026-08-22
**Auditor:** se-audit (dogfood run)

## Artifact audited

- **Name:** example-skill
- **Location:** `_template/example-skill/SKILL.md`
- **Version:** as committed (35 lines)

## Persona

- **Expertise level:** competent — familiar with agent skill conventions and Markdown
  authoring
- **Conventions already held:** knows Agent Skills specification, has read other
  `SKILL.md` files in this repository
- **Goal:** understand how to create a new skill by reading this template

## Oracle (derived intent)

No communicability contract exists for this artifact. The intended meta-message is
derived from its stated purpose (frontmatter description):

> "This skill demonstrates the repository's portable skill shape when an author needs a
> concise starting point for a new grouping skill and its validation handoff."

Derived intended meta-message: _"You are an author creating a new skill in this
repository; this template shows you the required structure — frontmatter, method,
output contract, and handoff — so you can fill in your skill's specifics without
starting from scratch."_

## Reconstructed meta-message

To a competent author familiar with skill conventions, this artifact says: _"Here is a
minimal skill file. Read the grouping plan and CONVENTIONS.md first, then follow the
four-step method, produce the promised artifact, and hand it off when criteria are
met."_

## Findings

| ID    | Type               | Sign(s)                                                                                            | Finding                                                                                                                                                                                                                                                                                                                                                                                                                                                                | CEM tag        | Severity |
| ----- | ------------------ | -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | -------- |
| F-001 | Underdetermination | `## Before starting` heading + "Read the grouping plan and CONVENTIONS.md"                         | The "Before starting" section instructs the reader to read the grouping plan and CONVENTIONS.md, but does not specify _what_ in those documents to look for. A competent author knows this, but a novice may not know when they have read "enough." The section conflates prerequisite reading with prerequisite status-checking.                                                                                                                                      | Not understood | low      |
| F-002 | Absence            | No "Required context" section                                                                      | The skill lacks an explicit "Required context" section (per CONVENTIONS.md concern checklist). The "Before starting" section partially fills this role but does not name the minimum artifacts and access needed to begin, nor what to do when a prerequisite is missing.                                                                                                                                                                                              | Not found      | medium   |
| F-003 | Absence            | No "Quality bar" section                                                                           | The skill lacks an explicit quality bar section. "Output and quality" describes the output shape but does not define what makes the result actionable, nor does it call out failure modes or unacceptable shortcuts.                                                                                                                                                                                                                                                   | Not found      | medium   |
| F-004 | Contradiction      | Frontmatter description vs. `## Output and quality` body                                           | The frontmatter description says the skill "demonstrates the repository's portable skill shape" and is for use "when an author needs a concise starting point." However, the "Output and quality" section says "Return the artifact shape promised by the grouping plan" — but this template _is_ the starting point, not a skill that returns an artifact. The description implies the template is a reference, while the body implies it is an executable procedure. | Not coherent   | high     |
| F-005 | Underdetermination | `## Handoff` — "Hand the validated artifact to the downstream consumer named by the grouping plan" | The handoff instruction assumes a grouping plan exists and names a downstream consumer. For a template that is itself the starting point, there is no grouping plan and no downstream consumer. The instruction is ambiguous about whether the template author should _create_ a grouping plan or whether one already exists.                                                                                                                                          | Not understood | medium   |

## Summary

The example-skill template serves its purpose as a minimal structural reference but
contains a fundamental contradiction: it presents itself as both a reference template
(what a skill looks like) and an executable procedure (what a skill does). This
ambiguity is most visible in finding F-004, where the frontmatter describes a
demonstration but the body describes an execution.

For a template that is purely a reference (not a runtime skill), the body should
consistently describe what the sections _are_ and _contain_, not what the reader
should _do_. Alternatively, if it is meant to be an executable skill, it needs the
full concern checklist (Required context, Quality bar) and a clear trigger scenario.

**Recommendation:** Resolve the template's identity. Either:

1. Make it a pure reference: describe each section's purpose and content, remove
   imperative instructions ("Read the grouping plan" → "The grouping plan and
   CONVENTIONS.md are prerequisites").
2. Make it a runnable skill: add Required context and Quality bar sections, clarify
   the trigger scenario, and ensure the method produces a verifiable output.
