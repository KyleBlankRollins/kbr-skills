# Agent Workflow Skills

Portable agent skills that encode a research → plan → review → build loop. This
grouping contains six skills with their own assets and references.

## Skills

| Skill                     | Description                                                                                    |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| `research-synthesis`      | Synthesizes raw research into a findings document or specification.                            |
| `implementation-planning` | Creates or revises an implementation plan from findings or a specification.                    |
| `plan-review`             | Reviews an implementation plan against its source artifact with stable finding IDs.            |
| `phase-design`            | Breaks an approved implementation plan into numbered phase files with gates and a phase index. |
| `phase-implementation`    | Executes a phase work order or remediates implementation-review findings.                      |
| `implementation-review`   | Reviews implemented work against requirements with stable finding IDs.                         |

## Shared references

This grouping does not use a grouping-level `references/` directory. Each skill carries
its own references and assets:

| Skill                     | Assets and references                                                               |
| ------------------------- | ----------------------------------------------------------------------------------- |
| `research-synthesis`      | `assets/findings-template.md`, `assets/spec-template.md`                            |
| `implementation-planning` | `assets/implementation-plan-template.md`, `assets/disposition-table-template.md`    |
| `plan-review`             | `assets/plan-review-template.md`                                                    |
| `phase-design`            | `assets/phase-template.md`, `assets/phase-index-template.md`, `references/gates.md` |
| `phase-implementation`    | `assets/disposition-table-template.md`, `references/validation-evidence.md`         |
| `implementation-review`   | `assets/implementation-review-template.md`                                          |

## Usage

Copy or install the `agent-workflow/` directory into your agent harness's skill
location. Each skill is a directory containing `SKILL.md`; skill-owned assets and
references travel with the skill.

### Per-harvest install notes

- **Claude Code:** Symlink or copy `agent-workflow/` into `~/.claude/skills/`.
- **Cursor:** Place in `.cursor/rules/`.
- **GitHub Models:** Reference in `AGENTS.md` or `.github/instructions/`.

Packaging into per-harness formats is deferred (see phase 06 of the repository build
plan).

## Workflow

The skills encode this loop:

1. `research-synthesis` → findings or spec
2. `implementation-planning` → implementation plan
3. `plan-review` → plan review with finding IDs
4. `implementation-planning` (revise) → revised plan with disposition table
5. `phase-design` → phase files + phase index
6. `phase-implementation` → implemented changes + validation record
7. `implementation-review` → implementation review with finding IDs
8. `phase-implementation` (remediate) → remediated changes + disposition table
9. Repeat 6-8 for each phase, then project-level review

No top-level orchestrator skill exists. The human coordinates the loop by advancing
artifact status and assigning the next skill.
