# 08 - Connections and Social Interaction

## Connection model

A connection inside the Sun is a mutual relationship between two participants. It is established by reciprocal taps, not by a one-sided invitation acceptance dialog.

The user can initiate a connection by tapping another participant's dot. The other participant can then tap the initiator's dot. When both have tapped each other, the connection is active.

Multiple connections are allowed simultaneously.

## Visual states

### No connection
There is no line between the two participants.

### One-sided request
When participant A taps participant B:
- A thin gray line appears between their dots.
- The line represents a pending, one-sided connection.
- B is able to tap A back.

The gray line is not yet a mutual connection.

### Mutual connection
When B taps A back:
- The connection becomes mutual.
- The line changes from gray to a gradient.
- The gradient fades from A's pastel dot color to B's pastel dot color.
- The line visually identifies the pair as connected.

The gradient endpoints should correspond to the two participants' individual colors. Exact gradient direction/orientation can be determined during implementation.

## Multiple connections

A participant can connect with multiple people. The interface must support more than one active connection at a time.

Examples:
- A connects to B.
- A also connects to C.
- B and C may also connect to each other.
- Each mutual relationship is represented by its own gradient line.

Do not restrict the system to a single selected contact or a single active line.

## Audio consequences

A mutual connection changes the audio experience:
- The connected pair hear each other at 100%.
- For everyone else, both connected participants' voices are reduced to 50% and slightly muffled.
- This is reciprocal and applies to both voices.
- The muffling is subtle enough that other room members can still partly understand the conversation.

The audio behavior is described in more detail in [Audio Behavior](07-audio-behavior.md).

## No extra interaction UI specified

The intended interaction is direct tapping on participant dots. No accept/reject modal, call button, contact list, or separate connection menu has been specified.

The gray line itself communicates that a tap has been made and the reciprocal tap is still needed. The gradient line communicates that the connection is mutual.

## Open interaction questions

- Does tapping your own dot or tapping an already connected dot have any special behavior?
- Can either participant cancel a pending one-sided request?
- Can either participant disconnect an established mutual connection, and if so, how?
- Does a connection persist if one participant leaves and re-enters the Sun?
- What happens if one participant leaves while a one-sided request or mutual connection exists?

Do not invent these behaviors before they are discussed.
