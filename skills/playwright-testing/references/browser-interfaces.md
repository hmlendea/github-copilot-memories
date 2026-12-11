# Browser Interfaces

## Clock And Time Zones

- Use `page.clock.setFixedTime()` when only `Date` must remain fixed while timers continue normally.
- When timer control is necessary, call `page.clock.install()` prior to navigation and prior to any other clock-dependent operation. The clock controls the context's pages and frames; do not independently reinstall it for each tab.
- `runFor()` advances time while executing due timers; `fastForward()` simulates suspension and fires due timers at most once. Select according to the contract rather than treating them as interchangeable.
- Use `pauseAt()` and `resume()` for staged interaction; use `setSystemTime()` only when a system-clock change, not timer execution, is intended.
- Use explicit ISO dates with offsets and a configured `timezoneId`. Exercise relevant day, month, year and daylight-saving boundaries independently of wall-clock time.
- Mocked browser time does not change server expiry, Node.js time, network latency or operating-system timers.

## Tabs, Popups And Frames

1. Create `page.waitForEvent('popup')` or `context.waitForEvent('page')` prior to the action. Use the resulting page rather than indexing `context.pages()` speculatively.
2. Await the destination URL and observable readiness. A page event does not establish complete navigation.
3. Use pages in one context for shared-session coordination and separate contexts for separate users. Explicitly close contexts created by the test.
4. Use `frameLocator()` and semantic locators for same-origin, cross-origin, nested or dynamically inserted frames. Ordinary page script remains subject to cross-origin rules; browser automation does not require deactivating web security.
5. Scope a dynamic frame by a stable contract, then await its content. Do not retain a stale frame object after replacement.

Register dialog handling prior to the initiating action and explicitly accept or dismiss the expected dialog. A listener that never resolves a dialog blocks the action; a dialog-only assertion does not prove the subsequent application result.

## Browser Permissions And Device APIs

- Configure geolocation and only the necessary permissions for the relevant origin. Exercise permitted, denied and unavailable states; browser support differs by permission.
- Use `grantPermissions()` and `clearPermissions()` with isolated contexts. Clearing a permission reinstates the default state; it does not universally force a denial.
- Test clipboard actions in the supported secure context and browser. Inspect the resulting text and preserve host clipboard contents where a desktop integration uses the real clipboard.
- Use controlled fake media devices or application-boundary substitutes for camera and microphone tests. Do not access real devices or grant unrestricted permissions.
- For notifications, verify subscription and interface state separately from delivery. A synthetic event is not evidence that an operating-system notification appeared.
- Install browser API substitutes prior to application scripts, limit them to the test context and state the resulting integration limitation.

## Mobile And Responsive Interfaces

- Use `devices` descriptors and explicitly required `viewport`, `deviceScaleFactor`, `isMobile` and `hasTouch` options. Apply intentional custom options after the descriptor so they are not overwritten.
- Device emulation is not a physical-device test. Record unsupported engine/device combinations and validate native-only requirements separately.
- Test relevant breakpoint boundaries, orientation, resized layouts, navigation menus, dialogs, on-screen content and overflow. A viewport change alone does not activate touch support.
- Use `tap()` in a touch-enabled context for tapping. A tap followed by mouse movement is not a swipe.
- Synthetic touch events exercise only application event handlers; they are untrusted and do not establish native scrolling, zoom or trusted pointer operation. Use a supported device harness when those interactions are required.
- Verify the final state and accessible alternative for gestures, including drag, prolonged press and pinch interactions. Do not introduce undocumented gesture APIs.

Primary references: [Clock](https://playwright.dev/docs/clock), [Emulation](https://playwright.dev/docs/emulation) and [Pages](https://playwright.dev/docs/pages).
