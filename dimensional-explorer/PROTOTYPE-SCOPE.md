# Prototype Scope

## Purpose

The first prototype should prove the central visual and technical idea without attempting to build the full game.

The first milestone is intentionally small: a native iPhone app showing a continuous particle field that remains still when the player is stationary and responds collectively to real-world movement.

## Update Alpha 1: motion-responsive particle field

Required:
- A dark indigo background.
- Identical, visible background dots in a slightly lighter dark indigo.
- A particle field that extends beyond the screen and feels spatially continuous.
- No autonomous particle wandering.
- When stationary, the field remains still.
- When the player moves, the field responds collectively to create the impression of travelling through it.
- Smooth movement designed with passenger comfort in mind.
- A rendering approach that can be tested and tuned on the target iPhone.

Not required:
- Particle counter.
- Asteroids or other objects.
- Particle-to-object assembly.
- Biome implementation unless explicitly added to this update.
- Resources, planet customization, creatures, or society.
- Full narrative onboarding or camera scanning.

The exact live sensor integration and movement mapping must be technically verified. Do not fabricate sensor behavior or claim it is complete without testing.

## Update Alpha 2: pre-formed objects

Build on the completed Alpha 1 field.

- Add objects, beginning with asteroids.
- Objects enter the visible area already formed.
- Each object has its own complete set of dots.
- Objects do not assemble from the background particle field.
- The background field continues to respond collectively to player movement.

Do not implement the previous free-particle halving/counting system. It has been replaced.

## Later milestones

- Biome palettes and atmospheric effects.
- Retro scientific-device onboarding and connection boot sequence.
- Camera scan tutorial.
- Calibration controls and haptics.
- Personal home planet setup.
- Resource collection.
- Planet customization.
- Creature creation.
- Society stability and development.
- Additional object types and dimensions.

## Definition of success for the first prototype

The prototype succeeds when:
1. The particle field looks clear and polished.
2. It remains still when the player is stationary.
3. It responds collectively and smoothly to real-world movement.
4. The motion is comfortable enough to continue testing, especially as a passenger.
5. The experience runs reliably on the intended iPhone hardware.

Build and verify one milestone at a time. Do not replace working features with a large untested rewrite.
