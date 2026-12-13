# Reactlab

**Webcam face analytics and a gaze-tracking stimulus lab that run entirely in your browser.**

Reactlab uses [MediaPipe Face Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker) to read 478 facial landmarks and 52 blendshapes from your webcam, then turns them into live emotion, attention and head-pose readouts. Its **Gaze Lab** lets you show images or videos (ads, for example), calibrate webcam eye tracking, and get heat maps, fixations, areas-of-interest stats and a reaction timeline, in the style of lab-based ad research.

It is a single `index.html` file with no build step, no npm install and no server-side code. **Nothing leaves your machine:** no uploads, no analytics, no CDN calls.

> ⚠️ **Accuracy, honestly.** Webcam gaze is about 2-4 cm on screen at best. Emotion scores are blendshape heuristics, not validated classifiers, and the engagement score is a heuristic for comparing stimuli. Use it for exploration, not for decisions about people.

## Features

### Live dashboard
- Webcam feed with face-mesh, contour and iris overlay
- Emotion estimate (happy, sad, angry, surprised, disgusted, fearful, neutral) with a valence/arousal map
- Head pose (yaw, pitch, roll) and gaze direction
- Blinks, PERCLOS drowsiness and a 30-second focus score
- Micro-expression detection
- Plain-English insights card, refreshed about once a second
- Neutral calibration, so readings are relative to your resting face
- **Teach expressions:** record your own examples of each emotion; they override the built-in formulas and can be saved to `profile.json`
- Snapshot, and CSV recording/export of the per-frame data

### Gaze Lab
- Load images and videos as stimuli, set durations, shuffle the order, optional fixation cross
- 13-point gaze calibration with 4-point validation, a head-steadiness meter and automatic re-checks between items
- Full-screen study run (Esc aborts)
- Results: gaze heat map with a time window, fixation plot, drawable areas of interest (dwell, share, time to first look, visits)
- Videos: playback with a gaze dot, a reaction/engagement timeline and clickable "reaction moments" with thumbnails
- Exports: heat map PNG, samples CSV, AOI CSV, reaction CSV

## Requirements

- A recent Chromium-based browser (Chrome, Edge, Arc, Brave). Firefox and Safari may work but are untested.
- A webcam.
- A way to serve the folder over `http://localhost` (the camera only works on localhost or HTTPS, not from `file://`). Python 3 is the easiest.

## Getting started

```bash
git clone https://github.com/bergonzzi/reactlab.git
cd reactlab
python3 -m http.server 8000
```

Open <http://localhost:8000/index.html>, allow camera access, and wait for the model to load.

Any static file server works, for example `npx serve .` or `php -S localhost:8000`.

## Usage

1. Sit about an arm's length from the screen, face evenly lit, camera roughly at eye level.
2. Look at the camera with a relaxed face and press **Calibrate neutral** (or `C`).
3. Watch the dashboard. Optionally teach your own expressions in the *Teach expressions* panel and **Save profile…**.
4. Open **🔬 Gaze Lab**, add images or videos, then **Start study**. Keep your head still during calibration; the meter turns red when you move too much.
5. Review the heat map, gaze plot, AOIs and (for videos) the reaction timeline, and export what you need.

### Keyboard shortcuts (dashboard)

| Key | Action |
|---|---|
| `C` | Calibrate neutral face |
| `P` | Pause / resume |
| `S` | Snapshot |
| `R` | Start / stop CSV recording |
| `M` | Toggle face mesh |
| `H` | Toggle HUD |
| `Esc` | Abort a running Gaze Lab study |

### Taught-expression profile

If a `profile.json` sits next to `index.html` it is loaded automatically at startup (a 404 for it in the console is normal when there is none). A copy is also kept in your browser's localStorage. `profile.json` describes your face, so it is in `.gitignore` and should not be committed.

## Project structure

```
index.html              The whole app (HTML, CSS and the module script inline)
vision_bundle.mjs       MediaPipe Tasks Vision 1.3.0 (unmodified)
wasm/                   MediaPipe WebAssembly runtime (unmodified)
face_landmarker.task    MediaPipe Face Landmarker model (unmodified)
docs/ARCHITECTURE.md    Code map, algorithms, known caveats and roadmap
licenses/mediapipe/     Apache 2.0 license and NOTICE for the bundled MediaPipe files
```

Your own stimuli (`images/`, `videos/`), study output (`results/`, `*.csv`) and `profile.json` are git-ignored, so you can keep them in the same folder while you work.

## Privacy

Everything runs locally in your browser. No camera frames, landmarks or results are sent anywhere. Face data is biometric-adjacent: if you run studies with other people, get their informed consent and handle exported files accordingly.

## Contributing

Issues and pull requests are welcome. Please keep the app a single self-contained `index.html` with no build step or CDN dependencies. Read [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) first; it explains the code layout, the algorithms and the known open issues (notably, thresholds have not been validated on a broad set of real faces).

## Roadmap

- Multi-participant aggregation: save per-participant sessions and combine them into group heat maps, AOI tables and reaction curves
- Mid-video accuracy re-checks
- Smarter recalibration (re-run only the worst points)

## License

Reactlab is released under the [MIT License](LICENSE). The bundled MediaPipe files are © Google LLC under the Apache License 2.0; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
