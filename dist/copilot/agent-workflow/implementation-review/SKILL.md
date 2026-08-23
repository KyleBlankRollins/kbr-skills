---
name: implementation-review
description: Reviews implemented work against its requirements, evaluating correctness, regressions, security, maintainability, requirement coverage, and missing tests. Use when a phase has been implemented and needs a structured review with stable finding IDs, or when a completed project needs a final review.
---

# implementation-review — review implemented work

## When to use

Use this skill when a phase has been implemented and needs a structured review before
it can be approved, or when a completed project needs a final review for drift. The
review produces stable finding IDs that the remediation path of `phase-implementation`
consumes.

**Boundary cases this skill does not handle:**

- Reviewing an implementation plan. That is `plan-review`'s role.
- Implementing a phase or remediating findings. That is `phase-implementation`'s role.
- Creating or revising plans. That is `implementation-planning`'s role.

## Required context

Before starting, confirm the following are available:

1. **The work to review** — either:
   - A completed phase (the phase file, the implemented changes, and the validation
     record), or
   - A completed project (all phase files, all implemented changes, and all validation
     records).
2. **The requirements** — the implementation plan or specification the work was built
   against.
3. **The review template** — read `assets/implementation-review-template.md` for the
   required output shape.
4. **An explicit scope** — `scope: phase` or `scope: project`. This determines the
   breadth of the review.

If the work's status is `draft` or `in progress`, stop and request that it be set to
`ready for review` before proceeding. If the requirements are missing, stop and request
them.

## Method

1. **Read the requirements.** Understand what the work should have produced.
2. **Read the validation record.** Understand what gates were run and what evidence was
   recorded.
3. **Inspect the implemented changes.** Review the diff, the new files, and the
   modified files. For each area:
   - **Correctness:** does the implementation meet the stated requirements?
   - **Regressions:** does the implementation break existing functionality?
   - **Security:** does the implementation introduce security concerns?
   - **Maintainability:** does the implementation introduce technical debt or unclear
     code?
   - **Coverage:** does the implementation have tests for the changed area?
   - **Requirement gap:** does the implementation fully address the requirements?
4. **For each issue, create a finding.** Each finding must have:
   - A stable ID (`IR-001`, `IR-002`, etc.)
   - A type (correctness, regression, security, maintainability, coverage, requirement
     gap)
   - The specific file and line number or artifact location
   - A description of the issue
   - A severity (high, medium, low)
5. **Run the relevant gates.** If the phase file defined gates that can be re-run
   (tests, linters, validators), run them and record the results.
6. **Write the review** using `assets/implementation-review-template.md`. Include a
   summary assessment and recommendations.

## Output contract

The output is an implementation review following `assets/implementation-review-template.md`,
containing:

- Review scope (phase or project)
- Summary assessment
- Findings table with stable IDs, types, locations, descriptions, and severities
- Recommendations (optional)

Every finding must have a stable ID that survives context wipes. The remediation path
of `phase-implementation` keys its disposition table to these IDs.

## Quality bar

A useful implementation review:

- Names every finding with a stable ID. No unnamed observations.
- References the specific file and line. "`src/api/handler.go:42`" is specific; "the
  handler function" is not.
- Distinguishes finding types. A correctness issue is not a maintainability issue.
- Assigns severity. Not every finding blocks approval, but the reviewer should state
  which ones do.
- Does not silently fix issues. The review finds them; remediation fixes them.

**Failure modes to avoid:**

- Reporting observations without IDs. An unkeyed observation cannot be tracked in a
  disposition table.
- Reviewing without running the gates. If the phase defined tests, run them.
- Silently fixing issues found during review. The reviewer's role is to find, not fix.
- Mixing phase and project scope. Use the explicit scope parameter.

## Handoff

Hand the implementation review to the downstream consumer:

- If `scope: phase`: the remediation path of `phase-implementation` consumes the
  review to address findings.
- If `scope: project`: the remediation path of `phase-implementation` consumes the
  review, or the project is complete if no findings exist.

Set the review status to `ready for review`. Do not self-approve. Only the user can
advance the reviewed work from `ready for review` to `approved` or `changes requested`.
