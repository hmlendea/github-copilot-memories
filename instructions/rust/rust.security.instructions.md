---
description: "Use for Rust security, sensitive data, personal data, masking, logs, exception messages, telemetry, secrets, or configuration values."
applyTo: '**/*.rs'
---
## Rust

### Security
- Never disclose sensitive data in logs, panic and error messages, or telemetry without masking it. This includes PAN/card numbers, CVV, passwords, keys, tokens, connection strings, and personal data, including names, e-mail addresses, phone numbers, postal addresses, IP addresses, and account identifiers; exclude or mask these fields in `Debug` and `Display` implementations.
- Never hardcode secrets, connection strings, or machine-specific paths in source code or tracked configuration files (`.env`, `.cargo/config.toml`, `Cargo.toml`, `config/*.toml`). Read them at runtime from environment variables (`std::env::var`) or a secret store; tracked files retain only substitute values.

### Security Rules

One directive per Rust security rule. Thresholds reflect the strictest values.

The Rust rule set defines no security rules; every Rust rule resides in the [rust-code-quality](../../skills/rust-code-quality/SKILL.md) skill.
