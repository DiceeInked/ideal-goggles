# 08 - Connections and Social Interaction

## Current scope

Mutual connections are part of the spatial-audio concept and should be designed for the normal grid world. The Sun-specific visual presentation is parked; do not make it a prerequisite for connection/audio work.

A connection is reciprocal: one participant initiates, and the other participant responds by initiating back. Multiple simultaneous mutual connections are allowed.

## Confirmed connection behavior

- Participant A initiates a connection to participant B.
- A one-sided request is pending until B reciprocates.
- When both have initiated toward each other, the connection is mutual.
- A participant may have more than one mutual connection at once.
- A mutual connection makes the two participants audible to each other at 100% volume in both directions.
- This 100% audio relationship remains active regardless of their world-space distance; it overrides the normal 16-unit proximity cutoff for that pair.
- Unconnected participants continue to follow the normal 50%-within-16-units rule.
- See [Audio Behavior](07-audio-behavior.md) for the audio specification.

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

The pairwise audio rule is settled: mutual connections override distance and provide 100% audio in both directions. The remaining audio policy must define:
- A listener's mix when several connected speakers are active simultaneously.
- How a third-party listener C hears A and B when A-B are connected and C is connected to one, both, or neither of them.
- Whether any third-party reduced-volume or muffling behavior applies in the normal grid. Do not carry over the parked Sun-room rule without confirmation.

Do not implement a simplistic global gain for a connected speaker. Mixing policy is per listener and per remote speaker.
