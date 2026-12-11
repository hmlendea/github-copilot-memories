# Requirements and Tickets

## Clarify a Decision

Consult the code, glossary, existing decisions and tracker first. Distinguish questions the repository can resolve from choices only the user can make. Present independent choices together; defer dependent questions until their premise is resolved. For each choice, describe a concrete scenario, your recommendation, its cost and the alternative it excludes. Confirm the result in the user's terms.

For an asynchronous questionnaire, establish who will respond and which decision each response must inform. Supply the minimum context and a neutral question per decision. Omit questions the evidence resolves; do not reply on the recipient's behalf.

## Specify or Map

If the discussion has concluded, synthesise it without repeating the interview: state the user's problem, desired result, acceptance scenarios, interface and testing decisions, exclusions and unresolved questions. Do not silently convert a proposal into a requirement.

If the objective spans several sessions but the solution is still indeterminate, maintain a decision map, not an implementation backlog. State the destination. Distinguish settled decisions with their rationale, specific unanswered questions with their dependencies, in-scope areas not yet precise enough to investigate, and exclusions. Resolve one available question by consulting primary sources, evaluating a prototype or obtaining the owner's decision. Revise dependent questions as evidence changes.

## Resolve Design Uncertainty

Select the unresolved decision whose reversal would cost the most. Use a disposable prototype to test a premise; specify the question, evidence and stopping condition, and exclude prototype code from delivery. If the uncertainty concerns integration, use a tracer bullet instead: deliver one narrow, production-quality operation via the real interfaces. Retain its tests and extend it incrementally. Revise the estimate after measuring the first slice.

## Divide an Accepted Specification

1. Identify the narrowest observable result that exercises the necessary components together. Prefer one usable vertical slice per ticket to separate tickets for each architectural tier.
2. For each ticket record the parent specification, result, observable acceptance criteria, dependencies and any decision or access that requires a person. Retain implementation details in the plan unless they are contractual.
3. Confirm that each slice can be verified independently, a ticket covers every requirement, and no dependency cycle exists. Present the proposed division for review.
4. Use the configured tracker or local format only on request. Create native blocking links after real identifiers exist, or list the dependencies in each local record. Preparing a specification or ticket list does not authorise publication.

## Plan Recurring Automation

For a repeated procedure, trace one recent instance prior to proposing automation. Specify the initiating event, inputs, permitted reads and changes, responsible operator, completion evidence and the decision that requires human review. Start with one bounded run. Define duplicate suppression, retry and cost limits, cancellation and escalation prior to proposing unattended execution. Do not provision services as part of planning.
