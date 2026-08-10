# Skill Authoring Conventions

**Status:** approved (conventions, not a work artifact)

This document is the shared authoring contract for every grouping in `kbr-skills`.
It is authoritative where a grouping plan is silent or less specific. A grouping
must remain self-contained when copied out of this repository, and its skills must
be usable as raw Markdown without a build step.

A grouping is a directory containing its skill directories plus an optional
grouping-level `references/` directory for material shared by those skills. Each
skill directory contains its own `SKILL.md` and may contain skill-owned assets and
references.

## 1. Frontmatter

Every skill is a directory containing a `SKILL.md` file. Its YAML frontmatter must
conform to the [Agent Skills specification](https://agentskills.io/specification):

```yaml
---
name: example-skill
description: Extracts tables from PDF invoices into CSV; use when a user provides a PDF invoice and asks for structured line-item data.
---
```

Required fields:

- `name` is a kebab-case identifier of no more than 64 characters.
  The frontmatter `name` **must equal the directory name** containing `SKILL.md`.
- `description` is a plain-text description of no more than 1024 characters. It is
  the primary triggering surface; follow the description rules below.

Optional Agent Skills specification fields may be used when they carry useful
information:

- `license` identifies the license applying to the skill.
- `compatibility` records relevant environment or tool requirements.
- `metadata` stores additional structured values such as author or version.

Other frontmatter keys are permitted only when they are explicitly documented as
harness-specific. For example, Claude Code's
`disable-model-invocation` may be used for Claude Code behavior, but it must be
identified as such and must not be treated as portable contract data. A skill must
not require another harness to interpret a harness-specific key.

Do not put arbitrary prose, undocumented keys, or build-only configuration in
frontmatter. Keep the body portable Markdown.

## 2. Descriptions

Write each description in the third person and make it keyword-rich without making
it vague. It must state both:

- **what** the skill does or produces; and
- **when** an agent should use it, including the recognizable task, artifact, or
  decision that triggers it.

Descriptions are intentionally direct: models tend to under-trigger skills, so the
description should clearly signal that the skill applies. At the same time, make it
well-differentiated from sibling skills. Name the distinctive input, method, output,
or boundary that separates it from nearby skills; do not rely on near-synonyms that
make selection ambiguous.

## 3. Concern checklist

Every `SKILL.md` must address each concern below. This is a checklist of concerns,
not a list of mandatory headings. Authors should address them in whatever structure
keeps the skill concise; the concerns must be **addressed**, not merely **present as
a heading**. Do not pad every skill with six mandatory sections.

- **When to use:** identify the triggering task and the cases that are outside
  the skill's boundary. The frontmatter description does most of this work.
- **Required context:** state the minimum artifacts, access, and input status
  needed to begin, plus what to do when a prerequisite is missing or not met.
- **Method:** give the short, repeatable procedure, including meaningful
  decisions, checks, and stopping conditions.
- **Output contract:** specify the required artifact shape, headings or records
  where needed, and validation evidence the result must contain.
- **Quality bar:** define what makes the result actionable and call out the
  important failure modes or unacceptable shortcuts.
- **Handoff:** identify the downstream consumer, if any, and the status or other
  preconditions required before handing the artifact onward.

Assume a capable model and remove anything that does not earn its tokens. Keep each
`SKILL.md` under 500 lines. Use progressive disclosure when detail is useful but
would make the skill noisy: put on-demand method material in an appropriate
reference file, while keeping the skill's trigger, essential procedure, contract,
and boundaries visible. When brevity and completeness appear to conflict, use
progressive disclosure and the Anthropic
[skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
as the tiebreaker.

## 4. Assets and references

Keep material with the narrowest ownership that still makes it available where it is
needed:

- A skill's own output template belongs in that skill's `assets/` directory and
  travels with the skill that produces it.
- Method or reference material shared by more than one skill in the same grouping
  belongs in the grouping-level `references/` directory. This is the DRY source of
  truth; packaging may vendor it into individual skills for a single-skill install
  target. Packaging is the build-time transformation that prepares source
  groupings for a harness-specific install format; it produces derived outputs and
  must not be required for the raw source grouping to work.
- References from `SKILL.md` must stay one level deep. A skill may link to files in
  its own directory or its grouping-level `references/`, but references must not
  form a chain that requires walking through another reference file to discover
  required context.
- Reference files longer than approximately 100 lines should open with a table of
  contents.

Do not place a cross-skill dependency in a skill call. Inline the necessary method or
bundle it as a reference file the skill can read. Do not make a skill depend on the
exact wording of another skill's output template; consume the artifact contract and
validate the artifact instead.

## 5. Artifact handoff

An artifact that carries planning, review, implementation, or validation work must
be a Markdown file with enough context for a fresh agent to continue without the
prior conversation. At minimum, include:

- a clear title;
- a status from this ladder, in order: `draft` -> `ready for review` -> either
  `changes requested` or `approved` -> `complete`;
- source artifacts and references used;
- explicit assumptions and open questions; and
- acceptance criteria and/or validation evidence when the artifact proposes or
  reports work.

Status has an owner. The producing skill may set an artifact to `draft` or
`ready for review`; a reviewer may set `changes requested` or `approved`; completion
is recorded by the downstream or receiving skill after it verifies that the approved
work and its validation evidence are present. Do not self-approve an artifact. A
handoff is complete only when the receiving skill can identify the artifact,
understand its current status, verify its prerequisites, and continue from the
recorded evidence.

## 6. Naming

Use kebab-case noun phrases for grouping directories, skill directories, and skill
names. Names should be short, specific, and stable. A skill directory name and its
frontmatter `name` are the same identifier, so changing one requires changing the
other and checking all references and packaging outputs.

Prefer names such as `semiotic-engineering`, `plan-review`, and `research-synthesis`.
Avoid spaces, underscores, camelCase, opaque abbreviations, verbs that describe a
single transient action, and names that differ from a sibling only by a synonym.

## Authoring checklist

Before requesting review of a grouping or skill, confirm:

- frontmatter passes the specification and `name` equals its directory name;
- the description states what and when, in third person, and is distinct from
  sibling descriptions;
- all six concerns are addressed without padded mandatory headings;
- assets and references follow the ownership and depth rules;
- every handoff artifact contains the required status and evidence; and
- names use stable kebab-case noun phrases.

This checklist is a review aid, not a substitute for the artifact's own output
contract or for automated conformance validation.
