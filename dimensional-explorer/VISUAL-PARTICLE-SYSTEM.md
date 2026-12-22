# Visual and Particle System

## Visual direction

The Realm is primarily a 2D environment with some sense of depth. Its particle field extends infinitely beyond the screen, creating the impression of a continuous world rather than a bounded play area.

The ordinary environment uses:
- A dark indigo background.
- Dots in a slightly lighter, still-dark indigo so they remain visible.
- Identical background particles.

Do not specify a gradient treatment yet. The exact gradient and glow approach remains undecided.

## Biomes and atmosphere

Different areas of The Realm can have distinct biomes and atmospheres. Depending on the area, environmental effects may include fog, faint light, and other subtle effects.

Each biome may use its own palette and effects. When the player enters a biome, its color scheme replaces the ordinary indigo background and particle colors. The normal indigo palette should not remain as an additional fixed layer unless a later design decision explicitly calls for it.

## Background particle behavior

The background particle field does not wander or animate autonomously.

- When the player is stationary, the field remains still.
- When the player moves in the real world, the field responds collectively to that movement.
- The intended impression is that the player is travelling through the field, rather than that individual particles are independently reacting or being controlled.
- The exact movement mapping, physics, damping, and sensor processing remain open for design and technical testing.
- Movement should be smooth and comfortable, especially for passenger use. Motion sickness reduction is a design goal, not a guarantee.

All background particles are identical. Their ordinary color is consistent, and the active biome palette replaces that ordinary color scheme.

## Objects

Objects, beginning with asteroids in the planned second update, enter the visible area already formed. Each object arrives with its own complete set of dots needed to display its shape.

Objects do not assemble from the surrounding background particles. Do not implement a free-particle allocation system, particle halving rule, or object-formation transition unless the user explicitly changes this design.

Details such as asteroid varieties, object movement, internal effects, and interactions remain open until specified.

## Rendering priorities

1. Smooth, comfortable field movement.
2. A clear and continuous sense of space beyond the screen.
3. Consistent, visible background dots.
4. Atmospheric biome palettes and restrained environmental effects.
5. Efficient rendering and stable frame pacing on supported iPhones.

Use a rendering architecture that can efficiently draw many particles. Benchmark on target hardware rather than assuming a particular implementation will perform well.
