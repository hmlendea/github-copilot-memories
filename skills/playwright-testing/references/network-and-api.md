# Network And API

## Define The Integration Boundary

For an end-to-end test, preserve the application's relevant frontend-to-backend integration. Substitute external payment, notification, analytics and identity providers when uncontrolled availability would obscure the contract. A component or exceptional-state test may substitute the application's API, but must declare that reduced coverage.

Use an authorised test environment and explicit resource identifiers. No genuine purchases, unsolicited messages, production mutations or external report uploads are implied by this procedure.

## Intercept Deterministically

- Register `page.route()` or `context.route()` prior to navigation or the initiating action. Use context routes for popups and their initial requests.
- Scope routes by URL and method, plus request content where operations share an endpoint. Every branch must fulfil, abort, continue or delegate the request.
- `route.fulfill()` supplies a response; `route.abort()` simulates transport failure. An HTTP error response and a transport failure are distinct contracts.
- `route.fetch()` contacts the real service prior to transforming its response. Do not use it when the scenario requires complete network isolation.
- `route.continue()` transmits immediately; `route.fallback()` delegates to another applicable route. Applicable routes execute in reverse registration order, and page routes take precedence over context routes.
- Routes affect browser traffic, not arbitrary server requests or a separate API client. Service-worker interception can prevent page routing; use a dedicated project with `serviceWorkers: 'block'` only when worker operation is not under test.
- Test loading with a controlled response promise released after the loading-state assertion. Resolve pending routes during teardown; do not substitute an arbitrary sleep.
- Use `context.setOffline()` for connectivity changes and `route.abort('timedout')` for a transport timeout. These controls do not individually reproduce bandwidth or server latency; Chromium CDP throttling is a separate, browser-specific simulation.

## HAR Recording And Replay

1. Record only authorised traffic and the required URLs. Closing a recording context flushes the HAR.
2. Sanitise credentials, session cookies, tokens, personal data and request/response bodies prior to persistence or publication.
3. Replay via `routeFromHAR()` with explicit URL scope and unmatched-request policy. Use rejection for deterministic isolation; use `fallback` only for intentionally permitted live traffic.
4. Record and refresh fixtures in a separate intentional operation; never use `update: true` to silently rewrite a failing expectation.
5. Verify fixtures remain compatible with the current service contract. Do not commit an unreviewed production capture.

## REST And GraphQL

- Use the `request` fixture for an isolated API context. `page.request` and `context.request` share the browser context's cookie store; a standalone `request.newContext()` does not.
- Supply `baseURL`, runtime credentials and relevant headers explicitly. Dispose manually created API contexts; responses retain resources until disposed or their context closes.
- Assert precise status, content type, schema, relevant values and consequential persistence. Parse JSON only when the contract permits JSON; a `204` response contains no body.
- Exercise successful CRUD, invalid input, absent records, authentication, authorisation, conflicts and permitted rate-limit cases. Do not generate uncontrolled load to discover limits.
- Provision via API, exercise via the interface and verify persistence via API where each observation addresses a distinct boundary. Clean up records even after assertion failure.
- For GraphQL, transmit named operations and variables; HTTP `200` does not establish success. Inspect `errors`, partial `data` and the operation's schema.
- Route GraphQL by operation identity and variables rather than replacing every request to the shared URL. Account for batched or persisted operations only when the application uses them.
- Cover query validation, mutation effects and role denial. Retain errors with a useful operation context but redact sensitive variables.

## Defensive Regression Checks

Use harmless test markers in an authorised isolated application. Verify encoding and absence of script execution, server rejection of invalid or absent CSRF credentials where applicable, and denial of another test account's object or function access. Concealed interface controls do not establish server authorisation.

Verify relevant cookie attributes and response policies conform to the application's contract. A token's length, a header's presence or one harmless probe is not a comprehensive security assessment. Load [API Security](../../api-security/SKILL.md) or [Secure Code Review](../../secure-code-review/SKILL.md) when a security assessment is requested.

Primary references: [Network](https://playwright.dev/docs/network), [Route](https://playwright.dev/docs/api/class-route) and [API Testing](https://playwright.dev/docs/api-testing).
