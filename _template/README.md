# Grouping Name

This directory is a self-contained grouping of portable Agent Skills. Replace this
README with the grouping's purpose, install notes, and skill index.

## Development

Install the development tools with Homebrew:

```sh
brew install pre-commit agent-ecosystem/tap/skill-validator
pre-commit install
```

The pre-commit hook runs automatically when a commit changes a `SKILL.md`. It validates
every skill in the source tree. Structural, link, and budget failures block the commit;
content-quality metrics are reported as warnings while the grouping is being calibrated.

The validator is a development dependency only. Skill bodies must remain portable
Markdown and must not depend on this repository's tooling.
