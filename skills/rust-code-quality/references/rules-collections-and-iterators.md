# Rust Rules: Collections And Iterators

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Initialise a vector with `vec![1, 2, 3]` instead of `Vec::new()` and successive `push` calls.
- Use `values.clear()` instead of `values.resize(0, value)`; if a resize was intended, correct the swapped arguments.
- Never index an array with a constant beyond its length; index within bounds, or use `get` when the index can exceed them.
- Never compose reversed interval expressions, for example `10..=0` or `&values[3..1]`; they iterate zero times or panic. Iterate downwards with `(0..=10).rev()` and order slice bounds ascending.
- Never use `iterator.next()` as the iterable of a `for` loop, which iterates the `Option` instead of the iterator; iterate the iterator directly, or use `if let Some(item) = iterator.next()`.
- Never call `skip(0)` on an iterator; it has no effect.
- Never call `step_by(0)`; it panics. Use a positive step.
- Terminate infinite iterators, for example `iter::repeat(value)`, with `take(count)` or another limiting adapter prior to collecting or exhausting them.
- Ensure key closures for `sort_by_key` and other `Ord`-keyed methods return the key, never `()`; delete the stray semicolon in `|item| { item.1; }`.
