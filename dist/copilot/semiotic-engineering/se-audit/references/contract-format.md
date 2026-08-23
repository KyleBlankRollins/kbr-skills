# Communicability Contract — template

## Table of contents

- [Purpose](#purpose)
- [Fields](#fields)
  - [Assumed interpreter (persona)](#assumed-interpreter-persona)
  - [Intent / meta-message](#intent--meta-message)
  - [Reply language](#reply-language)
  - [Per-sign-class commitments](#per-sign-class-commitments)
  - [Known ambiguities](#known-ambiguities)
- [Usage](#usage)

## Purpose

This template defines the communicability contract — the explicit specification of the
intended meta-message a software artifact should communicate. `se-design` produces a
filled copy of this template as its output. `se-audit` uses a filled contract as its
oracle: the audit compares the reconstructed meta-message against the contract to find
gaps.

When no contract exists, `se-audit` derives the intended meta-message from the
artifact's stated goals (README, design docs) and names the persona explicitly.

## Fields

### Assumed interpreter (persona)

Describe the intended user of the artifact. Be specific enough that a different persona
would produce different findings.

```markdown
**Expertise level:** [novice | competent | expert in the artifact's domain]
**Conventions already held:** [ecosystems, prior tools, paradigms the persona knows]
**Goal:** [what the persona is trying to accomplish with this artifact]
**Optional second persona:** [if naïve/expert readings should diverge, describe the
second persona here; otherwise omit]
```

### Intent / meta-message

A single-sentence claim about who the user is, what they want, and how they interact.
This is the intended meta-message — what the designer wants the artifact to communicate.

```markdown
**Meta-message:** [To a {persona}, this artifact says: {single-sentence claim}]
```

### Reply language

The input surface the user must learn to interact with the artifact. List the
communication channels the user must master.

```markdown
**API surface:** [functions, classes, methods the user calls]
**Configuration:** [config files, environment variables, flags]
**Error contract:** [how errors are communicated — return codes, exceptions, error types]
**CLI / UI:** [commands, flags, menus, shortcuts if applicable]
```

### Per-sign-class commitments

For each sign class, state what the artifact is responsible for communicating. These
are commitments the designer makes about what signs will be present and what they will
say.

```markdown
**Metalinguistic commitments:**

- [What the README/docs will communicate]
- [What error messages will communicate]
- [What deprecation warnings will communicate]

**Static commitments:**

- [What the public API surface will communicate through names and types]
- [What the directory/config structure will communicate]

**Dynamic commitments:**

- [What runtime behavior will communicate]
- [What state transitions will communicate]
- [What error paths will communicate]
```

### Known ambiguities

Decisions deliberately left to the reader — places where the artifact intentionally
does not prescribe a single interpretation. Listing these prevents the audit from
flagging them as absence or underdetermination findings.

```markdown
| Ambiguity     | Rationale             | Impact on interpreter               |
| ------------- | --------------------- | ----------------------------------- |
| [description] | [why it's deliberate] | [what the interpreter must resolve] |
```

## Usage

1. **Creating (se-design):** Fill each field based on the designer interview. The
   meta-message is the central claim; all other fields support and elaborate it.
2. **Auditing (se-audit):** Read the contract before inspecting. Compare each finding
   against the contract: a sign that matches the contract is not a finding; a sign that
   contradicts, omits, or underdetermines a contract commitment is a finding.
3. **Known ambiguities are not findings.** If the audit encounters a sign that matches
   a listed ambiguity, it must not be reported as a finding.
