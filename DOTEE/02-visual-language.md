# 02 - Visual Language

## Normal world

The normal world is deliberately minimal:

- Background: white.
- Grid dots: light gray.
- Ordinary dots: small, consistent circles.
- Participant's committed dot: same basic dot shape, twice the diameter of an ordinary dot.
- Participant color: user-selected light pastel color.
- Participant initials: up to three characters, displayed on the participant's dot.

The world should look like a clean dot grid, not a map with roads, cards, panels, or decorative scenery. The dots themselves are the primary interface.

## Dot size hierarchy

Let the ordinary grid-dot diameter be the baseline size.

- Ordinary unselected grid dot: 1x baseline diameter.
- Preview-selected grid dot: grows to the participant-dot size, 2x baseline diameter.
- Committed local participant dot: 2x baseline diameter.

The preview-selected dot is **not colored with the user's personal color**. It remains an ordinary gray dot while enlarged. The user's color appears only after the user releases and commits the new position.

The exact animation duration and easing are not specified. Transitions should feel smooth and restrained, not bouncy or continuously reactive to tiny pointer-distance changes.

## Preview state versus committed state

### Preview-selected dot
- Is the grid dot currently nearest the center of the screen.
- Grows smoothly to twice the normal dot size.
- Remains gray.
- Does not yet represent a committed move.
- Can change as the user continues dragging.

### Committed local participant dot
- Is the destination selected when the user releases.
- Is twice the ordinary dot diameter.
- Uses the user's chosen pastel color.
- Displays the user's up-to-three-character identifier.
- Becomes the camera's centered target after the release transition.

Do not color the preview dot early. This was explicitly corrected by the user.

## Selection transition

When a different grid dot becomes nearest the screen center:
- The previously previewed dot smoothly shrinks back to ordinary size.
- The newly previewed dot smoothly grows to twice the normal size.
- The newly previewed dot remains gray.
- This is a discrete change of selected dot, not continuous scaling based on distance from the screen center.

The system identifies the nearest dot to the screen center. It should not scale every dot according to how close it is to the center.

## The Sun palette and room view

The Sun is a very large yellow circle at the center of the grid world.

When the participant enters the Sun and releases:
- The camera zooms out enough to show the entire Sun.
- The dot grid fades away.
- The Sun's interior becomes dark gray.
- The area outside the Sun takes on the Sun's yellow color.
- Participants inside the Sun appear as dots using their own individual customized pastel colors.

The participant dots inside the Sun must retain their personal colors. They should not all become neutral gray.

## Connection-line appearance inside the Sun

- A one-sided connection request is represented by a thin gray line between the two participants.
- Once both participants have tapped each other, the line changes into a gradient.
- The gradient fades from one participant's pastel color to the other participant's pastel color.
- The line communicates connection state without requiring a textual label.

Line thickness, animation timing, and exact gradient behavior beyond the two endpoint colors remain open.

## Avoid inventing visual decoration

The user has emphasized a simple dot-based design. Do not add elaborate avatars, unrequested background gradients, unrequested panels, labels on every dot, rings, glows, particles, or ornamental effects without approval.

The only specified large environmental shape is the yellow Sun. The only specified connection graphic is the gray/gradient line.
