# Phase 06 — `tools/build` + `marketplace.json` + CI drift check

**Status:** in progress
**Source:** repo plan [Packaging build step](../IMPLEMENTATION-PLAN.md),
[Validation and conformance](../IMPLEMENTATION-PLAN.md), and build-order step 7.

## Objective

Build the packaging step now that real skills exist to feed it: a single small
`tools/build` script that emits the Copilot target and keeps the Claude Code marketplace
manifest in sync, a committed `dist/copilot/` output, and a CI drift check. Then
install-test both targets.

## Prerequisite gate

Trigger: about to start phase 06 → action: read the phase index → verification: phase 05
reads `approved`/`complete` and at least one grouping's skills exist and validate clean →
proceed only if true. The build is written **against the first real grouping**, so it cannot
start before skills exist.

## Required context

- The built groupings (from phase 05) and `skill-validator`.
- Repo plan's _Packaging build step_ and _Portability model_ sections for the exact
  transform contract.

## Work

1. Write `tools/build` (plain shell/node/python — **no framework**), invoked as
   `build [copilot|claude-code|all]`.
2. **Copilot target → `dist/copilot/<grouping>/`.** Emit each grouping as flat,
   **self-contained** skill directories: vendor the grouping's shared `references/` whole
   into each skill's own `references/`, and rewrite `../references/...` links to
   `references/...`.
3. **Claude Code target → committed `.claude-plugin/marketplace.json`** at the repo root,
   one plugin per grouping (`strict: false`, pointing at the source grouping directories).
   No `dist/` output for this target; the manifest is committed so `/plugin marketplace add`
   works.
4. **Commit `dist/copilot/`** so consumers can install without running the build. Derived
   artifacts are never hand-edited.
5. **Validation is part of the build**: run `skill-validator` on everything the build emits
   (and the source tree); the build **fails on validator errors** and surfaces warnings
   without failing.
6. Add the **CI drift check**: on PR, regenerate and diff `dist/copilot/` and
   `marketplace.json`; a diff fails CI. Wire `skill-validator` in CI with
   `--emit-annotations` for inline PR annotations.

## Gates

**Gate 06.1 — the build emits validator-clean output and fails on errors.**
Trigger: `tools/build all` implemented → action: run it → verification: it produces
`dist/copilot/<grouping>/` and `.claude-plugin/marketplace.json`, and its embedded
`skill-validator` pass exits `0` with zero errors; then inject a known spec error into a
source skill and re-run → the build **exits non-zero** → revert the error → proceed only
after observing both the clean pass and the failure-on-error. A build that passes on
known-bad input has not cleared this gate.

**Gate 06.2 — Copilot output is self-contained with rewritten links.**
Trigger: Copilot target emitted → action: check a grouping in `dist/copilot/` that used
shared `references/` → verification: every skill dir contains its own vendored `references/`,
`skill-validator`'s link check over `dist/copilot/` reports **zero unresolved links**, and
`grep -rn "\.\./references" dist/copilot/` returns **zero** hits → proceed only when all three
hold.

**Gate 06.3 — the Copilot artifact installs and is discovered.**
Trigger: `dist/copilot/` built → action: `cp -r dist/copilot/<grouping>/* .github/skills/`
in a scratch checkout → verification: the harness (or `skill-validator` pointed at
`.github/skills/`) discovers every member skill of the grouping → proceed only when all
member skills are discovered. (Clean up the scratch install afterward.)

**Gate 06.4 — the Claude Code marketplace installs each grouping as a plugin.**
Trigger: `marketplace.json` generated and committed → action: run `/plugin marketplace add`
against the repo → verification: each grouping appears as an installable plugin and installs →
proceed only when every grouping installs as a plugin.

**Gate 06.5 — the CI drift check actually catches drift.**
Trigger: CI drift check wired → action: hand-edit a file in `dist/copilot/` (simulating
drift) and run the check → verification: the check **fails** on the drift; then regenerate to
restore and confirm it **passes** → proceed only after observing both the catch and the
clean pass. A drift check that passes on hand-edited output has not cleared this gate.

**Gate 06.6 — human approval recorded.**
Trigger: gates 06.1–06.5 clear → action: status `ready for review`, request review →
verification: phase-index row for phase 06 reads `approved`/`complete` → proceed only after
approval.

## Definition of done / handoff

`tools/build all` produces artifacts that install cleanly in both targets, `dist/copilot/`
and `marketplace.json` are committed and guarded by a CI drift check that demonstrably
catches drift, and the build validates everything it emits. This closes the repo plan's
_Acceptance criteria_ for packaging; the repo is now installable via all three documented
paths.
