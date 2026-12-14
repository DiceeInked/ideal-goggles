# 01 - Project Overview

## What DOTEE is

DOTEE is a shared spatial audio-chat environment. Participants are represented by colored dots on a two-dimensional navigable plane rather than by video tiles or conventional character avatars.

The experience has two main contexts:

1. **The normal grid world:** a white field with evenly spaced light-gray dots. A participant navigates between grid positions by dragging.
2. **The Sun:** a large yellow circular public room at the center of the world. Entering it changes the camera and visual presentation. People inside it appear as colored dots and can talk in a shared room.

The visual system is the foundation. Audio and multiplayer are later layers that should be built only after movement, selection, camera behavior, and the Sun transition feel correct.

## Design principles

- **Dots are the interface.** Avoid unnecessary avatar art, panels, buttons, labels, or decorative clutter.
- **Position is grid-based.** A participant commits to a grid dot rather than stopping at an arbitrary point between dots.
- **Preview is not commitment.** A highlighted dot is only a candidate destination until the user releases.
- **Center determines selection.** The grid dot nearest the center of the screen is the preview target.
- **Transitions communicate state.** Smooth size and color transitions should make preview, commitment, and room entry understandable without extra UI.
- **The Sun is a place.** It is both the central visual landmark and the public shared room.
- **Build in verified milestones.** Make a small working milestone, test it, then continue.

## Primary user experience

A participant opens DOTEE and sees a white dot grid. Their own position is represented by a dot in the center of the screen. Their dot is twice the diameter of ordinary grid dots, colored with their chosen pastel color, and can display up to three identifying characters.

The camera begins locked onto the participant's committed dot. Dragging navigates the plane. As the user drags, the center of the screen moves relative to the grid and the nearest dot becomes the preview selection. The preview dot grows but stays gray. The previous preview dot shrinks back to normal size. Releasing commits the selected grid position, causes it to adopt the participant's color, and smoothly recenters the camera on it.

At the center of the plane is the Sun. A participant can navigate into it and release to enter the public-room view. Inside, the grid fades away and the view zooms out to show the entire Sun and its participants. The Sun's interior is dark gray; the world outside the Sun takes on the Sun's yellow color. Participants retain their own pastel dot colors.

## Eventual social experience

Inside the Sun, everyone can hear everyone else at the same default room volume. Tapping another participant creates a gray line between the two dots, indicating a one-sided connection request. The other participant can tap back. Once both have tapped each other, the line becomes a gradient from one participant's pastel color to the other's. Multiple mutual connections can exist simultaneously.

A mutual connection changes the audio mix for the room: the two connected participants hear each other at full volume, while their voices are reduced to 50% and slightly muffled for everyone else. The effect applies to both connected speakers, not just one speaker or one listener.

Outside the Sun, the proximity-audio concept uses a 16-unit hearing radius. Unconnected participants are audible only when within 16 units, at 50% volume; outside that radius they are inaudible. Tapping a participant establishes a mutual connection and increases connected audio to full volume. This audio system is deferred.

## Current scope

The first implementation should be a visual/movement prototype only. Simulated dots may be used to test the Sun view later, but real accounts, networking, microphones, and audio are not part of the first milestone.

A single index.html was suggested as a possible simple starting structure, but this has not been confirmed as a permanent architecture decision.
