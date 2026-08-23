# Semiotic Inspection Method (SIM) — the shared engine

## Table of contents

- [Purpose and scope](#purpose-and-scope)
- [Sign-class binding table](#sign-class-binding-table)
- [The inspection loop](#the-inspection-loop)
- [Finding types](#finding-types)
- [Pragmatic checks](#pragmatic-checks)
- [CEM tag vocabulary](#cem-tag-vocabulary)
- [The two hard rules](#the-two-hard-rules)
- [Parole→langue justification](#parole-langue-justification)

## Purpose and scope

This reference documents the Semiotic Inspection Method (SIM) as applied to software
artifacts — APIs, libraries, CLIs, services, and their supporting surfaces (README,
docs, error messages, config schemas). It is the shared engine that both `se-audit` and
`se-design` lean on. A skill reads this file; it does not invoke another skill.

SIM reconstructs the **meta-message** a software artifact actually sends to its users
(the interpreter) by examining the signs the artifact emits across three sign classes.
The result is a structured communicability assessment: what the artifact says, what it
contradicts, what it omits, and what it leaves ambiguous.

## Sign-class binding table

Every software artifact communicates through three channels of signs. Map each channel
to concrete artifact surfaces:

| Sign class     | Software manifestation                                                                                                                                                              |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Metalinguistic | README, docstrings, inline comments, error messages, `--help` output, man pages, changelog, deprecation warnings, API reference docs, tutorial text, design docs                    |
| Static         | Public API surface (function signatures, type definitions, class/method names), directory structure, file names, config schema keys, exported constants, environment variable names |
| Dynamic        | Runtime behavior: state transitions, side effects, return values, error paths, loading states, animation, response times, data flow, CLI progress output, service response codes    |

The three classes are interdependent. A static sign (a function name) may contradict a
metalinguistic sign (its docstring). A dynamic sign (unexpected error on valid input)
may reveal an absence in the static surface (missing validation).

## The inspection loop

Perform the loop as a **named persona** (see [Persona/interpreter](#persona-interpreter)).
Each pass through the loop produces findings. Do not mix personas in a single pass.

### Step 1: Read static + metalinguistic signs

1. Survey the metalinguistic surface: README, docs, `--help`, error messages, changelog.
   Record what the artifact claims about itself — its intended audience, purpose, usage
   patterns, and guarantees.
2. Survey the static surface: public API, types, names, directory layout, config schema.
   Record what the structure implies about the artifact's model of its user.
3. Compare the two. Where metalinguistic claims and static structure disagree, record a
   **contradiction** finding.

### Step 2: Walk the dynamic signs as the named persona

Execute the persona's typical journey through the artifact:

1. **Install / setup** — what does the first encounter communicate?
2. **First call / first use** — does the default behavior match the persona's expectation?
3. **First error / first unexpected state** — how does the artifact communicate failure?
4. **Recovery** — can the persona recover without leaving the artifact's communication
   surface (searching external forums)?

For each step, record what the artifact _does_ (dynamic sign) and what the persona
_understands_ from it. Tag any breakdown with CEM vocabulary (see below).

### Step 3: Reconstruct the meta-message _as that persona_

Synthesize: "To a [persona description], this artifact says: _[meta-message]_."

The meta-message is a single-sentence claim about who the user is, what they want, and
how they interact. For example: "You are a Python developer who wants to send HTTP
requests with sensible defaults and minimal ceremony; this library handles connection
pooling, timeouts, and redirects so you don't have to think about them."

### Step 4: Find gaps

Compare the reconstructed meta-message against the artifact's stated claims (from step 1)
and the persona's actual experience (from step 2). Identify:

- **Contradictions:** the artifact says one thing but does another.
- **Absences:** the artifact does not communicate something the persona needs to know.
- **Underdeterminations:** the artifact communicates ambiguously — multiple
  interpretations are possible and the persona cannot disambiguate from available signs.

### Step 5: Check illocutionary force

For each sign, determine its illocutionary force — what the artifact is _doing_ by
emitting that sign:

| Force       | Meaning                            | Software example                                    |
| ----------- | ---------------------------------- | --------------------------------------------------- |
| Assertive   | Stating a fact about the world     | "This function returns the user's email."           |
| Directive   | Telling the user to do something   | "Call `init()` before using the library."           |
| Commissive  | Committing to a future behavior    | "This parameter is deprecated and will be removed." |
| Expressive  | Expressing the artifact's attitude | Error messages with "sorry" or "unexpected"         |
| Declarative | Changing the world by saying it    | "Configuration file not found; using defaults."     |

A sign whose illocutionary force is unclear or mismatched with its content is an
underdetermination finding.

### Step 6: Run the abduction step

Identify the **wrong-but-best model** a user is likely to harden into an incorrect
understanding. For each gap or ambiguity, ask: "What is the most reasonable wrong thing
a [persona] could conclude from the available signs?" Record each as an abduction risk.

### Step 7: Tag breakdowns with CEM vocabulary

Where a walkthrough step produced confusion, error, or surprise, tag it with the
applicable CEM (Communicability Evaluation Method) breakdown category:

| CEM tag        | Meaning                                                                  |
| -------------- | ------------------------------------------------------------------------ |
| Not found      | The user cannot find a sign for the intended function                    |
| Not present    | The function the user needs does not exist in the artifact               |
| Not understood | The user finds a sign but cannot understand its meaning                  |
| Not visible    | The sign exists but the user does not notice it                          |
| Not relevant   | The user finds a sign but it does not match their current goal           |
| Not correct    | The sign communicates something that is incorrect for the user's context |
| Not coherent   | Multiple signs communicate inconsistent messages                         |
| Not stable     | The sign's meaning changes over time without notice                      |

Tag only where a breakdown actually occurred during the walkthrough. Do not speculate
about hypothetical breakdowns.

## Finding types

Every finding must be one of three types:

| Type               | Definition                                                                     | Software example                                                                    |
| ------------------ | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| Contradiction      | Two or more signs communicate inconsistent messages                            | Docstring says "returns user email" but function returns `None` on valid input      |
| Absence            | A sign the persona needs to interpret correctly is missing                     | No error message when required config key is missing; silent failure                |
| Underdetermination | A sign is present but supports multiple interpretations without disambiguation | Parameter named `mode` with no docs, no type hint, and three possible string values |

A finding that does not fit one of these three types is outside the communicability
scope and should be dropped (see [Hard rules](#the-two-hard-rules)).

## The two hard rules

1. **Name the sign or drop the finding.** Every finding must name the specific sign(s)
   that produced it — the exact function name, error message text, docstring paragraph,
   config key, etc. If you cannot point to a concrete sign, the finding is speculation
   and must be dropped.
2. **Communicability scope only.** A finding about speed, effort, task-completion time,
   aesthetic preference, or general usability that does not trace to a specific sign's
   meaning is outside scope. The question is always: "What does this sign communicate to
   the interpreter?" not "Is this easy to use?"

## Persona/interpreter

Every inspection is performed _as a named persona_. The persona defines:

- **Expertise level:** novice, competent, or expert in the artifact's domain
- **Conventions already held:** ecosystems, prior tools, paradigms the persona knows
- **Goal:** what the persona is trying to accomplish with the artifact

The persona must be declared before the inspection begins. A finding is valid only for
the persona that produced it. A second persona may produce different findings from the
same artifact; this is expected and should be recorded as a separate inspection pass.

## Parole→langue justification

Static signs (names, structure, types) are not merely "documentation" — they are the
langue (the system) that enables parole (actual use). A misspelled function name, a
misleading directory structure, or an inconsistent naming convention communicates at the
system level, before any dynamic interaction occurs. Taking static signs seriously is
justified because they constitute the user's first and most persistent model of the
artifact.

## References

- de Souza, C. S. (2005). _The Semiotic Engineering of Human-Computer Interaction._ MIT Press.
- de Souza, C. S. & Leitão, C. F. (2009). "Semiotic Engineering Methods for Scientific
  Research in HCI." _CHI 2009 Course._
