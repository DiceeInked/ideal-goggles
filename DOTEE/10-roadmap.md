# 10 - Development Roadmap

## Guiding rule

Build and test the visual/movement foundation before implementing audio or multiplayer. Each milestone should be small enough to verify independently.

## Phase 0: Documentation and specification

**Goal:** Preserve the concept and decisions in this folder.

Deliverables:
- Project overview.
- Visual and movement specification.
- Sun specification.
- Future audio and connection specification.
- Open questions and development roadmap.

Status: Documentation archive. No DOTEE implementation is claimed by this document.

## Phase 1: Static grid

**Goal:** Establish the simplest visual world.

Requirements:
- White background.
- Evenly spaced light-gray dots.
- Clean, minimal presentation.
- Grid fills the viewport and can represent a larger world.

No movement or audio required yet.

Acceptance checks:
- Grid spacing is consistent.
- Dot color is visibly light gray against white.
- Layout works on the target iPhone viewport.
- No unwanted page scrolling or browser UI interference.

## Phase 2: Local participant identity

**Goal:** Show the user's committed position.

Requirements:
- One local dot centered on initial load.
- Local dot is twice the diameter of ordinary dots.
- Hue-wheel color selection constrained to a light/pastel result.
- Up to three characters displayed on the local dot.

Acceptance checks:
- Color picker changes the dot's fill.
- Identifier length never exceeds three characters.
- Local dot is centered and visually distinct.

## Phase 3: Dragging and center-based preview selection

**Goal:** Implement the defining movement mechanic.

Requirements:
- Touch drag navigates the grid/camera.
- Nearest grid dot to screen center is selected.
- Only the selected dot grows.
- Preview dot grows to twice normal size but remains gray.
- Previous preview dot shrinks to ordinary size when selection changes.

Acceptance checks:
- Dragging changes which grid point is nearest screen center.
- The nearest dot is always the preview target.
- Preview remains gray during dragging.
- Old/new selection transitions are smooth.
- Selection is based on nearest-dot identity, not continuous distance scaling.

## Phase 4: Release and commit

**Goal:** Make the previewed grid position become the user's actual position.

Requirements:
- Releasing commits the current preview dot.
- Camera smoothly centers the selected dot.
- Committed dot takes the user's pastel color.
- Committed dot remains double size.
- Initials appear on the committed dot.

Acceptance checks:
- No position commit happens before release.
- On release, the correct selected grid dot becomes the participant position.
- Camera finishes centered on that position.
- Color change occurs on commit, not preview.

## Phase 5: Sun in the normal world

**Goal:** Introduce the central landmark.

Requirements:
- Very large yellow Sun at the center of the grid.
- It is visually distinct from ordinary dots.
- User can navigate into it.

Open implementation details:
- Exact size/radius.
- Exact entry boundary.
- How the Sun is drawn relative to grid dots.

## Phase 6: Sun entry/exit visual transition

**Goal:** Create the public-room view without networking.

Requirements:
- Releasing after moving into the Sun enters Sun mode.
- Camera zooms out to show the whole Sun.
- Grid fades away.
- Sun interior becomes dark gray.
- Outside region becomes Sun-yellow.
- Simulated participant dots can be used to test layout.
- Participant dots retain individual pastel colors.
- Dragging outside the Sun can leave.

No actual shared room/networking required yet.

## Phase 7: Visual polish and mobile verification

**Goal:** Refine the movement and transition until it feels right.

Possible items, subject to user approval:
- Fine-tune animation easing/duration.
- Improve touch responsiveness.
- Test edge cases around selecting adjacent dots.
- Test entry/exit transitions.
- Optional haptic feedback if browser/device support is confirmed.

Do not add unrequested visual effects.

## Phase 8: Multiplayer and room state (deferred)

Only begin after the user approves the visual foundation.

Future requirements:
- Shared participant list/positions.
- Sun membership.
- Participant color and initials synchronization.
- Join/leave handling.
- Multiple participants visible in the Sun.

Choose the real-time backend/signaling architecture before implementation.

## Phase 9: Audio and connections (deferred)

Only after multiplayer state is stable:
- WebRTC audio.
- Normal-world 16-unit proximity audio.
- Sun public-room audio.
- Reciprocal tap connections.
- Multiple simultaneous connections.
- Gradient connection lines.
- Per-listener 50%/100% mix rules.
- Subtle muffling for connected voices as heard by everyone else.

## Milestone discipline

At every phase:
1. State the exact goal.
2. Change only what is needed for that goal.
3. Test the result.
4. Report what was tested and what was not.
5. Fix regressions before moving forward.
6. Keep the repository understandable and remove obsolete files only when safe.
