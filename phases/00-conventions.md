# Phase 00 — `CONVENTIONS.md`, the shared authoring contract

**Status:** not started
**Source:** repo plan [Shared skill-authoring contract](../IMPLEMENTATION-PLAN.md) and
build-order step 1.

## Objective

Produce `CONVENTIONS.md` at the repo root: the single shared skill-authoring contract
every grouping inherits. This is authored **first** because every later phase references
it — the template encodes it, the validator enforces the mechanical parts of it, and the
two groupings are reconciled against it.

## Prerequisite gate

None — this is the first phase.

## Required context

- [`../IMPLEMENTATION-PLAN.md`](../IMPLEMENTATION-PLAN.md), especially the *Shared
  skill-authoring contract*, *Principles*, and *Portability model* sections.
- The Agent Skills specification (https://agentskills.io/specification) for the exact
  frontmatter field rules.
- Anthropic's skill authoring best practices
  (https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices).

## Work

Create `CONVENTIONS.md` covering, at minimum, each item the repo plan lists for the
contract. It must state:

1. **Frontmatter rules** conforming to the Agent Skills spec: required `name`
   (kebab-case, ≤64 chars, **must equal the directory name**) and `description` (≤1024
   chars); which optional spec fields (`license`, `compatibility`, `metadata`) are used;
   and that harness-specific keys (e.g. Claude Code's `disable-model-invocation`) are
   permitted **only when documented as harness-specific**.
2. **Description-writing rules**: third person, keyword-rich, states both *what* and
   *when*, well-differentiated from sibling skills.
3. **The concern checklist** — the six concerns every `SKILL.md` must *address* (when to
   use · required context · method · output contract · quality bar · handoff) — stated
   explicitly as **a checklist of concerns, not mandatory headings**, with the sub-500-line
   `SKILL.md` guidance and progressive-disclosure tiebreaker.
4. **Assets vs. references placement**: a skill's own output template travels in that
   skill's `assets/`; cross-skill material shared within a grouping lives in the
   grouping-level `references/`; file references stay one level deep; reference files over
   ~100 lines open with a table of contents.
5. **The artifact handoff format**: title + status ladder
   (`draft` → `ready for review` → `changes requested` / `approved` → `complete`),
   sources, assumptions/open questions, and acceptance criteria/validation evidence.
6. **Naming**: kebab-case noun phrases for directories and skill names.

Write it as the authority these documents defer to — the agent-workflow plan already
says "not restated in full here so the two documents cannot drift," so `CONVENTIONS.md`
must actually carry that detail.

## Gates

**Gate 00.1 — every contract topic is present.**
Trigger: `CONVENTIONS.md` drafted → action: check each of the six numbered work items
above has a corresponding section in the file → verification: produce a checklist mapping
each of the six items to a heading/anchor in `CONVENTIONS.md`; every item maps to exactly
one location → proceed only when all six map. A missing item means the gate has not
cleared.

**Gate 00.2 — the concern checklist is framed as concerns, not headings.**
Trigger: the concern-checklist section is written → action: read it back and confirm it
instructs authors to *address* the concerns "in whatever structure keeps the skill
concise" and explicitly warns against six mandatory padded headings → verification: the
literal phrase distinguishing "addressed" from "present as a heading" appears in the
section → proceed only when present. (This exists to prevent the *Section-skeleton
boilerplate* risk in the repo plan.)

**Gate 00.3 — frontmatter rule is spec-exact.**
Trigger: the frontmatter section is written → action: confirm it states `name` must equal
the directory name and give the two required fields with their length limits → verification:
the section names both required fields, both limits (64 / 1024), and the
name-equals-directory rule verbatim → proceed only when all three facts are stated.

**Gate 00.4 — human approval recorded.**
Trigger: gates 00.1–00.3 clear → action: set the file's status to `ready for review` and
request human review → verification: the human sets status to `approved` and the phase
index row for phase 00 reads `approved`/`complete` → proceed to phase 01 only after the
index shows approval. (Do not self-approve; per the artifact contract, status is
human-owned.)

## Definition of done / handoff

`CONVENTIONS.md` exists at the repo root, all gates cleared, phase-index row updated.
**Phase 01 consumes it**: the `_template/` skeleton must be a literal, conforming
embodiment of this contract, so any ambiguity found while building the template is a bug
to fix *here* before phase 01 proceeds.
