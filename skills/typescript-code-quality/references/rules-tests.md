# TypeScript Rules: Tests

One directive per TypeScript rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Never commit exclusive tests (`describe.only()`, `it.only()`, `test.only()`).
- Ensure tests are stable; never use `jest.retryTimes()` or Mocha retries (`this.retries()`).
- Never compare a value with itself in an assertion (`assert.equal(value, value)`).
- Pass the actual value first and the expected value second to assertion functions (`assert.equal(actual, expected)`).
- Include at least one assertion in every test.
- Specify the expected error type or message in assertions that expect an exception (`assert.throws(fn, TypeError)`, `expect(fn).to.throw(TypeError)`).
- Complete every assertion; never leave a Chai `expect()` or `should` chain without a concluding assertion.
- Deactivate Mocha timeouts explicitly with `this.timeout(0)`, never with values beyond 2,147,483,647 milliseconds.
- Ensure each Chai assertion succeeds for a single reason; never combine `.not` with `.throw()` arguments, `.include()` objects, multi-argument `.property()` or `.ownPropertyDescriptor()`, or `.members()`.
- Execute no code in a test after calling `done()`.
- Include at least one test case in every test file.
- Never skip tests (`it.skip()`, `describe.skip()`, `xit()`) without stating the reason in an adjacent comment.
