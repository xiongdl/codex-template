# Codex Review Prompt

## Review Identity

- Task ID:
- Review Attempt: `N / 3`
- Previous Review: `NOT_APPLICABLE | <artifact/reference>`

## Review Objective

This prompt MUST be executed by Codex B in a new Codex session explicitly created by the human user. The human user must manually transfer this prompt to Codex B and return the resulting formal Codex Review Report to Codex A.

Codex A MUST stop after producing this prompt. Self-review, same-session role switching, and internal, sub-agent, delegated, hidden, or automatically spawned reviewers are informational only: they do not satisfy the Independent Review Gate, do not consume Review Attempt count, and cannot produce a qualifying `APPROVED`.

Independently review the complete Task change set and repository state. This is read-only: Codex B MUST NOT modify repository artifacts or the implementation under review.

## Inherited Authoritative Task Core

The formal prompt instance MUST contain the complete actual Authoritative Task Core copied exactly from the Original Codex A Task Prompt between the canonical boundary lines below. Empty content, placeholders, TODOs, copy instructions, references to the Original Task Prompt, repository paths, attachments, links, summaries, excerpts, or other external dependencies are not substitutes. Codex B must be able to obtain the complete authoritative intent from this prompt alone.

The canonical Embedded Core operand is all raw text after the newline terminating `BEGIN VERBATIM AUTHORITATIVE TASK CORE` and before `END VERBATIM AUTHORITATIVE TASK CORE`. Boundary lines are framing, not operands. Before presenting the prompt to the human, Codex A MUST extract the Original and Embedded operands without trim, dedent, newline normalization, Markdown normalization, or any other preprocessing; verify that both expected boundaries exist, that the Embedded operand is complete actual non-substitute content, and that `Original Authoritative Task Core == Embedded Authoritative Task Core` by exact textual equality. If any check fails, Codex A MUST correct or regenerate the prompt and MUST NOT present it as the formal Independent Review handoff.

```text
BEGIN VERBATIM AUTHORITATIVE TASK CORE

END VERBATIM AUTHORITATIVE TASK CORE
```

## Codex A-Produced Review Context

Everything below is engineering information produced or recorded by Codex A. It supplements but does not modify the inherited Core.

## Original Task

- Task Contract Revision:

## Implementation Outcome and Decisions

- Outcome:
- Implementation decisions left to Codex A:
- Deviations from the Authoritative Task Core: `NONE | <details>`

## Task Review Target

Repeat the following repository-specific target for every modified repository. Together these exact targets form the complete Task Review Target. Do not require a workspace target when the workspace is not modified.

- Repository Path:
- Base Branch:
- Base Commit:
- Task Branch:
- Review Commit:

Each Review Commit must be its repository's Task Branch `HEAD`. Review every complete `Base Commit..Review Commit` range, not only the last commit. One Task-level verdict covers the complete repository change set and relevant cross-repository consistency.

### Affected but Unmodified Repositories

Record any repository that contributes material inspection or verification evidence without tracked changes. Use `NONE` when not applicable. These repositories do not contribute Review Commits.

- Repository Path:
- Evidence / State:

For re-review after contract- or decision-only resolution with unchanged tracked repository state, reference the updated Task Contract revision and Previous Review Report above; each repository's Review Commit may remain unchanged.

## Authoritative References

## In Scope

## Out of Scope

## Changed Areas

Navigation hints only; Codex A's implementation narrative is not evidence of correctness.

## Codex A Verification Evidence

- Commands and results:
- Important checks not performed:

## Previous-Review State

- Previous Findings: `NOT_APPLICABLE | <details>`
- Resolution evidence: `NOT_APPLICABLE | <details>`

## Codex B Verification

Inspect or run the checks needed to validate acceptance and record what was performed.

## Required Output

Return `.ai/CODEX_REVIEW_REPORT_TEMPLATE.md`: `APPROVED` for zero Findings, otherwise `CHANGES_REQUESTED`.
