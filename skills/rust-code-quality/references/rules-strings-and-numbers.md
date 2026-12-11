# Rust Rules: Strings And Numbers

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Never call `to_string()` on a `String`; use the value itself or `clone()`.
- Pass only syntactically valid regular expressions to `Regex::new`; escape metacharacters meant literally (`r"\("`) and reference capture groups by their correctly spelt name or number.
- Use the constants in `std::f32::consts` and `std::f64::consts` (`PI`, `FRAC_1_PI`, and others) instead of literal approximations, for example `3.14`.
- Delete casts that convert an expression to its existing type, for example `values.len() as usize`.
- Suffix numeric literals with a complete type name, for example `2_i32` or `250_u8`; never `2_32`, which denotes the integer `232`.
- Pass a limit of at least 2 to `splitn` and `rsplitn`; a limit of 0 or 1 never divides the string.
- Never apply `% 1` or `% -1` to integers; the result is invariably `0`.
- Never compose erasing operations that invariably produce `0`, for example `0 * value`, `value * 0`, `0 / value`, or `value & 0`; use `0` directly.
- Detect overflow with `checked_add`, `overflowing_add`, or the corresponding methods, never with comparisons, for example `left + right < left`, that themselves overflow.
- Replace conditional subtractions, for example `if total > used { used - total } else { 0 }`, with `saturating_sub` (`total.saturating_sub(used)`); the conditional form underflows when the operands are swapped.
- Delete bit masks that are unable to alter a comparison's result, for example the `| 2` in `value | 2 > 3`.
- Never compare masked values whose result the mask predetermines: `value & mask == constant` where `constant` contains a bit absent from `mask`, `value & mask < constant` where `mask < constant`, `value & mask > constant` where `mask <= constant`, `value | mask == constant` where `mask` contains a bit absent from `constant`, `value | mask < constant` where `mask >= constant`, and `value | mask > constant` where `mask > constant`.
- Never compare a value with its type's minimum or maximum where the result is predetermined, for example `values.len() <= 0` or `100 > i32::MAX`; compare for equality or delete the check.
- Delete redundant comparisons with constants where one term implies the other, for example `status_code <= 400 && status_code < 500`; correct the intended operator or constant.
- Never combine comparisons that can never be simultaneously true, for example `status_code <= 400 && status_code > 500`; correct the bounds or the operator.
- When clamping with `std::cmp::min` and `std::cmp::max`, nest them as `max(minimum, min(maximum, value))` or use `value.clamp(minimum, maximum)`; the swapped order invariably produces a constant.
