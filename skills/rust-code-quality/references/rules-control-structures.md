# Rust Rules: Control Structures

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Delete or correct expressions that neither alter control flow nor produce a side effect, for example `result == 0;` or `count + 1;`; they usually indicate an intended assignment or call.
- Return an expression directly instead of binding it with `let` and returning the binding immediately afterwards.
- Never assign a variable or field to itself (`value = value`); assign the intended value or delete the assignment.
- Never compose a loop whose body unconditionally exits on its first iteration via `return`, `break`, or `panic!`; use `if` or `if let` instead.
- Never compose a `while` loop whose condition depends only on immutable variables; the loop executes zero times or infinitely. Mutate a condition variable within the body, or use `loop` with `break`.
- Never use floating-point variables as `while` loop counters; count with an integer and derive the floating-point value from it.
- Never use identical expressions as both operands of a binary operator (`value == value`, `value - value`, `is_ready && is_ready`), including in assertion macros, for example `assert_eq!(value, value)`; correct the intended operand.
- Never repeat a condition in an `if`/`else if` chain; the later branch never executes, so correct or delete it.
- Simplify boolean expressions containing gratuitous terms whose value is predetermined, for example reduce `is_ready && is_valid || is_ready` to `is_ready`; inspect each one for a logic error first.
- Ensure the string literals in `match` arms correspond to the case conversion applied to the scrutinee; after `to_ascii_lowercase()`, every arm must be lowercase.
- Swap two values with `std::mem::swap(&mut first, &mut second)`, never with sequential assignments `first = second; second = first;`, which destroy the original value of `first`.
- Never call `unwrap()` where it invariably panics, for example on an `Option` within an `if option.is_none()` branch; invert the condition, or call `panic!` with a descriptive message.
- Limit the Cognitive Complexity of each function to 15; extract nested logic into descriptively named auxiliary functions.
