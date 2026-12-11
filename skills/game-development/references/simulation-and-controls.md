# Simulation And Controls

Consult this reference when a change affects temporal behaviour, physical interactions, camera response or player control.

## Separate The Clocks

- Advance simulation in the engine's fixed step where supported; interpolate presentation between states when appropriate. Bound catch-up after a suspension and reinitialise interpolation after a teleport or scene transition. Do not separately integrate a body whose movement the physics engine controls.
- Decide which systems use simulation time, unscaled time or an audio clock. Pausing a scene, slowing gameplay or applying a brief impact pause must not delay menu input or corrupt a timer. Combine overlapping pauses according to an explicit policy and resume normal time when the final applicable pause expires.
- Preserve edge-triggered input until the applicable simulation tick consumes or expires it. Treat held actions separately. Use simulated time and recorded inputs to compare motion under low, high and irregular rendering rates; fixed stepping alone does not guarantee deterministic physics.

## Resolve Input And Movement

1. Map devices to named actions and distinguish gameplay, menus and modal contexts. Define deadzones, sensitivity, inversion and digital diagonals. Preserve remaps, identify binding conflicts, provide defaults and verify unplugging, focus loss and device switching.
2. Specify collision participation and queries in a layer or category matrix. Select a character controller for intentionally authored movement and a dynamic body when impulses and material interactions matter. Identify triggers, query masks and self-exclusion separately.
3. Measure movement, deceleration, incline and contact tolerances. Probe high-velocity travel and slender geometry; use supported continuous collision detection or bounded substeps when measurement justifies them. Test initial overlap, moving platforms, stairs and changing frame rate rather than relying on an editor demonstration.

## Compose Camera And Response

- Establish the target, dead zone, bounds and framing first. Derive smoothing from elapsed time rather than a constant fraction per frame. Reset follow history on discontinuities; test obstruction and rapid direction reversals. For a third-person camera, use a volume query and ease its return after an obstruction.
- Separate essential action confirmation from ornament. Layer sound, animation, particles and optional camera impulse only when they clarify cause, direction or consequence. Apply shake to a presentation offset, not the gameplay camera's targeting transform. Offer reduced motion and flashing alternatives without concealing essential state.
- Verify with real input and at supported viewing distances. Record the action, latency to the first perceptible response, recovery duration and any combination that obscures the next decision.
