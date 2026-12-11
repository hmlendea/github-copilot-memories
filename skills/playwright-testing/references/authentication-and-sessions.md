# Authentication And Sessions

## Select A Session Strategy

- Exercise authentication via the interface when authentication is the contract. Use an existing authenticated API or prepared `storageState` to accelerate unrelated scenarios.
- Prefer a dependency project for reusable authentication preparation: it participates in normal reporting, fixtures and traces. Do not introduce `globalSetup` solely to bypass that visibility.
- Share an account only when concurrent tests are unable to alter server state or invalidate each other's sessions. Allocate separate accounts per parallel slot for mutable state, and separate records per case.
- Include project, CI run and partition identity in account allocation. Generate separate state when authentication is browser-specific or roles differ.
- Use separate browser contexts for distinct users. Pages in one context share the session; multiple tabs do not establish user isolation.

## Capture And Protect State

1. Await the completed redirect and an authenticated interface or service result prior to recording state.
2. `storageState` captures cookies and local storage. Request `indexedDB: true` when the installed version supports it and authentication requires IndexedDB; session storage is not captured automatically.
3. If session storage is genuinely required, reinstate only the necessary values with an origin-restricted initialisation script. Do not copy arbitrary browser storage into every origin.
4. Place session files in a Git-ignored restricted location and exclude them from public reports. They can impersonate accounts; never commit them, even to a private repository.
5. Regenerate expired state rather than silently treating an unauthenticated test as successful. In UI mode, verify the authentication dependency ran; it is not necessarily selected automatically.
6. Explicitly supply unauthenticated state for public-route, authentication and denial tests when the project default is authenticated.

Do not report token values, secret-bearing redirects, session content or complete authentication headers in logs.

## Verify Session Contracts

- Cover authentication success and denial, role-specific routes, direct unauthorised requests, expiry, refresh, logout and session invalidation.
- Verify password reset and verification tokens for malformed, expired and reused values; confirm the resulting authentication operation, not merely the notification.
- Test persistent and session-only access separately. A session cookie contains no persistence expiry; loading saved state manually into another context does not prove browser-restart persistence.
- For logout, verify protected access is denied and only the intended authentication state is cleared. Do not require elimination of unrelated application storage.
- Browser clock control affects client timers, not the server's signing clock, token expiry or session store. Test server expiry via an authorised controllable server clock, genuinely expired test credentials or the application's existing isolated test facility.
- Use separate contexts for role changes, simultaneous sessions and logout-from-all-devices scenarios; verify the policy in every affected session.

## OAuth, SSO And MFA

- Substitute the provider at the application's integration boundary or use an authorised test tenant. Browser routes are unable to intercept a server-to-server token exchange.
- Preserve state, nonce, PKCE and callback validation. A fabricated callback or direct session insertion is test preparation, not evidence that OAuth verification succeeds.
- Do not introduce universal MFA codes, arbitrary session-creation endpoints or production-accessible authentication bypasses for convenience.
- Use provisioned test authenticators and runtime secrets for MFA. Exercise rejection and expiry; do not deactivate MFA merely to obtain a pass.
- Use a controlled local notification sink or authorised test API for e-mail/SMS verification. Never transmit reset tokens or credentials to public disposable inboxes.
- Register popup listeners and context-level routes prior to authentication actions. Close created contexts and revoke allocated sessions in teardown where required.

Primary reference: [Authentication](https://playwright.dev/docs/auth).
