# Routine Design

1. Describe the operation from the caller's perspective: purpose, valid inputs, units, result, state changes and failure semantics. A query must not conceal a consequential mutation. If a flag selects unrelated operations, name each operation instead.
2. For complex logic, outline the decisions in domain terms prior to selecting syntax. Group steps at one level of abstraction. Extract a calculation when its name, inputs and result explain it without requiring the reader to reconstruct surrounding mutable state.
3. Initialise each value near its first use. Express distinct units, mutually exclusive states and valid transitions in types where practical. Validate external input at the boundary; reserve assertions for internal invariants. Correctness must not depend on assertions executing in production.
4. Prefer a guard for an exceptional case to nesting the ordinary case. For a loop, identify what remains true at each iteration and what guarantees termination. For a finite mapping, consider a decision table; check coverage, overlaps and the rule for an unrecognised value.
5. State who releases each resource on success, error and cancellation. Minimise shared mutable state; where it is necessary, name the synchronisation boundary.

Check the result with a representative caller and tests for the declared contracts. Preserve comments that explain a constraint, unit or non-obvious decision; simplify code that requires a narration of its mechanics.
