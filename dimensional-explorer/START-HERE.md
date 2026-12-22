# START HERE: Claude Instructions and Update Roadmap

> **Read this file first every time you begin work on this project.** Do not start coding until you have read this file and the relevant design documents linked below.

## Instructions for Claude

You are helping develop a native iPhone game currently titled **Super Awesome Science**. The project is being developed with Xogot/Godot in mind, but verify technical compatibility before relying on an API or feature.

Before making changes:

1. Read this file completely.
2. Read `README.md` for the document index.
3. Read the relevant design documents, especially `CORE-CONCEPT.md`, `VISUAL-PARTICLE-SYSTEM.md`, `MOTION-EXPLORATION.md`, `PROTOTYPE-SCOPE.md`, and `TECHNICAL-DIRECTION.md`.
4. Identify which update version the user has asked you to implement.
5. Implement only the features included in that update. Do not silently add later-version features.
6. If a requirement is ambiguous or a technical dependency is unverified, ask before making a consequential assumption. Do not invent mechanics or overwrite the user's design.
7. Work incrementally. Preserve working features, avoid broad rewrites, and test each milestone on the target iPhone when possible.
8. Report exactly what changed, what was tested, what could not be tested, and any remaining errors or limitations.
9. Keep project files organized and update documentation when an approved design decision changes.
10. Do not claim a feature works merely because code was written. Distinguish implemented, tested, and unverified behavior.

The design documents describe the eventual game as well as the first prototype. They are not permission to implement every described feature immediately. The update roadmap controls scope.

## Project identity

- Working title: **Super Awesome Science**.
- The other dimension is called **The Realm**.
- The player is an ordinary person.
- **Crazy Cat Creations** is the fictional science company, device manufacturer, and company responsible for publishing access to this technology through a phone app.
- The phone is the scientific instrument. The player does not pilot a spaceship.
- The worldbuilding is fictional science fiction, not real-world science.

## Update roadmap

Only the first two updates are currently defined. Later updates must not be invented or pre-implemented without the user's direction.

### Update Alpha 1: Motion-responsive particle field

Implement only the basic particle field:
- A dark indigo background.
- Identical, visible dots in a slightly lighter, still-dark indigo.
- The particle field extends beyond the screen and should feel spatially continuous.
- When the player is stationary, the field remains still.
- The field responds as a whole to the player's real-world movement, creating the impression that the player is moving through it.
- Use a smooth movement model designed with comfort in mind, especially for passenger use.
- Keep the implementation small, stable, and testable.

Do not add:
- A particle counter.
- Autonomous particle wandering.
- Objects or asteroids.
- Particle-to-object assembly.
- Resource collection, planet customization, creatures, or society systems.
- The full tutorial or boot sequence unless the user explicitly adds it to this update.

The exact sensor mapping and implementation details remain subject to technical verification and design decisions.

### Update Alpha 2: Pre-formed objects

Build on the completed Alpha 1 field.

Add objects, beginning with asteroids:
- Objects enter the visible area already formed.
- Each object has its own complete set of dots needed to display it.
- Objects do not assemble from the surrounding background particles.
- Background particles continue to respond to player movement as a field.
- Object movement, appearance, and interaction details must follow later design decisions and must not be invented.

Do not bring back the previous free-particle allocation/halving system. That system has been replaced.

Do not add resource collection, planet editing, creatures, society simulation, or other later systems unless the user explicitly changes the scope.

## Device and startup identity

Before each startup tutorial/ritual, show the device powered off with a black screen. The player can rotate it to inspect the back, including fictional model numbers and technical specifications, or tap it to start. The retro instrument interface is part of startup. After the glitch transition, the interface becomes a full-screen scanner-like view of The Realm rather than continuing to look like a physical gadget.

See `BOOT-SEQUENCE.md` for the sequence.

## Current particle-system rules

- All background particles are identical.
- The ordinary background palette is dark indigo with dots in a slightly lighter dark indigo.
- In a biome, the ordinary indigo colors are replaced by that biome's color scheme.
- Gradient treatment is deliberately unspecified for now. Do not lock in a gradient design or assume one.
- The particle field is still when the player is stationary and responds collectively to movement.
- Objects enter already formed with their own required dots. There is no particle assembly system.

## What is not finalized

Do not guess unresolved decisions. Ask when a decision is needed. Examples include:
- Exact movement-to-world mapping and comfort settings.
- Minimum supported iPhone and iOS versions.
- Sensor implementation and permission details.
- Exact biome designs and transitions.
- Asteroid varieties, behavior, and discovery rules.
- Later resource, planet, creature, and society mechanics.

## Definition of done for each update

For the requested update, provide:
- A concise list of implemented features.
- The files changed.
- The tests actually performed and their results.
- Device/build limitations.
- Known bugs and unfinished items.
- Confirmation that later-update features were not added prematurely.

**Never silently expand scope. Never replace verified working behavior with an untested rewrite.**
