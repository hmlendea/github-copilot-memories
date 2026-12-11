# Code-First And Lua Engines

Read only the record for the selected engine. Select APIs using the versions of project dependencies and the installed runtime.

| Engine | Lifecycle And Evidence |
|---|---|
| [Bevy](https://bevy.org/learn/) | Use components for entity state and resources for shared state. Define system ordering or sets only for demonstrated dependencies. Verify deferred command visibility, run conditions and the correct fixed schedule. Construct a minimal `App` with the required systems for headless tests and use the complete renderer for visual results. |
| [Defold](https://defold.com/manuals/) | Preserve collection, game object and component boundaries. Use script `self` for instance state, explicit message addresses, and focus acquisition and release for input. Distinguish factory instances from collection proxy loading and activation. Exercise load, unload, message delivery and the intended Bob bundle. |
| [Ebitengine](https://ebitengine.org/) | Use the `Game` contract: advance state in `Update`, present in `Draw`, and preserve logical sizing in `Layout`. Reuse images and distinguish an asset's owner from its consumers. Unit-test simulation without graphics, then verify the Go and platform-specific player, including browser builds when supported. |
| [LÖVE](https://love2d.org/wiki/Main_Page) | Confirm `conf.lua` and callback ownership. Use an accumulator for fixed simulation if required, independently of `love.draw`. Verify virtual canvas scaling and image filtering for pixel art. Exercise error exit, the packaged `.love` and supported runtime. |
| [pygame](https://www.pygame.org/docs/) or [pygame-ce](https://pyga.me/docs/) | Confirm the Python distribution; both use the `pygame` import. Drain events, advance the simulation and present in the project loop; let the clock pace rendering without defining deterministic rules. Test logic with controlled time and headless video where supported, then verify a visible window, input and audio. |
