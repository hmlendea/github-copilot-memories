# Infrastructure And Rollout

## Review Changes Prior To Applying

- For Terraform, confirm provider and module versions, dependency lock, environment and state responsibility. Protect remote state and saved plans as sensitive artefacts; use a backend with suitable access controls and locking when supported. Review creation, substitution, deletion and drift in a plan for the intended environment. Address moves explicitly instead of recreating infrastructure to correspond to a renamed declaration.
- For Ansible, scope inventory, host groups, privileges and serial execution. Use idempotent modules where possible, exclude credentials from diagnostic results and use handlers for necessary restarts. Check and diff modes contain module limitations; verify a representative isolated host and confirm that a second run produces no unintended change.
- Identify each destructive or irreversible operation, including deletion of archived copies, substitution of persistent storage and changes to network exposure. Require separate authorisation and verified restoration evidence for applicable operations.
- For GitOps, designate the reviewed repository and revision as the desired-state authority. Separate reconciliation identities by environment and define drift, pruning and emergency-change policy. Verify sync health and runtime readiness independently. Test drift and reversal in an isolated environment; a Git revert does not reverse data mutations.

## Control Promotion

- Use rolling delivery for compatible revisions; use blue-green or canary placement when separate capacity or staged comparison justifies it. Define observation intervals, comparison cohort, load floor, promotion and abort signals, and who may operate each gate. Verify that old and candidate revisions can coexist with the current schema.
- For observability, correlate structured logs, metrics, and traces by service, environment, and revision. Select a bounded label set, redact sensitive fields prior to export, and set an expiry policy. Verify a documented fault produces an actionable alert with an accountable operator and a useful diagnostic link; tool installation alone does not establish coverage.
- For OpenTelemetry or a managed equivalent, define span boundaries, context propagation and sampling prior to instrumenting a changed operation. Verify a request, a failed dependency and an asynchronous continuation with a local collector or test sink. Do not collect request bodies, credential values or unbounded identifiers by default; confirm export interruptions do not interrupt the application.
- Compare costs using measured utilisation, idle capacity, storage and transfer, dependency volume, and minimum-replica or initial-invocation trade-offs. Use interruptible capacity only for workloads that tolerate eviction. Verify a proposed saving relative to the operating objective.
- Exercise restoration rather than relying on a successful archival signal. Establish restoration-time and acceptable data-loss objectives; reinstate an archived copy in an isolated environment, verify business invariants and account for changes after its archived point.
