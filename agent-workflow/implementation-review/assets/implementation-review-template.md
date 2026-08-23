# Implementation Review — [Phase or Project Name]

**Status:** ready for review

## Review scope

- **Scope:** phase | project
- **What was reviewed:** [phase file or project area, version, and requirements]
- **Reviewer:** [agent identifier]

## Summary

[Overall assessment: does the implementation meet the requirements? Are there
regressions, security issues, or missing tests?]

## Findings

Each finding has a stable ID (`IR-###`), a type, and a reference to the specific code
or artifact.

| ID     | Type   | Location                | Finding       | Severity          |
| ------ | ------ | ----------------------- | ------------- | ----------------- |
| IR-001 | [type] | [file:line or artifact] | [description] | [high/medium/low] |
| IR-002 | [type] | [file:line or artifact] | [description] | [high/medium/low] |

**Finding types:**

- **Correctness** — the implementation does not meet the requirements.
- **Regression** — the implementation breaks existing functionality.
- **Security** — the implementation introduces a security concern.
- **Maintainability** — the implementation introduces technical debt or unclear code.
- **Coverage** — the implementation lacks tests for the changed area.
- **Requirement gap** — the implementation does not fully address the requirements.

## Recommendations

[Optional: suggested changes or areas to address before approval.]
