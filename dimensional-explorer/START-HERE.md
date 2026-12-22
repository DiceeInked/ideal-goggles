# START HERE: Claude Instructions and Update Roadmap

> **Read this file first every time you begin work on this project.** Do not start coding until you have read this file and the relevant design documents linked below.

## Instructions for Claude

You are helping develop a native iPhone game currently documented under the name **Dimensional Explorer**. The project is being developed with Xogot/Godot in mind, but verify technical compatibility before relying on an API or feature.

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

The design documents describe the eventual game as well as the first prototype. They are not permission to implement every described feature immediately. The update roadmap below controls scope.

## Update roadmap

Only the first two updates are currently defined. Later updates must not be invented or pre-implemented without the user's direction.

### Update Alpha 1: Free-moving dot field

**Scope: the dot field and its counter only.**

Implement:
- A clean, dark background.
- A field of 256 small dots when no objects are present.
- Dots that wander continuously and smoothly.
- A visually polished but restrained appearance, with individually visible dots and subtle gradient/glow treatment.
- A visible counter showing the current number of free dots.
- A structure that can be extended later, without implementing later gameplay now.

For this update:
- There are no asteroids.
- There is no resource collection.
- There is no planet customization.
- There are no creatures or society systems.
- Do not build the full tutorial or boot sequence unless the user explicitly adds it to this update.
- Do not implement object-formation behavior yet.
- Do not add unnecessary menus, story screens, or speculative mechanics.

The purpose is to establish and polish the core particle field and counter. The first version should be small, stable, and easy to test.

### Update Alpha 2: Asteroids

Build on the completed Alpha 1 particle field.

Add:
- Asteroids that can appear in the visible game space.
- Particle-based asteroid silhouettes.
- Smooth transitions as particles leave free wandering and form asteroid shapes.
- The free-particle count rule from `VISUAL-PARTICLE-SYSTEM.md`: 256 with no visible objects, 128 with one visible object, 64 with two, then 32, 16, 8, 4, 2, and 1 as visible objects increase.
- Object particle populations that can independently grow or shrink as needed. The free-particle count is not a total-particle cap.
- Smooth dissolution and return to free wandering when an asteroid leaves the visible screen.

Do not assume all asteroids need equal particle counts. Use enough object particles to achieve the intended silhouette and appearance. Preserve individual dot visibility when particles overlap.

Do not add resource collection, planet editing, creatures, society simulation, or other later systems in Alpha 2 unless the user explicitly changes the scope.

## Core project identity

The player does not pilot a spaceship. The iPhone is the fictional scientific instrument that connects the player to another dimension. The player physically moves in the real world, and the phone's sensors are intended to translate that movement into exploration in the connected dimension.

The other dimension is fictional science fiction. Its development age and scientific terminology are invented worldbuilding, not real-world scientific claims.

The initial experience eventually uses a retro, monochrome, pixelated scientific-device interface. A tutorial and startup sequence establish the connection, followed by a glitching transition into a colorful particle-based world. The full boot sequence is documented in `BOOT-SEQUENCE.md`, but it is not part of Alpha 1 unless explicitly requested.

## Important particle-system distinction

The free-particle count and object-particle count are separate concepts.

- Free particles follow the halving sequence as the number of visible objects increases.
- There must always be at least one free particle.
- Object particles are not limited by the free-particle count and are not constrained by a fixed total particle budget.
- Object particles may be created, duplicated, split, shrunk, merged, or removed smoothly to achieve a clean silhouette.
- When an object leaves the screen, its particles should smoothly return to the free field and the free count should update accordingly.

See `VISUAL-PARTICLE-SYSTEM.md` for the full description.

## What is not finalized

Do not guess the answers to unresolved design questions. Ask the user when a decision is needed. Examples include:
- Final game title and fictional dimension name.
- Exact visual palette and particle behavior parameters.
- Exact mapping from real-world movement to virtual movement.
- Minimum supported iPhone and iOS versions.
- Sensor and camera implementation details.
- Exact asteroid varieties and discovery rules.
- Later resource, planet, creature, and society mechanics.

## Definition of done for each update

An update is not complete just because the project opens or code compiles.

For the requested update, provide:
- A concise list of implemented features.
- The files changed.
- The tests actually performed and their results.
- Device/build limitations.
- Known bugs and unfinished items.
- Confirmation that later-update features were not added prematurely.

**Never silently expand scope. Never replace verified working behavior with an untested rewrite.**
