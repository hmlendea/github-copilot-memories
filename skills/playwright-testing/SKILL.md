---
name: playwright-testing
description: "Use when creating, reviewing or diagnosing Playwright browser, component or API tests; exploring a browser with Playwright CLI, recording with codegen, migrating Cypress or Selenium tests, or authoring locatable markup. Covers fixtures, assertions, authentication, network substitutes, projects, CI selection, forms, search, files, mobile layouts, accessibility, visual snapshots, localisation, WebSockets, service workers, Electron, extensions and WebMCP."
---

# Playwright Testing

Implement observable regression checks with Playwright. Preserve the repository's test runner, language conventions and supported browser matrix; do not introduce a parallel test architecture merely to apply this procedure.

## Establish The Contract

1. Inspect the installed Playwright version, package scripts, configuration, fixtures, existing tests and CI selection. Record the focused baseline and distinguish unavailable infrastructure from an assertion failure.
2. Identify the observable result and responsible boundary. Use API tests for service contracts, browser component tests for local interactions, and end-to-end tests for integrated journeys. Do not describe a substituted backend as full integration coverage.
3. Identify authorised services, accounts and mutations. Use isolated test data; never production credentials, public disposable inboxes or unrequested external uploads.
4. Load [Test Design](../test-design/SKILL.md) for coverage decisions and [Test Values](../test-values/SKILL.md) for fixtures. Use role/name locators, awaited retrying assertions, one isolated context per test and explicit resource cleanup as the default.

## Select Relevant Detail

Read only the references necessary for the operation:

| Concern | Procedure |
|---------|-----------|
| Application libraries, component tests, Electron, extensions and WebMCP | [Application Integration](references/application-integration.md) |
| Authentication, roles, OAuth, MFA and session expiry | [Authentication And Sessions](references/authentication-and-sessions.md) |
| Browser exploration, CLI sessions, codegen and generated tests | [Browser Exploration And Generation](references/browser-exploration-and-generation.md) |
| Clock, permissions, frames, tabs and mobile emulation | [Browser Interfaces](references/browser-interfaces.md) |
| Configuration, projects, containers, CI, dynamic selection and reports | [Configuration And CI](references/configuration-and-ci.md) |
| Failures, traces, console errors and intermittent tests | [Browser Diagnostics](../failure-triage/references/playwright.md) |
| Fixtures, page objects, factories and parallel isolation | [Fixtures And Data](references/fixtures-and-data.md) |
| Forms, search, filtering, record operations, file transfers, drag operations and canvas | [Interaction Testing](references/interaction-testing.md) |
| Locators, test identifiers, assertions and synchronisation | [Locators And Assertions](references/locators-and-assertions.md) |
| Manual case conversion, browser test review and defect reports | [Browser Test Handoff](../qa-acceptance/references/browser-test-handoff.md) |
| Migration from Cypress or Selenium | [Suite Migration](references/suite-migration.md) |
| Network interception, REST, GraphQL and defensive checks | [Network And API](references/network-and-api.md) |
| Real-time collaboration, offline operation and service workers | [Real-Time And Offline](references/real-time-and-offline.md) |
| Visual, accessibility, localisation and performance checks | [Visual And Accessibility](references/visual-and-accessibility.md) |

## Implement And Verify

- Register routes, event listeners and clock controls prior to the action they observe. Synchronise on a precise response or observable state, not a fixed delay or generic network idleness.
- Await Playwright actions and asynchronous assertions. Retry observations, not non-idempotent operations. Never conceal a defect with forced actions, unrestricted retries or silent exception suppression.
- Distinguish test-scoped state from worker-scoped resources. Account for project, CI job, partition and retry identity when allocating mutable data.
- Select APIs from documentation corresponding to the installed version. Experimental component, Electron, extension and browser-specific APIs require an explicit compatibility check.
- Run the changed cases using the repository's local executable and inspect selection. For intermittent or concurrency-sensitive corrections, repeat with retries deactivated and with normal parallel execution.
- Inspect traces and report attachments on failure. Review intentional snapshot changes rather than automatically accepting them; do not alter expected results solely to obtain a pass.
- Verify teardown after successful and unsuccessful execution. Preserve relevant evidence without exposing authentication state, personal data or service credentials.
- Report selected cases, browser/project coverage, commands, first-attempt failures, repeated trials and blocked checks. Static inspection or test discovery alone does not establish browser execution.
