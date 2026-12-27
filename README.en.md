# MOVE

A fitness community mobile app that also **checks your lifting form with your phone camera**.
[Versión en español](README.md)

![MOVE screens](pantallas-claro.png)

> Work in progress: it runs locally and has not been released, so it has no users yet. The source code is private; this repository shows what it does and how it is built.

## What it solves
People who train alone don't know whether their form is right and have no one to share progress with. MOVE brings workouts, community and a basic form check into one app.

- **Workouts:** build a routine by tapping a muscle on a body map. Guided sessions include a timer, rest periods, kg or lb, and personal records.
- **210 animated exercises** performed by a 3D character, in light and dark themes.
- **Community:** photo and video posts, comments, gyms, and training partner matching.
- **Badges:** earned with a video of the lift and community votes.

![Animated exercises](muneco.webp)

## Form check
The user uploads a video of a set and gets **a single correction**, drawn on the video at the moment of the mistake. There is also a real-time prototype using a PC camera.

```mermaid
flowchart LR
  A[Video] --> B[MediaPipe Pose<br>33 body points per frame]
  B --> C[Filters<br>framing, light, camera angle]
  C --> D[Split into<br>repetitions]
  D --> E[Measure<br>angles and tempo]
  E --> F[One correction]
```

**How it was measured.** The rules were compared against a public dataset of about 25 people performing good and bad sets. Accuracy is on **people the rules had not seen** (50% equals a coin toss):

| Exercise | Accuracy |
|---|---|
| Squat | 72% * |
| Biceps curl | 76% |
| Shoulder press, diagonal view | 73% |
| Shoulder press, front view | 63% |
| Push-ups, side view | 71–78% |

\* The final squat threshold was adjusted by hand so that half squats don't pass, and was measured on the same videos.

**Known limits**
- It currently covers 27 exercises, but only 4 base movements were measured with real people. Variants were checked with the 3D character.
- Rows, overhead triceps extensions and side bends were tested and **not enabled**, because the rules could not reliably tell a good set from a bad one.
- It is a guide, not a replacement for a coach.

## Architecture

```mermaid
flowchart TB
  App[Mobile app<br>React Native + Expo + TypeScript] --> API[Supabase<br>PostgreSQL, auth, storage]
  API --> An[Analyzer<br>Python + MediaPipe]
  An --> API
  B[Blender + Python] -->|210 animations| App
```

| Part | Technologies |
|---|---|
| App | React Native, Expo, TypeScript, Expo Router, Reanimated |
| Data | Supabase: PostgreSQL, authentication and storage |
| Form check | Python, MediaPipe, OpenCV, NumPy, SciPy |
| 3D character | Blender with Python |

## Dark mode
![Dark mode screens](pantallas-oscuro.png)

## Credits
- Dataset: [A Multi-View Raw Video Dataset of Seven Fitness Exercises](https://data.mendeley.com/datasets/kgbb3yn47p/3), CC BY 4.0.
- Muscle drawings: [react-native-body-highlighter](https://github.com/HichamELBSI/react-native-body-highlighter), © 2022 ELABBASSI Hicham, MIT. Cropped and recolored.
- Base 3D body: Blender Studio, CC0. Joints: MHR, by Meta.
- Icons: Lucide, ISC. Typefaces: Inter and Anton, SIL OFL 1.1.

© 2026 Fabrizio Castro. All rights reserved, except for the third-party material credited above.
