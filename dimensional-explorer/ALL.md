<!-- Source: README.md -->

# Super Awesome Science

A working documentation hub for an iPhone-based dimensional exploration game, currently titled **Super Awesome Science**.

The player is an ordinary person using technology published by the fictional science company Crazy Cat Creations. Installed as a phone app, it gives the player access to another dimension called **The Realm**. The phone is not a remote control for a spaceship: the player's real-world movement is translated into exploration in The Realm.

## Start here

**Claude and other coding assistants: read [START-HERE.md](START-HERE.md) first before changing or creating any project files.** It explains the project instructions, the current development stage, and the planned Alpha updates. Then read the linked design documents relevant to the task. Do not jump ahead to later features.

## Documents

- [Start here and update roadmap](START-HERE.md): mandatory starting point for coding assistants; version scope and implementation rules.
- [Core concept](CORE-CONCEPT.md): premise, player role, and experience pillars.
- [Boot sequence and onboarding](BOOT-SEQUENCE.md): the retro scientific-device interface, tutorial, startup ritual, and transition.
- [Visual and particle system](VISUAL-PARTICLE-SYSTEM.md): particle rendering, world appearance, and objects.
- [Motion and exploration](MOTION-EXPLORATION.md): translating real-world movement into virtual exploration.
- [Prototype scope](PROTOTYPE-SCOPE.md): first playable milestone and exclusions.
- [Long-term gameplay](LONG-TERM-GAMEPLAY.md): personal planetary environment, resources, creatures, and society.
- [Technical direction](TECHNICAL-DIRECTION.md): Xogot/Godot direction, iPhone constraints, and implementation considerations.

## Status and terminology

This is a concept and design reference, not a complete implementation specification. Confirmed ideas are requirements; unresolved choices remain open questions. The working title is **Super Awesome Science**, the other dimension is **The Realm**, and **Crazy Cat Creations** is the fictional science company and device manufacturer.

The initial development updates are deliberately small. **Update Alpha 1** establishes a motion-responsive particle field. **Update Alpha 2** introduces pre-formed objects, beginning with asteroids. Do not implement later features prematurely.

The first playable stages are much smaller than the eventual game: a movement-responsive particle field, followed by pre-formed objects.

---

<!-- Source: CORE-CONCEPT.md -->

# Core Concept

## High concept

**Super Awesome Science** is a mobile exploration game in which an ordinary person uses technology from the fictional science company **Crazy Cat Creations** to access another dimension called **The Realm**. Access is published through an app installed on the player's phone.

The phone is the scientific instrument and the player's window into The Realm. The player physically moves in the real world, and the phone translates that movement into exploration in the other dimension. The player does not pilot a spaceship.

## Fictional premise

The connected dimension is comparatively young and underdeveloped. In the fiction, it has been developing for roughly three years, while our world has existed for thousands of years. This is intentionally science fiction, not a claim about real physics or cosmology.

The initial experience frames the connection as a scientific discovery. The player operates an unfamiliar device interface, establishes a connection, and sees the retro startup interface transform into a full-screen view of The Realm.

## Player role

The player is an ordinary person exploring The Realm through the phone. Physical movement in the real world provides the input for virtual exploration.

The game does not require one-to-one geographic realism. A mile travelled in reality does not need to equal a mile in the game. The translation should feel coherent and comfortable, rather than scientifically exact.

## Experience pillars

1. **An accessible scientific technology.** Crazy Cat Creations has published access to the technology through a phone app.
2. **Physical exploration matters.** Real-world movement is translated into exploration in The Realm.
3. **A continuous particle environment.** Dots form the background field, which extends beyond the screen and responds collectively to movement.
4. **Atmosphere through biomes.** Different areas can replace the ordinary indigo palette with distinct colors and environmental effects.
5. **Smoothness is a core feature.** Motion and interface interactions should feel deliberate and polished.
6. **Discovery before complexity.** The first prototype proves movement and the visual environment before later gameplay systems are introduced.

## Product boundaries

- This is a native iPhone app/game direction, not a conventional browser game.
- The first prototype should be built in Xogot/Godot if the required iOS sensor and distribution workflow proves viable.
- TestFlight is the intended beta distribution route once an iOS build pipeline and the required Apple developer membership are available.
- The game is intended for safe use by a passenger or someone walking in a safe environment, never for interaction while driving.

## Open questions

- The invented, long scientific-sounding term for the player's personal planetary/home environment.
- Exact movement-to-world mapping and comfort settings.
- Minimum supported iPhone and iOS versions.
- Sensor implementation and permission details.
- Exact biome designs and transitions.
- Whether scanning uses live camera imagery only as a tutorial effect, or later becomes a recurring gameplay feature.

---

<!-- Source: BOOT-SEQUENCE.md -->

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

---

<!-- Source: VISUAL-PARTICLE-SYSTEM.md -->

# Visual and Particle System

## Visual direction

The Realm is primarily a 2D environment with some sense of depth. Its particle field extends infinitely beyond the screen, creating the impression of a continuous world rather than a bounded play area.

The ordinary environment uses:
- A dark indigo background.
- Dots in a slightly lighter, still-dark indigo so they remain visible.

Do not specify a gradient treatment yet. The exact gradient and glow approach remains undecided.

## Biomes and atmosphere

Different areas of The Realm can have distinct biomes and atmospheres. Depending on the area, environmental effects may include fog, faint light, and other subtle effects.

Each biome may use its own palette and effects. When the player enters a biome, its color scheme replaces the ordinary indigo background and particle colors. The normal indigo palette should not remain as an additional fixed layer unless a later design decision explicitly calls for it.

## Background particle behavior

The background particle field does not wander or animate autonomously.

- When the player is stationary, the field remains still.
- When the player moves in the real world, the field responds collectively to that movement.
- The intended impression is that the player is travelling through the field, rather than that individual particles are independently reacting or being controlled.
- The exact movement mapping, physics, damping, and sensor processing remain open for design and technical testing.
- Movement should be smooth and comfortable, especially for passenger use. Motion sickness reduction is a design goal, not a guarantee.

The ordinary particle color is consistent, and the active biome palette replaces that ordinary color scheme.

## Objects

Objects, beginning with asteroids in the planned second update, enter the visible area already formed. Each object arrives with its own complete set of dots needed to display its shape.

Objects do not assemble from the surrounding background particles. Do not implement a free-particle allocation system, particle halving rule, or object-formation transition unless the user explicitly changes this design.

Details such as asteroid varieties, object movement, internal effects, and interactions remain open until specified.

## Rendering priorities

1. Smooth, comfortable field movement.
2. A clear and continuous sense of space beyond the screen.
3. Consistent, visible background dots.
4. Atmospheric biome palettes and restrained environmental effects.
5. Efficient rendering and stable frame pacing on supported iPhones.

Use a rendering architecture that can efficiently draw many particles. Benchmark on target hardware rather than assuming a particular implementation will perform well.

---

<!-- Source: MOTION-EXPLORATION.md -->

# Motion and Exploration

## Core interaction

The player physically moves in the real world while carrying the iPhone. The phone interprets movement and translates it into exploration within The Realm.

The player is not controlling a spaceship. The phone is the interface and scientific instrument.

## Intended field response

The background particle field should behave as a shared environment:

- When the player is stationary, the field remains still.
- When the player moves, the field responds collectively, creating the impression that the player is moving through the particles.
- The design is not for individual particles to wander or independently react to motion.
- The exact mapping between real-world movement and visual field movement remains to be determined.

Passenger travel in a car is an important use case. The movement model and physics should be selected and tuned with visual comfort in mind. Do not assume a one-to-one mapping between vehicle movement and virtual distance.

## Potential sensor roles

Potential iPhone inputs include:

- **Core Motion / device motion:** acceleration, rotation, attitude, and related motion information.
- **Motion activity:** may help distinguish walking and vehicle travel where supported.
- **Core Location:** geographic movement, speed, and heading when permission and availability allow.

The final sensor set must be chosen based on actual device and operating-system support. Do not claim a sensor can measure a quantity it cannot reliably provide. Technical compatibility must be verified in the intended Xogot/Godot/iOS setup.

## Motion comfort

Motion sickness reduction is a design goal, not a guaranteed medical outcome. A moving 2D world can still cause discomfort if visual motion conflicts with the passenger's vestibular cues.

Design considerations:
- Prefer smooth, consistent field movement.
- Avoid unnecessary camera shake, abrupt zooms, and sudden acceleration.
- Tune the response to avoid exaggerated or contradictory turns.
- Consider adjustable motion intensity and a reduced-motion option.
- Test walking and passenger travel separately.
- Stop testing if the experience causes discomfort.

The exact physics model should be chosen and tested rather than assumed in advance.

## Safety

- The game is for passengers in vehicles, not drivers.
- Do not encourage phone interaction while driving.
- Walking exploration should be designed for safe environments and should not require looking continuously at the screen.
- Provide audio/haptic or glanceable feedback where practical.
- Avoid gameplay tasks that encourage crossing roads, entering unsafe locations, or moving without awareness of surroundings.

## Calibration and supported devices

The game may require a sufficiently recent iPhone with the motion capabilities needed for the intended experience. The actual minimum device and iOS requirements must be determined through implementation and testing, not guessed in advance.

If a sensor is unavailable or permission is denied, explain which experience is affected and offer a safe fallback where feasible. Do not silently substitute unreliable readings.

---

<!-- Source: PROTOTYPE-SCOPE.md -->

# Prototype Scope

## Purpose

The first prototype should prove the central visual and technical idea without attempting to build the full game.

The first milestone is intentionally small: a native iPhone app showing a continuous particle field that remains still when the player is stationary and responds collectively to real-world movement.

## Update Alpha 1: motion-responsive particle field

Required:
- A dark indigo background.
- Identical, visible background dots in a slightly lighter dark indigo.
- A particle field that extends beyond the screen and feels spatially continuous.
- No autonomous particle wandering.
- When stationary, the field remains still.
- When the player moves, the field responds collectively to create the impression of travelling through it.
- Smooth movement designed with passenger comfort in mind.
- A rendering approach that can be tested and tuned on the target iPhone.

Not required:
- Particle counter.
- Asteroids or other objects.
- Particle-to-object assembly.
- Biome implementation unless explicitly added to this update.
- Resources, planet customization, creatures, or society.
- Full narrative onboarding or camera scanning.

The exact live sensor integration and movement mapping must be technically verified. Do not fabricate sensor behavior or claim it is complete without testing.

## Update Alpha 2: pre-formed objects

Build on the completed Alpha 1 field.

- Add objects, beginning with asteroids.
- Objects enter the visible area already formed.
- Each object has its own complete set of dots.
- Objects do not assemble from the background particle field.
- The background field continues to respond collectively to player movement.

Do not implement the previous free-particle halving/counting system. It has been replaced.

## Later milestones

- Biome palettes and atmospheric effects.
- Retro scientific-device onboarding and connection boot sequence.
- Camera scan tutorial.
- Calibration controls and haptics.
- Personal home planet setup.
- Resource collection.
- Planet customization.
- Creature creation.
- Society stability and development.
- Additional object types and dimensions.

## Definition of success for the first prototype

The prototype succeeds when:
1. The particle field looks clear and polished.
2. It remains still when the player is stationary.
3. It responds collectively and smoothly to real-world movement.
4. The motion is comfortable enough to continue testing, especially as a passenger.
5. The experience runs reliably on the intended iPhone hardware.

Build and verify one milestone at a time. Do not replace working features with a large untested rewrite.

---

<!-- Source: LONG-TERM-GAMEPLAY.md -->

# Long-Term Gameplay

This document records the intended larger game beyond the first prototype. These features are not part of the initial particle-and-asteroid milestone.

## Personal starting world

When a player first joins the connected dimension, they receive a small personal planetary-type environment. The exact fictional category/name is undecided. The intended name should be a long, invented, scientific-sounding word that feels plausible in the game's fictional terminology without being presented as a real scientific term.

The player can establish an initial appearance through a small set of starting choices during connection setup. The planet is then preserved between app launches.

## Resources

Players will eventually discover and collect resources through exploration. Different resources may support different forms of development and customization.

The exact resource types, acquisition rules, inventory, and balance are undecided.

## Planet customization

Collected resources can be used to customize the player's personal world. This may include visual changes, environmental features, and other development options.

## Creature creation

Players may use collected resources to create creatures. Creature types, needs, behaviors, and creation mechanics are not yet specified.

## Society and stability

The player's world may develop a society that needs help remaining stable. Exploration and resource use can contribute to its continued development.

The exact meaning of society stability, the consequences of instability, and the player's responsibilities remain open design questions.

## Wider universe

The long-term game may include travel across multiple universes or regions, each with distinct visual effects, objects, resources, and discoveries.

The phone remains the connection device. The player continues to explore through physical movement rather than piloting a vehicle or spaceship.

## Development principle

Do not implement these systems before the first prototype's movement, particle rendering, and object formation are proven. Keep the initial build focused.

---

<!-- Source: TECHNICAL-DIRECTION.md -->

# Technical Direction

## Intended platform

The intended product is a native iPhone app. The preferred development environment under consideration is Xogot, using the Godot engine and GDScript.

The user wants to develop primarily from an iPhone and use Claude to help create and revise project files. Xogot should be evaluated against the actual requirements before committing to the full architecture.

## Why Godot/Xogot is being considered

Godot provides 2D rendering, shaders, animation, input handling, and project organization suitable for the particle-based prototype. Xogot provides an iPhone/iPad-oriented way to work with Godot projects.

However, the exact iOS export, sensor API, plugin, and TestFlight workflow must be verified. Do not assume that every desktop Godot capability or native extension is available inside Xogot.

## Motion integration risk

The game's central mechanic depends on reliable access to iPhone motion and possibly location information. Before building the full game, create a small technical spike to verify:
- Which motion sensor APIs are accessible from the chosen Godot/Xogot setup.
- Whether a native plugin or iOS extension is needed.
- Whether the resulting app can be exported, signed, and installed on the target iPhone.
- Whether sensor access works reliably during the intended passenger use.
- What happens when permissions are denied or sensors are unavailable.

If the required sensor APIs cannot be accessed cleanly from Xogot, evaluate a native iOS integration or a different development workflow before investing in the full game.

## Rendering direction

The initial particle field should be implemented with a batched or GPU-friendly approach. Avoid creating thousands of heavyweight scene nodes if a custom draw path, MultiMesh-like strategy, or shader-based rendering can do the job more efficiently.

The exact technique should be selected after a small performance test on the target iPhone. The appearance must preserve individually readable dots even when they overlap.

## Persistence

The player's personal planet and eventual progress should persist between launches. The first prototype may use simple local save data. A more complete account or cloud-sync system is not specified yet.

## TestFlight

TestFlight is the intended beta distribution route. It requires an iOS build that can be signed and distributed through Apple's developer infrastructure. Individual Apple Developer Program enrollment has age requirements; an adult may need to manage membership and distribution.

Do not treat TestFlight as a way to bypass native iOS build/signing requirements. Validate the export pipeline early.

## Development workflow

- Keep the project in version control.
- Use small, reviewable changes.
- Test each milestone on the actual iPhone.
- Maintain a simple debug overlay for particle counts, sensor values, and frame timing.
- Record known limitations and errors instead of silently hiding them.
- Avoid large rewrites that replace working features without verification.

## Open technical questions

- Exact minimum iPhone and iOS versions.
- Exact motion/location APIs available from the chosen engine setup.
- Whether camera scanning is a one-time tutorial effect or a later gameplay system.
- Particle rendering implementation and performance budget.
- Local save format and future synchronization needs.
- Exact build/signing route from Xogot to TestFlight.

---

<!-- Source: START-HERE.md -->

# START HERE: Claude Instructions and Update Roadmap

> **Read this file first every time you begin work on this project.** Do not start coding until you have read this file and the relevant design documents linked below.

## Instructions for Claude

You are helping develop a native iPhone game currently titled **Super Awesome Science**. The project is being developed with Xogot/Godot in mind, but verify technical compatibility before relying on an API or feature.

Before making changes:

1. Read this file completely.
2. Read `README.md` for the document index.
3. Read the relevant design documents, especially `CORE-CONCEPT.md`, `VISUAL-PARTICLE-SYSTEM.md`, `MOTION-EXPLORATION.md`, `PROTOTYPE-SCOPE.md`, and `TECHNICAL-DIRECTION.md`.
4. Identify which update version the user has asked you to implement.
5. Implement only the features included in that update. Do not silently add later-version features.
6. If a requirement is ambiguous or a technical dependency is unverified, ask before making a consequential assumption. Do not invent mechanics or overwrite the user's design.
7. Work incrementally. Preserve working features, avoid broad rewrites, and test each milestone on the target iPhone when possible.
8. Report exactly what changed, what was tested, what could not be tested, and any remaining errors or limitations.
9. Keep project files organized and update documentation when an approved design decision changes.
10. Do not claim a feature works merely because code was written. Distinguish implemented, tested, and unverified behavior.

The design documents describe the eventual game as well as the first prototype. They are not permission to implement every described feature immediately. The update roadmap controls scope.

## Project identity

- Working title: **Super Awesome Science**.
- The other dimension is called **The Realm**.
- The player is an ordinary person.
- **Crazy Cat Creations** is the fictional science company, device manufacturer, and company responsible for publishing access to this technology through a phone app.
- The phone is the scientific instrument. The player does not pilot a spaceship.
- The worldbuilding is fictional science fiction, not real-world science.

## Update roadmap

Only the first two updates are currently defined. Later updates must not be invented or pre-implemented without the user's direction.

### Update Alpha 1: Motion-responsive particle field

Implement only the basic particle field:
- A dark indigo background.
- Identical, visible dots in a slightly lighter, still-dark indigo.
- The particle field extends beyond the screen and should feel spatially continuous.
- When the player is stationary, the field remains still.
- The field responds as a whole to the player's real-world movement, creating the impression that the player is moving through it.
- Use a smooth movement model designed with comfort in mind, especially for passenger use.
- Keep the implementation small, stable, and testable.

Do not add:
- A particle counter.
- Autonomous particle wandering.
- Objects or asteroids.
- Particle-to-object assembly.
- Resource collection, planet customization, creatures, or society systems.
- The full tutorial or boot sequence unless the user explicitly adds it to this update.

The exact sensor mapping and implementation details remain subject to technical verification and design decisions.

### Update Alpha 2: Pre-formed objects

Build on the completed Alpha 1 field.

Add objects, beginning with asteroids:
- Objects enter the visible area already formed.
- Each object has its own complete set of dots needed to display it.
- Objects do not assemble from the surrounding background particles.
- Background particles continue to respond to player movement as a field.
- Object movement, appearance, and interaction details must follow later design decisions and must not be invented.

Do not bring back the previous free-particle allocation/halving system. That system has been replaced.

Do not add resource collection, planet editing, creatures, society simulation, or other later systems unless the user explicitly changes the scope.

## Device and startup identity

Before each startup tutorial/ritual, show the device powered off with a black screen. The player can rotate it to inspect the back, including fictional model numbers and technical specifications, or tap it to start. The retro instrument interface is part of startup. After the glitch transition, the interface becomes a full-screen scanner-like view of The Realm rather than continuing to look like a physical gadget.

See `BOOT-SEQUENCE.md` for the sequence.

## Current particle-system rules

- The ordinary background palette is dark indigo with dots in a slightly lighter dark indigo.
- In a biome, the ordinary indigo colors are replaced by that biome's color scheme.
- Gradient treatment is deliberately unspecified for now. Do not lock in a gradient design or assume one.
- The particle field is still when the player is stationary and responds collectively to movement.
- Objects enter already formed with their own required dots. There is no particle assembly system.

## What is not finalized

Do not guess unresolved decisions. Ask when a decision is needed. Examples include:
- Exact movement-to-world mapping and comfort settings.
- Minimum supported iPhone and iOS versions.
- Sensor implementation and permission details.
- Exact biome designs and transitions.
- Asteroid varieties, behavior, and discovery rules.
- Later resource, planet, creature, and society mechanics.

## Definition of done for each update

For the requested update, provide:
- A concise list of implemented features.
- The files changed.
- The tests actually performed and their results.
- Device/build limitations.
- Known bugs and unfinished items.
- Confirmation that later-update features were not added prematurely.

**Never silently expand scope. Never replace verified working behavior with an untested rewrite.**