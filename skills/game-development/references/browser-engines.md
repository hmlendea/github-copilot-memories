# Browser Game Engines

Confirm the package version, renderer and dependency resolution from the selected project's manifest and lockfile. Phaser provides scenes and optional game simulation; PixiJS primarily supplies 2D rendering, and three.js supplies 3D rendering. Do not introduce a second game loop merely to extend an existing engine.

| Engine | Implementation And Verification |
|---|---|
| [Phaser](https://docs.phaser.io/) | Use the installed major version's scene lifecycle and asset-loading interfaces. Distinguish scene shutdown from destruction and release subscriptions at the applicable stage. Use Arcade Physics colliders for physical contact and overlaps for detection without separation; verify ground contact, body bounds, velocity and recycled objects after reset. Verify canvas scaling, pointer coordinates, camera bounds and any accessible DOM overlay in the browser. |
| [PixiJS](https://pixijs.com/) | Use the installed major version's application initialisation and ticker timing. Use containers for display order and define which scene or service shares and releases each asset. Convert pointer coordinates into the applicable container space. Use render grouping only when measurements justify it; verify drag cancellation, resizing and scene re-entry. |
| [three.js](https://threejs.org/) | Keep camera aspect, renderer size and pixel-ratio limits coherent. Use compatible loader and decoder packages; test compressed glTF, expected named nodes, animation blending, texture colour spaces, illumination and shadow bounds. Select WebGL or WebGPU based on supported devices, not only development hardware. Dispose of owned geometry, materials, textures and listeners on teardown. |

Exercise production asset URLs, browser visibility changes, input, audio activation, device pixel ratio and renderer support in the delivered build. Inspect console and network failures. Screenshots verify visible output; deterministic game-state assertions use an intentional test interface, not pixel sampling. Consult [Playwright Testing](../../playwright-testing/SKILL.md) for browser automation.
