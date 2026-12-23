# 01 - Project Overview

## What DOTEE is

DOTEE is a spatial voice-chat environment. Participants are represented by colored dots on a navigable two-dimensional plane rather than video tiles or conventional character avatars.

The dot grid is the visual interface. Participants' positions determine who is nearby and therefore who can be heard. The primary product value is spatial audio communication, not the Sun or a conventional group-call layout.

## Current direction

**Audio-first.** The existing movement and identity prototype is the foundation. The next major development effort should establish reliable real-time voice communication, shared participant positions, and deterministic per-listener spatial audio.

The Sun/public-room concept is parked and removed from the active prototype. It remains in the documentation as a deferred idea. Do not build or restore it unless the user explicitly reopens that scope.

## Existing visual foundation

The current prototype includes:
- A white field with evenly spaced light-gray dots.
- A local participant position represented by a larger colored dot.
- Up to three identifying characters.
- Drag navigation across the grid.
- Center-based preview selection.
- Gray preview state while dragging.
- Release-to-commit behavior and smooth camera recentering.

The implementation's current sizing is four times the ordinary dot radius. Some older specifications refer to a different ratio; the current implementation and latest user-approved state take precedence unless the user changes it.

Preserve this working behavior while adding communication features.

## Confirmed normal-world audio behavior

- Unconnected participants are audible only when their world-space distance is 16 units or less.
- Within that radius, an unconnected participant is heard at 50% volume.
- Beyond 16 units, an unconnected participant is inaudible.
- Exactly 16 units is inside the audible range.
- Mutual connections are intended to make connected audio clearer/louder.
- More than one mutual connection may exist at the same time.

The precise behavior of connected participants beyond 16 units and the audio mix for overlapping connection pairs remain open. Do not infer a final rule.

## Design principles

- **Dots are the interface:** avoid unnecessary avatar art, panels, buttons, labels, and decorative clutter.
- **Position is meaningful:** use stable world coordinates, not screen pixels, to calculate distance.
- **Preview is not commitment:** a highlighted destination is provisional until release.
- **Audio rules are per listener:** one listener's connection state must not accidentally alter every other listener's mix.
- **Transitions communicate state:** visual changes should make selection and connection state understandable.
- **Build complete increments:** clarify requirements, plan, implement, test, audit, and only then present a finished change.

## Not currently specified

- Video calling.
- The Sun/public room in the active product.
- A final signaling provider or backend.
- A final participant capacity.
- Account/authentication design.
- A final rule for connected audio outside the 16-unit range.
