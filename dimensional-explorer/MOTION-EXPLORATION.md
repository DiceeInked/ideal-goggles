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
