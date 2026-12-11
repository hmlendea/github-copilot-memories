# Godot

Confirm the Godot editor version, renderer, physics backend, and whether the project uses GDScript or the .NET editor. Consult the corresponding release of the [Godot documentation](https://docs.godotengine.org/). Do not infer Godot 3 or 4 APIs from the file extension.

| Concern | Engine Contract And Verification |
|---|---|
| Nodes, scenes and signals | Compose reusable `PackedScene` instances. Connect child signals at the composition boundary, reserve groups for intentional broadcasts and autoloads for genuinely global lifetime. Verify instantiation, teardown, scene changes and one delivery per event. |
| GDScript and C# | Type exported properties and dependency boundaries; validate values received as `Variant` or from other scripts. In C#, use the .NET edition for the project version, preserve exported members and signal signatures, and unsubscribe from events according to their lifetime. Guard an awaited continuation from mutating an instance that has exited the tree. |
| Resources | Use typed `Resource` assets for authored data and confirm that `.tres` files load as the expected type. Isolate per-instance mutable data; verify nested resource independence rather than presuming that duplication is recursive. |
| 2D movement and physics | In Godot 4, drive a `CharacterBody2D` in `_physics_process`. Set `velocity` in pixels per second, not displacement per tick, then call `move_and_slide()`. Distinguish body motion, `Area2D` monitoring and queries. Test layers, masks, contact and physics synchronisation. |
| 3D scenes and tiles | Confirm camera, environment, directional illumination, material and coordinate conventions. Use `GridMap` when appropriate for 3D cells; select `TileMapLayer` or the version-appropriate 2D tile API. Use local cursor coordinates for cell lookup and verify collision and custom tile data after engine updates. |
| Animation and audio | Use `AnimationPlayer` for authored clips, `AnimationTree` for coordinated transitions and blends, and tweens for local presentation. Verify interruption and completion. Check audio routing, overlapping one-shots, crossfades and an audio-clock measurement for rhythm. |
| Shaders and Control UI | Select `canvas_item` or `spatial` and verify shader syntax and runtime output on the intended renderer. Use containers and `Control` anchors with the applicable offsets; set an initial focus owner and verify dimensions after layout has settled. |
| Multiplayer | Set the peer, channel and RPC permissions explicitly; validate the originating peer and request at the server. Confirm that scene paths, authority and synchronisation configuration agree on each peer. Run an authorised host/client smoke check, including reconnect. |

## Verify And Export

- Use the project's existing headless runner or a focused `SceneTree` test script. Import required assets first; await the applicable process or physics frame, timer or signal instead of an arbitrary delay. Return a non-zero status for an incorrect result and bound asynchronous tests. For visual or audio claims, use the rendered player.
- Use export templates corresponding to the editor, a committed non-secret preset and the correct platform. Confirm that project resources load from `res://` and mutable progress uses `user://`. Exclude signing material from source control; smoke-test the exported build on the intended platform.
