# 12 - Discussion History and Change Log

This file records major decisions in discussion order. The current rules are in [11 - Decisions and Open Questions](11-decisions-and-open-questions.md).

## 2026-12-09 to 2026-12-14: Original DOTEE concept

The user described a spatial voice room:
- White plane with a gray-dot grid.
- Participants represented by colored dots with up to three characters.
- Drag navigation and center-based selection.
- Proximity-based audio.
- A central public-room concept later named the Sun.
- Smooth shrinking/fading and camera-centering transitions.
- Haptic feedback was desirable if feasible.

The user clarified the normal-world proximity rule:
- Unconnected participants are audible at 50% volume only within 16 world units.
- Beyond 16 units they are inaudible.
- Tapping a participant was intended to establish a mutual connection and improve audio.

The user also specified reciprocal connection behavior: a first tap creates a pending gray line; the other participant taps back; a mutual connection is represented by a gradient between the two participants' colors. Multiple connections are allowed.

The user clarified that connected participants hear each other at 100%, while both connected speakers are reduced to 50% and slightly muffled for other listeners in the Sun-room concept. Complex overlapping mixes were not fully specified.

## 2026-12-14: Movement and identity

The user specified:
- White background and light-gray dots.
- Local participant represented by one grid dot.
- A larger local dot with a pastel color.
- Up to three identifying characters.
- Camera initially centered on the local dot.
- Dragging navigates the plane.
- The grid point nearest the screen center becomes the preview.
- Preview transitions are smooth and discrete, not continuously scaled by distance.
- The preview remains gray while dragging.
- Release commits the position, changes the dot to the user's color, and recenters the camera.

The current implementation uses a local dot four times the ordinary dot radius. Older documentation values that differ are superseded by the current implementation/user-approved state.

## 2026-12-14: Sun concept

The user introduced the Sun as a large yellow central dot/public room, with entry/exit transitions and a public-room audio model. The user reversed an initial restriction and specified that participants could enter it.

The Sun and its visual details are preserved in [06 - The Sun](06-the-sun.md).

## 2026-12-23: Audio-first direction and Sun pause

The user confirmed that the existing movement prototype appears to be working, but the Sun is present and does not work meaningfully. The user asked to remove the Sun for now and focus primarily on audio communication.

The user also requested a more efficient development process: thoroughly interpret the request, understand the project, plan before implementation, complete the feature, test for bugs, fix them, compare the result against the original request, and clean up before presenting it.

Resulting direction:
- Sun is parked and removed from the active prototype.
- Audio communication becomes the next major product priority.
- Preserve the existing movement/identity foundation.
- Create repository-level agent instructions.
- Keep unresolved audio and architecture decisions explicit.
- Do not present unfinished work as complete.

## 2026-12-23: Mutual connection range clarified

The user confirmed that a mutual connection should keep the two connected participants audible to each other at 100% volume even when they are more than 16 world units apart. This override is symmetric in both directions and applies to that connected pair. Unconnected participants remain subject to the normal 16-unit / 50% rule.

The pairwise range rule is now confirmed. Third-party mixing behavior, connection lifecycle details, and normal-grid connection visuals remain open.

## Documentation status

This file records decisions and changes; it is not proof that the audio system has been implemented or tested.
