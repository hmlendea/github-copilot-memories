# Game Development Catalogue Integration

## Provenance And Reuse Boundary

[Awesome Gamedev Agent Skills, revision `38c4a02`](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/38c4a0267b7fc7e454a53186992ba30d209f04ac), dated 7 December 2026, supplies a catalogue of 79 skills and a separate router. The source is distributed under the [Apache License 2.0](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/LICENSE); its [NOTICE](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/NOTICE) credits Abhishek Barali and the project's contributors.

The integration expresses applicable concepts in independently composed procedures. It does not incorporate upstream text, executable examples, templates, media, dependencies, vendor integrations or installation commands. The identifiers below preserve the source spelling. Each source skill is assigned one principal destination; several procedures may apply to a single request.

## Concept Placement

| Source Identifiers | Responsible Procedure |
|---|---|
| Router | [Game Development](../../skills/game-development/SKILL.md): resolve the applicable project and version, then select the engine and discipline; respect custom engines, title-specific modding and existing MonoGame conventions. |
| `ai-behavior-trees-utility-ai`, `dialogue-systems`, `game-ai`, `level-design`, `procedural-gen` | [Gameplay And Level Design](../../skills/game-development/references/gameplay-design.md): decisions and cancellation, narrative graphs, traversal and pacing, and seeded content verification. |
| `card-game`, `fps-shooter`, `platformer`, `puzzle`, `roguelike`, `rpg`, `survival-crafting`, `tower-defense`, `visual-novel` | [Genre Contracts](../../skills/game-development/references/gameplay-design.md#select-the-genre-contracts): observable rules and tests, not whole-game templates. First-person action guidance concerns fictional simulation, input and presentation. |
| `game-docs`, `game-jam`, `prototype-fast` | [Prototype And Playtest](../../skills/game-development/references/gameplay-design.md#prototype-and-playtest): playable slice, delivery timetable, observed play and design decisions. |
| `camera-systems`, `game-feel`, `input-systems`, `physics-tuning` | [Simulation And Controls](../../skills/game-development/references/simulation-and-controls.md): clocks, controls, contacts, framing and perceptible response. |
| `audio-design`, `create-game-assets`, `shader-programming` | [Game Assets And Presentation](../../skills/game-development/references/assets-and-presentation.md): authorised asset families, repeatable import, rights, materials and audio. |
| `save-systems` | [Saved State And Multiplayer](../../skills/game-development/references/saved-state-and-multiplayer.md): migration, valid saves, authority, conflict recovery and economy. |
| `game-ui-ux` | [Game Interfaces](../../skills/ui-design-review/references/game-interfaces.md): accessible HUDs, prompts, focus, scaling and player evidence. |
| `performance-optimization` | [Game Performance](../../skills/performance-profiler/references/game-performance.md): comparative frame-time and resource evidence. |
| `itch-publish`, `steam-publish` | [Game Distribution](../../skills/release-verification/references/game-distribution.md): local artefact validation and authorised storefront verification. |
| `godot-2d-movement`, `godot-3d-essentials`, `godot-animation`, `godot-audio`, `godot-csharp`, `godot-export`, `godot-gdscript`, `godot-gdscript-headless-testing`, `godot-multiplayer`, `godot-nodes-scenes`, `godot-physics`, `godot-resources`, `godot-shaders`, `godot-signals-groups`, `godot-tilemap`, `godot-ui-control` | [Godot](../../skills/game-development/references/godot.md), with [Test Design](../../skills/test-design/SKILL.md#verify-game-simulation-and-delivery) for engine-independent verification. |
| `unity-animation`, `unity-build-pipeline`, `unity-build-size`, `unity-csharp-scripting`, `unity-input-system`, `unity-navmesh`, `unity-physics`, `unity-scriptableobjects`, `unity-tilemap-2d` | [Unity](../../skills/game-development/references/unity.md): component, asset and player lifecycle. |
| `unreal-behavior-trees`, `unreal-blueprints`, `unreal-cpp-gameplay`, `unreal-enhanced-input`, `unreal-niagara`, `unreal-packaging` | [Unreal Engine](../../skills/game-development/references/unreal.md): gameplay systems, editor assets and packaged execution. |
| `roblox-characters`, `roblox-datastores`, `roblox-luau`, `roblox-networking`, `roblox-physics`, `roblox-simulator-economy`, `roblox-studio-workflow`, `roblox-ui` | [Roblox](../../skills/game-development/references/roblox.md): execution context, server authority, persistent data, interface and Studio verification. |
| `phaser-arcade-physics`, `phaser-core`, `pixijs-rendering`, `threejs-gltf-loading`, `threejs-materials-lighting`, `threejs-scene-setup` | [Browser Game Engines](../../skills/game-development/references/browser-engines.md): simulation versus rendering responsibilities, asset lifecycle and browser evidence. |
| `bevy-ecs`, `defold-core`, `ebitengine-game`, `love2d-core`, `pygame-core` | [Code-First And Lua Engines](../../skills/game-development/references/code-first-engines.md): runtime contracts and representative checks. |

## Deliberate Adaptations

- Use project evidence and version-specific vendor documentation. The catalogue's [version records](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/docs/VERSION-SUPPORT.md) and [evaluation results](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/evals/RESULTS.md) describe upstream conditions; they do not verify this repository's routing or games developed with it.
- Treat timings, progression formulas, movement parameters and renderer settings as project decisions. Preserve obsolete API names only where a project's installed version or an external identifier requires them. Use a real player for claims a headless test does not exercise.
- Reuse existing checks and project tooling. The router is an on-demand text procedure, not a plug-in, command dispatcher or automatic instruction. Vendor tooling, online operations and publishing require independent authorisation.
