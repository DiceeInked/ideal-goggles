# 05 - Player Identity and Customization

## Participant representation

A participant is represented by a dot on the grid or inside the Sun.

In the normal world, the local participant's committed dot:
- Is one of the grid positions.
- Is twice the diameter of an ordinary grid dot.
- Uses a user-selected light pastel color.
- Displays an identifier of up to three characters.

Inside the Sun, participant dots retain their individual customized colors.

## Color selection

The user chooses their dot color using a simple hue wheel.

The intended result is a light/pastel color. The exact color picker implementation, hue-to-pastel mapping, saturation/brightness constraints, and default color have not yet been specified.

Do not assume the user wants fully saturated neon colors. The description specifically says a light pastel color.

The color is the fill/color of the participant's dot. The exact text color, contrast treatment, outline, and accessibility fallback have not been finalized.

## Initials / identifier

The user can choose an initial or short identifier displayed on their dot.

- Maximum length: three characters.
- Only the initials/short identifier are displayed on the dot.
- The identifier is associated with the participant, not with a grid position.
- The user's identifier should follow their committed participant dot as they move.

The accepted character set, case handling, empty-value behavior, and whether the identifier is required are open questions.

## Preview and identity

During a drag, the preview-selected grid dot is gray even though it has grown to twice normal size. It does not temporarily display the user's pastel fill color merely because it is the current candidate.

On release, the selected dot becomes the user's committed participant dot and gains the user's pastel color. The identifier should be displayed on the committed dot.

Whether initials appear during preview has not been specified. Do not invent that behavior.

## Persistence

It has not yet been decided whether a user's color and initials persist:
- Only during the current session.
- Across browser reloads on the same device.
- Across authenticated sessions/devices.

Do not implement account identity or cloud persistence in the first visual prototype unless separately approved.
