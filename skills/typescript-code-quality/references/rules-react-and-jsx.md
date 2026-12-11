# TypeScript Rules: React And JSX

One directive per TypeScript rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Never use deprecated React APIs; migrate to their substitutes.
- Never mutate `this.state` directly; use `setState()`.
- Use only recognised DOM properties and attributes in JSX (`className`, not `class`); no additional properties are permitted.
- Pass React `children` as nested JSX content, never as a `children` prop.
- Delete redundant JSX fragments (fragments with a single child or within an element).
- Use the callback form of `setState()` (`setState(previousState => …)`) when the next state derives from the previous state.
- Never use `this` in function components.
- Never use the return value of `ReactDOM.render()`; use a callback ref.
- Destructure the `useState` return value into symmetrically named variables (`[count, setCount]`).
- Declare React component props read-only (`Readonly<Props>` or `readonly` members) so that components never modify them.
- Provide stable identities to React Context Provider values; memoise objects and functions with `useMemo()` or `useCallback()`.
- Never use `ReactDOM.findDOMNode()`; use refs.
- Never use `isMounted()`; cancel pending operations in `componentWillUnmount()` or effect clean-up functions.
- Return a value from every React `render()` method.
- Enclose comments within JSX children in braces (`{/* comment */}`).
- Never let JSX conditions produce non-boolean values (`{count && <List />}`); convert the condition to a boolean (`{count > 0 && <List />}`).
- Escape JSX special characters (`>`, `"`, `'`, `}`) in text with HTML entities or expressions.
- Delete unused React prop type declarations.
- Never use string refs; use callback refs, `createRef()`, or `useRef()`.
- Never use legacy React lifecycle methods (`componentWillMount`, `componentWillReceiveProps`, `componentWillUpdate`) or their `UNSAFE_` variants.
- Never define `shouldComponentUpdate()` in classes extending `React.PureComponent`.
- Never combine `children` with `dangerouslySetInnerHTML` on one element.
- Name user-defined JSX components in Pascal case.
- Ensure spacing between inline JSX elements on separate lines is explicit (`{' '}`); JSX eliminates the line break.
- Declare every prop in `defaultProps` as non-required in `propTypes`.
- Provide a `key` property to every JSX element in a list or iterator.
- Never define React components within other components; define them at module level.
- Never use array indexes as JSX `key` values.
- Call React Hooks only at the top level of function components and custom Hooks, never conditionally, in loops, or in nested functions.
- Never call a React state setter with its own state variable (`setCount(count)`).
- Delete unused methods of React components.
- Never call a `useState` setter directly in a component body or `render()`; call it from effects or event handlers.
- Use stable JSX keys; never generate them with `Math.random()`, `Date.now()`, or other per-call values.
