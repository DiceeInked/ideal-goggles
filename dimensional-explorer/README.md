# Dimensional Explorer

A working documentation hub for an iPhone-based dimensional exploration game.

The phone is not a remote control for a spaceship. It is presented as a scientific instrument that establishes and maintains a connection to a fictional, developing dimension. The player physically moves through the real world while the phone interprets movement and translates it into exploration in that dimension.

## Start here

**Claude and other coding assistants: read [START-HERE.md](START-HERE.md) first before changing or creating any project files.** It explains the project instructions, the current development stage, and the planned Alpha updates. Then read the linked design documents relevant to the task. Do not jump ahead to later features.

## Documents

- [Start here and update roadmap](START-HERE.md): mandatory starting point for coding assistants; version scope and implementation rules.
- [Core concept](CORE-CONCEPT.md): premise, player role, and experience pillars.
- [Boot sequence and onboarding](BOOT-SEQUENCE.md): the retro scientific-device interface, tutorial, startup ritual, and transition.
- [Visual and particle system](VISUAL-PARTICLE-SYSTEM.md): particle allocation, object formation, rendering, and visual direction.
- [Motion and exploration](MOTION-EXPLORATION.md): translating real-world movement into virtual exploration.
- [Prototype scope](PROTOTYPE-SCOPE.md): first playable milestone and exclusions.
- [Long-term gameplay](LONG-TERM-GAMEPLAY.md): personal planetary environment, resources, creatures, and society.
- [Technical direction](TECHNICAL-DIRECTION.md): Xogot/Godot direction, iPhone constraints, and implementation considerations.

## Status and terminology

This is a concept and design reference, not an implementation specification. Confirmed ideas are described as requirements; unresolved choices are explicitly marked as open questions. The game's final title, the fictional dimension's name, and the long scientific-sounding name of the player's home-world type have not been chosen.

The initial development updates are deliberately small. **Update Alpha 1** introduces only the free-moving dot field and its counter. **Update Alpha 2** adds asteroids and their particle-formed silhouettes. Do not implement Alpha 2 features during Alpha 1.

The first playable stages are much smaller than the eventual game: movement-responsive exploration, the particle system, and later simple asteroid formations.
