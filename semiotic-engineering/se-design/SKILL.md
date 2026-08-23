---
name: se-design
description: SE-framed design interview that produces a communicability contract for a software project's sign surface. Use when the user wants to design the communicability of a new API, library, CLI, or service before building, or to formalize the intended meta-message of an existing project.
disable-model-invocation: true
---

# se-design — Semiotic Engineering communicability contract design

## When to use

Use this skill when the user wants to design the communicability of a software
artifact before building it, or to formalize the intended meta-message of an existing
project. The skill interviews the designer (the user) to make the intended
meta-message explicit and produces a structured communicability contract.

**Boundary cases this skill does not handle:**

- Auditing an existing artifact's communicability. That is `se-audit`'s role.
- General product design or UX research. This skill is scoped to the sign surface and
  meta-message, not workflow design or user research.
- Writing code or generating API implementations. This skill produces a contract, not
  an implementation.

## Required context

Before starting, confirm the following are available:

1. **A designer (the user)** who can answer questions about the intended audience,
   purpose, and communication goals of the artifact.
2. **A target project or concept** — the artifact whose communicability is being
   designed. This may be a new project (pre-build) or an existing project whose
   communicability contract has not been formalized.
3. **The shared references** — read [`../references/glossary.md`](../references/glossary.md)
   (term definitions) and [`../references/contract-format.md`](../references/contract-format.md)
   (the output template). These are in the `semiotic-engineering/` grouping directory.

If the user cannot describe the artifact's intended audience and purpose, stop and
request the missing information before proceeding.

## Method

### 1. Read the contract template

Read [`../references/contract-format.md`](../references/contract-format.md) to understand the output shape. The contract has
five fields: assumed interpreter, intent/meta-message, reply language, per-sign-class
commitments, and known ambiguities.

### 2. Model the design as a tree

Frame the design space as a tree of decisions. The root is the meta-message. Each
branch is a dimension of the communicability contract:

```
Meta-message
├── Assumed interpreter (persona)
│   ├── Expertise level
│   ├── Conventions already held
│   └── Goal
├── Reply language
│   ├── API surface
│   ├── Configuration
│   ├── Error contract
│   └── CLI / UI
├── Per-sign-class commitments
│   ├── Metalinguistic
│   ├── Static
│   └── Dynamic
└── Known ambiguities
```

### 3. Work the design in rounds

Each round addresses one level of the tree. Start at the root (meta-message) and work
outward. Within each round:

1. **Present the settled frontier.** Show the user what has been decided so far.
2. **Ask numbered questions.** Each question targets an undecided node. Frame each
   question with a recommended answer based on what the user has already stated.
3. **Record the decision.** Update the tree with the user's answer.
4. **Check for new branches.** A decision may open new sub-decisions. Add them to the
   frontier.

### 4. SE-seeded frontier questions

Seed the first round with these questions derived from the meta-message dimensions:

**Round 1 — Meta-message:**

- Who is the intended user of this artifact? What is their expertise level?
- What is the single most important thing this artifact should communicate to that user?
- What is the user trying to accomplish when they reach for this artifact?

**Round 2 — Reply language:**

- What is the primary interaction surface (API, CLI, config, UI)?
- How should errors be communicated to the user?
- What must the user learn before they can use the artifact effectively?

**Round 3 — Per-sign-class commitments:**

- What will the README and docs communicate about the artifact's purpose and usage?
- What will the public API surface communicate through names and types?
- What will runtime behavior communicate about success and failure?

**Round 4 — Known ambiguities:**

- What decisions are deliberately left to the user's judgment?
- Where might a user need to make a choice that the artifact cannot prescribe?

### 5. Find facts via sub-agents, leave decisions to the user

When a question requires research (e.g., "what conventions does our target ecosystem
use?"), use available tools to gather facts. Present the facts to the user and let them
make the decision. Do not make design decisions on the user's behalf.

### 6. Done when the frontier is empty

The design is complete when every node in the tree has a recorded decision and no new
branches remain. Produce the filled contract.

## Output contract

The output is a filled communicability contract following [`../references/contract-format.md`](../references/contract-format.md),
written to the project being designed. The contract contains:

- **Assumed interpreter (persona):** expertise level, conventions, goal
- **Intent / meta-message:** single-sentence claim
- **Reply language:** API surface, configuration, error contract, CLI/UI
- **Per-sign-class commitments:** metalinguistic, static, dynamic
- **Known ambiguities:** table of deliberate ambiguities with rationale and impact

The contract is the oracle that `se-audit` later checks against. It must be specific
enough that a future audit can determine whether a sign matches or contradicts a
commitment.

## Quality bar

A useful communicability contract:

- Has a specific, testable meta-message. "Good user experience" is not testable; "the
  user should be able to complete X without consulting external docs" is testable.
- Names the persona concretely enough that a different persona would produce a
  different contract.
- Lists known ambiguities explicitly. An ambiguity that is not listed will be flagged
  by `se-audit` as a finding.
- Does not prescribe implementation details. The contract describes what the artifact
  should communicate, not how it should be built.

**Failure modes to avoid:**

- Writing a contract that is too vague to audit against.
- Making design decisions for the user instead of presenting options.
- Omitting known ambiguities to avoid admitting uncertainty.

## Handoff

Hand the filled contract to the project being designed. Set its status to `draft`.
The contract is ready for review when the user confirms it matches their intent.

The downstream consumer is `se-audit`, which uses the contract as its oracle. The
contract may also inform implementation decisions during development.

Do not self-approve the contract. Only the user (the designer) can advance it from
`draft` to `ready for review`.
