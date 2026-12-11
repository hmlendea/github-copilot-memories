# Game Assets And Presentation

Consult this reference when preparing asset families, import settings, rendering effects or interactive sound.

## Establish The Asset Contract

1. Inspect existing assets, art direction, camera, lighting and technical constraints. Record scale, orientation, anchor, palette roles, visual hierarchy and intended resolutions. Select a representative asset and approve it in the game prior to producing a family.
2. Maintain a manifest with intended use, source, licence, dimensions, pivot, frame count, import settings and conversion decisions. Use existing or authorised assets first. If a generation or conversion service is authorised, exclude restricted inputs and record the service, rights and edits. A request for assets does not authorise service installation or use.
3. Produce related sprites, tiles, icons, textures or models as families. Use repeatable cropping, scaling, slicing and compression. Confirm real alpha and inspect edges over light and dark surfaces. Verify tile seams, atlas padding, frame pivots and silhouettes at the intended scale.
4. Import colour textures with the project's colour-space policy and data maps as linear where required. Check texture filtering and mipmaps under motion and zoom. For 3D, verify unit scale, orientation, normals, UVs, rig, materials and collision proxies. Test the imported asset, not only the source file or contact sheet.

## Bind Presentation To The Simulation

- Select animation states and transitions from observable gameplay. Compare interruption, looping, root motion and blend parameters; define whether motion originates in simulation or in a clip. Tie gameplay consequences to cosmetic events only when the contract and timing tests require it.
- Establish a material or shader's inputs, coordinate and colour spaces and renderer support. Use controlled parameters and the appropriate clock for UV animation, tint, dissolves or rim illumination. Measure transparency and overdraw and test the real renderer, build and device.
- Route music, effects, ambience, dialogue and interface sounds via composable buses. Preserve individual volume and mute preferences; cap concurrency and use constrained variation for repeats. For dialogue intelligibility, test ducking and recovery; for rhythm, use the audio timeline rather than frame time.
- Verify at least one representative gameplay sequence with captured settings, renderer and target device. Exercise initial and repeated playback, pause, accessibility alternatives and failure or absent assets. Confirm attribution and redistribution terms prior to packaging.
