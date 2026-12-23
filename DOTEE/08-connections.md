# 08 - Connections and Social Interaction

## Current scope

Mutual connections are part of the spatial-audio concept and should be designed for the normal grid world. The Sun-specific visual presentation is parked; do not make it a prerequisite for connection/audio work.

A connection is reciprocal: one participant initiates, and the other participant responds by initiating back. Multiple simultaneous mutual connections are allowed.

## Confirmed concept

- Participant A initiates a connection to participant B.
- A one-sided request is pending until B reciprocates.
- When both have initiated toward each other, the connection is mutual.
- A participant may have more than one mutual connection at once.
- A mutual connection changes the audio experience; see [Audio Behavior](07-audio-behavior.md).

## Visual representation

The earlier visual concept used:
- No line when there is no connection.
- A thin gray line for a one-sided request.
- A gradient line between the participants' pastel colors for a mutual connection.

This visual treatment was originally specified in the Sun/public-room context. Whether and how to display these lines in the normal grid is not yet confirmed. Do not add connection lines or new connection UI without resolving the intended interaction in the current interface.

## Open interaction rules

Ask before implementing behavior for:
- Tapping one's own dot.
- Tapping a dot with an existing pending or mutual connection.
- Cancelling a pending request.
- Disconnecting an established mutual connection.
- Request expiration and offline participants.
- Whether a connection persists after leaving/rejoining.
- How a participant is notified of an incoming request without adding unwanted UI.

## Audio consequences still requiring confirmation

The audio policy must define how connection status affects:
- Audibility outside the normal 16-unit range.
- Both directions of the connected pair.
- A listener connected to one or both speakers in overlapping connection pairs.
- Third-party listeners who are connected to only one member of another connected pair.

Do not implement a simplistic global gain for a connected speaker. Mixing policy is per listener and per remote speaker.
