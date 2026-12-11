# Rust Rules: Naming And Layout

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Never import with wildcards (`use std::collections::*`); import each name explicitly or import the module and qualify its members. Exempt: modules whose name contains `prelude`, and test modules, whose name contains `test`.
- Never place lint attributes, for example `#[deny(dead_code)]` or `#[forbid(dead_code)]`, on `extern crate` or `use` items, where they have no effect; `#[allow(unused_imports)]` and `#[macro_use]` remain permitted.
- Delete superfluous semicolons, for example a `;` after the closing brace of an `if` or `match` block, or a doubled `;;`.
- Never embed invisible Unicode characters (zero-width space, soft hyphen, word joiner) directly in string literals; express them as escapes, for example `\u{200B}`.
- Use abbreviated field initialisation (`Coordinate { latitude, longitude }`) when a variable shares the field's name, never `Coordinate { latitude: latitude, longitude: longitude }`.
- Separate every array element with a comma, including the final element on each line; an absent comma between `-3` and `-4` on successive lines compiles as the subtraction `-3 - 4`.
