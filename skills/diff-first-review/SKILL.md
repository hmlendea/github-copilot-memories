---
name: diff-first-review
description: "Use to review a diff for defects, standards and specification conformance, or to prepare a pull request description with evidence and merge risk."
---

## Review A Change

1. Establish the comparison: staged, unstaged, a specified revision, or the branch merge base. State which diff you examined. Inspect file names and statistics, then relevant hunks.
2. **Standards and correctness:** check the changed contracts against the applicable repository rules. Trace affected symbols to their callers, definitions and focused tests. Read unchanged files only for a concrete dependency, invariant or compatibility risk. Prioritise defects, security, regressions and absent coverage, not unrelated style.
3. **Specification:** compare each acceptance criterion with the diff and its tests. Identify omissions and changes outside scope. If no specification is available, mark this aspect unverified rather than inventing requirements.
4. Report each distinct observation once as `path:line - severity: issue`, with impact and the minimum correction. Distinguish the two assessments. If there are no defects, state the remaining uncertainty or test gaps.

For an explicitly requested independent review, assign distinct review criteria to independent reviewers and withhold prior verdicts until their assessments return. Consolidate equivalent observations by cause and inspect the cited evidence yourself. A corroborated observation still requires evidence; a credible severe observation from one reviewer requires adjudication rather than dismissal by vote.

## Describe A Pull Request

For a description rather than a review, use the project's template. Explain what changes for the user and why; include a diagram only if it clarifies a relationship more economically than prose. Cite verification that distinguishes the prior result from the proposed one, and label checks not performed. State who or what is affected by a merge, whether it can be reversed, and any data or deployment step that a revert would not undo. Return the proposed text without publishing it.
