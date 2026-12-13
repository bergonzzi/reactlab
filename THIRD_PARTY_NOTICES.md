# Third-party notices

Reactlab bundles the following unmodified third-party files so the app runs offline with no CDN.

| Files | Project | Version | License |
|---|---|---|---|
| `vision_bundle.mjs`, `wasm/vision_wasm_internal.*`, `wasm/vision_wasm_module_internal.*` | [MediaPipe Tasks Vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) (`@mediapipe/tasks-vision`) | 1.3.0 | Apache-2.0 |
| `fonts/inter-latin-wght.woff2` | [Inter](https://github.com/rsms/inter) (via `@fontsource-variable/inter`) | 5.3.2 | SIL OFL 1.1 |
| `fonts/jetbrains-mono-latin-wght.woff2` | [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) (via `@fontsource-variable/jetbrains-mono`) | 5.3.1 | SIL OFL 1.1 |
| `face_landmarker.task` | [MediaPipe Face Landmarker model](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) | float16 / 1 | Apache-2.0 |

Font license texts are in [`licenses/Inter-OFL.txt`](licenses/Inter-OFL.txt) and [`licenses/JetBrainsMono-OFL.txt`](licenses/JetBrainsMono-OFL.txt).

Copyright Google LLC and the MediaPipe authors. The full license text and the upstream NOTICE file are in [`licenses/mediapipe/`](licenses/mediapipe/).

To update them, copy `vision_bundle.mjs` and the `wasm/` folder from a newer `@mediapipe/tasks-vision` npm package, and download the model from
`https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task`.
