# 06 - The Sun: Public Shared Room

## What the Sun is

The Sun is a very large yellow dot/circle at the center of the normal grid world.

It is a special place and the public shared room. Entering the Sun is how a participant joins the server/public room in the eventual multiplayer version.

The Sun is a visual landmark in the grid world and a transition into a different camera/view mode.

## Entering the Sun

The user navigates their participant position into the Sun using the same drag-to-select and release-to-commit movement system.

The user explicitly changed an earlier idea: **the user can enter the Sun.** Do not block movement at the Sun boundary.

When the user moves their body/committed position into the Sun and releases:
1. The user enters the Sun/public-room mode.
2. The camera zooms out so the entire Sun is visible.
3. The ordinary dot grid fades away.
4. The participants inside the Sun become visible.
5. The Sun interior becomes dark gray.
6. The area outside the Sun takes on the Sun's color (yellow).

The transition should communicate that the participant has entered a distinct shared space.

## Appearance inside the Sun

- The Sun's interior is dark gray.
- The region outside the Sun is yellow, matching the Sun's color.
- The normal dot grid fades away.
- Every participant inside the Sun is represented by a dot.
- Each participant dot retains that participant's individually customized pastel color.
- Do not recolor every participant to the same gray.

The exact participant-dot size in the Sun view has not yet been specified. The normal-world local dot is twice the ordinary grid-dot size, but the public-room scale should be designed and tested rather than assumed.

## Public-room audio (eventual feature)

Inside the Sun, everyone can hear everyone else at the same default volume.

This is the public room's baseline audio behavior. It differs from the proximity-audio behavior in the normal world.

Audio is deferred from the first prototype. The first implementation should only establish the visual transition and participant-dot representation, using simulated participants if needed.

## Leaving the Sun

While inside the Sun, the participant can drag outside the Sun to leave.

The user explicitly described being able to drag back outside the Sun. The exact exit commit/transition details should mirror the same clear interaction language, but the final camera behavior and return animation have not yet been specified in full.

Do not make the Sun a one-way portal.

## Social connections inside the Sun

Participants can tap other participant dots:
- First tap creates a thin gray line between the two participants, indicating that one participant has initiated a connection.
- The other participant can tap back.
- Once both have tapped each other, the line becomes a gradient fading between their two pastel colors.
- Multiple connections can be active simultaneously.

See [Connections](08-connections.md) and [Audio Behavior](07-audio-behavior.md) for the full eventual interaction/audio rules.

## Unresolved Sun details

Not yet specified:
- Exact Sun radius/diameter in world units.
- Exact entry threshold and whether the committed point needs to be strictly inside the circle or may be on its boundary.
- Exact zoom level and animation duration.
- Whether the user can pan/zoom freely while inside the Sun.
- Exact participant-dot size and collision/overlap behavior in the Sun.
- Maximum participant count.
- Exact exit transition and camera return behavior.
