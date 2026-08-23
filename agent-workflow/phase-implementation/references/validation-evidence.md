# Validation Evidence — reference for phase implementation

## Table of contents

- [Purpose](#purpose)
- [What counts as validation evidence](#what-counts-as-validation-evidence)
- [Recording validation evidence](#recording-validation-evidence)
- [Common validation patterns](#common-validation-patterns)

## Purpose

This reference documents what counts as validation evidence and how to record it. It is
read by `phase-implementation` when executing a phase work order and recording the
validation result.

## What counts as validation evidence

Validation evidence is a concrete artifact that demonstrates a gate has cleared. It
must be:

- **Observable.** A file that exists, a command that exits 0, a test that passes, a
  link that resolves.
- **Specific.** "All tests pass" is not evidence; a test run log or CI output is.
- **Durable.** The evidence should survive a context wipe. A file in the repository is
  better than a terminal scrollback.

## Recording validation evidence

Record validation evidence in a Markdown file co-located with the phase work. Include:

```markdown
## Validation record — [phase name]

**Date:** [date]
**Validator:** [agent or tool that performed the validation]

### Gates

| Gate        | Result      | Evidence                          |
| ----------- | ----------- | --------------------------------- |
| [gate name] | pass / fail | [link to evidence or description] |

### Notes

[Any deviations, unexpected results, or observations from the validation run.]
```

## Common validation patterns

### Structural validation

```
**Gate:** Run the project's linter/formatter.
**Evidence:** `npm run lint` exits 0 with no warnings.
```

### Test validation

```
**Gate:** Run the test suite for the affected area.
**Evidence:** `go test ./...` exits 0, all 42 tests pass.
```

### Artifact existence validation

```
**Gate:** Verify the output file exists and contains required fields.
**Evidence:** `test -f src/api/handler.go` returns 0; file contains `func HandleRequest`.
```

### Link validation

```
**Gate:** Verify all internal links resolve.
**Evidence:** `find . -name "*.md" -exec markdown-link-check {} \;` exits 0.
```
