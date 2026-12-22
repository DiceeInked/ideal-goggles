# Boot Sequence and Onboarding

## Design goal

The opening should feel like operating an unfamiliar, retro scientific instrument made by the fictional company Crazy Cat Creations. The initial interface is monochrome, pixelated, and deliberately utilitarian. It should look like a physical device interface rather than a conventional modern game menu.

The tutorial teaches the player how to operate the instrument and establish the connection. The visual transformation is part of the story: the retro interface is the device's startup/connection layer, and the vivid particle world appears only after the connection succeeds.

## Powered-off device presentation

Before each startup tutorial or ritual, show the device powered off with a black screen. Present it as an object the player can rotate. The player can inspect the back, which includes fictional model numbers, technical specifications, and other manufacturer details, or tap the device to start it. Exact model numbers and specification text are not yet decided.

## First-time onboarding

The first-time sequence should be guided and playful, with satisfying haptic feedback on supported interactions.

### 1. Initial instrument display

- Show a monochrome, retro, pixelated instrument UI.
- Include a small fictional company identity: **Crazy Cat Creations**, with a cat logo.
- The display should resemble a scientific device with controls, labels, readouts, and a central viewing area.
- The interface is intentionally restrained before connection: no full-color dimensional world yet.

### 2. Camera scan tutorial

- Prompt the player to press a button in the bottom-left area.
- The display switches to a pixelated/retro treatment of the phone's live camera feed.
- The player is invited to look around and walk around a little while the area is scanned.
- As scanning proceeds, the camera view becomes more stable while retaining its retro pixelated treatment.
- Prompt the player to press the same button again to stop/confirm and disable the camera view.

Implementation note: camera access requires an explicit permission request. The tutorial must explain why it is requested before presenting the system permission dialog. Camera use must be optional or gracefully handled if permission is declined. Do not imply that the camera can identify or scan objects beyond what is actually implemented.

### 3. Three calibration levers

- Present three switches/levers along the bottom of the interface.
- Ask the player to flick each one.
- Each completed lever action should trigger a satisfying haptic response and a small visual refinement: the pixelation reduces slightly.
- The device displays fictional technical status messages as each stage completes, such as calibration, sensor synchronization, or rendering preparation.
- The terminology is atmospheric science fiction, not real scientific claims.

### 4. Main wheel interaction

- Present a wheel on the left side.
- The player taps or operates it.
- The device initially responds with playful feedback along the lines of: “Come on, that was weak. Go do it more.”
- The player must operate it repeatedly, with the requested pace increasing.
- This is the stage where relevant permission prompts can appear, after clear explanations. The exact permission list depends on the implemented features and should be requested only when needed.
- Haptics and UI feedback should respond to each successful interaction.

The wheel interaction was described as the first of the physical-control calibration actions, before the bottom-left camera button and three levers in the overall tutorial ordering. The final tutorial flow should therefore introduce the wheel first, then the camera scan, then the three levers, then the small log switch and final start button.

### 5. Small log switch and concealed control panel

- Place a smaller switch to the left of the central screen area.
- The player drags it all the way upward.
- As the switch moves, a rounded-corner square panel at the top of the screen lowers and slides out of the way.
- This reveals that the top section was not a flat graphic: it conceals a button beneath it.
- The Crazy Cat Creations logo area is displaced as part of this physical-looking mechanism.
- The panel movement should be smooth and visibly tied to the player's drag progress.

### 6. Final start button

- Once the concealed button is revealed, show a large tutorial arrow and a prompt to press it.
- Pressing it begins the connection sequence.
- The tutorial may playfully protest if the player skips ahead, but it must not block the action. Example tone: “Wait, no! Don't do that yet. Come on, you liked the tutorial.”
- The first successful startup proceeds into the transformation sequence.

## Connection transformation

1. Show a simple, smooth loading indicator in the same pixelated visual style as the instrument.
2. Introduce small glitches. The pixelation begins to break down and the display becomes progressively less pixelated.
3. Show fictional technical loading/status information as appropriate.
4. The device UI itself begins to glitch.
5. A stronger glitch transition occurs and the screen goes black.
6. The unusual loading symbol returns, now formed from particles/dots.
7. Reveal the player's newly configured personal planet/home environment in full color, with smooth, unpixelated particle rendering.
8. The game is now connected and the main dimensional exploration experience begins.

The transformation should feel like the player has crossed from the instrument's local diagnostic interface into a view of the other dimension. The world should appear to extend beyond the little instrument screen rather than remain trapped inside a retro camera frame. Once fully booted, the interface is a full-screen scanner-like view of The Realm, not an interface that still looks like a physical science gadget.

## Returning players

- The tutorial and initial planet setup should not repeat after completion.
- Every app launch should present a short startup ritual.
- The player can repeat the full lever/wheel-style interaction if desired, but should be able to use the small log switch and revealed start button to boot quickly.
- The concealed panel should animate every time: dragging the switch moves the panel down and out of the way, revealing the button.
- The app may play a brief playful line if the player skips the longer ritual. The line should never delay or prevent startup.
- Preserve the player's planet customization and progress between launches.

## Mystery and optional Easter eggs

Mystery details are confined to the startup/loading screen. Tiny visual details and optional Easter eggs may be discovered by doing certain things out of order. There is no mystery layer during ordinary gameplay.

## Optional recurring dialogue / ARG idea

There may be optional dialogue for players who repeatedly choose to run the full startup sequence rather than using the quick route. Keep any such details confined to startup and avoid direct copying of another work.

This could become a lightweight ARG-like layer: unusual comments, rare dialogue, or subtle hints that reward curiosity. It is not required for the first prototype.

## Haptics and accessibility

- Use short, consistent haptic feedback for button presses, lever flicks, wheel interactions, and successful state changes where hardware supports it.
- Haptics should reinforce the action, not become noisy or compulsory.
- Provide a way to reduce or disable haptics.
- All controls need clear visual states and accessible labels.
- Do not require fast or strenuous physical movement to complete calibration; provide an accessible alternative or adjustable interaction threshold.