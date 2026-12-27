# MOVE

App móvil de comunidad fitness que además **revisa tu técnica con la cámara del celular**.
[English version](README.en.md)

![Pantallas de MOVE](pantallas-claro.png)

> En desarrollo: funciona en local y todavía no está publicada ni tiene usuarios. El código es privado; este repositorio muestra qué hace y cómo está construida.

## Qué resuelve
Quien entrena solo no sabe si lo hace bien ni tiene con quién compartirlo. MOVE junta en una app las rutinas, la comunidad y una revisión básica de la técnica.

- **Rutinas:** se arman tocando el músculo en un mapa del cuerpo. El entrenamiento guiado lleva reloj, descansos, kilos o libras y récords.
- **210 ejercicios animados** con un personaje 3D, en claro y oscuro.
- **Comunidad:** publicaciones con fotos y videos, comentarios, gimnasios y búsqueda de compañero de entrenamiento.
- **Insignias:** se ganan con un video del levantamiento y los votos de la comunidad.

![Ejercicios animados](muneco.webp)

## Revisión de técnica
El usuario sube un video de su serie y recibe **una sola corrección**, marcada sobre el video en el momento del error. También hay un prototipo en tiempo real con la cámara de la PC.

```mermaid
flowchart LR
  A[Video] --> B[MediaPipe Pose<br>33 puntos del cuerpo por cuadro]
  B --> C[Filtros<br>encuadre, luz, ángulo de cámara]
  C --> D[Separar<br>repeticiones]
  D --> E[Medir<br>ángulos y ritmo]
  E --> F[Una corrección]
```

**Cómo se midió.** Las reglas se compararon con un dataset público de unas 25 personas con series bien y mal hechas. Los aciertos son con **personas que las reglas no habían visto** (50 % equivale a tirar una moneda):

| Ejercicio | Aciertos |
|---|---|
| Sentadilla | 72 % * |
| Curl de bíceps | 76 % |
| Press de hombros en diagonal | 73 % |
| Press de hombros de frente | 63 % |
| Flexiones, de lado | 71–78 % |

\* En la sentadilla el límite final se ajustó a mano para no dejar pasar medias sentadillas, y se midió sobre los mismos videos.

**Límites conocidos**
- Hoy cubre 27 ejercicios, pero solo 4 movimientos base se midieron con personas. Las variantes se comprobaron con el personaje 3D.
- Remo, tríceps sobre la cabeza e inclinación lateral se probaron y **no se activaron**, porque no distinguían bien una serie buena de una mala.
- Es una guía y no reemplaza a un entrenador.

## Arquitectura

```mermaid
flowchart TB
  App[App móvil<br>React Native + Expo + TypeScript] --> API[Supabase<br>PostgreSQL, usuarios, archivos]
  API --> An[Analizador<br>Python + MediaPipe]
  An --> API
  B[Blender + Python] -->|210 animaciones| App
```

| Parte | Tecnologías |
|---|---|
| App | React Native, Expo, TypeScript, Expo Router, Reanimated |
| Datos | Supabase: PostgreSQL, autenticación y almacenamiento |
| Técnica | Python, MediaPipe, OpenCV, NumPy, SciPy |
| Personaje 3D | Blender con Python |

## Modo oscuro
![Pantallas en modo oscuro](pantallas-oscuro.png)

## Créditos
- Dataset: [A Multi-View Raw Video Dataset of Seven Fitness Exercises](https://data.mendeley.com/datasets/kgbb3yn47p/3), CC BY 4.0.
- Dibujos de músculos: [react-native-body-highlighter](https://github.com/HichamELBSI/react-native-body-highlighter), © 2022 ELABBASSI Hicham, MIT. Recortados y recoloreados.
- Cuerpo 3D base: Blender Studio, CC0. Articulaciones: MHR, de Meta.
- Íconos: Lucide, ISC. Tipografías: Inter y Anton, SIL OFL 1.1.

© 2026 Fabrizio Castro. Todos los derechos reservados, salvo los materiales de terceros citados arriba.
