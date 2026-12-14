# 04 - Movement and Selection Mechanics

## Core interaction

Movement is performed by dragging the screen. There is no specified joystick, keyboard control, or conventional walking animation.

The camera begins automatically centered on the participant's committed dot. The user navigates by dragging the plane/view. During the drag, the system identifies whichever grid dot is closest to the center of the screen.

The user is not committed to a new position until the drag ends and the screen is released.

## Initial state

When the user first enters the normal grid world:
- Their committed dot is at the center of the screen.
- The camera is locked/centered on that dot.
- The local dot is twice the diameter of ordinary dots.
- The local dot uses the selected pastel color.
- The local dot displays up to three identifying characters.

## Drag behavior

While the user drags:
1. The view/camera navigates across the grid.
2. The user's original committed dot moves away from the center of the screen as the view is dragged away from it.
3. The system checks which grid dot is nearest the center of the screen.
4. That nearest dot becomes the current preview selection.
5. The previously preview-selected dot shrinks smoothly back to normal size and returns to the ordinary gray appearance.
6. The newly preview-selected dot grows smoothly to twice the normal size.
7. The newly preview-selected dot remains gray.

The preview dot does not take the user's pastel color while the user is still dragging. The user explicitly corrected this point.

The selection is based on which dot is closest to the center of the screen. It is not a continuous distance-based scaling effect. A dot does not gradually become larger simply because it is getting closer. Instead, when the nearest-dot identity changes, the old selection shrinks and the new selection grows.

## Release/commit behavior

When the user releases the screen:
- The currently preview-selected grid dot becomes the committed destination.
- The camera shifts smoothly by however much is needed to bring that selected dot perfectly to the center.
- The selected dot becomes the user's actual participant dot.
- It changes from gray preview appearance to the user's chosen pastel color.
- It remains twice the ordinary dot diameter.
- The user's initials/identifier are displayed on it.

The release operation is the commitment boundary. Before release, the highlighted dot is only a preview. After release, it is the user's actual position.

## Camera behavior

The intended interaction is movable-camera navigation with center-based selection. The camera initially centers the user's committed position. Dragging changes the view over the plane, allowing the original dot to move away from screen center and a different grid dot to become the preview. On release, the camera smoothly recenters the newly committed dot.

Avoid implementing a fake movement system where the user's dot is permanently pinned to the center throughout the drag while the selection logic is disconnected from the visible grid.

## Animation requirements

The following transitions should be smooth:
- Old preview dot shrinking.
- New preview dot growing.
- Preview state changing as the nearest dot changes.
- Camera recentering after release.
- Preview dot changing from gray to the user's pastel color on commit.

The user described the size transition as a smooth grow/shrink when the selected dot changes, not a continuous scale response to the pointer's exact distance. Exact durations, easing curves, and haptic feedback are not finalized.

## Haptics

A previous discussion mentioned that haptic ticks would be desirable if feasible, especially around selection/snap behavior. Treat haptics as an optional enhancement, not a required first milestone. Verify browser/iPhone support before promising it.

## Movement prototype acceptance checks

A first movement prototype should be considered ready for user testing only when:
- The background is white and the grid dots are evenly spaced and light gray.
- The local dot starts centered and is twice normal size.
- Dragging navigates the plane.
- The nearest dot to the screen center is the only enlarged preview.
- The preview dot remains gray during the drag.
- The old preview smoothly shrinks when a new nearest dot is selected.
- The new preview smoothly grows.
- Releasing commits the preview position.
- The committed dot becomes the user's selected pastel color.
- The camera smoothly centers the committed dot.
- The behavior works on the user's iPhone.

Do not claim these checks have passed until they have actually been tested.
