# Reactlab architecture notes

Developer notes for contributors. Everything below reflects the code in `index.html` as of December 2026.

## 1. What this is

**Reactlab** (the project name; the page title and header use it). Internally the code still uses the old working name "BETS" (Biometric Emotion & Telemetry Suite) in two localStorage keys, `bets.settings.v2` and `bets.profile.v1`. Those keys are deliberately **not** renamed so existing users keep their saved settings and taught-expression backup. If you ever rename them, migrate the old values.

A single-file, local-only browser app (`index.html`, about 2,580 lines, no build step, no npm dependencies). It uses MediaPipe FaceLandmarker through a local `vision_bundle.mjs` and `wasm/` folder, runs entirely in the browser and sends nothing anywhere. It is an exploration of emotion/attention analytics and lab-style stimulus testing of the kind used in ad research.

It has two parts:

1. **Live monitor** (main view, `#viewLive`): webcam feed with mesh overlay, emotion estimate, valence/arousal map, biometrics, head pose and gaze, attention/drowsiness, micro-expressions, plain-English insights, user-taught expressions with file persistence.
2. **Studies / Gaze Lab** (`#gl`, a fixed panel to the right of the navigation rail, opened from the rail's "Studies" item, `#labOpen`): load images and videos, calibrate gaze, run a study, get heat maps, fixations, AOI stats, and for videos a reaction timeline with reaction moments.

## 2. Files and running it

The project folder (served with `python3 -m http.server`, then open `http://localhost:<port>/index.html`, localhost or https is needed for the camera):

```
index.html            <- the whole app
vision_bundle.mjs     <- MediaPipe tasks-vision 1.3.0 bundle (not modified)
wasm/                 <- MediaPipe wasm files
face_landmarker.task  <- model file
profile.json          <- OPTIONAL: saved taught-expression profile (auto-loaded if present)
```

A harmless 404 for `profile.json` in the console is expected when no profile has been saved.

## 3. Conventions and constraints

- Keep it as **one self-contained `index.html`** with the module script inline. Do not introduce a build step or external CDN dependencies.
- Be honest about accuracy. Webcam gaze is about 2-4 cm on screen at best. Emotion scores are blendshape heuristics, not validated classifiers. Engagement score is a heuristic for comparing stimuli. The UI copy already says this; keep it that way.
- Everything stays local. No uploads, no analytics. Face data is biometric-adjacent; any export feature should carry consent wording.
- CSS gotcha already hit once: the webcam element is hidden by `#webcam { opacity: 0; width: 1px … }`. Do **not** reintroduce a global `video { … }` rule, because it hides the Gaze Lab stimulus video and thumbnails.

## 4. Code map (`<script type="module">`)

Sections, in order (search for the header comments):

| Section | What's in it |
|---|---|
| Helpers | `$`, `clamp`, `surface()` (HiDPI canvas wrapper), `roundRect` |
| Settings (persisted) | localStorage key `bets.settings.v2`: tess, contours, iris, hud, mirror, smooth (response slider), learned |
| Emotion model | `EMOTIONS`/`EMO` (label, colour, valence/arousal anchors; the `emoji` field is legacy and no longer rendered), `emoDot(e)` coloured marker, `expressionScores(s)` blendshape heuristics |
| State | baselines, smoothed scores, blink state, attention buffers |
| Per-frame analysis | `analyse(categories, landmarks, now, matrix)`, `headPose()`, `detectMicro()`, `updateBlink()`, `gaze()` |
| Teach expressions | `FEATURES` (41 blendshapes), `learnedScore`, `startTeach/teachFrame/finishTeach`, `profileJson/applyProfile/loadInitialProfile/saveProfile` |
| Attention | `pushAttention`, `attStats` (focus score, PERCLOS) |
| Insights | `buildInsights`/`renderInsights`: rule-based plain-English card, refreshed about 1/s |
| Calibration UI | neutral calibration (C key) |
| Drawing / Charts / UI ticker (20 Hz) / Actions / Camera | rendering, DOM updates, CSV record/export, `getUserMedia` |
| **Gaze Lab** | after "Calibration UI"... see section 6 |
| Signal quality strip | `checkLighting` (1 Hz, 32×18 luma sample), `updateQuality` (4 Hz) feed `#qFace/#qLight/#qHead/#qNeutral/#qSpeed` |
| Navigation | `showView` / `closeLab` / `setNav` switch between Live monitor, Studies and Calibration & profile (`#viewProfile`) |
| Onboarding + help | `<dialog id="onboard">` 3 steps; `onboardGate` holds the camera start until consent; remembered in localStorage `reactlab.onboarded.v1`; `<dialog id="helpDlg">` (`?` key) |
| Boot + render loop | `loop()` calls `labFrame()` when `lab.active`; boot enables the Lab button after `loadInitialProfile()` |

The Gaze Lab block starts at `const LAB_SETTLE…` and has sub-sections: per-frame feature extraction and recording (`featureOf`, `labFrame`), live head-steadiness meter, regression model (`expand`, `solve`, `fitModel`), calibration + validation (`calibrate`, `validate`, `setScore`, `recheck`), study flow (`runStudy`, `present`), setup screen (`updateSetup`, `addFiles`), results (`heatCanvas`, `fixationsOf`, `aoiStats`, `paintResult`, `drawResults`, `renderStats`, `renderAois`, `selectStimulus`, `showResults`), reaction timeline (`reaction`, `drawTl`, playback, `renderMoments`, `makeThumbs`, Reaction CSV).

## 5. Dashboard algorithms worth knowing

- **Landmarker**: VIDEO mode, `outputFaceBlendshapes` and `outputFacialTransformationMatrixes` on, 478 landmarks (irises 468-477), GPU delegate with CPU fallback.
- **Emotions**: baseline-subtracted blendshapes, then per-emotion heuristic scores, EMA smoothing (Response slider 10-80%, default 35), label hysteresis (4 frames, +0.06 margin), `neutral = 1 - 1.8*max(others)`. Valence/arousal from circumplex anchors.
- **Neutral calibration**: 45 frames records blendshape baseline and head-pose baseline (`poseBase`). Taught emotions (from `profile.json`) override the formulas: score = `clamp(x·t/|t|²) × max(0, cos)³` against the mean taught vector.
- **Head pose**: from the 4×4 column-major matrix: `yaw = atan2(R02,R22)`, `pitch = atan2(R12, hypot(R02,R22))`, `roll = atan2(R01,R11)`. `POSE_SIGN` auto-corrects yaw and roll by comparing with a landmark-based estimate; **pitch sign has no auto-check** (derived on paper, untested on a real face). `analyse` returns both `yaw/pitch` (baseline-relative) and `yawRaw/pitchRaw`. The Gaze Lab uses the raw ones.
- **Expression gate**: confidence fades past 30° yaw / 25° pitch (relative), frozen below 0.3.
- **Micro-expressions**: ≥300 ms quiet (<0.15), rise ≥0.30 within 200 ms, fall to <0.15 within 60-400 ms, on unsmoothed intensities, disabled when gate < 0.6.
- **Blinks**: close >0.55, open <0.35, 40-800 ms; PERCLOS over 60 s (>8% tired, >15% drowsy). Focus score = 30 s average of facing × gaze-on-screen × eyes-open at 10 Hz.
- **Profile persistence**: `profile.json` auto-load via fetch; save via File System Access API (`showSaveFilePicker`) with download fallback; localStorage backup key `bets.profile.v1`.

## 6. Gaze Lab details

**Calibration** (`calibrate`): 13 dots, then 4 validation dots (`VAL_POINTS`). Per dot: `LAB_SETTLE` 700 ms, `LAB_POINT` 900 ms, `LAB_FIX` 1000 ms for the pre-item cross.

- Features per frame (`featureOf`): iris position relative to eye corners and lids (both eyes averaged), raw yaw, raw pitch, blendshape gaze x/y. Frames with eye closure > 0.35 are dropped.
- Model: degree-2 polynomial plus linear terms (17 terms) on standardised features, ridge λ = 0.01·n (intercept unpenalised), solved by Gauss-Jordan (`solve`). Per-point outlier trimming (distance > 2.5× median).
- Quality from mean validation error relative to screen width: <5% good, <9% fair, else poor (`setScore`).
- `model.ref` = mean raw yaw, pitch and face width during calibration. During recording, frames are dropped if |Δyaw| > 12°, |Δpitch| > 10° or face width ratio outside ±15%.
- **Head-steadiness meter** (`meterUpdate`): score 1 = 9° yaw / 8° pitch / 12% width from the reference; shown during calibration and re-checks. `model.steady` is the 90th percentile of the score during calibration; the setup screen adds advice if it is above 1.
- **Re-check** (`recheck`): before every item after the first (checkbox `#glRecheck`, default on). It waits up to 8 s for the head to return (score ≤ 0.85), runs the 4 validation dots, and recalibrates if error > max(6% of width, 1.5× the calibration error). The result is stored on `st.meta.check` and shown in the stats.
- `lab.size` stores the viewport at calibration; a changed viewport forces recalibration.

**Study** (`runStudy`/`present`): fullscreen, optional shuffled order, optional centre cross, image for N seconds or video to the end. Per frame it records smoothed gaze `{t,x,y}` (EMA 0.5, in px), expression samples about every 100 ms `{t, face, c, v, a, s:[6 intensities], on}`, and micro-expression events. `on` = gaze inside the stimulus rectangle. Fullscreen exit or Esc aborts.

**Results**: heat map = Gaussian splatting on a 256-wide grid with a colour LUT and a time window; fixations by I-DT (≥100 ms); AOIs are drawable rectangles with dwell, share, time-to-first-look, visits. Exports: heat map PNG, samples CSV, AOI CSV, Reaction CSV (`image,t_ms,face,emotion,intensity,valence,arousal,happy,sad,angry,surprised,disgusted,fearful,on_stimulus,engagement,micro_event`).

**Reaction timeline** (`reaction(st)`): intensity = max of 6 emotion scores smoothed over 3 samples; engagement = `on ? 0.35 + 0.65*clamp(intensity*1.5) : 0`, 1 s moving average; peak threshold = max(0.30, mean + 0.75·sd); up to 8 peaks at least 2 s apart. Video results have a transport (play, scrub, "Gaze dot", "Heat follows playhead") and clickable moment cards with thumbnails.

**Video loading notes**: WebM from recorders may report infinite duration. `addFiles` forces a duration by seeking to 1e101. AV1/Opus WebM worked in Chrome.

## 7. Testing approach used so far

There is no real-face test coverage, only mocked. The test harness is not in this repository, so recreate it if you want regression tests:

- Headless Chromium via Playwright (run Python with `-I`), launched with `--use-fake-device-for-media-stream --use-fake-ui-for-media-stream --autoplay-policy=no-user-gesture-required`, serving a copy of the app with `python3 -m http.server`.
- A mock `vision_bundle.mjs` that exports a fake `FaceLandmarker` returning 478 synthetic landmarks plus 52 blendshapes, with test hooks: `window.__hold` (fix the expression phase, no face loss), `window.__still` (no motion), `window.__gaze` (fixed gaze), the mock reads `#glDot` when `dataset.active==="1"` so gaze follows the calibration dot, `window.__bias` (shift gaze to simulate drift), `window.__yawAdd` (rotate head, radians), a scripted reaction by `glVid.currentTime` (surprise ~2-3 s, happy ~4.2-5.2 s), and `?flip=1` to flip the matrix sign.
- A test-copy-only string replace shortens `LAB_SETTLE/POINT/FIX` to 250/450/300 ms and exposes `window.__lab`/`__view`.
- Verified with the mock: calibration (~4 px error), recording accuracy, AOI stats, PNG/CSV exports, teach and persistence, insights, video playback and reaction peaks, meter colours, drift-triggered recalibration.

## 8. Known caveats and open risks

1. **Untested on a real face**: yaw/roll sign auto-check helps, but pitch sign and all thresholds (gate, micro-expressions, peak threshold, head limits) were chosen on paper and the mock.
2. Users report calibration quality "poor/fair" at best. The meter, raw-pose decoupling and re-checks were added for that, but they are unconfirmed on real hardware. Likely real-world levers: camera height, lighting, glasses, head motion, distance.
3. The re-check does not run mid-video, only between items.
4. Peak detection and engagement are heuristics, tuned only on mock data.
5. Fingerprinting/matching stimuli across sessions does not exist yet (see next section).

## 9. Next planned work: multi-participant aggregation

Agreed direction (not started): a file-based merge.

- **Save session**: per participant JSON, anonymous ID plus date; per stimulus the gaze samples as 0-1 positions inside the stimulus rect (so screen sizes do not matter), expression samples, micro events, AOIs; calibration quality and re-check errors; stimulus name, size, duration and a quick content fingerprint. No camera frames and no landmarks.
- **Combine sessions** screen: load several files, match stimuli by fingerprint (manual rematch if renamed), participant list with quality badges and include/exclude toggles (default exclude poor sessions), warn when fewer than about 5 participants.
- **Per stimulus**: group heat map (each person's map normalised to equal weight, then averaged, optional "share of participants who looked here" view); AOI table (% who looked, mean/median dwell, mean time to first look, spread); for video, mean intensity/engagement curve with spread band plus a "% of participants reacting" curve whose peaks become group moments; emotion mix.
- **Exports**: group heat map PNG, combined AOI CSV, per-participant summary CSV, group reaction CSV.
- Build in two steps: (1) session files + group heat map + AOI table, (2) video reaction aggregation.
- **Open question**: all participants on this one machine and screen, or sessions collected from different computers (needs stricter quality filtering and louder warnings).

## 10. Other ideas

Mid-video accuracy re-checks, more calibration points or re-running only the worst points, other lab-style functions beyond the video + reaction timeline.

## UI conventions ("Instrument" design system)

- Tokens live in `:root` at the top of `index.html`: graphite surfaces (`--bg`, `--panel`, `--panel-2`, `--inset`), one accent (`--accent` #5b9dff), status colours with AA-contrast text variants (`--good-text`, `--warn-text`, `--bad-text`). Use these instead of new hex values.
- Inter for UI text, JetBrains Mono for every number/readout. Both are self-hosted in `fonts/`.
- No emoji in the UI: emotions use a coloured dot (`emoDot`) plus their label; insights use the inline SVG set in `ICON_PATHS`.
- Emotion colours also differ in lightness so they stay distinguishable for colour-blind users.
- Every control is a real `<button>`, `<input>` or `<a>`; keep `:focus-visible` rings and the `[hidden] { display: none !important }` rule.
