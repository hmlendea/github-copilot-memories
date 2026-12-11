---
name: game-development
description: "Use to prototype, implement, debug or package a game in Godot, Unity, Unreal Engine, Roblox, Phaser, PixiJS, three.js, Bevy, Defold, Ebitengine, LÖVE, pygame, or another engine. Covers gameplay loops, level design, game AI, procedural generation, dialogue, movement, input, cameras, physics, game feel, assets, shaders, audio, saves and multiplayer."
---

# Game Development

Identify the project and the requested change prior to selecting guidance. Apply only the engine and discipline relevant to the observable result.

## Identify The Project

1. Locate the relevant project root. In a repository with several games, inspect the manifests of the affected project rather than inferring the engine from a source extension. Treat examples, exported artefacts and generated files as weaker evidence than the active project and its dependencies.
2. Establish the engine or library version, language, renderer, physics backend, supported platforms and input devices as relevant. Use the project's version and official documentation for that release; do not infer an upgrade from a reference example.
3. For an existing title mod, use the title-specific modding procedure for its file formats, packaging and compatibility. For XNA, MonoGame or NuciXNA, use [C# MonoGame / NuciXNA](../csharp-monogame/SKILL.md) for engine conventions. For an unidentified or custom engine, use the portable guidance and established project APIs. Request an engine decision only when implementation depends on it and the repository and request do not resolve it.

| Project Evidence | Engine Reference |
|---|---|
| `Cargo.toml` with `bevy`; `game.project`; Go module importing `github.com/hajimehoshi/ebiten/v2`; `main.lua` with `love.*` callbacks; Python dependencies and `pygame` imports | [Code-First And Lua Engines](references/code-first-engines.md) |
| `project.godot`, scene files, project settings and the installed editor; `.csproj` for Godot .NET | [Godot](references/godot.md) |
| Project package manifest and lockfile resolving `phaser`, `pixi.js` or `three` | [Browser Game Engines](references/browser-engines.md) |
| Rojo project mappings or Roblox place files and the intended Studio experience | [Roblox](references/roblox.md) |
| `ProjectSettings/ProjectVersion.txt` and the Unity package manifest and lockfile | [Unity](references/unity.md) |
| `.uproject`, engine association or source checkout, and plugin declarations | [Unreal Engine](references/unreal.md) |

## Select The Discipline

| Requested Result | Responsible Procedure |
|---|---|
| Playable prototype, game jam, rules, balance, levels, genre, procedural generation, NPC decisions or dialogue | [Gameplay And Level Design](references/gameplay-design.md) |
| Input, movement, collisions, camera or game feel | [Simulation And Controls](references/simulation-and-controls.md) |
| Cohesive art, import, animation, shader or game audio | [Game Assets And Presentation](references/assets-and-presentation.md) |
| Save integrity, multiplayer authority, replication or economy | [Saved State And Multiplayer](references/saved-state-and-multiplayer.md) |
| HUD, menu, subtitles, prompts or game accessibility | [UI Design Review](../ui-design-review/SKILL.md), specifically [Game Interfaces](../ui-design-review/references/game-interfaces.md) |
| Reproducible gameplay verification or a frame-time, memory or size regression | [Test Design](../test-design/SKILL.md) or [Performance Profiler](../performance-profiler/SKILL.md), respectively |
| Export or storefront delivery | Engine packaging guidance and [Release Verification](../release-verification/SKILL.md) for artefact and distribution checks |

Engine guidance owns API and lifecycle specifics; portable guidance owns player-facing rules and invariants. Read the relevant section, not every reference. Use an existing project tool or an authorised editor integration only for the intended project and operation. Do not install tooling, change a live experience or publish an artefact by inference.

## Implement And Verify

1. State the player action, expected result and failure or recovery case. For an existing defect, reproduce it in the smallest representative scene or level; preserve unrelated scenes, settings and artefacts.
2. Select the smallest playable slice. Separate authoritative simulation, data and presentation where their lifecycles differ. Reuse the project's input, content and resource conventions; introduce abstractions only for a demonstrated requirement.
3. Exercise pure rules with controlled inputs, engine integration with a representative scene, and rendering, audio, input, packaging or networking in the applicable player or authorised test session. A compile or headless pass does not establish what a player sees, hears or receives.
4. Record the engine version, platform, scenario, expected and observed results and any unverified surface. When the runtime is unavailable, perform applicable source checks and describe the remaining in-engine procedure without claiming a pass.
