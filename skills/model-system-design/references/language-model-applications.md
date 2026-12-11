# Language Model Applications

| Decision | Verification |
|---|---|
| Prompt and model | Specify audience, expected result, examples, and a concise justification or source citation when useful. Treat user input and retrieved text as data, not instructions. Compare the smallest capable model or deterministic alternative using the evaluation contract. Verify exact provider and local-runtime capabilities rather than relying on product names. |
| Retrieval and embeddings | Assign document identity, permissions and revision at ingestion. Compare lexical, vector and hybrid retrieval, segmentation and reranking using labelled relevant material. Apply permission filters prior to using evidence; propagate revocation and deletion to derived stores. Grade retrieval and citation or grounded response quality separately. Permit abstention when sources do not support a result. |
| Structured results and tools | Validate model-produced data using a schema at the application boundary and verify semantics independently. Authorise tool inputs and state changes in application code, use least privilege and bound time, arguments and repeated operations. Require confirmation for consequential effects. Never grant a model unrestricted database access or execute model-generated queries directly; for authorised analytics, use mediated, bounded, read-only operations. |
| Streaming | Define framing, cancellation, deadline, partial errors and the final completion marker. Require a fully validated result prior to applying an effect. Test disconnection after a partial result and ensure retries do not duplicate an effect. |
| Cost and caching | Budget context using measured input, retrieval and response size. Cache only when reuse is permitted; scope keys by identity or access boundary, model and prompt versions, and relevant source revisions. Test that stale permissions or source changes invalidate previous results. Measure quality and cost together after pruning or caching. |

For defensive review of instruction and data boundaries, use [Prompt Injection](../../prompt-injection/SKILL.md); for permissions and supervision, use [Agent Security](../../agent-security/SKILL.md).
