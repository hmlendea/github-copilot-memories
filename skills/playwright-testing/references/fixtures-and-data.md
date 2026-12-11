# Fixtures And Data

## Assign Responsibilities

| Mechanism | Responsibility |
|-----------|----------------|
| Fixture | Resource creation, dependency composition, scope and teardown |
| Helper function | Stateless transformation or a clearly named operation without concealed lifecycle |
| Page or component object | Reused locators and operations expressing user intent |
| Test | Scenario, observable contract and assertions |

Use composition rather than a universal base-page hierarchy. A page object may expose locators and navigation operations; resource allocation and disposal remain in fixtures. Do not introduce an abstraction merely to satisfy a usage-count threshold.

- Represent repeated widgets with component objects scoped to a root locator. Retain locators rather than captured elements, and expose domain operations instead of wrapping every Playwright method.
- Use synchronous constructors. Perform navigation or asynchronous preparation via an explicit operation or fixture. Do not obscure business assertions or conceal mutations in getters and helpers.

## Define Fixture Lifetimes

- Extend the existing `test` with `test.extend()` and import that extension consistently. A test importing the unextended runner will not receive its custom fixtures.
- The standard `page` and `context` fixtures are test-scoped; the browser is reused by workers. Preserve context isolation instead of sharing one mutable page in `beforeAll()`.
- Separate resource allocation and teardown with `await use(resource)`. Register cleanup immediately after allocation and use `try/finally` where a later preparation failure could bypass cleanup. Surface cleanup failures without concealing the original failure.
- Worker-scoped fixtures may depend on worker-scoped resources, not test-scoped `page` or `context`. Use workers for expensive isolated accounts or services, not shared mutable test records.
- Fixtures are normally lazy; automatic fixtures are appropriate for universal diagnostics, not speculative preparation of every possible resource.
- Use fixture options for genuine variation. Compose independently useful fixtures, including `mergeTests()` where the installed version supports it; do not construct one enormous fixture with unrelated responsibilities.
- Maintain local, predictable hooks. `beforeAll()` and `afterAll()` can execute again when Playwright replaces a failed worker; they are not exactly-once distributed initialisers.

## Isolate Data And Authentication

1. Use factories with complete valid defaults and explicit variants. Consult [Test Values](../../test-values/SKILL.md); use reserved domains and no genuine personal information.
2. Assign mutable records to an execution-specific namespace containing the CI run, project and partition, then the worker or test identity. A process-local counter or `parallelIndex` alone is not globally unique.
3. `parallelIndex` identifies the parallel slot and survives worker replacement; `workerIndex` identifies a worker process and can change after failure. Use each according to the intended resource lifetime.
4. Provision records via an authorised API or isolated database fixture. Assert preparation success prior to exercising the interface; do not interpret an absent fixture as a production defect.
5. Record exact created identifiers and clean up only those resources. Idempotent cleanup tolerates an explicitly expected absent record but must report permission, transport and other unexpected failures.
6. Use transaction rollback only when application writes participate in that transaction. A browser communicating with a separate service usually does not share the test process's database transaction.
7. Control time, locale and random generation. A reproducible random seed is useful for generated cases; record it, and combine deterministic data with a unique namespace to prevent concurrent collisions.

## Preserve Independent Cases

- Organise cases by product capability within existing package boundaries. Name cases by the expected result and relevant condition; use tags for categories that span directories. Configure monorepo projects with explicit package test selection, base URLs and fixture ownership.
- Parameterise data by declaring named tests from a table; do not presume Playwright provides another runner's `test.each()` API.
- Each test must run independently and in the normal parallel configuration. Model a genuinely dependent user journey as one test with `test.step()` stages rather than a sequence of order-dependent tests.
- Use serial groups only for a demonstrated unavoidable dependency, documenting that failures can skip subsequent cases and retry the group together.
- Authentication reuse is conditional on server-state isolation; consult [Authentication And Sessions](authentication-and-sessions.md).

Primary reference: [Fixtures](https://playwright.dev/docs/test-fixtures).
