---
name: threat-modelling
description: "Use to create or revise a defensive threat model for a system, architecture change or integration. Covers data-flow diagrams, assets, trust boundaries, STRIDE classification, mitigation priorities and residual risk."
---

# Threat Modelling

## Establish The System Boundary

1. Define the revision, environment, assumptions and accountable reviewers. Identify sensitive assets and the confidentiality, integrity and availability requirements for each.
2. Diagram actors, processes, stores and directional data exchanges. Mark every transition between identities, tenants, environments or administrative domains. Annotate the data, principal and authorisation control for each transition; distinguish observed controls from proposed controls.
3. Use STRIDE as a defensive classification: spoofing (identity), tampering (integrity), repudiation (accountability), information disclosure (confidentiality), denial of service (availability) and elevation of privilege (authorisation). Consider each category at relevant components and boundaries; record why any material category is inapplicable. Describe violated guarantees without constructing exploits or conducting active intrusion.

## Prioritise Controls

- For each scenario, record the affected asset, prerequisite access, control evidence, probability and impact rationale, and proposed mitigation. Prefer architectural prevention to detection alone; assign each control an accountable owner and a verification criterion.
- Verify controls with design or configuration evidence and benign assertions of intended policy. Mark unverified controls as unverified, not absent or effective. Use [Agent Security](../agent-security/SKILL.md) for model-controlled authority and [Pipeline Security](../pipeline-security/SKILL.md) for build and release boundaries when a separate assessment is required.
- Deliver the annotated diagram and a risk register containing scenario, severity, evidence, mitigation, owner, verification status and residual risk. Identify who may accept unresolved risk and which changes require reassessment.
