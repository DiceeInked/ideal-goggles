# Prototype Scope

## Purpose

The first prototype should prove the central technical and visual idea without attempting to build the full game.

The first milestone is intentionally small: a native iPhone app with a responsive particle field, a free-particle counter, basic movement response, and eventually simple asteroid formations.

## Milestone 1: particle field and counter

Required:
- A dark, minimal background.
- 256 small particles when no objects are visible.
- Particles wander smoothly and independently.
- Particle movement responds to simulated or live device motion once the motion layer is ready.
- A visible counter reports the current free-particle count.
- Smooth animation and stable performance.
- Particle gradients and restrained glow.
- Basic touch/debug controls may be included for testing.

Not required:
- Asteroids.
- Resources.
- Planet customization.
- Creatures.
- Society simulation.
- Multiple dimensions/universes.
- Full narrative onboarding.
- Camera scanning.

## Milestone 2: motion input

- Integrate supported iPhone motion sensors.
- Add a debug mode to display raw/processed sensor values and the resulting virtual movement.
- Smooth sensor noise and tune sensitivity.
- Test walking and passenger travel separately.
- Keep simulation input available so particle behavior can be tested without physically moving.

## Milestone 3: first object formations

- Add one simple asteroid silhouette.
- Reduce free-particle count from 256 to 128 when one object is visible.
- Dynamically create/retire object particles as required for silhouette quality.
- Add a second object and verify the free count becomes 64.
- Test objects entering and leaving the visible area.
- Confirm particles return smoothly to free movement when objects leave.

## Milestone 4: visual polish

- Tune particle size, gradient, glow, overlap, and movement.
- Add object-specific color and subtle animation.
- Benchmark on the actual target iPhone.
- Confirm that particle count and rendering strategy remain performant.

## Later milestones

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
1. The particle field looks attractive and feels smooth.
2. The free-particle count follows the specified halving sequence as objects become visible.
3. Object particle populations can grow or shrink independently.
4. Object silhouettes form and dissolve smoothly.
5. Real-world movement can influence virtual exploration in a controllable, testable way.
6. The experience can be run and tested on the intended iPhone hardware.

Build and verify one milestone at a time. Do not replace working features with a large untested rewrite.