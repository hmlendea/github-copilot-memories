---
description: "Use for C# null handling, exceptions, error handling, or type casting."
---

## C#

### Null Handling

- Use `is null` / `is not null` pattern. Do NOT use `== null` or `!= null`.
- No null-coalescing `??` operator.
- Resolve every `CS8600` warning (`Converting null literal or possible null value to non-nullable type`) when present. Correct the nullable flow with an appropriate nullable type, null guard, validation, or explicit default only when that default is semantically valid; never suppress the warning or use the null-forgiving operator merely to silence it. A change is complete only when the affected files produce no `CS8600` diagnostic; verify with the focused build or IDE diagnostics before reporting completion, and report any that remain.
- Resolve every `CS8602` warning (`Dereference of a possibly null reference`) when present. Prove non-null before the dereference with a guard, pattern check, or non-null contract, and handle the null branch; never suppress the warning or use the null-forgiving operator merely to silence it. A change is complete only when the affected files produce no `CS8602` diagnostic; verify with the focused build or IDE diagnostics before reporting completion, and report any that remain.
- Resolve every `CS8603` warning (`Possible null reference return`) when present. Return a proven non-null value, guard and handle the null case, or declare the return nullable when that is the genuine contract; never suppress the warning or use the null-forgiving operator merely to silence it. A change is complete only when the affected files produce no `CS8603` diagnostic; verify with the focused build or IDE diagnostics before reporting completion, and report any that remain.
- Resolve every `CS8604` warning (`Possible null reference argument for parameter`) when present. Guard or validate the argument at the call site or require a non-null contract so the null flow is proven safe; never suppress the warning or use the null-forgiving operator merely to silence it. A change is complete only when the affected files produce no `CS8604` diagnostic; verify with the focused build or IDE diagnostics before reporting completion, and report any that remain.
- Resolve every `CS8618` warning (`Non-nullable property must contain a non-null value when exiting constructor`) when present. Satisfy it with a `required` member, a constructor assignment, an initialiser, or a nullable declaration chosen for the genuine design; never suppress the warning or use the null-forgiving operator merely to silence it. A change is complete only when the affected files produce no `CS8618` diagnostic; verify with the focused build or IDE diagnostics before reporting completion, and report any that remain.

### Exception Handling

- Use `throw;` (NOT `throw exception;`) to preserve the stack trace when rethrowing.
- Use only BCL exceptions (`ArgumentNullException`, `KeyNotFoundException`, `AuthenticationException`). Do NOT create custom exception types unless no BCL exception fits properly.
- Centralise reusable error messages in a dedicated message/constants type. Use named formatting helpers for parameterised messages and avoid duplicating message strings at throw sites.
- Use `nameof(...)` rather than hardcoded type, variable, parameter, or property names in exception messages and validation diagnostics; compose nested or configuration paths from `nameof(...)` segments so renames remain safe.
- For a null argument, use `ArgumentNullException.ThrowIfNull` when supported by the target framework; otherwise throw `ArgumentNullException` with the real parameter name. Reuse an existing project guard helper when available; do not create a custom exception or derive one from a guard utility for this case.

### Type Casting

- Prefer `expression as TargetType` over `(TargetType)expression` wherever the cast may fail (i.e. when the object is not guaranteed to be of that type at compile time). Use a direct cast only when you are certain of the type and want an exception on failure.
