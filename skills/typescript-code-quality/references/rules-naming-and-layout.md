# TypeScript Rules: Naming And Layout

One directive per TypeScript rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Place the opening parenthesis of a call's argument list on the callee's line, never at the start of a subsequent line.
- Never export mutable bindings; export only `const` declarations, functions, and classes.
- Never use absolute file-system paths in imports; use relative paths or package names.
- Never import a module into itself.
- Start the name of every function invoked with `new` with a capital letter.
- Declare variables with `let` or `const`, never `var`.
- Merge multiple imports from a single module into one `import` declaration.
- Never reassign imported bindings.
- Never rename import, export, or destructuring bindings to the identical name (`{ foo as foo }`, `{ foo: foo }`).
- Declare namespaces with the `namespace` keyword, never `module`; `declare module 'name'` remains valid for ambient module declarations.
- Name the specific rules in every ESLint suppression comment (`eslint-disable`, `eslint-disable-line`, `eslint-disable-next-line`); never suppress all rules at once. **Local precedence:** The coding instructions require comments to start with a capital letter and conclude with a period; suppression directives are a required external contract, so retain the tool syntax exactly and report each occurrence.
- Name default exports; never export an anonymous function, class, or arrow function as the default.
- Re-export with `export … from` syntax rather than importing and then exporting.
- Use the dedicated default syntax (`import foo from`, `export default`) rather than `import { default as foo }` or `export { foo as default }`.
- Import Node.js standard-library modules with the `node:` protocol (`import fs from 'node:fs'`).
- Never use vacant specifier lists in `import` or `export` declarations (`import {} from 'module'`, `export {}`); use a side-effect import (`import 'module'`) where intended.
- Align module dependencies with the intended architecture; never introduce a dependency the architecture prohibits.
- Locate each file in the directory the intended architecture prescribes.
- Eliminate each dependency that an architecture directive marks for elimination, to resolve dependency cycles.
- Resolve every `TODO` comment and delete it once complete; format any interim one as `// TODO: Description.`
- Resolve every `FIXME` comment and delete it once resolved.
- Enclose multi-line blocks in curly braces; never indent several statements under a brace-less `if`, `for`, or `while`.
- Delete unused imports and unused imported bindings.
- Never bind or assign the special identifiers `eval`, `arguments`, `undefined`, `NaN`, and `Infinity`.
- Place each `if` statement on its own line; never place it directly after the closing brace of a preceding `if` block without `else`.
- Delete commented-out code; retain only explanatory comments.
- Name classes and interfaces per `^[A-Z][a-zA-Z0-9]*$` (Pascal case). **Local precedence:** The naming instructions additionally require an `I` prefix on interfaces and prohibit abbreviations and single-letter names; apply both.
