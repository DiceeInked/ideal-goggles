# 09 - Technical Direction and Constraints

## Current project tools

The user's stated current development workflow is:
- GitHub for source control and repository storage.
- Vercel for hosting/deployment.

Do not assume that Supabase or another hosted backend has been approved. A persistent real-time server/signaling solution may eventually be required, but it must be discussed before adding a new service.

## First prototype scope

The first prototype is a visual/movement experiment, not the complete calling application.

It should be possible to open and test on the user's iPhone.

A simple single-file index.html was suggested as a possible starting point to keep the first experiment easy to understand and inspect. This is a proposal, not yet a permanent architecture decision.

Avoid building the full backend before the movement mechanic is validated.

## World coordinates and rendering

The movement implementation should distinguish:
- World/grid coordinates.
- Camera position/offset.
- Screen center.
- Nearest grid point to screen center.
- Preview-selected grid point.
- Committed participant position.

The implementation should not treat the player's colored dot as a free-floating cursor that can stop between grid points. A committed position corresponds to a grid point.

The grid can be rendered efficiently from the visible region, but the visual behavior should preserve the impression of a broad, continuous dot plane.

The exact rendering approach (Canvas 2D, SVG, DOM, or another method) has not been selected.

## Mobile input

The first prototype should work with touch dragging on iPhone. Pointer/touch handling should avoid accidental page scrolling, text selection, or browser gestures interfering with the navigation interaction.

The exact zoom gestures and whether pinch-to-zoom is supported remain open.

## Future multiplayer architecture

The eventual application needs shared participant identities and positions, plus a shared public room inside the Sun.

Real-time synchronization will be required for:
- Participant joining/leaving.
- Participant position updates.
- Participant colors and short identifiers.
- Sun membership.
- Connection-request state.
- Mutual connection state.

The exact backend, database, signaling server, hosting arrangement, and scaling strategy are not decided.

Vercel can host the front-end, but persistent real-time signaling and room coordination must be architected deliberately. Do not assume a standard short-lived serverless request is equivalent to a persistent signaling service.

## Future audio technology

WebRTC is a likely browser technology for real-time microphone audio. It has not yet been implemented or tested for DOTEE.

Future work will need to address:
- Microphone permission and capture.
- Connection/signaling establishment.
- Audio routing/mixing.
- Per-listener volume behavior.
- Subtle muffling/filtering for selected voices.
- Mobile browser audio lifecycle and permissions.
- User privacy and clear microphone state.

None of this belongs in the first movement prototype.

## Development and verification standards

The user prefers:
- Incremental, testable milestones.
- Claims grounded in actual tests.
- Clear identification of assumptions and unknowns.
- Avoidance of large speculative rebuilds.
- Cleanup of obsolete/unused files when appropriate.
- Testing on the actual iPhone before declaring mobile behavior successful.

Do not claim that a feature works merely because code was written or a deployment succeeded. Distinguish implementation, deployment, and user-tested success.
