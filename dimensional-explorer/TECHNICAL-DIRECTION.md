# Technical Direction

## Intended platform

The intended product is a native iPhone app. The preferred development environment under consideration is Xogot, using the Godot engine and GDScript.

The user wants to develop primarily from an iPhone and use Claude to help create and revise project files. Xogot should be evaluated against the actual requirements before committing to the full architecture.

## Why Godot/Xogot is being considered

Godot provides 2D rendering, shaders, animation, input handling, and project organization suitable for the particle-based prototype. Xogot provides an iPhone/iPad-oriented way to work with Godot projects.

However, the exact iOS export, sensor API, plugin, and TestFlight workflow must be verified. Do not assume that every desktop Godot capability or native extension is available inside Xogot.

## Motion integration risk

The game's central mechanic depends on reliable access to iPhone motion and possibly location information. Before building the full game, create a small technical spike to verify:
- Which motion sensor APIs are accessible from the chosen Godot/Xogot setup.
- Whether a native plugin or iOS extension is needed.
- Whether the resulting app can be exported, signed, and installed on the target iPhone.
- Whether sensor access works reliably during the intended passenger use.
- What happens when permissions are denied or sensors are unavailable.

If the required sensor APIs cannot be accessed cleanly from Xogot, evaluate a native iOS integration or a different development workflow before investing in the full game.

## Rendering direction

The initial particle field should be implemented with a batched or GPU-friendly approach. Avoid creating thousands of heavyweight scene nodes if a custom draw path, MultiMesh-like strategy, or shader-based rendering can do the job more efficiently.

The exact technique should be selected after a small performance test on the target iPhone. The appearance must preserve individually readable dots even when they overlap.

## Persistence

The player's personal planet and eventual progress should persist between launches. The first prototype may use simple local save data. A more complete account or cloud-sync system is not specified yet.

## TestFlight

TestFlight is the intended beta distribution route. It requires an iOS build that can be signed and distributed through Apple's developer infrastructure. Individual Apple Developer Program enrollment has age requirements; an adult may need to manage membership and distribution.

Do not treat TestFlight as a way to bypass native iOS build/signing requirements. Validate the export pipeline early.

## Development workflow

- Keep the project in version control.
- Use small, reviewable changes.
- Test each milestone on the actual iPhone.
- Maintain a simple debug overlay for particle counts, sensor values, and frame timing.
- Record known limitations and errors instead of silently hiding them.
- Avoid large rewrites that replace working features without verification.

## Open technical questions

- Exact minimum iPhone and iOS versions.
- Exact motion/location APIs available from the chosen engine setup.
- Whether camera scanning is a one-time tutorial effect or a later gameplay system.
- Particle rendering implementation and performance budget.
- Local save format and future synchronization needs.
- Exact build/signing route from Xogot to TestFlight.