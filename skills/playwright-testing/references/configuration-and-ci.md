# Configuration And CI

## Inspect And Configure

- Reuse the repository's package manager, lockfile, scripts and configuration. Use the installed local Playwright executable; do not permit a convenience command to download an unrelated release.
- Define `testDir`, `baseURL`, browser/device projects and environment inputs from repository evidence. Validate required variables without printing secret values.
- Use projects for relevant browser, device, role, locale or test-type differences. Maintain API-only projects independent of browser allocation where possible.
- Set `forbidOnly` in CI. Preserve explicit assertion and test timeouts, and bound the suite with `globalTimeout` below the CI job deadline so reports and teardown can complete.
- Measure capacity prior to increasing workers. Browser, database and application contention can increase latency with additional parallelism.
- Retain retries only under the repository's explicit policy, with first-attempt failures visible. Do not use Mocha/Jest retry settings as substitutes for Playwright configuration or supersede a stricter local no-retry rule.

## Services And Dependencies

1. Use `webServer` with the repository's real launch command and readiness URL. A live port alone may not establish database or application readiness.
2. Use multiple declared servers where frontend and backend are separate. Ensure `baseURL`, host binding, ports and container service aliases agree.
3. Do not reuse an arbitrary service occupying a port. `reuseExistingServer` is appropriate only for a verified compatible local instance, not an unidentified shared or CI process.
4. Prefer project `dependencies` and `teardown` for preparation requiring fixtures, assertions, traces and reports. Dependency failure must block its consumers.
5. `globalSetup`/`globalTeardown` suit process-level preparation without normal test fixtures. Each independent invocation or CI partition may execute them; they are not distributed exactly-once coordination.
6. Restrict database migration, snapshot restoration and test-data provisioning to explicitly authorised disposable resources. Never execute a destructive reset or volume deletion on an inferred destination.
7. Stop only processes created by the execution, identified by PID or an isolated container/project identity. Never terminate every process sharing an executable name.

## Selection And Annotations

- Declare expressive tags in test details and select with `--grep` or `--grep-invert`; expressions also match other title components, so inspect the selected cases with `--list`.
- Use `test.step()` for significant stages rather than every individual click.
- `test.skip()` and `test.fixme()` omit execution; document the issue and reason. `test.fail()` executes with expected failure and exposes an unexpected pass; do not use it to normalise an unexplained defect.
- `test.slow()` changes the timeout, not the correctness requirement. Apply it only to an inherently longer case.
- Preserve browser/project coverage when dividing rapid pull-request checks from comprehensive periodic checks. Quarantine requires a visible separate route, responsible maintainer and review date.
- Confirm the runner selected the intended cases; a selection containing no cases must not be reported as a successful suite.

## Parallel Execution And CI Partitions

1. Distinguish workers on one machine from `--shard=i/n` partitions on separate jobs. Playwright partition indices are one-based.
2. With `fullyParallel`, Playwright can distribute individual tests; otherwise distribution is primarily file-level. Serial groups retain their dependency semantics. Do not cap partitions by file count when test-level distribution is active.
3. Use identical test selection and configuration in each partition, changing only its index and isolated resource namespace.
4. Namespace accounts, records, ports and artefacts by run, project and partition as well as worker. Every job can contain a worker with `parallelIndex` zero.
5. Produce a `blob` report in every partition, preserve uniquely named artefacts and merge them once with `merge-reports`.
6. Verify all expected partitions and report files arrived. A successful merge of incomplete inputs does not establish a successful suite.
7. Preserve every job's failure status while collecting reports after failure; do not turn the test command into `continue-on-error`, `|| true` or equivalent.

## Govern Dynamic Selection

1. Prefer static project and tag selection for declared intent. Use an explicit selection list when available, or a supported reporter `preprocess()` hook when eligibility is determined after collection.
2. Resolve a validated, versioned manifest of project, file and case identity or stable case identifiers. Report stale, ambiguous or unmatched records. Do not interpolate untrusted titles as regular expressions or use a service's response as execution authority.
3. Use the identical selection manifest for every partition. If the manifest is unavailable or invalid, explicitly report the condition and execute the normal required suite, or terminate the job. Verify selected, excluded and executed counts; `TestRun` markings do not change setup and teardown projects. Inspect serial-group effects separately.
4. Distinguish `exclude()` (absent from reports), `skip()`/`fixme()` (reported without execution) and `fail()` (executed with expected failure). Do not reclassify intermittent tests as expected product failures; retain an independently executed quarantine selection with an issue, maintainer and review date.
5. Inspect the installed version's CLI and reporter types. Where supported, `--add-reporter` preserves configured reporters, whilst `--reporter` replaces them; verify the policy reporter remains active. Do not rely on an uncaught reporter error to terminate CI. `--last-failed` is diagnostic, not a substitute for the planned selection.
6. If adopting isolated retries, verify the installed runner's worker and serial-group semantics. Retain first-attempt evidence and the repository's flaky-result gate, such as `--fail-on-flaky-tests` where supported.

## CI Providers And Containers

- Install locked dependencies and the required version's browser binaries and operating-system dependencies. Do not presume restoring a browser cache also installs system libraries.
- Align the Playwright container image with the installed package version and repository image-pinning policy. Official browser images do not install the project's Node dependencies.
- Measure whether browser caching is beneficial; if retained, key it by operating system and Playwright version. Never cache authentication files, reports containing secrets or mutable test databases.
- Use service aliases within container networks rather than the host's `localhost`; verify volume permissions, process reaping and sufficient shared memory.
- GitHub Actions uses explicit matrix partition indices; GitLab exposes one-based `CI_NODE_INDEX`; CircleCI's `CIRCLE_NODE_INDEX` requires conversion from zero-based indexing. Inspect Azure DevOps and Jenkins job definitions rather than presuming identical index conventions.
- On every provider, use protected runtime secrets, least-privilege job permissions, bounded execution and failure-time artefact collection. Untrusted pull-request code must not receive privileged credentials.
- For GitHub Actions edits, load [GitHub Actions Workflow](../../github-actions-workflow/SKILL.md) and preserve its applicable templates. These notes are not a competing workflow template.

## Reports And Coverage

- Select concise terminal reporting for CI, HTML for local investigation, JUnit for compatible test-result ingestion, JSON for structured analysis and blob reports for partition merging.
- Use `testInfo.attach()` and `testInfo.outputPath()` for uniquely attributed evidence. Preserve the complete HTML report directory, including copied attachments.
- Retain traces on failure or the first retry according to the evidence budget. If retries are zero, `on-first-retry` produces no trace; select a failure-preserving mode for that case.
- Collect failure screenshots and selective video only when useful. Apply access controls and a preservation period to all reports; do not upload them to a vendor without permission.
- Browser V8 JavaScript/CSS coverage is Chromium-specific. Collect once per page, convert using correct source maps and merge distinct per-test/partition results.
- Use an instrumented test build when non-Chromium JavaScript coverage is required. Exclude instrumentation from production distribution and merge only compatible coverage data.
- Runtime coverage omits scripts never loaded. Reconcile reports with the intended source inventory and enforce the repository's thresholds; a vacant or incomplete report is not evidence of complete coverage.
- Do not confuse executed lines, downloaded CSS or a coverage percentage with assertion quality. Reuse [Test Audit](../../test-audit/SKILL.md) when consolidation or deletion is requested.

Primary references: [Configuration](https://playwright.dev/docs/test-configuration), [Project Dependencies](https://playwright.dev/docs/test-projects#dependencies), [CI](https://playwright.dev/docs/ci), [Reporter API](https://playwright.dev/docs/api/class-reporter#reporter-preprocess), [TestRun](https://playwright.dev/docs/api/class-testrun), [Command Line](https://playwright.dev/docs/test-cli) and [Sharding](https://playwright.dev/docs/test-sharding).
