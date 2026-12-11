---
name: qa-acceptance
description: "Use when defining manual QA acceptance criteria or a validation plan for an application change, defect correction or release candidate; converting manual cases into browser tests; reviewing browser coverage; or preparing a defect report from a failing test. Covers Given-When-Then criteria, coverage dimensions, evidence and handoff."
---

Formulate acceptance criteria that an independent reviewer can execute on a running application without consulting the author. Automated tests detect regressions; QA validation evaluates the application capability as delivered. For case conversion, browser test review and defect reporting, consult [Browser Test Handoff](references/browser-test-handoff.md).

## Applicability

- **Use when:** a user-facing modification requires a documented validation plan, a reviewer must verify changes to observable results, an incident requires an explicit regression check prior to resolution, or a release candidate requires pre-distribution verification.
- **Do not use when:** a modification is purely internal (utility refactoring, identifier renaming, private performance calibration) where automated unit tests provide sufficient coverage, or when defining programmatic API interface contracts (use API contract specifications instead).

## Acceptance Criterion Format

State one independently verifiable result per criterion:

```markdown
- **Given** <initial condition>, **when** <action>, **then** <observable result>.
```

Separate multiple actions or results into distinct criteria.

## Mandatory Coverage Dimensions

Every comprehensive validation plan must evaluate each relevant dimension, or explicitly designate it as `N/A: <justification>`:

1. **Golden path:** the primary successful user journey, end to end.
2. **Empty and minimal states:** zero elements, a single element, and omitted optional inputs.
3. **Boundary inputs:** extreme string lengths, maximum and minimum numeric magnitudes, unusual Unicode characters, and right-to-left scripts where applicable.
4. **Error states:** network unavailability, authorisation denial, invalid input, resource conflicts, and absent entities.
5. **Concurrency and sequencing:** multiple concurrent operations, contention with background processing, and cancellation or interface refresh during active mutations.
6. **Performance envelope:** the largest plausible operational payload the modification must process without interface interruption or request timeouts.
7. **Backward compatibility:** existing persisted records, historical identifiers, legacy configuration values, and user preferences continue operating correctly.
8. **Telemetry and audit:** required audit records, metrics, notifications, and operational diagnostics emitted during execution.

## Evidence Standards

Every evaluated criterion requires concrete recorded proof:

- Screenshots or brief video recordings for visual and interface observations.
- Terminal transcripts or HTTP response payloads for service and command results.
- Diagnostic log extracts or persistence records for telemetry and audit requirements.
- Measured intervals for performance and latency criteria.

Subjective affirmations without recorded evidence do not constitute verification.

## Defect Quarantine and Follow-Up

- An unmet criterion obstructs acceptance unless the system owner documents an explicit waiver linked to a registered tracking issue.
- Unregistered defects or undocumented deferrals do not constitute valid waivers.
- Introducing a criterion during an active verification pass requires re-executing the entire plan from the start to prevent masked regressions.

## Reviewer Handoff

Report validation in three distinct categories:

- **Pass:** criteria fulfilled completely, accompanied by concise evidence summaries.
- **Fail:** unmet criteria, accompanied by reproducible steps and observed differences.
- **Blocked:** criteria that could not be evaluated, accompanied by the precise blocking dependency.

## Prohibited Patterns

- Describing implementation tests rather than observable conditions (acceptance defines what is true on delivery; test suites verify the condition).
- Coupling criteria to internal implementation details (internal identifiers, database query plans, unexposed component state).
- Providing uniform, unprioritised catalogues without distinguishing essential criteria from secondary observations.
- Declaring criteria passed without concrete verifiable proof.
