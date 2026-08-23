---
name: plan-review
description: Reviews an implementation plan against its source artifact, finding missing requirements, unsupported assumptions, dependency errors, architectural risks, and unclear validation. Use when an implementation plan is ready for review and needs a structured assessment with stable finding IDs.
---

# plan-review — review an implementation plan

## When to use

Use this skill when an implementation plan has been produced (or revised) and needs a
structured review before it can be approved for phase design. The review produces
stable finding IDs that the revision path of `implementation-planning` consumes.

**Boundary cases this skill does not handle:**

- Reviewing implemented work. That is `implementation-review`'s role.
- Creating or revising a plan. That is `implementation-planning`'s role.
- Breaking a plan into phase files. That is `phase-design`'s role.

## Required context

Before starting, confirm the following are available:

1. **The implementation plan** to review. Its status should be `ready for review`.
2. **The source artifact** the plan was created from (findings document, specification,
   or the original requirements).
3. **The review template** — read `assets/plan-review-template.md` for the required
   output shape.

If the plan's status is `draft`, stop and request that it be set to `ready for review`
before proceeding. If the source artifact is missing, stop and request it.

## Method

1. **Read the source artifact.** Understand the requirements, constraints, and desired
   outcomes the plan should address.
2. **Read the implementation plan.** Compare each section against the source artifact.
3. **For each gap or risk, create a finding.** Each finding must have:
   - A stable ID (`PR-001`, `PR-002`, etc.)
   - A type (missing requirement, unsupported assumption, dependency error,
     architectural risk, unclear validation)
   - The specific section or claim in the plan
   - A description of the issue
   - A severity (high, medium, low)
4. **Check for missing requirements.** Does the plan address every requirement in the
   source artifact? If not, record a finding.
5. **Check for unsupported assumptions.** Does the plan assume something that is not
   supported by the source artifact? If so, record a finding.
6. **Check dependencies.** Are dependencies missing, misordered, or circular? If so,
   record a finding.
7. **Check architectural risks.** Does the plan's approach introduce a risk that is not
   addressed by validation? If so, record a finding.
8. **Check validation criteria.** Does every phase have testable validation criteria?
   If not, record a finding.
9. **Write the review** using `assets/plan-review-template.md`. Include a summary
   assessment and recommendations.

## Output contract

The output is a plan review following `assets/plan-review-template.md`, containing:

- Review scope (what was reviewed)
- Summary assessment
- Findings table with stable IDs, types, sections, descriptions, and severities
- Recommendations (optional)

Every finding must have a stable ID that survives context wipes. The revision path of
`implementation-planning` keys its disposition table to these IDs.

## Quality bar

A useful plan review:

- Names every finding with a stable ID. No unnamed observations.
- References the specific section or claim in the plan. "Section 3 lacks validation"
  is specific; "the plan is incomplete" is not.
- Distinguishes finding types. A missing requirement is not an architectural risk.
- Assigns severity. Not every finding blocks approval, but the reviewer should state
  which ones do.

**Failure modes to avoid:**

- Reporting observations without IDs. An unkeyed observation cannot be tracked in a
  disposition table.
- Reviewing without the source artifact. The plan must be evaluated against its
  requirements, not against the reviewer's opinion.
- Making recommendations that change scope. The review finds gaps; the revision
  decides how to address them.

## Handoff

Hand the plan review to the downstream consumer:

- The revision path of `implementation-planning` consumes the review to produce a
  revised plan with a disposition table.
- If the review finds no blocking issues, the plan may proceed to `phase-design`
  after the user approves it.

Set the review status to `ready for review`. Do not self-approve. Only the user can
advance the plan from `ready for review` to `approved` or `changes requested`.
