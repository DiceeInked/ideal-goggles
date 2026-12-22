# Visual and Particle System

## Visual direction

The connected dimension is rendered as a minimalist, high-quality 2D particle environment. The visual language should feel polished, atmospheric, and satisfying without relying on heavy conventional 3D scenes.

The world is built primarily from small dots with soft gradients, restrained glow, subtle depth cues, and smooth movement. Shaders may be used, including computationally substantial shaders where justified, but their visible result should remain minimal and clean.

## Free-particle population

The free-particle population follows a halving sequence as visible objects are introduced:

- 256 free particles when no objects are visible.
- 128 when one object is visible.
- 64 when two objects are visible.
- 32, 16, 8, 4, 2, and finally 1 as additional objects enter the visible scene.

There must always be at least one free particle.

The free-particle count is the controlled count. It is not the total number of particles in the scene.

## Object particle populations

Particles assigned to objects are not constrained by the free-particle count or by a fixed global total. Each object receives however many visible particles are needed to create its silhouette and appearance.

The system may:
- Duplicate particles to increase an object's visual density.
- Shrink particles smoothly until they disappear when fewer are needed.
- Split or merge particle representations through smooth transitions.
- Adjust object particle count subtly and dynamically to improve silhouette accuracy and visual quality.

The object particle count can therefore increase or decrease independently of the free-particle count.

When an object leaves the visible screen, its object particles should smoothly return to the free-particle population/field, restoring the appropriate free count. The transition should not look like a sudden teleport or hard reset.

## Allocation examples

The free-particle count is based on the number of objects currently visible, not the total number of objects in the universe. The exact handling of more than eight visible objects and object-specific allocation priorities remains an implementation/design question.

The object particles should be distributed according to each object's visual needs, not necessarily equally. Larger or more complex silhouettes may require more particles.

## Particle appearance and overlap

- Particles remain individually visible.
- If two or more particles overlap, their individual presence should still be perceptible. Avoid rendering the whole object as one merged blob.
- Use gradients and soft glow to make particles feel rich and dimensional.
- Metaball-like effects may be used selectively as a secondary effect, but should not erase individual dot identity.
- Motion should be fluid and satisfying, with smooth acceleration, damping, and transitions.
- Avoid harsh popping, flickering, or arbitrary jitter.

## Object formation

When an object becomes visible/approaches the player's view:
1. The free-particle population adjusts to the next halving step.
2. A subset of particles begins moving toward target positions that describe the object's silhouette.
3. Additional particles may be created or removed to achieve the required density.
4. The shape becomes increasingly recognizable and settles into a clean silhouette.
5. The object may have restrained internal gradients, subtle pulsing, rotation, or other signature effects.

The silhouette should be the priority. Internal detail and glow must not compromise the object's recognizable outer shape.

When the object leaves the visible screen, its particles dissolve back into the free field and the free count returns to the appropriate level.

## Asteroids in the first game build

Asteroids are the first object type planned for the prototype after the basic free-particle simulation. They should be distinguishable through silhouette, color, particle density, and subtle effects. The first prototype may begin with simple test shapes before introducing multiple asteroid varieties.

## Rendering priorities

1. Smooth motion and stable frame pacing.
2. Clear, accurate silhouettes.
3. Individually readable overlapping dots.
4. Attractive gradients and restrained glow.
5. Efficient rendering on supported iPhones.

Use a rendering architecture that can batch large numbers of particles rather than creating an unnecessarily expensive scene node for every dot. The exact implementation should be benchmarked on target devices.