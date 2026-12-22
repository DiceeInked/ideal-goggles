# Motion and Exploration

## Core interaction

The player physically moves in the real world while carrying the iPhone. The phone interprets movement and translates it into exploration within the connected dimension.

The player is not controlling a spaceship. The phone itself is the fictional scientific instrument and the player's window into the other dimension.

## Sensor roles

Potential iPhone inputs include:

- **Core Motion / device motion:** acceleration, rotation, attitude, and related motion information.
- **Motion activity:** help distinguish walking and vehicle travel where supported.
- **Core Location:** geographic movement, speed, and heading when permission and availability allow.
- **Camera:** used during the onboarding scan sequence as described in the boot-sequence document. Camera access should not be assumed to be continuously required for ordinary exploration.

The final sensor set must be chosen based on actual device and operating-system support. Do not claim a sensor can measure a quantity it cannot reliably provide.

## Movement mapping

The game does not need one-to-one real-world distance. One real-world mile does not have to equal one virtual mile.

The mapping should:
- Feel coherent and predictable.
- Smooth noisy sensor data.
- Avoid abrupt virtual acceleration.
- Support both walking and passenger travel.
- Allow calibration and sensitivity adjustments.
- Avoid requiring the player to stare at the screen while walking.

## Passenger use and motion comfort

A major intended use case is exploring during car rides as a passenger. The environment should respond to vehicle movement in a way that is visually consistent with the movement the passenger is experiencing.

Motion sickness reduction is a design goal, not a guaranteed medical outcome. A moving 2D world can still cause discomfort if visual motion conflicts with the passenger's vestibular cues.

Design considerations:
- Keep a stable visual reference where possible.
- Use gentle, consistent motion cues.
- Avoid unnecessary camera shake and abrupt zooms.
- Smooth acceleration and braking responses.
- Avoid exaggerated or contradictory turns.
- Provide adjustable motion intensity and a reduced-motion option.
- Test with real passengers and stop if the experience causes discomfort.

Do not describe the game as a treatment or guarantee that it prevents motion sickness.

## Safety

- The game is for passengers in vehicles, not drivers.
- Do not encourage phone interaction while driving.
- Walking exploration should be designed for safe environments and should not require looking continuously at the screen.
- Provide audio/haptic or glanceable feedback where practical.
- Avoid gameplay tasks that encourage crossing roads, entering unsafe locations, or moving without awareness of surroundings.

## Calibration and supported devices

The game may require a sufficiently recent iPhone with the motion capabilities needed for the intended experience. The actual minimum device and iOS requirements must be determined through implementation and testing, not guessed in advance.

If a sensor is unavailable or permission is denied, explain which experience is affected and offer a safe fallback where feasible. Do not silently substitute unreliable readings.