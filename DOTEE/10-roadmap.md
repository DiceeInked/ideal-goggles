# 10 - Development Roadmap

## Guiding rule

The movement foundation already exists and appears to be working in the user's current testing. Preserve it. The next product priority is spatial voice communication. Work should be fully specified, implemented, tested, audited, and cleaned before presenting a finished result.

## Phase 0: Current direction and repository preparation

**Goal:** Make the active scope unambiguous.

- Remove the Sun from the active prototype.
- Preserve the Sun concept as parked documentation.
- Establish repository-level agent instructions.
- Align README, audio specification, technical direction, and decision register.
- Record the current implementation and testing baseline.

## Phase 1: Audio requirements and architecture decision

**Goal:** Resolve decisions that would otherwise cause expensive rework.

Deliverables:
- Precise connection lifecycle and cancellation/disconnect behavior.
- Deterministic rules for overlapping connections and per-listener mixes.
- Expected initial participant capacity.
- Comparison of signaling/room services and media topology.
- STUN/TURN and relay strategy.
- Cost, privacy, reliability, and iPhone Safari evaluation.
- Acceptance-test plan.

Confirmed audio rules to carry into the architecture:
- Unconnected participants are audible at 50% volume at distances ≤16 world units and inaudible beyond 16.
- A mutual connection overrides that cutoff symmetrically: the connected pair hears each other at 100% regardless of distance.

Do not start substantial network/audio implementation until material architecture decisions are approved.

## Phase 2: Real-time participant presence

**Goal:** Establish reliable shared participant state without yet claiming audio is complete.

Potential deliverables, subject to architecture approval:
- Room join/leave.
- Stable participant identity for a session.
- Synchronization of world positions, color, and initials.
- Disconnect/reconnect and stale-participant cleanup.
- Tests with multiple browser instances.

## Phase 3: Two-participant audio proof

**Goal:** Verify the complete audio path with the smallest useful participant count.

Acceptance:
- Explicit microphone permission.
- Two-way audio between two independent clients.
- Mute/unmute and leave cleanup.
- Reliable signaling and reconnect behavior.
- iPhone Safari playback and permission tests.
- No duplicate streams or persistent capture after leaving.

## Phase 4: Spatial audio rules

**Goal:** Apply the agreed proximity and mutual-connection model.

Acceptance:
- Unconnected audio at 50% at distances ≤16 world units.
- Unconnected audio inaudible at distances >16 units.
- Mutually connected participants hear each other at 100% in both directions, regardless of distance.
- Camera movement and zoom do not affect world-space audio distance.
- Gain is applied independently for each listener and remote participant.
- Edge cases and position-update latency are tested.

## Phase 5: Mutual connections and advanced mixing

**Goal:** Add reciprocal connection state and complete the remaining mix behavior.

Only begin advanced mixing/UI work after the remaining open rules in [07 - Audio Behavior](07-audio-behavior.md) and [08 - Connections](08-connections.md) are resolved.

Acceptance:
- Mutual connection lifecycle behaves consistently.
- Multiple simultaneous connections work.
- Per-listener mixes match the approved rules.
- Disconnect, participant departure, and reconnect cases are covered.

## Phase 6: Final polish and release readiness

- Review usability and status feedback.
- Check iPhone Safari and desktop browsers.
- Profile CPU, memory, network, and battery impact.
- Review privacy and microphone lifecycle.
- Remove dead code and temporary assets.
- Update documentation and final test report.
- Use a preview deployment before any production release.

## Parked feature: The Sun

The Sun/public-room visual concept is not on the active roadmap. It may be reconsidered only after an explicit user request and a review of how its public-room audio model fits the implemented spatial-audio architecture.

## Milestone completion discipline

A milestone is not done until:
1. Requirements and acceptance criteria are clear.
2. The implementation is complete for that scope.
3. Relevant tests pass.
4. Regressions are checked.
5. Bugs found during audit are fixed and retested.
6. Documentation matches the result.
7. Remaining limitations are stated accurately.
