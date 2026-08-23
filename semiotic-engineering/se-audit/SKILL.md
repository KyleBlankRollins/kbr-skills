---
name: se-audit
description: SE communicability audit of a codebase's signs — reconstructs the meta-message an API, library, CLI, or service actually sends and identifies gaps, contradictions, and underdetermined signs. Use when the user requests a communicability review of a software artifact's surface.
disable-model-invocation: true
---

# se-audit — Semiotic Engineering communicability audit

## When to use

Use this skill when the user asks for a communicability review of a software artifact:
an API, library, CLI tool, or service. The skill reconstructs the meta-message the
artifact actually sends to its users and identifies where that message contradicts,
omits, or ambiguates the intended communication.

**Boundary cases this skill does not handle:**

- General usability reviews (speed, effort, task-completion time). Those are outside
  communicability scope.
- Cognitive Dimensions of Notations analysis. That is a separate skill outside this
  grouping.
- Security audits, performance audits, or code quality reviews. This skill examines
  signs, not implementation correctness.

## Required context

Before starting, confirm the following are available:

1. **The target artifact** — a repository, package, API surface, or CLI tool to audit.
   The agent needs read access to the artifact's source, docs, and runtime behavior.
2. **Optionally, a communicability contract** from `se-design`. If a contract exists,
   read it as the oracle. If no contract exists, derive the intended meta-message from
   the artifact's README, stated goals, and design docs — and **name the persona
   explicitly** before inspecting.
3. **The shared references** — read [`../references/sim-method.md`](../references/sim-method.md)
   (the inspection engine), [`../references/glossary.md`](../references/glossary.md) (term
   definitions), and [`../references/contract-format.md`](../references/contract-format.md)
   (contract template for reference). These are in the `semiotic-engineering/` grouping
   directory.

If the target artifact is not accessible or the user has not specified what to audit,
stop and request the missing input before proceeding.

## Method

### 1. Establish the persona

Declare the persona for this audit pass. Choose a persona that matches the artifact's
intended audience. Record:

- **Expertise level:** novice, competent, or expert in the artifact's domain
- **Conventions already held:** ecosystems, prior tools, paradigms the persona knows
- **Goal:** what the persona is trying to accomplish with this artifact

If a communicability contract exists, use the persona from the contract. If no contract
exists, derive the persona from the artifact's stated audience.

### 2. Read the oracle

If a contract exists, read it now. Note the intended meta-message, per-sign-class
commitments, and known ambiguities. Known ambiguities are not findings.

If no contract exists, read the artifact's README and stated goals to establish the
intended meta-message. Record this as the working oracle.

### 3. Run the inspection loop

Follow the Semiotic Inspection Method from [`../references/sim-method.md`](../references/sim-method.md):

1. **Read static + metalinguistic signs** — survey README, docs, `--help`, error
   messages, public API surface, names, types, directory layout, config schema.
2. **Walk the dynamic signs as the persona** — install, first call, first error,
   recovery. Record what the artifact does and what the persona understands.
3. **Reconstruct the meta-message** — synthesize what the artifact actually says to
   this persona.
4. **Find gaps** — compare reconstructed meta-message against the oracle. Identify
   contradictions, absences, and underdeterminations.
5. **Check illocutionary force** — for each sign, determine what it _does_ (assert,
   direct, commit, express, declare). Flag mismatches.
6. **Run the abduction step** — identify the wrong-but-best model a user could form.
7. **Tag breakdowns with CEM vocabulary** — where walkthrough steps produced confusion,
   tag with the applicable CEM category.

### 4. Apply the two hard rules

From [`../references/sim-method.md`](../references/sim-method.md):

1. **Name the sign or drop the finding.** Every finding must name the specific sign(s)
   that produced it. If you cannot point to a concrete sign, drop the finding.
2. **Communicability scope only.** No speed, effort, task-completion, or usability
   findings unless they trace to a specific sign's meaning.

### 5. Produce the findings report

Write the report as a Markdown file. Include:

- **Artifact audited:** name, version, source location
- **Persona:** the declared persona
- **Oracle:** the contract or derived intended meta-message
- **Reconstructed meta-message:** what the artifact actually says
- **Findings table:** each finding with type (contradiction / absence /
  underdetermination), the specific sign(s) named, CEM tag if applicable, and
  abduction risk if identified
- **Summary:** the overall communicability assessment — is the artifact saying what it
  intends to say?

## Output contract

The output is a Markdown findings report containing:

- A clear title and status (`draft` initially)
- The artifact audited and persona used
- The oracle (contract or derived intent)
- The reconstructed meta-message
- A findings table with typed, sign-named entries
- A summary assessment

The report must be specific enough that a designer (or `se-design`) can act on each
finding. Vague findings ("the API is confusing") that do not name a sign are not
compliant.

## Quality bar

An actionable audit:

- Names every sign it reports. No unnamed findings.
- Stays within communicability scope. No usability or performance findings.
- Distinguishes contradiction, absence, and underdetermination. Every finding has
  exactly one type.
- Records the persona. A finding without a persona is not reproducible.
- Does not flag known ambiguities from the contract.

**Failure modes to avoid:**

- Reporting a finding without a concrete sign name.
- Reporting a usability issue as a communicability finding.
- Mixing multiple personas in a single findings table without labeling which persona
  produced which finding.

## Handoff

Hand the findings report to the downstream consumer:

- If `se-design` produced the contract, hand the report back to the designer for
  remediation of the gaps found.
- If no contract exists, the report serves as the communicability assessment. The user
  may use it to inform design decisions or request a contract from `se-design`.

Set the report status to `ready for review` when complete. Do not self-approve.
