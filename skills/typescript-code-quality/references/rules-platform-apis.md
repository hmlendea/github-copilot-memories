# TypeScript Rules: Platform APIs

One directive per TypeScript rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Import only a package's public exports, never its internal modules (`./node_modules/foo/helpers`).
- Use `Blob` methods (`text()`, `arrayBuffer()`) rather than `FileReader`.
- Use `globalThis` rather than `window`, `self`, or `global`.
- Use modern DOM methods (`replaceWith()`, `before()`, `after()`, `append()`, `prepend()`) rather than `replaceChild()`, `insertBefore()`, `insertAdjacentText()`, and `insertAdjacentElement()`.
- Never include a request body in HTTP `GET` or `HEAD` requests (the `body` option of `fetch()`).
- Access `data-*` attributes via `dataset`, not `getAttribute()` or `setAttribute()`.
- Delete DOM nodes with `remove()`, not `parentNode.removeChild()`.
- Never import polyfills for functionality that all supported environments provide natively.
- Use `structuredClone()` for recursive cloning rather than `JSON.parse(JSON.stringify())` or library functions (`_.cloneDeep()`).
- Never use deprecated APIs; use their documented substitutes.
