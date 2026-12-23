# 07 - Audio Behavior

## Status and priority

**Active specification area.** Spatial voice communication is the next major product priority. The current prototype does not yet implement microphone capture, real-time transmission, participant networking, or audio mixing.

## Normal-world proximity audio

The user's confirmed rule is:
- Each participant has a 16-world-unit hearing radius.
- An unconnected participant is audible at 50% volume when their distance is 16 units or less.
- At distances greater than 16 units, an unconnected participant is completely inaudible.
- The threshold is inclusive: exactly 16 units is audible.

Do not replace this with gradual distance fading. The later explicit clarification superseded the earlier broad fading interpretation.

Distance must be calculated from synchronized world-space participant positions, not screen coordinates or CSS pixels. Camera movement and zoom must not change the actual audio distance.

## Mutual connections

A mutual connection overrides the normal proximity limit for the connected pair:
- Each connected participant hears the other at 100% volume.
- This applies in both directions.
- The pair remains audible to each other at 100% even when they are more than 16 world units apart.
- The 16-unit / 50% rule continues to apply to unconnected participants.

A mutual connection is established when both participants have initiated toward each other. Multiple simultaneous mutual connections must be supported.

The following details remain open and must not be silently invented:
- Whether pending requests expire or can be cancelled.
- How an established connection is disconnected.
- How a listener's mix behaves when several connection pairs overlap.
- Whether connecting A-B changes how A and B are mixed for a third listener C who is connected to one of them.
- Whether any third-party muffling or reduced-volume rule applies in the normal grid world. The earlier 50% and muffling behavior was described for the parked Sun/public-room concept and must not be assumed to apply here.
- How a listener's mix is balanced when several connected speakers are active simultaneously.

Audio gain must be applied independently per listener and per remote speaker. Do not apply one participant's connection state as a global gain change for every listener.

## Audio quality and lifecycle requirements

Implementation must account for:
- Explicit, user-initiated microphone permission.
- Clear microphone active/muted state.
- Permission denial and missing-device handling.
- User-gesture requirements for audio playback on iOS Safari.
- AudioContext suspension/resume behavior.
- Device changes and track termination.
- Joining, leaving, reconnecting, and stale participant cleanup.
- Network loss, delayed signaling, and ICE failure.
- No duplicate tracks, feedback loops, or microphone capture continuing after the user leaves.
- Per-listener gain and any future filtering, without applying one user's mix policy globally.

Do not request microphone permission on page load.

## Candidate browser technology

WebRTC is the leading candidate for real-time browser audio. It does not by itself provide room discovery, signaling, authentication, participant presence, or a scalable media topology. Those pieces must be designed separately.

No signaling provider, SFU, TURN provider, backend, or paid service has been approved. Evaluate the complete architecture before implementing production-style audio.

## Audio acceptance tests

Before calling audio complete, test at minimum:
- Two participants can join and hear each other in both directions.
- Microphone permission granted, denied, and unavailable.
- Mute/unmute and leaving fully stop local capture as intended.
- Unconnected audio is 50% at 16 units and inaudible beyond 16.
- Mutually connected participants hear each other at 100% in both directions, including beyond 16 units.
- World-space movement changes unconnected audibility without camera zoom changing it.
- Connection state is mutual and consistent for both participants.
- Multiple simultaneous connections do not break other audio streams.
- Network interruption, reconnect, and participant departure clean up correctly.
- iPhone Safari foreground/background and screen-lock behavior is understood and tested.
- No unexpected autoplay, feedback, duplicate playback, or leaked media resources.

Record which tests were automated, mocked, desktop-browser, deployed, and real-device. Do not treat one category as proof of another.
