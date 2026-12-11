# Unreal Engine

Confirm the engine association, active plugins, build platform, map and project's C++ and Blueprint boundary. Select the corresponding release in the [Unreal Engine documentation](https://dev.epicgames.com/documentation/en-us/unreal-engine).

| Concern | Engine Contract And Verification |
|---|---|
| Blueprint composition | Use events, interfaces and dispatchers for distinct communication requirements. Preserve existing asset references and compile affected Blueprints; exercise default values, repeated activation and dependent maps. Do not create redundant per-frame polling. |
| C++ gameplay | Use the appropriate actor or component lifecycle and reflected declarations when editor exposure, replication or garbage collection requires them. Distinguish construction from gameplay start and verify reference lifetime, teardown and an automation case for the domain rule. |
| Enhanced Input | Scope mapping contexts to the local player and interaction mode, manage context priority and prevent duplicate registration after possession changes. Verify action phases, controller input, rebinding and menu transitions. |
| AI | For existing Behaviour Tree assets, verify Blackboard keys, branch priority, aborts and completion or cancellation of latent tasks. Select StateTree only when explicit hierarchical states and transitions suit the project. Test perception loss, navigation failure and an interruption during a running action. |
| Niagara | Expose intentional user parameters and set bounds, scalability and lifetime. Test activation, pooling reset, visibility at distance and performance under representative concurrent effects rather than one preview. |

## Package And Verify

Use the project's supported build, cook, stage and package procedure. Verify the intended maps, default startup map, dynamically referenced assets, prerequisites and target configuration. Inspect output logs and exercise standalone or packaged execution; a successful Play In Editor session does not establish a working cook or shipped player.
