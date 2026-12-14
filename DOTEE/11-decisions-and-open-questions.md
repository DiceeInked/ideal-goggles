# 11 - Decisions and Open Questions

This file is the current decision register. Use it to prevent earlier tentative ideas from overriding later explicit corrections.

## Confirmed current decisions

| Topic | Current decision |
|---|---|
| Project name | DOTEE, all caps |
| Primary environment | White 2D plane with evenly spaced light-gray dots |
| Ordinary dot | Small light-gray circle |
| Local committed dot | Twice ordinary diameter |
| Local color | User-selected light pastel color |
| Color control | Simple hue wheel |
| Identifier | Up to three characters displayed on the dot |
| Initial camera | Centered on the local committed dot |
| Navigation | Drag the plane/view |
| Preview target | Grid dot nearest the center of the screen |
| Preview size | Grows to twice ordinary size |
| Preview color | Remains gray; does not take the user's color |
| Selection changes | Old preview shrinks; new preview grows smoothly |
| Commit | Release commits the preview-selected dot |
| Post-release camera | Smoothly centers the committed dot |
| Post-release color | Committed dot adopts the user's pastel color |
| Sun | Huge yellow circle at center of world |
| Sun entry | User can enter; earlier blocking idea was reversed |
| Sun transition | Zoom out to show entire Sun; grid fades |
| Sun interior | Dark gray |
| Outside of Sun in Sun view | Sun-yellow |
| Sun participants | Dots retain individual customized colors |
| Sun public audio | Everyone hears everyone at equal default volume |
| Sun connection request | Tap creates thin gray line |
| Mutual connection | Other participant taps back |
| Connected line | Gradient between the two pastel colors |
| Multiple connections | Allowed simultaneously |
| Connected-pair audio | Pair hears each other at 100% |
| Other listeners | Both connected speakers are at 50% and slightly muffled for everyone else |
| Normal-world unconnected audio | Audible only within 16 units, at 50%; inaudible beyond |
| Immediate development priority | Visual/movement prototype only |
| Current named tools | GitHub and Vercel |

## Explicit corrections / superseded ideas

### Preview dot color
**Old mistaken interpretation:** The preview dot takes the user's pastel color while hovering.

**Current decision:** The preview dot stays gray while it is enlarged. It takes the user's pastel color only after release/commit.

### Entering the Sun
**Earlier tentative idea:** The user cannot physically enter the Sun and movement is constrained around its edge.

**Current decision:** The user can enter the Sun. Releasing after moving into it triggers the zoomed-out public-room view.

### Sun participant colors
**Possible mistaken interpretation:** Participant dots become gray inside the Sun.

**Current decision:** Participants retain their own individual customized pastel colors. The Sun's interior background is dark gray.

### Connected-speaker audio
**Old incomplete interpretation:** Only one direction or one listener's audio changes.

**Current decision:** Both connected participants' voices are reduced to 50% and slightly muffled for everyone else in the room. The connected pair hear each other at 100%.

### Normal-world proximity threshold
**Earlier broad wording:** Unconnected voices fade with distance.

**Current clarification:** An unconnected participant is audible only when at distance 16 units or less, at 50% volume; beyond 16 units the voice is fully inaudible.

## Open questions: visual/movement

1. What is the exact grid spacing in pixels/world units?
2. What is the ordinary dot diameter?
3. Does zooming out make grid dots appear smaller and closer together, or should their screen spacing remain fixed? This was the last question asked before the documentation request and is still unanswered.
4. Is manual zoom available during ordinary navigation, or is zoom only used for the Sun transition?
5. What are the animation durations/easing curves for preview growth/shrink and camera recentering?
6. Should the preview dot display the user's initials while it is gray and uncommitted?
7. Is the grid world truly infinite, or simply large enough to feel continuous?
8. What are the Sun's exact world-space dimensions and entry boundary?
9. What is the exact exit transition from the Sun back to the grid?
10. What participant-dot size should be used inside the Sun?
11. Should haptic ticks be added when the preview selection changes or commits? This was mentioned as desirable if feasible, but is not required.

## Open questions: identity

1. What character set is accepted for the three-character identifier?
2. Is the identifier optional?
3. Should color and initials persist after reload or between devices?
4. What is the default color before customization?

## Open questions: connections/audio

1. Can a pending one-sided gray-line request be cancelled, and how?
2. How does a participant disconnect an established mutual connection?
3. What happens to connections if a participant leaves the Sun?
4. Does a connection persist after re-entry?
5. Does a normal-world mutual connection remain audible at 100% beyond the 16-unit range?
6. How should audio mixing behave when a listener has several simultaneous connections?
7. Does connecting A-B change how A and B are heard by every other participant regardless of whether those other participants are connected to one of them? Current wording says the voices are reduced/muffled for everyone else, but complex overlapping cases need precise rules.

## Open questions: implementation

1. Which rendering approach should be used (Canvas 2D, SVG, DOM, etc.)?
2. Should the first prototype be a single index.html or a small multi-file app?
3. What real-time signaling/backend service will be used when multiplayer begins? GitHub and Vercel are the currently stated tools; no additional platform should be assumed.
4. What is the eventual participant capacity for the Sun?

## How to update this register

When the user makes a new decision:
- Update the relevant specification file.
- Update this register.
- If a decision supersedes an earlier one, record the old idea under the corrections section rather than leaving both as equal current rules.
- Keep unanswered questions open. Do not turn guesses into decisions.
