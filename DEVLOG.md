# DEVLOG

## 2026-11-24 — Initial Native Scaffold

- **Build result:** NOT BUILT (authoring sandbox had no Android SDK and could not reach Maven/Google repositories; Gradle plugin resolution failed).
- **Test results:** None executed.
- **Device tests:** None (not yet installed on a Galaxy A36).
- **Performance:** None measured.

### Written (source only, unverified)

- **`:core` module:** Quality metrics (mean/histogram, under/over-exposed fraction, variance of Laplacian, frame-to-frame MAD, YCrCb skin coverage with validity rule), assessor with reasons, overlay gate (`POOR` -> original), latency stats (warm-up, mean, median, p95), FPS meter, and benchmark report text.
- **`:app` module:** CameraX `Preview` + `ImageAnalysis` (RGBA, keep-latest) + `ImageCapture`, zoom, exposure compensation, AWB lock (only if reported), lens toggle, and camera state/error display.
- **OpenCV pipeline:** Green channel extraction, brightness/contrast, normalization, Gaussian/median denoise, CLAHE, multiscale Hessian vesselness, thresholding, overlay rendering, and per-stage timings.
- **UI & storage:** Five screens (`SCAN`, `SESSIONS`, `MODELS`, `HARDWARE`, `SETTINGS`), local capture storage, and threshold/processing persistence.
- **Testing:** JVM unit tests (`:core`), instrumented pipeline tests (synthetic images only), and a manual device test checklist.

### Known limitations / pending

- Everything above is unverified; expect compile errors on the first build (versions in `gradle/libs.versions.toml` are unresolved).
- Per-frame allocations remain (new `Bitmap` per processed frame and temporary `Mat` objects); not yet profiled or optimized.
- Vesselness `c`-parameter is frame-adaptive (`0.5 * max structure` per scale); behavior on real skin images is unknown.
- Skin coverage uses a fixed YCrCb color rule (lighting-dependent), and quality thresholds are engineering estimates awaiting calibration.
- Latency measurements only count frames where the pipeline runs (`ORIGINAL` view bypasses the pipeline).
- Camera-pipeline integration tests (lifecycle, capture, error handling) are manual only (see `docs/DEVICE_TEST_CHECKLIST.md`).
- Portrait orientation only; compile/target SDK 35 (Android 15), with Android 16 not yet targeted.
- No NIR/UVC support and no AI model or inference runtime (by design).
- Original Expo prototype was not inspected (see `docs/AUDIT.md`).
