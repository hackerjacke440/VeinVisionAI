# VeinVision AI (Research Prototype)

Native Android (Kotlin, Jetpack Compose, CameraX, OpenCV) vein-pattern visualization research app for the Samsung Galaxy A36 5G.

> [!WARNING]
> VeinVision AI is an experimental research and educational application. It is not a medical device and must not be used to make clinical decisions or guide needle insertion.

**Status:** Source written — not yet built or tested on a device (see `DEVLOG.md`).

## Modules

- **`:core`** — Frame quality metrics, YCrCb skin coverage rules, overlay gating, latency statistics, and FPS metering.
- **`:app`** — CameraX preview/analysis/capture pipeline, OpenCV vesselness processing, and Compose UI (`SCAN`, `SESSIONS`, `MODELS`, `HARDWARE`, `SETTINGS`).

## Build

Requires Android Studio / Android SDK 35 and network access to Google and Maven Central:

```bash
# First time only, with a local Gradle installation:
gradle wrapper --gradle-version 8.9

./gradlew :core:test                       # JVM unit tests (quality metrics, thresholds, latency stats)
./gradlew :app:assembleDebug               # Debug APK -> app/build/outputs/apk/debug/
./gradlew :app:connectedDebugAndroidTest   # OpenCV pipeline tests (requires a device or emulator)
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

<!-- YOLO achievement test commit -->
> **Note:** Library versions in `gradle/libs.versions.toml` were chosen without resolving them; bump if Gradle sync reports any conflicts.

## Research Scope and Validation

VeinVision AI explores smartphone-based visualization of superficial vein patterns using camera-based image processing.

The research prototype focuses on:

- **Image acquisition:** CameraX-based frame capture and analysis.
- **Image processing:** OpenCV-based vesselness enhancement.
- **Frame quality:** Skin coverage and image-quality assessment.
- **Visualization control:** Overlay gating based on processing conditions.
- **Performance monitoring:** Frame rate and processing-latency statistics.

### Validation Priorities

The prototype should be evaluated in the following areas:

1. Image quality and consistency under different lighting conditions.
2. Stability of vein-pattern visualization across different skin appearances.
3. Processing latency and frame-rate performance.
4. Reliability of camera acquisition and analysis.
5. Device compatibility and resource consumption.

All results should be documented in the project development log and device-testing checklist.

**Research limitation:** These objectives are experimental. No diagnostic accuracy, clinical effectiveness, or suitability for vascular access has been established.
Co-authored-by: HackerJackeProject <eljihanibilal@gmail.com>
## Layout
- `core/` pure Kotlin/JVM: quality metrics, assessor, view gate, latency/FPS, processing config. Unit-testable without Android.
- `app/` Android: CameraX controller, FrameAnalyzer, OpenCV `VesselnessPipeline`, Compose UI (SCAN, SESSIONS, MODELS, HARDWARE, SETTINGS).
- `docs/` AUDIT.md, decisions/, DEVICE_TEST_CHECKLIST.md.
<!-- YOLO achievement test commit -->
