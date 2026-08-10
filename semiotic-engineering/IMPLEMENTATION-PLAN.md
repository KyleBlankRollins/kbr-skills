# Semiotic Engineering skills — implementation plan

Plan for a family of portable agent skills that apply Clarisse de Souza's Semiotic
Engineering (SE) to software projects. Design rationale lives in the companion brainstorm
(`semiotic-engineering-skills.md` in the Web-Portfolio repo); this document is the build
plan for _this_ repo. **Nothing here is built yet — this is the plan to review before any
files are written.**

## Decisions locked (from the design discussion)

- **Two skills, not three.** `se-design` and `se-audit`. The originally-planned third skill
  (`semiotic-inspection`, a shared engine both would _invoke_ at runtime) is dropped as a
  runtime dependency — cross-skill invocation doesn't travel across harnesses. The shared
  method becomes a **bundled reference file** each skill reads instead.
- **Pure to SE.** Cognitive Dimensions of Notations is deliberately excluded to keep the
  audit's scope fence (communicability, not usability). If a general surface audit is ever
  wanted, it's a _separate_ skill.
- **Cognitive walkthrough is the CEM substitute**, performed as the contract's persona. It's
  the dynamic-sign inspection mechanism. No skill claims to "run CEM."
- **Packaging: Markdown only, for now.** One `SKILL.md` per skill plus bundled Markdown
  references. No build system and no per-harness adapter files yet. Portability rests on the
  fact that every harness consumes Markdown; mapping into each harness's expected location is
  deferred to install time (see [Portability](#portability-deferred)).
- **Findings have three shapes:** contradiction, absence, underdetermination.
- **The interpreter is explicit:** every reconstruction is done _as a named persona_.

## Portability traps this plan avoids

Two runtime dependencies in the original design would have broken cross-harness use. Both
are resolved by **inlining**, not depending:

1. **Skill-to-skill invocation** (`se-*` calling `semiotic-inspection`). Resolved: the SIM
   method lives in `references/sim-method.md`, and each SKILL.md instructs the agent to read
   it. A file read works in every harness.
2. **The `/grilling` dependency.** `se-design` was to "run `/grilling`" (a separate Pocock
   skill). Resolved: the grilling technique (design-tree / frontier / rounds) is **inlined**
   into `se-design`'s SKILL.md as a short procedure, so the skill is self-sufficient.

## Repository layout

The **portable unit is the `semiotic-engineering/` directory** — you copy/install it whole,
which keeps the shared references DRY while staying self-contained (no dependency outside the
directory).

```
semiotic-engineering/
  IMPLEMENTATION-PLAN.md      # this file
  README.md                   # what these are; per-harness install notes
  references/
    sim-method.md             # the shared engine (the old "semiotic-inspection")
    glossary.md               # SE terms bound to software artifacts
    contract-format.md        # the communicability-contract template
  se-design/
    SKILL.md
  se-audit/
    SKILL.md
```

## Shared references

### `references/sim-method.md` — the engine

The procedure both skills lean on. Contents:

- **Sign-class binding table** (GUI → library/API/CLI/service): metalinguistic (README,
  docstrings, error messages, `--help`, deprecation warnings, changelog); static (public API
  surface, names, directory structure, config schema); dynamic (runtime behavior, state
  transitions, side effects, error paths).
- **The inspection loop:** read static + metalinguistic signs → walk the dynamic signs as the
  named persona (install → first call → first error → recovery) → reconstruct the
  meta-message _as that persona_ → find gaps → check illocutionary force → run the abduction
  step → tag breakdowns with CEM vocabulary.
- **The three finding types:** contradiction / absence / underdetermination, each with a
  software example.
- **The pragmatic checks:** illocutionary force (assertion vs. request vs. directive vs.
  commissive) and abduction (the wrong-but-best model a user hardens into).
- **CEM tag vocabulary** as a breakdown lexicon (borrowed, not "run").
- **The two hard rules:** "name the sign or drop the finding" and the communicability-scope
  fence (no speed/effort/task-success findings).
- **The parole→langue justification** for taking static signs seriously.

### `references/glossary.md`

Short definitions of the SE terms as they bind to software: sign, meta-message,
metacommunication, communicability, the three sign classes, illocutionary force, abduction,
persona/interpreter, communicability contract.

### `references/contract-format.md`

Template for the **communicability contract** — `se-design`'s output and `se-audit`'s oracle.
Fields:

- **Assumed interpreter (persona):** expertise level, conventions already held, ecosystems /
  prior tools known. (Optionally a second persona if naïve/expert readings should diverge.)
- **Intent / meta-message:** who the user is, what they want, how they interact.
- **Reply language:** the input surface the user must learn — API, flags, config, error
  contract.
- **Per-sign-class commitments:** what each channel is responsible for communicating.
- **Known ambiguities:** decisions deliberately left to the reader, so the audit doesn't flag
  them as absence findings.

## Skill 1 — `se-audit` (build first; load-bearing)

Reconstructs the meta-message an existing project actually sends and diffs it against intent.

- **Frontmatter:** `name: se-audit`; `description:` (SE communicability audit of a codebase's
  signs); `disable-model-invocation: true` (user-invoked only). _Note: `disable-model-invocation`
  is Claude-Code-specific; other harnesses ignore unknown keys._
- **Inputs:** a target (repo / package / API surface); optionally a communicability contract
  from `se-design`. If no contract, derive the intended meta-message from README/stated goals
  and **name the persona explicitly** before inspecting.
- **Procedure:** read `references/sim-method.md`, then run the inspection loop over the target.
- **Output:** a findings report — each finding typed (contradiction / absence /
  underdetermination), naming the specific sign(s), tagged with CEM vocabulary where a
  walkthrough breakdown occurred, and scoped strictly to communicability.
- **Guardrails:** the two hard rules, enforced in the skill body.

## Skill 2 — `se-design`

Interviews the designer to make the intended meta-message explicit and writes the contract.

- **Frontmatter:** `name: se-design`; `description:` (SE-framed design interview producing a
  communicability contract); `disable-model-invocation: true`.
- **Inlined grilling engine:** model the design as a tree; work it in rounds; ask the settled
  frontier as numbered questions each with a recommended answer; find facts via sub-agents,
  leave decisions to the user; done when the frontier is empty.
- **SE-seeded frontier:** the questions are seeded by the meta-message dimensions — assumed
  interpreter, intent, reply language, and the three sign channels.
- **Output:** a filled `contract-format.md` written to the project being designed. This is the
  oracle `se-audit` later checks against.

## Portability (deferred)

"Markdown only" means: the `SKILL.md` body is pure Markdown that any harness can read; only
the frontmatter and file location are harness-specific. Deferred until skills exist and are
proven:

- An install note / script mapping the SE directory into each harness's expected location
  (`~/.claude/skills/`, `.cursor/rules/`, `.github/instructions/`, `AGENTS.md`, …).
- A frontmatter-differences reference if we later want native triggering in more than Claude
  Code.

No adapters, no build step, until there's a reason.

## Build order

1. `references/sim-method.md` — the engine everything else leans on.
2. `references/contract-format.md` and `references/glossary.md`.
3. `se-audit/SKILL.md` — the load-bearing skill; validates the method end to end.
4. `se-design/SKILL.md` — inlined grilling + SE frontier.
5. `README.md` — overview and (deferred) install notes.
6. Dogfood `se-audit` against a small real library; tighten the method from what it misses.

## Open questions

- **Persona default:** single persona, or default to a naïve + expert dual pass (the theory
  says the readings diverge)? Leaning single-with-optional-second to keep reports focused.
- **Where `se-design` writes the contract:** project root, or a `docs/` convention? Depends on
  the target project; likely a prompt-time choice.
- **Shared-references vs. per-skill bundling:** current plan shares `references/` at the SE-dir
  level (portable unit = the directory). Revisit only if single-skill install into a harness
  becomes a real need.
