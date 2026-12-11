---
name: refactoring
description: "Use to assess technical debt, refactor code without changing observable results, select a remedy for a code smell, or establish characterisation tests and seams prior to a legacy change."
---

# Refactoring

For a technical debt assessment, document the impediment, observed cost or risk, affected change, and evidence. Compare deferral, incremental correction and replacement on operational risk and effort. Prioritise evidenced constraints rather than code volume; when a repair is not requested, deliver the ranked record without modifying code.

1. Name the change that the current structure impedes. Identify the public results to preserve, including errors, mutation, call order and persisted formats. Separate a requested correction or capability from structural edits so each intent can be verified independently.
2. Locate an observation point and run the relevant checks. When coverage is insufficient, record what the current code does there, including surprising results. A characterisation test documents an observation, not an endorsement. Use a distinct test for the requested change.
3. If time, I/O, a global or a constructor prevents observation, introduce a **seam**: a point where a collaborator can vary without editing the logic under test. For example, supply a clock at construction and retain the existing default for callers. If even that change is risky, wrap the existing operation or place a distinct calculation in a separately tested function; verify both the connection and the calculation.
4. Select the least invasive remedy that addresses the diagnosed cost:
   - Extract or rename a calculation when its inputs and result express one concept. Inline a forwarding method when it contributes no policy, translation or compatibility.
   - Move a decision that repeatedly interrogates another object's state to the object responsible for its invariant. Combine parameters only when they represent a coherent value.
   - Simplify repeated type or state decisions at their source. Introduce polymorphism only when independent variants justify it; similar text is not necessarily duplicate knowledge.
   - Prior to deleting an apparently unused member, inspect reflection, serialisation, generated callers and extensions as well as direct references.
5. Apply one transformation at a time. Preserve evaluation order, side effects, resource lifetimes and error semantics. Run the focused check after each step; if the result changes unexpectedly, isolate the responsible step prior to continuing.

Stop when the original change is straightforward. Report the impediment resolved, contract checks and remaining gaps. If a temporary seam remains, identify what permits its retirement. Do not present an unverified rewrite as a refactoring.
