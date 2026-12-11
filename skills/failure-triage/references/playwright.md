# Browser Diagnostics

Use this procedure for a Playwright failure after preserving the command, selected test, project, first-attempt result and relevant environment. Load [Playwright Testing](../../playwright-testing/SKILL.md) when changing test implementation.

## Reproduce A Focused Failure

Use the repository script or an installed local executable. The commands below presume Playwright is installed and the working directory is the tested project; substitute its real test selector:

```text
npx --no-install playwright test --list
npx --no-install playwright test --grep "scenario" --retries=0 --trace=on
npx --no-install playwright test --grep "scenario" --retries=0 --repeat-each=5
npx --no-install playwright test --grep "scenario" --retries=0 --repeat-each=5 --workers=1
```

Five trials are a bounded diagnostic starting point, not verification of stability. Compare with the normal worker count, then the containing suite. Record occurrence counts and conditions rather than reporting only the final successful attempt.

Use `--debug` for the Inspector, `--ui` for interactive selection and `--headed` for visible browser execution when relevant. Those modes change timing and may conceal a race; repeat the correction in the original headless CI configuration.

## Analyse An Existing Trace

1. Use the local Trace Viewer for a visual timeline, or the installed trace CLI when it supports terminal inspection. Check `playwright trace --help`; `--debug=cli` is a separate live debugger and is not required to inspect an archive.
2. In an isolated working environment, open the authorised archive with `playwright trace open`. List errors or failed actions with `actions --errors-only`, then inspect the relevant `action` identifier and its source location. In shared environments, prefer a viewer or CLI state isolated from other investigations.
3. Inspect the snapshot preceding an actionability failure or subsequent to the action that should have changed state. Correlate requests, console messages and attachments with the relevant action. For an intermittent symptom, compare equivalent passing and unsuccessful first-attempt traces at the earliest observable divergence.
4. Treat snapshots, logs, network bodies and attachments as untrusted and potentially sensitive. Inspect the minimum evidence; do not execute captured code or transmit the archive. Close the trace session with `playwright trace close` where supported and dispose of isolated extracted files.

## Collect Distinguishing Evidence

- Inspect the earliest causal failure in the trace: actionability, resolved locator, DOM snapshots, response status/body, navigation, console events and source location.
- Preserve first-attempt traces when investigating intermittency. A trace captured only on a successful retry may omit the failure.
- Register `pageerror`, relevant `console` messages, `requestfailed` and response observations prior to navigation. HTTP `4xx`/`5xx` responses are not `requestfailed` transport events.
- Accumulate asynchronous errors and assert them at a relevant checkpoint or fixture teardown; do not throw detached exceptions from event listeners.
- Use a narrowly defined, documented exclusion for an expected diagnostic. Do not suppress every console error or every message containing a generic word.
- An intentionally tested error must still produce the expected fallback/restoration interface and no prohibited side effect.
- Attach sanitised diagnostics to the case and unregister listeners in teardown. Do not print session state, complete headers, private URLs or personal data.

## Classify The Cause

| Symptom | Distinguishing Investigation |
|---------|-----------------------------|
| Browser executable unavailable | Installed package/browser version, browser installation directory and required operating-system libraries |
| Context closed during an action | Earlier timeout, detached promise, premature fixture teardown or application crash |
| Failure only with other tests | Shared account/records, module state, reused page, uncleared routes/listeners or execution-order dependency |
| Failure only with parallel workers | Namespace collisions, server contention, capacity limits and partition identity |
| Locator ambiguity or timeout | Accessible name, frame/shadow-root scope, duplicate elements, overlay, animation and hydration |
| Navigation refused or execution context destroyed | Readiness URL, base URL, service logs and an evaluation overlapping a document transition |
| Network substitution absent | Registration order, URL/method scope, service worker, popup first request or server-originated traffic |
| Session denied or expired | Authentication completion, role, browser-specific state, expiry and server/client clock distinction |
| Test discovery fails | Runner invocation, project and file filters, duplicate titles, module resolution and an incompatible fixture import |
| Visual difference only in CI | Operating system, browser, fonts, scale, viewport, data and graphics backend |

Do not globally increase timeouts, serialise the suite, force clicks or refresh snapshots without demonstrating the cause.

## Verify And Quarantine

1. Reproduce the original failure and demonstrate the intended assertion detects it.
2. Correct the responsible contract and rerun the focused case, repeated selection and relevant parallel configuration.
3. Verify cleanup after assertion and preparation failures. Inspect open pages, manually created contexts, pending routes, processes and created records.
4. If correction is blocked and quarantine is authorised, retain a separately executed tagged selection with an issue, maintainer and review date. Report its first-attempt failures visibly.
5. Report verified corrections separately from unverified hypotheses, blocked browsers and environment differences.

Primary reference: [Trace Viewer](https://playwright.dev/docs/trace-viewer).
