# Suite Migration

Use when replacing Cypress or Selenium coverage with Playwright. Preserve verified contracts, not individual commands or the original test count.

## Inventory And Cut Over

1. Record the existing suite's selected cases, assertion failures, coverage boundaries, runner versions, browsers, configuration, CI reports and data preparation. Distinguish runner differences from application defects.
2. Map each case to its observable contract, prerequisite, browser or platform requirement and destination. Identify coverage better exercised by a unit or API suite, and retain separate checks for unsupported browsers, genuine devices or native integration.
3. Migrate one representative journey while retaining the previous runner. Use separate accounts, data namespaces and artefact destinations if both runners exercise mutations. Port shared preparation into [fixtures](fixtures-and-data.md) only after verifying the representative case.
4. Convert capability by capability. Compare observations, required failure detection, browser/project selection and teardown in CI. A count of converted files or a successful retry does not establish parity.
5. Retain the previous execution route until each required contract is verified and any exceptions are accepted. Retire only the superseded scripts, dependencies, artefact consumers and CI jobs after that gate; document the reversible cut-over.

## Translate Cypress Semantics

| Cypress Contract | Playwright Contract |
|------------------|---------------------|
| Command queues, chained subjects and `.should()` retry | Explicit `await`, lazy locators and awaited retrying assertions. Do not replace retrying assertions with immediate reads. |
| `cy.intercept()` aliases and `cy.wait()` | Register routes and response promises prior to the initiating action. Distinguish observing traffic from substituting it, and verify method and operation identity. |
| `Cypress.Commands.add()`, hooks and `cy.task()` | Use fixture lifetimes for resources, helpers for operations and authorised Node.js services for process-bound operations. Validate data at the browser/Node boundary. |
| `cy.session()` | Use isolated contexts and scoped `storageState` when appropriate. Verify authentication, server-state isolation and unsupported storage mechanisms rather than copying session artefacts. |

## Translate Selenium Semantics

| Selenium Contract | Playwright Contract |
|-------------------|---------------------|
| Cached `WebElement`, stale references and implicit waits | Locate at action time. Use Playwright actionability and retrying observations; do not port implicit waits or stale-element retry loops. |
| `ExpectedConditions` and `WebDriverWait` | Replace each condition with its equivalent locator, URL or event assertion. Retain explicit waits for a genuine event or state not covered by actionability. |
| Switching window handles and frames | Use a separate `Page` for each tab or popup and frame-scoped locators. Register the popup listener prior to the action. |
| Driver lifecycle, page factories and the previous runner | Use the Playwright binding appropriate to the project's language and runner. Map browser, context and page lifetimes and retain only the necessary objects and configuration. |

Do not treat Cypress retries, Selenium Grid capabilities or installed vendor browsers as automatically equivalent to Playwright defaults. Use [Configuration And CI](configuration-and-ci.md) for versioned projects, selection and artefacts; use [Network And API](network-and-api.md) for routes and service boundaries.

Primary references: [Actionability](https://playwright.dev/docs/actionability), [Authentication](https://playwright.dev/docs/auth), [Network](https://playwright.dev/docs/network) and [Pages](https://playwright.dev/docs/pages).
