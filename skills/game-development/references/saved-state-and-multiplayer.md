# Saved State And Multiplayer

Consult this reference when saved progress or network participants affect authoritative game state.

## Persist Progress

1. Serialise plain data with stable identifiers, a schema version and explicit defaults. Separate settings, profile, slot and transient state. Validate every loaded value, including size and references, and never instantiate arbitrary types from a save.
2. Apply validated migrations in order to a copy. Do not silently interpret an unsupported future version as a vacant save. Report corruption, preserve the source for restoration and offer verified last-known-valid data when available.
3. Serialise writes per slot and debounce autosaves. Where the platform guarantees it, commit via a temporary file on the destination volume and atomic replacement; use the platform's supported storage transaction otherwise. Preserve a valid copy until the replacement commits. Atomic visibility is not a durability guarantee; verify flushing or interruption semantics when they matter.
4. Test round-trip equivalence, legacy and future versions, truncation, write interruption, conflicting sessions and restoration. For cloud saves, define revision or conflict rules and visible status; an absent response is not evidence that a write failed or succeeded.

## Establish Network Authority

- Represent client messages as requests, not state declarations. Authenticate the session and validate authorisation, types, bounds, rate, phase and identity at the authority. The server resolves consequential state, including inventory, progression and purchases. Do not credit a client-side price, balance or completed action.
- Distinguish transitions requiring ordered, reliable delivery from frequent replaceable samples. Timestamp or sequence state as appropriate, bound queues and decline stale or duplicate requests where necessary. Prediction may improve local response, but reconciliation and interpolation must preserve the server result.
- Specify initial snapshots, late join, reconnect, disconnect and ownership transfer. Test multiple authorised peers under controlled latency, loss and jitter. Verify that cosmetics remain separate from simulation and that duplicate events do not produce duplicate state changes.

## Safeguard The Economy

- Model sources, sinks, progression and caps; simulate representative sessions and compare how long players must wait to afford the next consequential choice. Calculate offline accrual from server time and cap the interval. Use appropriate precision for persisted balances and format abbreviated quantities only for display.
- Apply each purchase or receipt once using a durable idempotency identifier. Verify both debit and entitlement within the strongest supported transaction boundary; reconcile incomplete effects explicitly. Use authorised test environments, never real payments.
- Check current platform and jurisdiction rules for monetisation, paid random items, disclosures and eligibility. Do not recommend manipulative progression or require spending to verify a design. Defer release if an applicable requirement is unresolved.
