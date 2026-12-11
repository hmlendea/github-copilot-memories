# Rust Rules: Functions And Parameters

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Limit each function to 7 parameters; divide the function or group related parameters into a struct.
- Declare public functions that dereference a pointer parameter (`*const T` or `*mut T`) as `unsafe fn`, so that callers must guarantee pointer validity.
- Never return a `&mut` reference derived from an immutable reference parameter; accept a `&mut` parameter instead.
