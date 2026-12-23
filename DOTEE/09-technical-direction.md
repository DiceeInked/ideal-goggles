# 09 - Technical Direction and Constraints

## Approved project tools

The user's current development workflow is:
- GitHub for source control and repository storage.
- Vercel for front-end hosting/deployment.

Do not assume another backend, database, signaling provider, or paid service has been approved. Propose and compare options before adding one.

## Current implementation

The active prototype is a lightweight single-page HTML/CSS/JavaScript app using Canvas 2D. It has a working movement and local identity foundation. The Sun has been removed from the active prototype.

Do not rewrite the existing movement system as a side effect of adding audio. Keep visual navigation and world-coordinate logic stable, testable, and independent from audio transport.

## Audio architecture

WebRTC is the leading browser technology candidate for live audio, but it is not a complete application architecture. Before implementation, choose and document:
- Room and participant identity/presence model.
- Signaling transport and service.
- Peer topology and expected room size.
- STUN/TURN and relay fallback.
- Position and connection-state synchronization.
- Per-listener audio routing and gain/filter graph.
- Reconnection, timeout, stale-session, and cleanup behavior.
- Authentication/authorization and basic abuse controls.
- Privacy, data retention, and recurring service costs.

A peer-to-peer full mesh may be acceptable for a small initial experiment but should not be assumed to scale to arbitrary room sizes. Evaluate an SFU or managed media service if expected participant count warrants it.

Vercel can host the front end and suitable serverless endpoints, but do not assume an ordinary short-lived serverless function is a persistent WebSocket/signaling server. Verify the limits and capabilities of any proposed service before choosing it.

## Spatial model

Audio distance must use stable world coordinates:
- Each participant has a synchronized world position.
- Distance is calculated in world units.
- Screen position, camera offset, device pixel ratio, and zoom are presentation details and must not affect audibility.
- Position updates must be timestamped or otherwise handled to avoid stale or jittery audio decisions.

Grid position is discrete in the current movement concept. Preserve this unless the user approves a different position model.

## iPhone Safari

Treat iPhone Safari as a first-class target. Verify:
- User-gesture microphone permission.
- Audio playback unlock/resume behavior.
- AudioContext lifecycle.
- Background/foreground transitions.
- Screen lock and interruption behavior.
- Device switching and route changes where possible.
- Touch interaction while audio is active.
- Memory, CPU, and battery impact.

Do not promise uninterrupted background audio unless verified on the target platform.

## Development standard

Use the implementation repository's root `AGENTS.md` as the detailed engineering protocol. The required process is: understand, plan, implement, test, audit/clean, then deliver. A build or syntax check alone is not a complete browser/device test.

Never claim a feature works merely because its code exists or a deployment succeeds. Clearly distinguish static checks, automated tests, mocked tests, browser tests, deployed tests, and real-device tests.
