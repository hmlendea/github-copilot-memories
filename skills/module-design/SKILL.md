---
name: module-design
description: "Use when designing or reviewing module boundaries, use cases, dependency direction, routine interfaces, enterprise persistence, architecture decisions, technology selection or Model Context Protocol (MCP) tool interfaces."
---

# Module Design

Use this procedure for software architecture. It does not cover the placement or authoring of Copilot instructions, skills, or agents.

## Establish The Boundary

1. Trace one use case from its caller to the decision and data it requires.
2. Identify which module enforces the rule, which callers depend on it and which details can change independently.
3. Treat a module as a unit with a responsibility and an interface, not merely a file or directory.
4. Group decisions that change together. Two stages that interpret one file format share knowledge even if they execute at different times. Separate them only if each can use the format without duplicating its rules.

## Define Responsibilities And Interfaces

- State the invariant and exclusions. Compare two plausible interfaces using a real caller: which decisions, call sequences and error cases must that caller comprehend? Prefer the interface that conceals more of the mechanism, not the one with fewer methods.
- Separate business policy from delivery and storage details. Where substitution matters, let the use case define the operation it requires; an adapter implements it and application startup connects the two. Runtime calls may go outwards while source dependencies point inwards.
- Translate transport and persistence types at the boundary. Test policy without starting infrastructure, then test the translation with the real adapter. Do not introduce a service, interface or deployment boundary solely to mirror a diagram.
- For routine contracts and control structures, consult [Routine Design](references/routine-design.md). For business logic, persistence and remote interface choices, consult [Enterprise Application Design](references/enterprise-application-design.md).
- For an MCP server interface, consult [MCP Tool Design](references/mcp-tool-design.md).
- For technology selection, service decomposition or a decision record, consult [Architecture Decisions](references/architecture-decisions.md).
- Preserve public contracts unless the user requests an incompatible change; describe the migration and its consequences.

## Verify The Boundary

1. Check that callers rely on the intended interface rather than module internals.
2. Review dependencies for cycles, unnecessary coupling, or responsibility boundaries that conflict with repository conventions.
3. Verify the boundary via focused tests at the public interface and the repository's relevant checks.
4. Report the responsibility, interface, dependency direction, compatibility impact, and verification performed. When the request is for design guidance only, present trade-offs without restructuring code.
