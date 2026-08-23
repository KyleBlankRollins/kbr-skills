# Semiotic Engineering Skills

Portable agent skills that apply Clarisse de Souza's Semiotic Engineering (SE) to
software projects. This grouping contains two skills and three shared reference files.

## Skills

| Skill       | Description                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `se-audit`  | Communicability audit of a codebase's signs — reconstructs the meta-message an API/library/CLI/service actually sends and identifies gaps. |
| `se-design` | SE-framed design interview that produces a communicability contract for a software project's sign surface.                                 |

## Shared references

| Reference                       | Contents                                                             |
| ------------------------------- | -------------------------------------------------------------------- |
| `references/sim-method.md`      | The Semiotic Inspection Method — the shared engine both skills read. |
| `references/glossary.md`        | SE terms bound to software artifacts.                                |
| `references/contract-format.md` | Template for the communicability contract.                           |

## Usage

Copy or install the `semiotic-engineering/` directory into your agent harness's skill
location. Each skill is a directory containing `SKILL.md`; the shared references live
in `references/` at the grouping level.

### Per-harvest install notes

- **Claude Code:** Symlink or copy `semiotic-engineering/` into `~/.claude/skills/`.
- **Cursor:** Place in `.cursor/rules/`.
- **GitHub Models:** Reference in `AGENTS.md` or `.github/instructions/`.

Packaging into per-harness formats is deferred (see phase 06 of the repository build
plan).

## Portability

The grouping is self-contained. No skill invokes another skill at runtime; shared
method material is read from `references/` as Markdown files. The `disable-model-invocation`
frontmatter key is Claude Code-specific behavior and is documented as such per
`CONVENTIONS.md`.
