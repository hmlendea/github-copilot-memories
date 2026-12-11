# Unity

Confirm the editor release in project settings, the installed package versions, rendering pipeline and delivery platform. Consult the corresponding [Unity documentation](https://docs.unity3d.com/). Preserve scene, prefab and `.meta` identifiers during moves or migrations.

| Concern | Engine Contract And Verification |
|---|---|
| Component scripting | Use serialised references for scene dependencies and preserve serialised fields during renames, for example with `FormerlySerializedAs`. Balance subscriptions and coroutine ownership with component activation and teardown. Exercise scene transitions and Play Mode re-entry. |
| ScriptableObject data | Use assets for authored definitions. Separate per-session mutable state or reset it explicitly where domain reload is deactivated. Verify that Play Mode and two consumers do not inadvertently modify shared settings. |
| Input and animation | Identify the configured input implementation. For the Input System package, inspect the action asset and scope action maps to gameplay and UI. Test device switching. Use `Animator` parameters and observed transition or state completion rather than a fixed clip delay; verify interruption and root-motion ownership. |
| Physics and tilemaps | Apply Rigidbody forces or kinematic motion in the fixed step and do not move the identical dynamic body by `Transform`. Distinguish 2D and 3D components, masks and queries. Convert world coordinates to cells via the grid; verify orientation and collider updates after a tile edit. |
| Navigation | Verify the installed AI Navigation package, baked surface, agent dimensions and links. Check route completeness and arrival semantics, bound destination refreshes and exercise unreachable and disconnected regions. |

## Build And Measure The Player

- Use the project's versioned build entry point or supported Build Profile. Check the build result and logs; an editor exit alone does not establish an exported player. Review release versus development settings, target modules and supported architectures.
- Compare delivered size and installed footprint for the intended platform and configuration. Inspect build reports and content bundles for duplicated dependencies, unused assets, texture settings and code stripping. Verify the smallest justified stripping exceptions and exercise reflection or dynamically loaded content in the delivered player.
