# 12 - Discussion History and Change Log

This file records the major project decisions in discussion order. The current rules are summarized in [Decisions and Open Questions](11-decisions-and-open-questions.md).

## 2026-12-09: Initial DOTEE concept (recovered from prior project context)

The user described a shared spatial voice room for friends:
- A white plane with a gray-dot grid.
- Participants represented by colored dots with up to three letters.
- Drag navigation.
- Proximity-based audio.
- A large central public dot/room.
- A movable-camera approach (called Option A in the earlier discussion), with the selected position centered.
- Smooth shrinking/fading and centering transitions.
- Haptic feedback was desired if feasible.

The earlier discussion included a 16-unit distance and 50% unconnected volume. Some details were still tentative at that point.

## 2026-12-14: Confirmed project and clarified audio range

The user confirmed that the project being discussed was exactly the DOTEE spatial audio-chat concept.

The user clarified the normal-world proximity rule:
- An unconnected participant is audible only when they are 16 units away or less.
- Within that circle, their voice is at 50% volume.
- Outside the circle, they cannot be heard.
- Tapping their dot makes the audio louder by establishing a connection.

The user then redirected immediate development priority: do not build video/audio calling features first. Focus on the visual system and movement mechanic.

## 2026-12-14: Detailed normal-world visual and movement description

The user specified:
- White background.
- Light-gray dots.
- The participant is one of the grid dots.
- The participant's dot is twice the size of ordinary dots.
- The participant chooses a light pastel color using a simple hue wheel.
- The participant can display an initial/identifier up to three characters.
- Initially the camera is locked so the participant dot is in the center.
- Dragging navigates the plane/camera.
- The system finds the grid dot nearest the center of the screen.
- The nearest dot grows to the participant-dot size.
- When a new dot becomes nearest, the old one shrinks and the new one grows.
- The selection transition is smooth but is not a continuous distance-based scaling effect.
- On release, the camera smoothly shifts enough to bring the selected dot exactly to the center.

## 2026-12-14: Preview color correction

The user explicitly corrected an incorrect interpretation:
- The currently previewed/hovered dot does **not** take the user's pastel color.
- While selected during dragging, it is simply a larger gray dot.
- Only after the user releases the screen does the selected dot gain the user's color.

This is a confirmed rule and must be preserved in all future implementation.

## 2026-12-14: The Sun concept and reversal of entry behavior

The user introduced a giant yellow dot at the center of the grid, called **the Sun**.

The first version of the idea suggested the user could not physically enter it and would be constrained near its outer edge. The user immediately changed this plan:

**Current rule:** The user can enter the Sun.

When the user moves into the Sun and releases:
- The camera zooms out to show the entire Sun.
- The dot grid fades away.
- The Sun interior becomes dark gray.
- Everything outside the Sun takes on the Sun's yellow color.
- Participants inside the Sun become visible as dots.
- The Sun is the public room/server entry point.
- Users can drag back outside the Sun to leave.

The later version supersedes the earlier blocking idea.

## 2026-12-14: Public-room participant colors and connection behavior

The user specified:
- Participants inside the Sun retain their individual customized colors.
- Everyone inside the Sun can hear everyone else at the same volume by default.
- Tapping another participant creates a gray line connecting the two dots.
- The other participant can tap the initiator back.
- When the connection becomes mutual, the line changes from gray to a gradient between the two participants' pastel colors.
- The room supports multiple simultaneous connections.

## 2026-12-14: Connected audio mix correction

The user clarified that a mutual connection changes how both connected speakers are heard by the rest of the room:
- The two connected participants hear each other at 100%.
- For everyone else, the voice of each connected participant is lowered to 50%.
- Those voices are also slightly muffled for everyone else.
- The muffling is subtle; other people should still be able to make out what is being said.
- This is not a one-way effect and does not apply only to the person who initiated the connection.

## 2026-12-14: Immediate implementation priority

The user emphasized that the project should soon move from discussing the eventual system to building the actual visual system.

The agreed priority is:
1. Static dot grid.
2. Player dot and customization.
3. Center-based dot selection.
4. Smooth highlighting transitions.
5. Dragging and camera movement.
6. Release and camera recentering.
7. Sun boundary/entry.
8. Sun zoom transition.

No microphone permissions, audio transmission, WebRTC, or real multiplayer should be part of the first milestone.

## Documentation status

This archive captures the decisions recovered from the December 9 discussion and the detailed December 14 conversation. It is a project specification, not evidence that the application has been implemented or tested.

Future discussions should update the relevant specification and this history when a decision changes.

## Additional recovered details from the 2026-12-09 discussion

The earlier concept discussion also included these initial ideas. They are recorded here because they explain how the concept evolved; they should not override the more detailed current decisions elsewhere in this folder.

- The central public location was initially described as a large central dot, with users automatically connected to the public room and able to tap to join/leave.
- An early connection description emphasized immediate mutual connection without a separate acceptance dialog.
- An early audio interpretation described unconnected voices as 50% volume with volume fading based on distance, reaching zero when too far away.
- The 16-unit distance was already part of that early discussion.
- The movable-camera movement approach was called Option A in that discussion.
- Smooth shrinking/fading transitions and a satisfying movement/centering animation were desired.
- Haptic feedback was mentioned as desirable if feasible.

The December 14 discussion supplied the more detailed current interaction model: a first tap draws a gray pending line, the other participant taps back to establish the mutual connection, and the line then becomes a two-color gradient. It also clarified the strict normal-world 16-unit rule: unconnected voices are 50% within the radius and inaudible outside it. Inside the Sun, the public-room default is equal-volume room audio, with the separate connected-pair mix behavior documented in the current audio specification.
