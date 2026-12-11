---
name: deployment-design
description: "Use when selecting a cloud or container runtime or designing Docker, Compose, Swarm, Kubernetes, Helm, Terraform, Ansible, AWS Lambda, Azure Functions, Cloud Run, serverless, edge hosting, ingress, or staged deployment configuration."
---

# Deployment Design

## Define The Operating Contract

1. Record the workload, deployment unit, environment, state stores, expected traffic and failure objectives. Compare a managed service, container, function or edge runtime by latency, execution limits, network and storage access, operational responsibility, and cost per useful operation. Existing infrastructure takes precedence unless the evidence favours a change.
2. Identify the immutable artefact, build inputs, runtime identity, secret source, and environment-specific configuration. Promote the tested artefact rather than rebuilding it per environment. Preserve a revision and artefact identifier that an operator can confirm after promotion.
3. Separate acceptance of traffic, process health, and completion of initialisation. Specify scaling signals, concurrency, shutdown and drain semantics, and effects on shared dependencies. Define how rollback operates if the deployed revision has altered persisted state.
4. Determine the authorised scope prior to applying, promoting, issuing certificates, changing traffic, or performing a fault exercise. A plan or validation request does not authorise a remote mutation.

## Select The Relevant Procedure

- For image builds, orchestrators, functions and routing, consult [Runtime And Traffic](references/runtime-and-traffic.md).
- For infrastructure plans, machine configuration, staged delivery, and operating evidence, consult [Infrastructure And Rollout](references/infrastructure-and-rollout.md).
- For a compatibility-sensitive state change, use [Migration Architect](../migration-architect/SKILL.md). For checking an artefact users have received, use [Release Verification](../release-verification/SKILL.md).

## Verify The Delivery

Generate or validate the effective configuration that will be applied. Confirm an authorised isolated deployment can start, serve the selected operation, encounter an unavailable dependency without overstating health, terminate within its deadline, and return to the verified revision or an explicitly selected forward correction. Report the intended runtime, plan or artefact identity, promotion and reversal criteria, observed evidence and unresolved risks.
