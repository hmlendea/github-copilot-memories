# Real-Time And Offline

## WebSockets And Server-Sent Events

1. Register connection and frame listeners prior to navigation or the initiating operation. Filter by endpoint and message identity rather than counting arbitrary frames.
2. Use `page.routeWebSocket()` or its supported context equivalent for controlled WebSocket substitution. Register it prior to socket creation; ordinary HTTP routing does not substitute WebSocket frames.
3. Distinguish a fully substituted connection from one forwarded with `connectToServer()`. Explicitly manage forwarding and close/error events when intercepting messages.
4. Verify message content, visible state and consequential persistence. Test disconnect, reconnect, authentication expiry, duplicate delivery, ordering and stale messages according to the protocol contract.
5. Use bounded retrying observations for eventual propagation. Do not mutate application globals, manufacture an `online` event or dispatch a fake socket message and describe that as a real transport test.
6. For Server-Sent Events, verify the event-stream contract, event identifiers and reconnect semantics. A finite fulfilled response can test parsing; sustained streaming requires an authorised streaming fixture or service.

## Multiple Participants

- Allocate one context and session per user, including role variants. Share only the scenario's intentionally collaborative resource.
- Synchronise participant readiness prior to concurrent actions. Starting two promises together does not guarantee a particular server race.
- Verify each participant's resulting state, permissions and persistence. For optimistic locking, assert the expected conflict and preservation of the accepted version.
- Exercise duplicate submissions, concurrent edits, presence departure and resumed connections where relevant.
- Use controlled server synchronisation when a specific interleaving is essential. Do not replace concurrency verification with repeated arbitrary sleeps.
- Close all created contexts in teardown and delete only the scenario's resources.

## Offline And Service-Worker Lifecycle

- Separate unexpected connectivity failure from intended offline-first operation. A route-substitution project may block workers; a PWA project must retain them.
- Register the worker event prior to navigation when inspecting Playwright worker objects. Worker registration does not establish activation or control of the page.
- Await activation and, where necessary, `navigator.serviceWorker.controller` or `controllerchange` prior to asserting controlled-page operation. `navigator.serviceWorker.ready` alone does not prove the current page is controlled.
- Verify the cache contains the required resources or records prior to switching offline. Assert observable offline content rather than waiting a fixed interval.
- Use `context.setOffline(true)` and later reinstate connectivity. Browser offline mode does not deactivate a separate server process or API request client.
- Cover initial installation, activation, cache version changes, obsolete-cache cleanup, refresh, offline navigation, fallback content and re-established connectivity.
- Verify queued mutations are replayed according to the application's delivery contract without unintended duplication or data loss.
- Isolate service workers, caches and storage with separate contexts and origins. Never clear an unrelated active profile or every cache on a shared environment.
- Playwright's worker inspection and particular network controls are Chromium-specific. Distinguish those APIs from application-level PWA checks supported by another browser.
- Synthetic push, notification-click and background-sync events test event handling only. Genuine delivery and operating-system presentation require a separate supported harness and explicit permission.

Primary references: [WebSocket Routing](https://playwright.dev/docs/api/class-websocketroute) and [Service Workers](https://playwright.dev/docs/service-workers).
