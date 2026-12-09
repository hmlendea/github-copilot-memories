---
description: "Use when writing or editing C# code. Covers namespaces, using directives."
applyTo: "**/*.{cs}"
---
## C#

### Namespaces

- Use block namespaces (`namespace Foo { ... }`), never file-scoped (`namespace Foo;`).
- Namespace follows responsibility: account validation belongs in `[Root].Service.Account`, not generic `Services`/`Utilities`.
- Organise first by layer (`Controllers`, `Services`, `Repositories`, `Domain`, `DataObjects`), then domain (for example, `Service/Account/`). Namespace and folder mirror exactly; relocate files immediately after namespace changes.
- Standard namespaces: `[RootNamespace].Configuration`, `.DataAccess`, `.DataAccess.DataObjects`, `.Logging`, `.Service`, `.Service.Mapping`, `.Service.Models`.
- No `[xyz].Interfaces`; colocate interfaces with implementations.

### Using Directives
- Place all `using` directives above and outside the namespace.
- Add only the `using` directives the file needs; never leave a speculative or previously required directive in place after the code that used it is removed.
- Resolve every `IDE0005` (`Using directive is unnecessary`) warning, including those surfaced as a build warning, an error, or an IDE diagnostic. A change is complete only when the affected files produce no `IDE0005` diagnostic; verify with the focused build or IDE diagnostics before reporting completion, and report any that remain.
- No inline fully qualified types, including BCL types. Add a `using` and use the short name (e.g. `using System;` plus `Enum`, not `System.Enum`).
- Group `using` directives in this order: `System.*`; `Microsoft.*`; third-party, one group per alphabetically ordered package root; current solution. Alphabetise within groups and place one blank line between groups.
- Exactly one blank line between final `using` and namespace.
- Never use `global using ...` or `GlobalUsings.cs`. Manually add `using ...` to each `.cs` file that requires it.
