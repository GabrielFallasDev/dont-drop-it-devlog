# Don't Drop It! — Development journal

**Status:** In development · **Platform:** Roblox · **Genre:** Physics-based delivery adventure

Carry ordinary objects through extraordinary industrial environments. A successful delivery depends on handling the cargo, reading the environment and choosing the right route — not just reaching the finish line.

> This is a public design and progress journal, not the game's source-code repository. The game and its assets are not included or released here.

## Core gameplay

1. Choose a delivery contract and assess the cargo.
2. Navigate the route while managing the object's handling characteristics.
3. Complete the delivery and receive an evaluation.
4. Use earned rewards to unlock new opportunities and specialized equipment.

The central design challenge is making the difference between a light, fragile object and a large, heavy object meaningful without making controls frustrating.

## Development snapshot · December 2026

The following reflects the current development direction and reported prototype progress, not a finished or independently certified build.

| System | Current direction |
| --- | --- |
| Cargo handling | Prototype with distinct weight, momentum and turning behavior; balance and feedback still need testing. |
| Crazy Factory | Industrial map under iteration, with environmental obstacles and a top-down 2.5D camera. |
| Contracts | Delivery objectives, evaluation and rewards form the progression loop. |
| Cyber Lab | Equipment showroom and upgrade system; robotic component visuals and animations are being refined. |
| Presentation | Materials, lighting, interface hierarchy and readable visual feedback are active polish areas. |
| Multiplayer | Solo and cooperative transport are part of the project; stability needs systematic playtesting. |

## Design decisions

### 01 — Weight must change the way the player moves

A refrigerator should not feel identical to an egg. Changes in acceleration, turning and carrying feedback should be readable and consistent. The player needs to understand why a delivery is difficult rather than feel randomly punished.

### 02 — The route is part of the challenge

The 2.5D camera should show enough of the environment to support planning. Obstacle timing and silhouettes should be legible, so difficulty comes from execution instead of surprise or obstructed visibility.

### 03 — Rewards should unlock meaningful choices

Progression should encourage players to take on more interesting cargo, contracts and routes. Equipment should alter the delivery experience in understandable ways rather than simply inflate numbers.

### 04 — Art should support playability

Industrial materials, controlled lighting, custom 3D components and clean interfaces should make interactions and obstacles easier to read. Visual quality is evaluated together with performance.

## Roadmap

- [ ] Refine Cyber Lab equipment and its installation presentation.
- [ ] Establish one consistent material, lighting and UI direction.
- [ ] Validate the complete solo delivery loop.
- [ ] Test cooperative cargo interaction and synchronization.
- [ ] Check camera clarity, input responsiveness and mobile performance.
- [ ] Run external beta playtests; record issues and iterate.
- [ ] Prepare release materials after gameplay and stability pass review.

## Playtest acceptance criteria

| Scenario | What a pass should demonstrate |
| --- | --- |
| Light vs. heavy load | Players can perceive a meaningful difference in handling. |
| Cargo collision or drop | Feedback accurately represents what happened to the object. |
| Tight turn | Controls and camera allow deliberate, predictable maneuvers. |
| Obstacle crossing | Visual cues let players anticipate the obstacle. |
| Completed delivery | Evaluation and reward match the result; progression can be understood. |
| Equipment preview | Appearance and gameplay effect are clearly explained. |
| Co-op handoff | Both players see consistent cargo behavior and can recover from interruptions. |

These are planned checks, not test results. Future entries should record the build, observation, change and retest outcome.

## Development approach

This project uses AI-assisted implementation alongside human-directed design choices, testing and iteration. Roblox Studio is the main game environment; Blender and selected generative 3D tools support asset work. The goal is to improve a playable game with each iteration, not to optimize for repository activity alone.

---

**Resumen en español:** diario de desarrollo de un juego original de transporte de objetos en Roblox. Aquí se documentan las decisiones, avances comunicados, objetivos y pruebas previstas; no se publica el juego ni su código privado.

[Back to the developer profile](https://github.com/GabrielFallasDev)
