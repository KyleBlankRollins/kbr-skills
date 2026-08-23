# Agent Workflow — grouping implementation plan

**Status:** complete (initial build delivered)

Part of the `kbr-skills` repository (see the repo-level plan at
[`../IMPLEMENTATION-PLAN.md`](../IMPLEMENTATION-PLAN.md)). This is the build plan for the
**`agent-workflow`** grouping: a family of portable skills that encode my typical
research → plan → review → build loop. It describes the source workflow first, then the
skills that generalize it. The grouping inherits the repo-wide skill-authoring contract
(`../CONVENTIONS.md`); only conventions specific to this workflow are restated here.
**The initial build is delivered: all six skills exist, validate clean, and pass the
packaging build.**

> The grouping name was settled as `agent-workflow` per the phase-04 reconciliation
> (2026-08-22). The alternatives `dev-workflow` and `build-loop` were considered and
> set aside; the original name is kept.

> **Differentiation from [`obra/superpowers`](https://github.com/obra/superpowers).** This
> grouping shares a lineage with Jesse Vincent's rules-and-gates-post-inspired skills and
> encodes a similar research → plan → review → build loop. It differs in two ways that
> are embedded in the design below: (1) a **multi-model role split** where Opus-class
> agents handle planning and review while a cheaper model handles bounded implementation
> (see [Participants](#participants)); and (2) an **artifact-status handoff contract**
> where each artifact carries an explicit status ladder (`draft` → `ready for review` →
> `changes requested`/`approved` → `complete`) and the consuming skill gates on that
> status (see [Shared Artifact Contract](#shared-artifact-contract)). Superpowers encodes
> a single-agent workflow; this grouping is built for a multi-agent, multi-model pipeline.

## Participants

- Me. A human who sets goals and does research and review of implementations. Sometimes, I write my own code, but I often leave the implementation to AI agents.
- PLANNING AGENT. A planning agent that uses at least Opus-level models. The agent takes research notes or SPEC files as inputs and creates an implementation plan.
- BUILDER AGENT. An implementation agent. Usually uses a model like Codex 5.3 or GPT 5.6 Luna. They don't need to be super capable models because they're working off of very well defined guidance in phase docs.
- REVIEWER AGENT. Another Opus-level agent that reviews both implementation plans and completed work. In other words, it validates outputs from both PLANNING AGENT and BUILDER AGENT.

## Workflow

1. I research the project. Write notes, sometimes use AI to help me. Then, I compile my notes into a single document. Sometimes, this turns into a full SPEC document. Sometimes, it's a structured file of findings and high-level direction.

- OUTCOME: At the end of my research, there's always ONE main artifact document in markdown format.

2. PLANNING AGENT: If working against a findings doc with high level guidance, I ask PLANNING AGENT to synthesize the findings and create an implementation plan. The plan turns the findings into real work. If working against a SPEC, I ask PLANNING AGENT to create an implementation plan based on the SPEC.

- OUTCOME: PLANNING AGENT creates a single-file implementation plan.

3. REVIEWER AGENT: I ask REVIEWER AGENT to look over the implementation plan. I specifically ask it to look for any gaps or assumptions that need to be clarified. Depending on the situation, I'll also ask it to look for software architecture best practices and greenfield project best practices.

- OUTCOME: A markdown file that contains a review of the implementation plan.

4. PLANNING AGENT: Implements feedback from the review.

- OUTCOME: The implementation plan is updated

5. PLANNING AGENT: I ask PLANNING AGENT to break the implementation plan into smaller chunks of work. My typical phrasing looks like this: "Break this plan into discrete phases of work. Each phase should have its own markdown file and be written for AI agent implementation. Include gates as details in this article: https://blog.fsck.com/2026/04/07/rules-and-gates/"

- OUTCOME: A set of markdown phase files that follow this naming convention: `00-some-topic`, `01-some-topic`, etc. Typically, these live within a dedicated directory.

6. BUILDER AGENT: I create a builder agent and ask it to implement the first phase of the project, giving it a direct link to the respective phase file.

- OUTCOME: The phase work is implemented and the specified gates pass

7. REVIEWER AGENT: I ask the REVIEWER AGENT to review the implemented work.

- OUTCOME: A markdown file that contains a review of the phase's work

8. BUILDER AGENT: I ask the builder agent to implement feedback from the phase review

- OUTCOME: The phase work is updated

9. BUILDER AGENT: I clear the BUILDER AGENT's context or start a new BUILDER AGENT and continue until all phase work is complete. Repeating the review cycle for each phase.

- OUTCOME: All phase work is completed and reviewed. All gates pass.

10. REVIEW AGENT: I ask the REVIEW AGENT to review ALL of the completed project work. This last review is important for identifying drift.

- OUTCOME: A markdown file that contains a review of the project's work

11. BUILDER AGENT: I ask the builder agent to implement feedback from the project review

## Portable Skill Architecture

The workflow should be encoded as skills that transform one durable artifact into
another. Agent roles and harness features are orchestration concerns: any capable
agent can activate the appropriate skill for its current artifact and assignment.

Each skill should be independently usable. A user should be able to give an agent a
single artifact and request the skill's output without first running the whole
workflow.

### Shared Artifact Contract

The generic handoff format — Markdown files carrying a title, status, sources,
assumptions, and acceptance criteria — is defined once for the whole repo in
`../CONVENTIONS.md`. This section records the additions specific to the workflow
grouping.

The skills use Markdown files as their handoff format. Each artifact should contain:

- A clear title and status (`draft`, `ready for review`, `changes requested`,
  `approved`, or `complete`)
- The source artifacts, repository areas, and external references it relies on
- Explicit assumptions, open questions, and decisions where applicable
- Acceptance criteria or validation evidence when it proposes or reports work

Artifacts should be specific enough that a fresh agent can continue the work without
access to the previous agent's conversation. Links and repository-relative paths are
portable; references to a particular model, editor, agent framework, or tool are not.

The `changes requested` status exists so that a reviewed artifact can express "this
was assessed and needs work" — the state that planning and implementation revision
consume. Status is owned by the human, not the skills: a skill reads status to decide
whether it may begin (for example, `phase-design` refuses or warns on a plan that is
not `approved`), but only the human advances an artifact from `ready for review` to
`approved` or `changes requested`.

**Findings carry stable IDs.** Because dispositions must survive a context wipe,
review artifacts number every finding with a short prefixed ID (`PR-003` for plan
reviews, `IR-012` for implementation reviews). The consuming skill records a
disposition table keyed to those IDs — each row states the finding ID, whether it was
`accepted` or `declined`, and the rationale — so a fresh agent can verify that every
finding was handled without reading the original review conversation.

**A project has a state artifact.** Phase work is tracked by a phase index — a table
in the phase directory with one row per phase (phase, status, review link, gate
result). This lets a fresh agent orient to which phase is next and what has been
reviewed without any conversation history. It is a convention, not an orchestrator:
`phase-design` creates the index, and `phase-implementation` and `implementation-review`
may record their validation evidence or gate result in their row. However, **status is
owned by the human** per `CONVENTIONS.md` §5: the producing skill may set an artifact to
`draft` or `ready for review`, but only the human advances a row from `ready for review`
to `approved` or `changes requested`. The skills' "update their own row" is limited to
recording the gate result and validation link — the status column remains the human's
domain.

### Recommended Skills

| Skill                     | Input                                                                                               | Output                                        | Owns                                                                                                                                                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `research-synthesis`      | Raw notes, links, code observations, and a goal                                                     | Findings document or specification            | Reconciling evidence, recording constraints, identifying unknowns, and separating facts from recommendations                                                                                          |
| `implementation-planning` | Findings document or specification (create); or an existing plan plus its plan reviews (revise)     | Implementation plan                           | Translating outcomes into ordered changes, affected areas, risks, acceptance criteria, and validation; when revising, resolving each finding with a keyed disposition while preserving approved scope |
| `plan-review`             | Implementation plan plus its source artifact                                                        | Plan review with stable finding IDs           | Finding missing requirements, unsupported assumptions, dependency errors, architectural risks, and unclear validation                                                                                 |
| `phase-design`            | Approved implementation plan                                                                        | Numbered phase files and a phase index        | Creating independently executable increments with prerequisites, file-level work, gates, rollback considerations, and handoff notes; seeding the phase index                                          |
| `phase-implementation`    | A work order (a phase file, or a set of accepted review findings) and the repository                | Implemented change plus validation record     | Executing one bounded work order, keeping scope controlled, running the relevant gates, recording deviations and finding dispositions, and updating its phase-index row                               |
| `implementation-review`   | A phase or completed project (`scope: phase \| project`), its requirements, and validation evidence | Implementation review with stable finding IDs | Evaluating correctness, regressions, security, maintainability, requirement coverage, and missing tests; never silently fixing work; updating its phase-index row                                     |

This is six skills. It collapses three near-duplicate skills from an earlier draft:
plan revision folds into `implementation-planning` (same output contract, template,
and quality bar, plus one extra input and a disposition requirement), and review
remediation folds into `phase-implementation` (both take a work order, make scoped
changes, run the relevant gates, and record validation evidence and deviations —
their instructions would otherwise be ~80% shared). Well-differentiated skills also
trigger more reliably than a larger set of overlapping ones, because harnesses pick
skills by matching descriptions and near-synonyms like `review-remediation` versus
`phase-implementation` cause misfires or hesitation.

### Why These Boundaries Work

- **Research synthesis is not planning.** It produces a trustworthy description of
  the problem space, including uncertainty. Planning makes commitments about how to
  act on that information.
- **Planning is not phase design.** A plan explains the whole change; phase files are
  executable work orders for a narrow slice. Combining them tends to make either the
  plan too operational or the phases too vague.
- **Creating and revising share a skill.** Revising a plan against review findings
  uses the same method, output contract, template, and quality bar as writing one,
  with an extra input and a requirement to record a disposition per finding. So
  `implementation-planning` covers both, the same way `implementation-review` covers
  phase and project scope with one parameter.
- **Executing a phase and remediating a review share a skill.** Both take a work
  order — a phase file, or a set of accepted review findings — make scoped changes,
  run the relevant gates, and record validation evidence and deviations. Modeling the
  input as a work order with two shapes drops a skill whose instructions would
  otherwise be mostly copy-paste of another's.
- **Plan review and implementation review stay separate.** Both produce independent
  findings, but they gather evidence differently: plan review reads, while
  implementation review runs gates and inspects diffs. That difference in required
  access and mode of work is enough to keep them apart.
- **Phase and project review use one skill.** Their review method is the same; only
  the review scope changes. The skill accepts an explicit `scope: phase | project`
  input rather than duplicating nearly identical instructions.

### The Reviewer ≠ Remediator Rule

The separation that must be enforced is not a skill boundary but an orchestration
rule: the agent that graded the work does not fix it. Remediation is implementation
work — it lives in `phase-implementation` and cites the review it consumes — but the
agent instance that produced the review must not be the one that runs the remediation
work order. Enforce this at the harness level by assigning a fresh agent (or clearing
context) between review and remediation, exactly as the phase loop already starts a
clean builder for each phase.

### Skill Contract and Authoring Conventions

Every skill in this grouping follows the repo-wide skill-authoring contract in
[`../CONVENTIONS.md`](../CONVENTIONS.md): the ordered `SKILL.md` sections (When to use,
Required context, Method, Output contract, Quality bar, Handoff), the frontmatter
conventions, the rule that a skill's own output template travels in its `assets/`, and
the requirement that harness-specific instructions stay out of the skill body (say
"inspect the repository and run the narrowest relevant validation" rather than naming
terminal commands or proprietary tools). Those are not restated in full here so the two
documents cannot drift.

Two contract points are specific to this workflow and are enforced by the skills
themselves:

- **Input-status precondition.** A skill that consumes an `approved` artifact (for
  example `phase-design`) refuses or warns when its input is not `approved`; the
  revision path of `implementation-planning` and the remediation work order of
  `phase-implementation` expect `changes requested`.
- **Finding IDs and disposition tables.** The review skills number every finding with a
  stable prefixed ID (`PR-###`, `IR-###`); the consuming skills record a disposition
  table keyed to those IDs. See [Shared Artifact Contract](#shared-artifact-contract).

### Directory Layout

This grouping directory is the portable unit; skills are its direct children.

#### Layout deviation list (vs. required spine)

| #   | Required spine (`CONVENTIONS.md`/`_template`)                        | Declared layout                                                                                                             | Status                   | Resolution                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| --- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `IMPLEMENTATION-PLAN.md` at grouping root                            | Present                                                                                                                     | ✅ Matches               | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 2   | `README.md` at grouping root                                         | Present                                                                                                                     | ✅ Matches               | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 3   | Grouping-level `references/` directory (optional)                    | Not declared; skills carry their own `references/` under `phase-design` and `phase-implementation`                          | ✅ Resolved              | `CONVENTIONS.md` §4 permits grouping-level `references/` but does not require it. Skill-owned `references/` are within spec — the rule is that shared material uses grouping-level `references/`, and skill-owned material stays with the skill. The two skills with `references/` (`phase-design/references/gates.md`, `phase-implementation/references/validation-evidence.md`) carry material specific to that skill, not shared across the grouping, so skill-owned placement is correct. |
| 4   | One subdirectory per skill, each with `SKILL.md`                     | Six skill directories, each with `SKILL.md`                                                                                 | ✅ Matches               | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 5   | `name` in frontmatter equals directory name                          | Not yet authored (skills are not built)                                                                                     | ⏳ Defers to build phase | Enforced by Gate 05.x and `skill-validator` pre-commit hook                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 6   | Skill-owned assets in skill's `assets/`                              | Each skill directory declares an `assets/` with its output templates                                                        | ✅ Matches               | —                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 7   | Skill-owned references in skill's own directory (not grouping-level) | `phase-design/references/gates.md` and `phase-implementation/references/validation-evidence.md` are skill-owned, not shared | ✅ Matches               | See item 3 above                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

**Result: zero unresolved deviations.** The declared layout conforms to the required spine. Items 3 and 5 have recorded rationales for the reviewer to verify.

#### Declared layout

```text
agent-workflow/
	IMPLEMENTATION-PLAN.md          # this file
	README.md
	research-synthesis/
		SKILL.md
		assets/findings-template.md
		assets/spec-template.md
	implementation-planning/
		SKILL.md
		assets/implementation-plan-template.md
		assets/disposition-table-template.md
	plan-review/
		SKILL.md
		assets/plan-review-template.md
	phase-design/
		SKILL.md
		assets/phase-template.md
		assets/phase-index-template.md
		references/gates.md
	phase-implementation/
		SKILL.md
		assets/disposition-table-template.md
		references/validation-evidence.md
	implementation-review/
		SKILL.md
		assets/implementation-review-template.md
```

Templates belong with the skill that creates their artifact. A downstream skill may
read an artifact created from another skill's template, but it should not require that
template or depend on its exact wording. Two conventions travel in these templates:
the review templates (`plan-review`, `implementation-review`) number each finding with
a stable prefixed ID, and the disposition-table template — carried by both consuming
skills, `implementation-planning` and `phase-implementation` — records the
accept/decline decision and rationale keyed to those IDs.

### Workflow Traceability

| Current workflow step             | Portable skill                                                               |
| --------------------------------- | ---------------------------------------------------------------------------- |
| 1. Research and consolidate notes | `research-synthesis`                                                         |
| 2. Create an implementation plan  | `implementation-planning` (create)                                           |
| 3. Review the plan                | `plan-review`                                                                |
| 4. Apply plan feedback            | `implementation-planning` (revise)                                           |
| 5. Break the plan into phases     | `phase-design`                                                               |
| 6. Implement a phase              | `phase-implementation` (phase work order)                                    |
| 7. Review phase work              | `implementation-review` with `scope: phase`                                  |
| 8. Apply phase-review feedback    | `phase-implementation` (remediation work order)                              |
| 9. Repeat each phase              | `phase-implementation`, `implementation-review`, then `phase-implementation` |
| 10. Review completed project work | `implementation-review` with `scope: project`                                |
| 11. Apply project-review feedback | `phase-implementation` (remediation work order)                              |

### First Version Scope

Start with these four skills: `implementation-planning` (which creates and revises
plans from day one), `plan-review`, `phase-design`, and `phase-implementation` (which
executes both phase and remediation work orders). They encode the highest-value loop
and can operate against the research notes you already create. Because revision lives
inside `implementation-planning`, the starter set can already act on plan-review
feedback — there is no reviewed-but-unactionable gap. Add `implementation-review`
next, then add `research-synthesis` when you want more rigor at the document
boundaries.

Avoid a top-level “workflow orchestrator” skill initially. It would either duplicate
the human's judgment about when to advance a project or become coupled to whichever
agent harness happens to run it. A lightweight checklist or prompt can coordinate the
portable skills without becoming a required dependency.
