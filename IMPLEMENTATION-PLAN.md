# kbr-skills — repository implementation plan

**Status:** complete (initial build delivered)
**Last updated:** 2026-08-22

This plan defined the repository's conventions, portability model, and build order
for the initial two groupings. The plan is now **superseded by the phase index**
([`phases/README.md`](phases/README.md)) for current state; this file is retained as
a historical record of the design decisions that shaped the repo.

Plan for `kbr-skills`, a repository that houses many independent **groupings** of
portable agent skills. This is the _repo-level_ plan: it defines the container, the
conventions every grouping inherits, and the portability model — not the internals of
any single grouping. Each grouping keeps its own build plan (see
[`semiotic-engineering/IMPLEMENTATION-PLAN.md`](semiotic-engineering/IMPLEMENTATION-PLAN.md)
for the first worked example).

## Sources

- **The Agent Skills open standard** — [specification](https://agentskills.io/specification)
  and [integration guide](https://agentskills.io/integrate-skills)
  ([spec repo](https://github.com/agentskills/agentskills)). Released by Anthropic in
  December 2025 and since adopted by Claude Code, GitHub Copilot, Codex CLI, Gemini CLI,
  Cursor, and dozens of other tools. The conventions and portability model below conform
  to it rather than inventing a parallel format.
- **Anthropic's
  [skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)** —
  conciseness, progressive disclosure, description writing, evaluation-first authoring.
- **[`anthropics/skills`](https://github.com/anthropics/skills)** — Anthropic's own
  multi-skill repo; independently validates the self-contained-folder + template +
  conventions shape this repo uses.
- **[`obra/superpowers`](https://github.com/obra/superpowers)** (Jesse Vincent) — the
  most-starred community skills repo and the closest prior art to the `agent-workflow`
  grouping; a reference for cross-harness distribution and for differentiating that
  grouping (see [Known groupings](#known-groupings-initial-set)).
- **Harness packaging docs** —
  [Claude Code plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces),
  [GitHub Copilot Agent Skills](https://github.blog/changelog/2025-12-18-github-copilot-now-supports-agent-skills/),
  [VS Code Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills).
- **Validation tooling** —
  [`agent-ecosystem/skill-validator`](https://github.com/agent-ecosystem/skill-validator).
- Reference shape for a well-formed skill grouping: Matt Pocock's
  [`skills`](https://github.com/mattpocock/skills) (`grill-with-docs` and its
  `/grilling` + `/domain-modeling` dependencies).

## Scope

This plan owns:

- The repository's purpose and top-level layout.
- The **shared skill-authoring contract** every grouping conforms to.
- The **portability model**, hoisted to the repo so no grouping re-decides it.
- The **packaging build step** that bundles groupings for specific harnesses
  (GitHub Copilot and Claude Code, for now).
- Repo-root artifacts (README index, conventions doc, license, grouping template).
- The build order across the initial set of groupings.

This plan explicitly does **not** own the internal method, skills, or templates of any
grouping. Those live in each grouping's own `IMPLEMENTATION-PLAN.md`. When repo
conventions and a grouping's needs conflict, the conflict is a repo-level open question
to resolve here, not a silent per-grouping deviation.

## Principles (repo-level decisions locked)

- **A grouping is the unit of everything.** It is the unit of authorship, review,
  versioning, and — critically — **installation**. A user copies or installs one
  grouping directory whole; it must be self-contained, depending on nothing outside its
  own directory.
- **Skills conform to the Agent Skills spec.** Every skill is a directory whose name
  matches its `SKILL.md` frontmatter `name`, valid against the
  [specification](https://agentskills.io/specification). Conformance is what makes the
  portability model below mostly free — most target harnesses consume this format
  natively.
- **No cross-grouping runtime coupling, and no repo-level orchestrator.** Groupings do
  not invoke each other at runtime. The repo is a container, not a framework. This is
  the repo-scale version of the workflow doc's "avoid a top-level orchestrator skill"
  rule: coordination is a human/harness concern, never an encoded dependency.
- **No skill-to-skill invocation across harnesses.** Where one skill needs another's
  method, the method is **inlined or bundled as a reference file the skill reads**, not
  called. (This is exactly how the semiotic-engineering grouping resolved its
  `semiotic-inspection` and `/grilling` dependencies.) A file read works in every
  harness; a skill call does not.
- **Markdown source, usable raw; the build step is packaging-only.** Every `SKILL.md`
  body is pure Markdown any harness can read, and the source tree is directly usable by
  directory copy with no build. The build step exists only to produce per-harness
  packaging (see [Packaging build step](#packaging-build-step)); no skill may depend on
  the build to function, and `dist/` outputs are derived artifacts, never hand-edited.
- **Harness-specific instructions stay out of skill bodies.** Say "run the narrowest
  relevant validation," not a named terminal command or proprietary tool. Optional
  command examples go in a grouping's `references/`, never in the method itself. This
  is what keeps a grouping portable across the Opus / Codex / GPT agent mix.

## Repository layout

```text
kbr-skills/
  README.md                     # what this repo is; index of groupings; install philosophy
  CONVENTIONS.md                # the shared skill-authoring contract every grouping follows
  LICENSE
  .claude-plugin/
    marketplace.json            # Claude Code marketplace: one plugin per grouping (build-synced)
  tools/
    build                       # packaging script: build [copilot|claude-code|all]
    validate-skills             # skill-validator wrapper with allowlist support
  dist/                         # derived artifacts only — never hand-edited
    copilot/                    # flattened, self-contained skill dirs per grouping
  .github/workflows/
    ci.yml                      # CI: validate, build, drift check
  _template/                    # copy-to-start skeleton for a new grouping
    IMPLEMENTATION-PLAN.md
    README.md
    references/.gitkeep
    example-skill/
      SKILL.md
  semiotic-engineering/         # grouping 1 (plan already present)
    IMPLEMENTATION-PLAN.md
    README.md
    references/
    se-design/SKILL.md
    se-audit/SKILL.md
  agent-workflow/               # grouping 2 (name settled per phase-04 reconciliation)
    IMPLEMENTATION-PLAN.md
    README.md
    research-synthesis/SKILL.md
    implementation-planning/SKILL.md
    plan-review/SKILL.md
    phase-design/SKILL.md
    phase-implementation/SKILL.md
    implementation-review/SKILL.md
```

**Every grouping directory has the same required spine:** an `IMPLEMENTATION-PLAN.md`, a
`README.md`, one subdirectory per skill (each with a spec-conforming `SKILL.md`), and an
optional grouping-level `references/` for method/reference material shared by more than
one skill in that grouping. `_template/` is a literal copy-to-start for the next
grouping, so the spine stays uniform without anyone re-reading `CONVENTIONS.md` from
scratch.

## Shared skill-authoring contract (`CONVENTIONS.md`)

Hoisted from the workflow doc so it is written once and inherited by all groupings.
`CONVENTIONS.md` will specify:

- **Frontmatter conforms to the Agent Skills spec.** Required: `name` (kebab-case, max
  64 chars, must equal the directory name — a spec requirement, not just house style)
  and `description` (max 1024 chars). Optional spec fields (`license`, `compatibility`,
  `metadata` for author/version) are used where useful. Harness-specific keys such as
  Claude Code's `disable-model-invocation` are permitted but must be documented as
  harness-specific; other harnesses ignore them.
- **Descriptions are the triggering surface.** Written in third person, keyword-rich,
  and slightly "pushy" — models measurably under-trigger skills — stating both what the
  skill does and when to use it, and well-differentiated from sibling skills, since
  harnesses select skills by matching descriptions and near-synonyms misfire.
- **A concern checklist, not mandatory headings.** Every `SKILL.md` must have
  _addressed_ these concerns, in whatever structure keeps the skill concise: _when to
  use_ (largely the description's job; expanded in the body only if the frontmatter
  can't carry it) · _required context_ (minimum artifacts and access to begin, including
  any input-status precondition and the response when unmet) · _method_ (the short
  repeatable procedure) · _output contract_ (required headings, decision records,
  validation evidence) · _quality bar_ (what makes output actionable; failure modes) ·
  _handoff_ (which downstream skill consumes the result, and preconditions). Anthropic's
  authoring guidance is the tiebreaker: assume a capable model, cut anything that
  doesn't earn its tokens, and keep `SKILL.md` under 500 lines — move detail to
  reference files loaded on demand.
- **Assets and references placement.** A skill's _own output template_ travels with the
  skill that produces it, in that skill's `assets/`. _Cross-skill_ method or reference
  material shared within a grouping lives in the grouping-level `references/` (the DRY
  source of truth; the build step vendors it per-skill where a target needs that — see
  [Packaging build step](#packaging-build-step)). File references stay one level deep
  from `SKILL.md`; reference files longer than ~100 lines open with a table of contents.
  A downstream skill may read an upstream artifact but must not depend on the exact
  wording of another skill's template.
- **The artifact handoff format:** Markdown files carrying a title and status
  (`draft` → `ready for review` → `changes requested` / `approved` → `complete`),
  their source artifacts and references, explicit assumptions/open questions, and
  acceptance criteria or validation evidence when they propose or report work — specific
  enough that a fresh agent continues without the prior conversation.
- **Naming:** directories and skill names are kebab-case noun phrases (the repo's
  existing pattern — `se-design`, `plan-review`); one pattern applied consistently
  across the collection, per Anthropic's naming guidance.

## Portability model (hoisted)

Deciding this once, at the repo, is a primary reason the repo exists — otherwise every
grouping re-litigates it. The Agent Skills open standard has done most of the work: the
spec defines what lives _inside_ a skill directory, and compliant harnesses discover
skills by scanning known locations for directories containing a `SKILL.md`.

- **Primary install path: copy the grouping directory into `.agents/skills/`.** The
  `.agents/skills/` convention (project-level) and `~/.agents/skills/` (user-level) are
  the emergent cross-client locations scanned by compliant harnesses, alongside
  client-specific dirs (`.claude/skills/`, `.github/skills/`, `~/.copilot/skills/`, …).
  Discovery is typically nested (clients scan several levels deep for `SKILL.md`), so a
  grouping copied whole is found intact: member skills are discovered, non-skill files
  (`README.md`, `IMPLEMENTATION-PLAN.md`) are ignored, and the grouping-level
  `references/` travels along. The "install-time transform" is `cp -r`.
- **Where directory copy isn't enough, the build step packages** (below). Two known
  cases: harnesses with flat, single-level discovery or single-skill install units
  (GitHub Copilot's documented layout; claude.ai custom skill upload), and harnesses
  with a native bundle format worth meeting (Claude Code plugins).
- **No adapters beyond the two current build targets.** Each new target must prove its
  need before being added, and is added as a small function in the existing script —
  never a framework.

## Packaging build step

A single small script, `tools/build` (plain shell — no framework), invoked
as `build [copilot|claude-code|all]`. It performs one flattening transform plus
per-target packaging, and validates everything it emits.

- **Copilot target → `dist/copilot/<grouping>/`.** Copilot has no bundle format;
  distribution is bare skill folders dropped into `.github/skills/` or
  `~/.copilot/skills/`, with flat discovery and references expected inside the skill
  folder. The build emits each grouping as a flat set of **self-contained** skill
  directories: the grouping's shared `references/` is vendored whole into each skill's
  own `references/` (vendoring everything is simpler than tracing links, and unused
  files cost nothing until read), and `../references/...` links are rewritten to
  `references/...`. Install is `cp -r dist/copilot/<grouping>/* .github/skills/`.
  The vendored output is validated with `--strict` mode, which fails on any
  structural error or warning (see [Validation and conformance](#validation-and-conformance)
  for the allowlist policy).
- **Claude Code target → committed manifests, no `dist/` output.** A plugin install
  copies the whole plugin directory, so a grouping travels intact — grouping-level
  `references/` included, no vendoring needed. The build generates and keeps in sync a
  repo-root `.claude-plugin/marketplace.json` defining one plugin per grouping
  (`strict: false`, pointing at the source grouping directories). The manifest must be
  committed for `/plugin marketplace add` to work, which is why this target lives at the
  repo root rather than in `dist/`.
- **`dist/copilot/` is committed, with a CI drift check** (regenerate and diff on PR),
  so consumers can install from the repo without running anything. Derived artifacts
  are never hand-edited.
- **Validation is part of the build:** the source tree is validated first, then every
  emitted skill is checked with `skill-validator` (below); the build fails on validator
  errors and surfaces warnings without failing (except for the Copilot vendored output,
  which uses `--strict` mode to guarantee self-contained artifacts — see the
  `tools/validate-skills` allowlist for the documented exception).

## Validation and conformance

[`agent-ecosystem/skill-validator`](https://github.com/agent-ecosystem/skill-validator)
(`brew install agent-ecosystem/tap/skill-validator` or `go install`) is the conformance
tool. It is a dev-time dependency only — the "usable raw" principle is untouched. It
covers, off the shelf:

- **Spec compliance** — structure, frontmatter fields, naming.
- **Internal link resolution** — the guard for the build's link rewriting (a missed
  `../references/...` in Copilot output fails the build) and for links to reference
  files that don't exist yet in the source tree.
- **Token/line budgets** — the sub-500-line `SKILL.md` guidance becomes an enforced
  check with configurable thresholds.
- **Multi-skill directories** — pointed at a grouping (or a `dist/` output), it
  auto-discovers every skill and reports in aggregate.

It runs in three places: the build step (source tree validated with allowlist, Copilot
output validated with `--strict`), pre-commit on the source tree (it ships pre-commit
hooks, including platform-specific ones), and CI (GitHub Actions with `--emit-annotations`
for inline PR annotations, plus the `dist/` drift check). Its opinionated content-quality
metrics (imperative language, code-block ratios, information density) are treated as
**warnings only** until a real grouping has calibrated them — the tool's style opinions
must not compete with `CONVENTIONS.md` as the de facto contract. What remains manual
review: the concern checklist and the artifact handoff format.

**Strict-mode allowlist:** The `--strict` flag used on `dist/copilot/` fails on any
structural error or warning except the "potentially unreferenced file" heuristic, which
is a documented consequence of the whole-vendoring packaging contract. The `tools/validate-skills`
wrapper maintains this allowlist. See `phases/05-build-grouping-skills.md` Gate 05.1
for the source-level allowlist policy.

## Known groupings (initial set)

| Grouping               | Source spec                                       | Status                                                       |
| ---------------------- | ------------------------------------------------- | ------------------------------------------------------------ |
| `semiotic-engineering` | `semiotic-engineering-skills.md` (Web-Portfolio)  | Built: 2 skills, all validators pass, packaging output clean |
| `agent-workflow`       | `agent-workflow/IMPLEMENTATION-PLAN.md` (in-repo) | Built: 6 skills, all validators pass, packaging output clean |

The repo is designed to grow past these two; they are the initial validation set for the
conventions, not the boundary.

`agent-workflow` has close prior art in
[`obra/superpowers`](https://github.com/obra/superpowers) (same lineage — its grouping
plan already cites Vincent's rules-and-gates post). Its plan should state what it
encodes that Superpowers doesn't: the multi-model role split (Opus-class planner and
reviewer, cheaper builder) and the artifact-status handoff contract.

## Build order (historical)

For reference — the build order that was followed to reach the current state.
See the [phase index](phases/README.md) for current status.

1. `CONVENTIONS.md` — the contract every grouping is checked against.
2. `_template/` — encodes the contract as a runnable starting point. Wire up
   `skill-validator` pre-commit hooks at the same time, so conformance is checked from
   the first authored skill.
3. `README.md` and `LICENSE` — repo front door.
4. Bring `semiotic-engineering/` into conformance with the finalized conventions (its
   plan predates them; reconcile layout and frontmatter, don't rewrite its method).
5. Reconcile the `agent-workflow/` grouping plan (moved in from Web-Portfolio) against
   the finalized conventions — its `Skill Contract` section already defers to
   `CONVENTIONS.md`, so this is mostly confirming the layout and frontmatter match.
6. Build skills grouping-by-grouping, each per its own plan and build order. Dogfood at
   least one grouping end to end before declaring the conventions stable — for these
   workflow-enabler skills, real use is the validation, not per-skill test scenarios.
7. `tools/build` + `.claude-plugin/marketplace.json` + CI drift check — written against
   the first real grouping, then run for both targets and install-tested in each.

## Risks and traps

- **Convention drift across groupings.** The failure mode for a multi-grouping repo is
  six subtly different `SKILL.md` shapes. Mitigation: `_template/` plus a single
  `CONVENTIONS.md`, `skill-validator` in pre-commit and CI, and reviewing each new
  grouping against the conventions.
- **Section-skeleton boilerplate.** The concern checklist must not regress into six
  mandatory headings padded into every skill — that fights the conciseness guidance the
  skills depend on to perform. The checklist is reviewed as "addressed," not "present."
- **Premature shared infrastructure.** Hoisting _anything_ beyond conventions, the
  template, and the packaging script (a shared runtime, a cross-grouping library, more
  build targets than have proven need) reintroduces the coupling the "grouping is the
  portable unit" rule exists to prevent.
- **Derived-artifact drift.** `dist/copilot/` and `marketplace.json` going stale
  against the source tree, or being hand-edited. Mitigation: build-synced only, CI
  regenerate-and-diff check.
- **Validator style opinions becoming the contract.** `skill-validator`'s content
  metrics are heuristics; keeping them warnings-only until calibrated prevents them
  from silently overriding `CONVENTIONS.md`.
- **Grouping plans and repo conventions diverging silently.** The semiotic-engineering
  plan was written before this one. Its layout must be reconciled explicitly (step 4),
  not left as a quiet exception that the next author copies.

## Acceptance criteria

- A new grouping can be started by copying `_template/` and following `CONVENTIONS.md`,
  with no other file needing edits.
- Each grouping directory is self-contained: it can be copied out of the repo (into
  `.agents/skills/` or equivalent) and used with no reference to anything outside
  itself.
- Every skill in the source tree and in `dist/` passes `skill-validator` with no
  errors.
- `tools/build all` produces artifacts that install cleanly in both targets: the
  Copilot output works from `.github/skills/`, and the Claude Code marketplace installs
  each grouping as a plugin.
- `README.md` indexes every grouping, and each linked grouping conforms to
  `CONVENTIONS.md`.
- The `semiotic-engineering` grouping validates the conventions against a real,
  already-planned grouping without forcing a rewrite of its method.

## Resolved questions (decision record)

- **Shared references vs. single-skill install.** Resolved: grouping-level
  `references/` stays as the DRY source of truth; the build step vendors references
  per-skill for targets whose install unit is a single skill folder. No hand-duplicated
  copies in the source tree.
- **Conformance enforcement.** Resolved: `skill-validator` in build, pre-commit, and CI
  handles spec/structure/links/budgets; manual review covers only the house-specific
  contract (concern checklist, handoff format). The Copilot vendored output uses
  `--strict` mode with a documented allowlist for the "potentially unreferenced file"
  heuristic.
- **Frontmatter portability.** Resolved by conforming to the Agent Skills spec; a
  frontmatter-differences reference is no longer needed.
- **Second grouping's name.** Resolved: `agent-workflow` is the settled name
  (phase-04 reconciliation, 2026-08-22). Alternatives `dev-workflow` and `build-loop`
  were considered and set aside. The directory on disk already uses this name.
- **License.** Resolved: Apache-2.0, matching the ecosystem this repo conforms to
  (`anthropics/skills` precedent). The `LICENSE` file is committed.
