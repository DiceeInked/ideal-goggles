# DOTEE

A spatial audio-chat concept built around a shared, navigable field of dots and a central public space called the Sun.

**Status:** Specification and visual-design stage. The immediate implementation target is a visual/movement prototype. Multiplayer networking and audio are deliberately deferred.

## Documentation map

- [01 - Project overview](01-project-overview.md)
- [02 - Visual language](02-visual-language.md)
- [03 - World and dot grid](03-world-and-dot-grid.md)
- [04 - Movement and selection](04-movement-and-selection.md)
- [05 - Player identity](05-player-identity.md)
- [06 - The Sun](06-the-sun.md)
- [07 - Audio behavior](07-audio-behavior.md)
- [08 - Connections](08-connections.md)
- [09 - Technical direction](09-technical-direction.md)
- [10 - Development roadmap](10-roadmap.md)
- [11 - Decisions and open questions](11-decisions-and-open-questions.md)
- [12 - Discussion history](12-discussion-history.md)

## Core idea

DOTEE is not built around conventional video tiles or walking avatars. Its primary world is a clean white two-dimensional plane populated by a regular grid of light-gray dots. Each dot represents a possible position. A participant is represented by one dot, enlarged to twice the ordinary dot size and colored with a user-selected pastel color.

The user navigates by dragging the plane. The dot nearest the center of the screen becomes preview-selected: it grows to the participant-dot size but remains gray. Only when the user releases does the selected position become the user's committed position and take on their personal color. The camera then smoothly centers that position.

At the center of the world is a very large yellow circle called **the Sun**. Entering the Sun and releasing transitions into a zoomed-out public-room view. Participants inside the Sun remain visible as individually colored dots. Inside the Sun, everyone can hear the room by default; participants can also establish mutual connections by tapping each other's dots.

## Immediate scope

The first build is **not** an audio app yet. It is a movement and visual prototype.

The first prototype should focus on:
1. White background and evenly spaced light-gray dot grid.
2. One local participant dot, initially centered.
3. Color and up-to-three-character identity customization.
4. Dragging and center-based dot preview selection.
5. Smooth shrinking/growing transitions between previewed dots.
6. Release-to-commit behavior and smooth camera recentering.
7. The Sun's visual presence and entry/exit transition after basic movement feels correct.

Do not add microphone capture, WebRTC, audio mixing, real participant networking, or a full server in the first milestone.

## Project constraints

- Documentation repository: DiceeInked/ideal-goggles.
- Documentation folder: DOTEE/.
- Project name spelling: DOTEE, all caps.
- Current development workflow preference: GitHub and Vercel. Do not assume additional backend platforms have been approved.
- The first prototype should be mobile-friendly and testable on the user's iPhone.
- Work in small, verifiable milestones. Be explicit about what has and has not been tested.
- Keep the implementation understandable. Avoid large speculative rebuilds.

## Status vocabulary

- **Specified:** directly described or confirmed by the user.
- **Deferred:** part of the eventual concept but intentionally not part of the first prototype.
- **Open:** not decided yet; do not silently invent a final answer.
- **Historical:** an earlier idea or interpretation that has since been corrected or superseded.

When notes differ, the current source of truth is [Decisions and Open Questions](11-decisions-and-open-questions.md).
