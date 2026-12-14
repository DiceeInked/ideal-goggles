# 07 - Audio Behavior (Deferred)

> This file records the intended eventual audio behavior. None of this is required for the first movement/visual prototype.

## Two audio contexts

DOTEE has two distinct audio contexts:

1. **Normal grid world:** unconnected participants are audible only within a 16-unit radius. A tap-based mutual connection can raise connected audio to full volume.
2. **Inside the Sun:** everyone can hear the public room at the same default volume. Mutual connections create a private clarity priority between connected participants while reducing/muffling their voices for everyone else.

Do not collapse these into one rule. The Sun is a special shared room with its own default audio behavior.

## Normal world: proximity audio

The user's clarification establishes the following rule:

- Each participant has a 16-unit hearing radius.
- An unconnected participant can be heard only when they are 16 units away or less.
- Within that radius, the unconnected voice is at 50% volume.
- Beyond 16 units, that participant is inaudible (zero volume).
- Tapping the other participant's dot establishes a mutual connection.
- A connected participant's voice is heard at 100% volume.

The 16-unit threshold is inclusive: exactly 16 units is within hearing range.

The earlier broad concept included volume fading with distance. The later explicit clarification says the unconnected voice is at 50% within the 16-unit circle and completely inaudible outside it. Treat the later, explicit rule as the current specification unless the user revises it.

The exact behavior of connected participants at distances beyond 16 units has not been fully specified in the latest clarification. The initial concept suggests a connection may make the participant audible at full volume, but this should be confirmed before implementation.

## Inside the Sun: public-room audio

Inside the Sun:
- Everyone can hear everyone else.
- Everyone starts at the same default room volume.
- The public-room baseline does not depend on the normal world's 16-unit proximity radius.

## Inside the Sun: connected-participant mix

When two participants establish a mutual connection:
- The two connected participants hear each other at 100% volume.
- For everyone else in the room, each connected participant's voice is lowered to 50%.
- For everyone else in the room, each connected participant's voice also receives a slight muffling effect.
- The muffling is intentionally subtle: it should make those voices less prominent/harder to understand, but still possible to make out.
- This treatment applies to both connected participants' voices. It is not one-way and is not merely a local adjustment on the person who initiated the connection.

The effect is about how the room mix is heard by other listeners. The connected speakers' voices are de-emphasized for other listeners while the connected pair hears each other clearly.

## Multiple connections

A participant can have multiple simultaneous mutual connections.

Do not impose a one-connection-only rule. A participant may connect with multiple people, and multiple connection lines may be visible at once.

The exact audio mixing behavior for a listener who belongs to multiple overlapping connection pairs has not yet been detailed. Preserve the stated principles and ask before making complicated priority/mixing assumptions.

## Technical audio implementation

The likely browser technology for real-time audio is WebRTC, but the actual architecture has not been selected or tested. WebRTC is a future implementation consideration, not a commitment to a particular signaling provider or server architecture.

The first visual milestone must not request microphone permissions or attempt audio transmission.
