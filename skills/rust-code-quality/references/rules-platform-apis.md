# Rust Rules: Platform APIs

One directive per Rust rule in this area. Explicit local instructions prevail; see the [rule catalogue](../SKILL.md#rule-catalogue) for precedence notes.

- Use `write_all` and `read_exact` instead of `write`, `read`, and their vectored variants when the returned byte count is ignored; the latter may process only part of the buffer.
- Trim the trailing newline (`trim_end()`) from lines read with `Stdin::read_line` prior to parsing them.
- Use `env!("NAME")` instead of `option_env!("NAME").unwrap()`, so an absent variable produces a compilation error.
- Configure `OpenOptions` consistently; never combine `read(true)` with `truncate(true)`, and pair `truncate(true)` with `write(true)`.
- Specify Unix file permissions, for example in `OpenOptionsExt::mode` or `PermissionsExt::set_mode`, as octal literals (`0o644`), never decimal (`644`).
- Implement `visit_str` in every serde `Visitor` that implements `visit_string`, as the `Visitor` contract requires.
