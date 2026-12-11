# Roblox

Identify whether Studio or a repository managed by Rojo supplies the authoritative place data. Consult [Roblox Creator Hub](https://create.roblox.com/docs) for current platform APIs. Use connected Studio tooling only when authorised for the intended place; do not install it or publish to infer a result.

| Concern | Engine Contract And Verification |
|---|---|
| Luau and Studio | Inspect execution context and Rojo mappings prior to editing. Restrict privileged code and data to the server and exclude secrets from shared modules. Initialise participants present at service startup and release connections on teardown. Use Studio execution rather than static analysis alone to verify place hierarchy. |
| Characters and physics | Scope state and subscriptions to the character lifetime (`CharacterAdded` and `CharacterRemoving`), not just the player session. Use the project's `Animator` and rig contract; check respawn and animation markers. Set query filters and collision groups explicitly and establish physics network ownership; replicated transforms do not establish authoritative state. |
| Remotes and replication | Choose `RemoteEvent`, `UnreliableRemoteEvent` or `RemoteFunction` according to ordering, delivery and response requirements. Validate request context, distance where relevant, values and rate on the server. Exercise multiple Studio clients, streaming, respawn and disconnect; a solo run does not establish replication. |
| Data stores | Use `UpdateAsync` where concurrent writers require an atomic transform; its callback must be synchronous and free of side effects. Manage session ownership, request budgets, bounded retries and shutdown. Do not overwrite progress with defaults after an unsuccessful load; verify in a separate test universe or storage scope and treat ordered leaderboards as derived data. |
| Simulator economy | Let the server determine prices, balances and reward eligibility and deduplicate receipts durably. Check offline accrual limits, duplicate receipts and currency display without real purchases. Confirm current platform eligibility and disclosures prior to proposing paid random items. |
| Interface | Use adaptive layout, safe-area policy and explicit controller selection. Prefer `GuiButton.Activated` for a shared activation route; test touch, controller and keyboard in Studio and on representative devices. |

Verify in increasing scope: static checks, a local Studio play session, a multi-client session and then the authorised test experience where relevant. Distinguish an edit to local assets from a published revision.
