# Rust Rules: Types And Traits

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Ensure accessor and mutator methods access the field their name designates; `fn name(&self)` returns `self.name` and `fn set_name(&mut self, name: String)` assigns `self.name`, never another field.
- Never implement `PartialOrd` manually while deriving `Ord`; derive both, or implement `partial_cmp` as `Some(self.cmp(other))`.
- Never implement `PartialEq` manually while deriving `Hash`; derive both, or implement both manually so that equal values produce equal hashes.
- Never implement both `Borrow<str>` and `Borrow<[u8]>` on a type that implements `Hash`; `str` and `[u8]` hash differently, so hash-based collections produce inconsistent results.
- Never call `self.to_string()` or format `self` within a formatting trait implementation, for example `Display::fmt`; it recurses until the stack overflows. Format the fields instead.
- Never define an inherent `to_string(&self)` method on a type that implements `Display`; it shadows `ToString::to_string`. Rely on the `Display` implementation.
- Never apply `#[inline]` to trait method declarations without a default body, where it has no effect; place it on the implementations.
- Never hash a unit value, for example `().hash(&mut state)`; hash a distinguishing value instead, for example `0_u8`.
- Never compare unit values, for example `assert_eq!(reset(), clear())` where both functions return `()`; the comparison is invariably true. Compare the intended values.
- Never assign discriminants outside the `i32` interval to enumerations with `#[repr(isize)]` or `#[repr(usize)]`; they truncate on 32-bit platforms. Use `#[repr(i64)]` or `#[repr(u64)]` instead.
