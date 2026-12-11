# Rust Rules: Concurrency And Async

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Await futures produced within `async` blocks and functions instead of returning them unawaited, which nests futures: `async { load().await }`, never `async { load() }`.
- Never bind a lock guard to `_` (`let _ = mutex.lock()`), which releases the lock immediately; bind it to a named variable (`let _guard = mutex.lock()`) or call `std::mem::drop` explicitly.
