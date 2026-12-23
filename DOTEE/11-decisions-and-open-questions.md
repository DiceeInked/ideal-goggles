# 11 - Decisions and Open Questions

This is the current decision register. Latest explicit user direction supersedes older project plans.

## Confirmed current decisions

| Topic | Current decision |
|---|---|
| Project name | DOTEE, all caps |
| Core experience | Spatial voice chat represented by dots on a navigable 2D plane |
| Immediate priority | Real-time audio communication and spatial audio |
| Current visual foundation | White 2D plane with evenly spaced light-gray dots |
| Local committed dot | Four times ordinary dot radius in current implementation |
| Local color | User-selected color |
| Identifier | Up to three characters |
| Navigation | Drag the plane/view |
| Preview target | Grid dot nearest the center of the screen |
| Preview color | Gray during drag; takes user color only after release/commit |
| Commit | Release commits the preview-selected grid point |
| Normal-world unconnected audio | 50% volume at distance ≤16 world units |
| Beyond unconnected range | Inaudible at distance >16 world units |
| Threshold | Exactly 16 units is within range |
| Mutual connection audio | 100% volume in both directions, regardless of distance |
| Connection range override | A mutual connection overrides the 16-unit cutoff for that connected pair only |
| Multiple connections | Must be supported |
| Sun | Parked; removed from active prototype for now |
| Video calling | Not currently specified |
| Current approved tools | GitHub and Vercel |
| Browser priority | iPhone Safari must be tested |

## Superseded or parked ideas

### Sun/public room

The Sun was previously a central yellow landmark and public room with a zoom transition and shared-room audio. The user has now asked to remove it for the time being and focus on audio communication. It is parked, not permanently deleted from project history.

### Immediate development priority

Older roadmap versions prioritized completing all movement and Sun visuals before audio. The current priority is audio-first, while preserving the already working movement foundation.

### Preview dot color

The preview dot stays gray while enlarged during dragging. It adopts the user's color only after release/commit.

### Normal-world proximity threshold

For unconnected participants, the current rule is a strict 16-unit cutoff: 50% volume at or inside 16 units, zero beyond. Do not use gradual distance fading unless the user changes the rule.

### Mutual connection range

An earlier open question asked whether mutual connections should override the 16-unit range. The user confirmed that they should: connected participants hear each other at 100% in both directions even when farther than 16 units apart. This is a pair-specific override; it does not change the rules for unconnected participants.

## Open questions: audio and connections

1. Can a pending one-sided request be cancelled? How?
2. How does either participant disconnect an established mutual connection?
3. Do pending requests or mutual connections expire?
4. What happens to connections when a participant leaves or reconnects?
5. How should audio be mixed for a listener who has multiple simultaneous connections?
6. If A-B are connected, how does listener C hear A and B when C is connected to A, B, both, or neither?
7. Should third-party listeners hear connected speakers at reduced volume or with muffling in the normal grid? The earlier rule was part of the parked Sun/public-room concept and is not automatically active.
8. Should connection lines be displayed in the normal grid world, and if so, how?
9. What is the expected initial maximum number of participants in one room?

## Open questions: architecture

1. Which signaling/room service is acceptable?
2. Is a small peer-to-peer proof sufficient initially, or is a managed SFU/media service needed from the start?
3. What TURN provider/relay strategy is acceptable, including recurring costs?
4. What session identity/authentication model is needed for the first real test?
5. What privacy and retention rules should apply to participant metadata and any diagnostic data?

WebRTC is the leading browser media candidate, but no complete backend or signaling architecture has been approved. Do not add services or incur costs without approval.

## Open questions: visual and identity

Older movement questions remain recorded in the movement/identity specifications. Do not let them block audio architecture unless a decision materially affects the spatial coordinate model or audio experience.

## How to update this register

When the user makes a new decision:
- Update the relevant specification.
- Update this register.
- Mark the old decision as superseded rather than leaving contradictory rules.
- Keep unanswered questions open.
- Do not convert an implementation guess into a confirmed product decision.
