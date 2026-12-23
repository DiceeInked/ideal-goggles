# DOTEE

A spatial voice-chat environment built around a navigable two-dimensional field of participant dots.

**Current direction:** audio-first. The existing dot-grid movement and local identity prototype is the visual foundation. The next major product work is real-time voice communication, participant synchronization, and spatial audio behavior.

## Documentation map

- [01 - Project overview](01-project-overview.md)
- [02 - Visual language](02-visual-language.md)
- [03 - World and dot grid](03-world-and-dot-grid.md)
- [04 - Movement and selection](04-movement-and-selection.md)
- [05 - Player identity](05-player-identity.md)
- [06 - The Sun (parked)](06-the-sun.md)
- [07 - Audio behavior](07-audio-behavior.md)
- [08 - Connections](08-connections.md)
- [09 - Technical direction](09-technical-direction.md)
- [10 - Development roadmap](10-roadmap.md)
- [11 - Decisions and open questions](11-decisions-and-open-questions.md)
- [12 - Discussion history](12-discussion-history.md)

## Current active experience

- White background and evenly spaced light-gray dots.
- Local participant position initially centered.
- Local dot is four times the ordinary dot radius in the current implementation.
- User-selected dot color and up to three initials.
- Drag navigation with center-based preview selection.
- Preview remains gray until release; release commits and recenters.

The Sun is removed from the active prototype for now. Its concept remains documented as deferred history and is not part of the current build.

## Audio-first behavior already specified

- Normal-world spatial voice communication is the immediate product priority.
- An unconnected participant is audible at 50% volume at distances up to and including 16 world units.
- An unconnected participant is inaudible beyond 16 world units.
- A mutual connection makes the connected pair audible to each other at 100% volume in both directions, regardless of distance.
- Multiple simultaneous connections must be supported.
- Video calling is not currently specified.

The rules for third-party listeners when connection pairs overlap, connection lifecycle, and normal-grid connection visuals remain open. Do not invent them.

## Project constraints

- Current approved tools: GitHub and Vercel.
- Keep iPhone Safari a first-class target.
- WebRTC is the leading browser media candidate, not a selected end-to-end architecture.
- The signaling/room service, relay strategy, and participant capacity must be evaluated before implementation.
- Do not add a backend provider, database, or paid service without explicit approval.
- Make complete, testable, documented changes rather than repeatedly exposing unfinished drafts.

See [09 - Technical Direction](09-technical-direction.md), [10 - Development Roadmap](10-roadmap.md), and the implementation repository's root `AGENTS.md` for engineering requirements.

## Status vocabulary

- **Confirmed:** directly stated or explicitly approved by the user.
- **Active:** part of the current implementation priority.
- **Parked:** intentionally excluded for now; retain its documentation but do not implement it.
- **Deferred:** intended for later, after prerequisites are met.
- **Open:** not decided; ask before making a consequential choice.
- **Historical:** an earlier idea superseded by a later decision.
