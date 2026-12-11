# Game Interfaces

Consult this reference for a HUD, menu, overlay, input prompt or subtitle system. Verify in the intended game player. A browser audit can assess a DOM overlay but does not establish accessibility or rendering within a canvas or native scene.

## Design For Play

- Rank information by when the player requires it. Place persistent decisions in stable regions; display contextual prompts only while the interaction is available. Communicate urgency and status by form, text, position or sound as well as colour. Check legibility over the scene, not only on a solid reference background.
- Use containers, anchors and safe insets rather than fixed offsets. Establish scaling and text-size policies from supported devices and viewing distance. Verify cropped, ultrawide and narrow views where supported, translated text, fallback glyphs and captions over changing backgrounds.
- Initialise the HUD from a state snapshot and revise it on relevant state changes. Unsubscribe on teardown and rebind on respawn or scene transition. Keep consequential rules in simulation; the HUD displays results and communicates unavailable actions and recovery.

## Route Focus And Input

1. Select an initial focus owner when a menu appears. Provide predictable directional movement, confirm and Back actions, visible focus, and focus restoration when a modal closes. Test when the focused item becomes unavailable or disappears, and when the panel reopens.
2. Display prompts for the active input mode and current bindings. Test controller, keyboard and touch as supported, including hot-plugging and remapping. A modal must not transmit its confirm action to gameplay; define how input and focus resume after it closes.
3. Distinguish game time from interface time. Exercise overlays during pauses, transitions and slow motion. Preserve essential cues with reduced movement, screen shake or flashing. Subtitles identify speakers when necessary and remain legible at the selected scale.

## Verify The Player

Exercise opening and closing a menu, rebinding an action, switching input devices, pausing and resuming, and updating the HUD during a state change or reconnect, as applicable. Record player build, aspect ratio, display scaling, input device, locale and accessibility settings. Capture the observed response and distinguish engine limitations from unavailable verification. Use [Rendered Interface Verification](rendered-interface.md) for the general reporting criteria.
