# Browser Test Handoff

Use when converting a manual case to a browser regression test, reviewing the result, or preparing a defect report from a failing test.

## Convert The Case

1. Record the requirement or case identifier, initial state, action and expected result. Identify contradictory requirements or absent expectations prior to automation; do not infer the contract from a recording.
2. Assess impact, repeatability, observability and maintenance cost. Automate deterministic contracts at the least expensive responsible boundary. Retain manual checks for subjective assessment, consent or hardware that the available automation does not represent.
3. Convert preconditions into isolated fixtures and actions into domain operations. Preserve a discoverable case identifier in metadata or the repository's traceability map. Divide a manual script when its checks represent independent contracts; parameterise only equivalent cases.
4. Execute the result independently and under the normal CI selection. Distinguish proved, partially automated, manual and blocked cases. Review the original acceptance criteria for any unrepresented requirement.

## Review The Regression Check

- Inspect the claimed defect, fixture boundaries, relevant assertions and cleanup. An assertion that passes without exercising the operation, or checks a substitute's own response, does not verify the product.
- Demonstrate failure at the intended assertion with a controlled regression or the prior defective version. Reinstate the correct version, then repeat with retries deactivated and normal parallel execution where timing or isolation is a concern.
- Classify observations by impact. Incorrect contracts, unverified negative cases, secret exposure and shared destructive state require correction; minor style preferences are separate from release gates. Cite a specific observation and the necessary correction.
- Use [Playwright Testing](../../playwright-testing/SKILL.md) for browser-specific implementation and [Test Audit](../../test-audit/SKILL.md) when deciding whether another test can replace this check.

## Prepare A Defect Report

1. Classify the result as a confirmed application defect, a test defect, an environmental failure or an indeterminate intermittent symptom. Do not file an application defect solely from the runner's failure status.
2. Record the build, environment, case identifier, project/browser, minimal authorised command or manual steps, expected and observed results, occurrence count and user impact. Identify the first causal divergence, not just the final timeout.
3. Include only sanitised trace excerpts, screenshots or request evidence necessary to reproduce the symptom. Do not include an authentication file, complete sensitive trace, personal data or production credentials. Obtain authorisation prior to publication.
4. Retain the regression check. If quarantine is authorised, associate it with the issue, responsible maintainer and review date, and preserve a separate visible execution route.

For unresolved browser failures, consult [Browser Diagnostics](../../failure-triage/references/playwright.md).
