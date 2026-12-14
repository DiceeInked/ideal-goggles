# 03 - World and Dot Grid

## World model

The normal DOTEE environment is a two-dimensional plane populated by a regular grid of dots.

The plane is conceptually much larger than the visible screen. It should feel navigable beyond the current viewport. The exact technical representation (finite bounds, effectively infinite coordinates, or a large generated region) has not yet been chosen.

## Grid appearance

- Background is white.
- Dots are light gray.
- Dots are evenly spaced.
- Each ordinary dot is a small circle.
- The local participant is represented by one of the same grid dots, enlarged to twice normal diameter and colored with their selected pastel hue.
- The grid itself is visually quiet. The participant dot and current preview selection provide the main points of focus.

The exact pixel spacing, dot diameter, responsive scaling, and zoom limits are unresolved.

## Coordinate model

The eventual implementation should use a real world-coordinate model rather than faking movement by animating an icon independently of the grid.

A useful conceptual model is:
- Every grid position has a stable world coordinate.
- The camera has a world-space center or offset.
- The center of the screen maps to a world-space location.
- The nearest grid coordinate to that location is the preview selection.
- Releasing commits the participant to that grid coordinate.
- The camera then moves smoothly so the committed coordinate is exactly centered.

This is a conceptual requirement, not a final code-level specification. Coordinate units, grid indexing, and camera math still need to be selected during implementation.

## Screen center as selection reference

The grid dot nearest the center of the screen is the active preview candidate.

The active candidate can change while dragging. The system does not need to wait until the user releases to determine which dot is nearest the screen center. It should update the preview as the drag changes the camera/view position.

Only one grid dot should be treated as the current preview selection at a time.

## The Sun's location

The Sun is located at the center of the grid world.

It is a giant yellow dot/circle, visually much larger than ordinary grid dots. It is a special region and the entry point to the public shared room.

The Sun is not simply another ordinary grid point. It has a distinct room-entry behavior and a separate visual mode.

## Relationship between grid and Sun

In the normal world, users navigate the dot grid toward the center. The Sun is visible as the major central landmark.

A user can move their position into the Sun. When they release while inside it, they enter the Sun's public-room view.

The user later clarified that entering the Sun is allowed. An earlier idea that the user should be physically blocked from entering was explicitly reversed and is obsolete.

## Zoom and bounds

Zooming is part of the Sun transition: after entry, the view zooms out so the whole Sun can be seen and the participants inside it are visible.

It has not yet been decided whether users can manually zoom during ordinary grid navigation, whether grid spacing changes with zoom, or whether zoom is only controlled by transitions. Do not decide this without asking.

The normal plane's boundaries, if any, have not been defined. Do not assume the world is infinite in implementation without recording it as a chosen technical decision. The visual concept should give the impression of a broad navigable plane.
