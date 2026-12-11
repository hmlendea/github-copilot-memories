---
name: failure-triage
description: "Use to classify a test, build, lint, type-check or command failure, or to diagnose an intermittent defect or performance regression. Includes Playwright diagnostics, test quarantine, production incident coordination and post-incident review."
---

For an active service incident or a post-incident review, consult [Service Incident Review](references/service-incident-review.md).

Classify the failure prior to expanding the investigation. Preserve the command, exit status, distinct error identifiers, affected paths and nearest relevant diagnostics; redact sensitive values. Distinguish a regression from a pre-existing, environmental, dependency or intermittent failure. Mark the cause indeterminate when evidence is insufficient.

- For a regression, trace the named symbol, changed hunk and immediate contract first. For an unrelated failure, record the evidence and continue unless it blocks validation.
- Retry only after a concrete repair, evidence of a transient cause, or as part of a bounded measurement of intermittency. Do not repeat commands speculatively.

## Diagnose An Unresolved Defect

1. Define a check that distinguishes the reported symptom from normal operation. If it requires human observation, request the precise action and result; do not claim independent confirmation. For intermittent symptoms, record the occurrence count, trial count and conditions.
2. Reduce the case one input or step at a time while preserving the symptom. Rank plausible causes and state a prediction that distinguishes each from the others.
3. Vary one condition per probe. Inspect the nearest relevant state or use temporary, identifiable instrumentation. For a performance regression, compare measurements under equivalent conditions rather than inferring latency from logs.
4. Exercise the defect at the observable contract, verify the regression test prior to and after the correction, and repeat the original scenario. Eliminate temporary instrumentation. Report the supported cause, evidence and any verification still blocked.

## Intermittent Tests

1. Repeat a bounded selection with retries deactivated; record first-attempt results, execution count and environment. A successful retry is evidence of intermittency, not correction.
2. Compare an isolated case, its containing suite and the normal parallel configuration. Change one dimension per comparison: data isolation, ordering, resource contention, timing or external dependency.
3. Correct the demonstrated cause rather than increasing global timeouts, serialising the entire suite or suppressing errors. Repeat both the original failing configuration and the isolated case.
4. If quarantine is authorised, record the issue, responsible maintainer, review date and separate execution route. Preserve visibility of quarantined failures; exclusion from a blocking job is not a successful result.

For Playwright failures, consult [Browser Diagnostics](references/playwright.md) for traces, console and network evidence, version checks and focused reproduction commands.
