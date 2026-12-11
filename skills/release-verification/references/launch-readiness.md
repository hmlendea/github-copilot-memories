# Launch Readiness And Release Notes

## Prepare A Launch Decision

1. Confirm intended version, audiences, delivery surfaces, dependencies, accountable decision-maker and planned window. Define explicit criteria for proceeding, deferral and reversal.
2. Verify evidence for required tests, rollout and migration, reversal, support readiness, documentation, communications and monitoring. Name the responsible person and evidence for each gate; record gaps as unresolved.
3. Plan staged exposure where feasible. Specify who may pause the launch, the observation interval and the signal that initiates review or reversal. Preparation does not authorise deployment or communication.
4. For a release flag, define accountable maintainer, default, eligible audience, deterministic assignment and expiry. Test both supported states, configuration unavailability and reversal. A flag is not an authorisation boundary; retiring it requires checking persisted state and consumers.

## Compose Release Notes

Compare explicit initial and final revisions. Use merged changes, related issues, tests and documentation to verify what users receive; omit unreleased changes and deduplicate equivalent changes. Group user-visible enhancements, corrections and compatibility changes. State affected audiences, required migration actions and documented limitations separately. Do not publish or include restricted incident or security information.

Use the existing version scheme. If the project promises Semantic Versioning, derive the increment from the declared public contract, including compatibility changes that commit labels omit. Distinguish prerelease identifiers from build metadata; document any special pre-1.0 policy. Automated changelogs are candidates for review, not evidence that changes are compatible or released.
