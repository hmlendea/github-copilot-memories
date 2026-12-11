# Locators And Assertions

## Select A Stable Contract

- Prefer `getByRole()` with an accessible name for interactive elements and `getByLabel()` for labelled controls. Use visible text for content and `getByTestId()` when a deliberate test contract is necessary.
- Preserve genuine application labels and external API spelling. `getByPlaceholder()` describes an input hint, not a substitute for an accessible label.
- Scope a locator to its dialog, row, list item or component, then use `filter({ has, hasText })` or chained locators. An inner `has` locator is relative to the candidate and must remain in the identical frame.
- Treat strict-mode ambiguity as a selector defect. Use `first()`, `last()` or `nth()` only when position is part of the contract; do not conceal ambiguous identity.
- Prefer locators to retained element handles: locators resolve the current DOM for each action. Do not depend on generated classes, lengthy CSS ancestry, XPath or private application attributes.
- Locators traverse open shadow roots; closed roots are unsupported and XPath does not pierce shadow roots. Use `frameLocator()` for iframe content rather than presuming a document-level selector traverses frames.
- `locator.all()` and immediate count or visibility reads do not await a changing collection. Establish its expected state with `toHaveCount()` or a retrying assertion prior to iterating.

## Author Locatable Markup

- Correct semantics first: label fields, name icon-only controls and expose appropriate roles. Reserve test identifiers for cases where the accessible contract is insufficient, including locale-independent component identity and collections with repeated labels.
- Preserve the application's established identifier and `testIdAttribute` conventions. When no convention exists, use consistent kebab-case names that describe user intent or domain identity, for example `invoice-row` or `invoice-submit`; omit style, position, translated text and volatile values.
- A repeated identifier can denote the collection. Scope individual actions to a row with observable identity, or use a stable, non-sensitive record identifier if the contract requires unique keys. Never use array indices to identify records that can move.
- Place the attribute on the operative DOM element; verify that component wrappers forward it in the installed application library. Test identifier renames require corresponding consumer edits. Retain the attributes in the build subject to tests if a production transform normally strips them.

## Observe State, Not Elapsed Time

1. Use the appropriate action: `fill()`, `check()`, `selectOption()`, `press()` or `click()`. Playwright performs action-specific visibility, stability, event-reception and enabled/editable checks.
2. Assert the result with awaited locator assertions, including `toBeVisible()`, `toHaveText()`, `toHaveValue()`, `toHaveAttribute()` and `toHaveCount()`. `expect(await locator.isVisible()).toBe(true)` is an immediate observation, not a retrying assertion.
3. Use `toHaveURL()` or `waitForURL()` for an exact navigation contract. A successful navigation does not establish hydration or business readiness; assert the relevant interactive state.
4. Create the `waitForResponse()`, popup, download or file-chooser promise prior to the initiating action, then await that promise. Filter responses by the relevant URL, HTTP method and operation; assert status and content separately.
5. Use `expect.poll()` for a repeatedly retrieved value or `expect(...).toPass()` for a bounded sequence of observations. Specify timeout and intervals where necessary; `toPass()` defaults differ from ordinary assertion timeouts. Do not repeat purchases, submissions or other mutations within a polling callback.

Do not use `waitForTimeout()`, deprecated navigation waits or `networkidle` as general readiness tests. Persistent connections and polling can prevent network idleness; an idle network can also precede a usable interface.

## Preserve Diagnostic Meaning

- Distinguish test, assertion, action, navigation, fixture and global timeouts. Change only the demonstrated constraint and retain a bounded execution budget.
- Use generic assertions for synchronously available values and API payloads; use browser assertions for evolving DOM state.
- Soft assertions accumulate failures without terminating the case. Check `test.info().errors` prior to a dependent mutation or terminate on an essential prerequisite failure.
- Custom matchers must preserve negation, expected/observed values and useful diagnostics; extend Playwright's expectation API rather than replacing its retry semantics.
- Do not use `force: true`, synthetic clicks or `evaluate()` to bypass inaccessible controls. A narrowly justified component-level simulation must state that it does not establish genuine user interaction.

Primary references: [Locators](https://playwright.dev/docs/locators), [Assertions](https://playwright.dev/docs/test-assertions) and [Actionability](https://playwright.dev/docs/actionability).
