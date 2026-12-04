# CLAUDE.md

Guidance for Claude Code when working in this repository. There is no README, so this file
and the code are the reference.

## What this is

TapeWear is a native Android research app (Kotlin, Camera2, Android Views) that registers and
authenticates a physical pattern with the phone camera. A locator model finds the pattern in
a frame, an embedder turns the crop into a vector, and the vector is compared by cosine
similarity with the template enrolled for a pattern slot. An experiment mode logs the trials
of a user study to CSV files. The app's visible name is TAWRing. `app` is the only module.

- Application ID and namespace: `com.example.tapewear`
- SDK levels: min 24, target 36, compile 36
- Build: Gradle 8.13 (wrapper), Android Gradle Plugin 8.13.2, Kotlin 2.0.21, TensorFlow Lite
  2.17.0

## Commands

```bash
./gradlew :app:assembleDebug     # debug APK in app/build/outputs/apk/debug/
./gradlew :app:assembleRelease   # minified release APK; the build files set no signing
```

- The Android SDK location comes from `local.properties`, which is not committed.
- Plugin and library versions are in `gradle/libs.versions.toml`; TensorFlow Lite is declared
  in `app/build.gradle.kts`.
- There are no automated tests of the app's code. `ExampleUnitTest` and
  `ExampleInstrumentedTest` are the Android Studio template files.

## Where things are

Under `app/src/main/java/com/example/tapewear/`:

- `ui/`: the four screens in `main/`, `register/`, `auth/` and `settings/`. `RegisterActivity`
  and `AuthenticateActivity` are the largest files and hold the Camera2 code of their screens.
- `ml/`: `ModelManager.kt` (the YOLO and TAW-Loc locators and the classical embedder),
  `TfLiteEmbedder.kt` (the neural embedder), `ScoringEngine.kt` (detect, embed, score) and
  `CrossAuthEngine.kt` (similarity matrix of all enrolled tags).
- `data/`: enrollment templates, experiment state, settings and the embedding archive.
- `config/AuthConfig.kt`: every threshold and default. `Quality.kt`: the frame quality gates.
  `MetricsLogger.kt`: the CSV logs.
- `app/src/main/assets/`: the three TensorFlow Lite models.
- `Questionnaire and Consent Form/`: the two documents of the user study.

## Things to know before changing code

- **The tracked files were anonymized for a review artifact** (commits "Anonymize review
  artifact identifiers" and "Prepare anonymous artifact submission"). Do not add names of
  people, labs or institutions to the code, the resources or the documents.
- **Model files.** `best_float32.tflite` (YOLO locator, about 11 MB),
  `tawloc_v1_maskrect_float32.tflite` (TAW-Loc locator, about 3 MB) and
  `tapewear_embedder.tflite` (embedder, about 1 MB) are loaded by these names. Do not replace
  a model without being asked.
- **No fallback locator.** `OverlayDetector` returns no detections on purpose; its log message
  says it is disabled for research runs. Do not add a fallback.
- **Tuned values.** The defaults in `AuthConfig.kt` and `Quality.kt` decide which frames are
  used and what counts as a match. `SettingsStore.kt` saves the ones the Settings screen can
  change. Do not change a default as a side effect of other work.
- **Demo mode needs a file that is not committed.** With `AuthConfig.DEMO_MODE` on, the
  register and authenticate screens read frames from the asset `1.mp4`, which `.gitignore`
  leaves out.
- **Experiment logs hold participant and operator IDs.** They are written on the phone under
  the app's external files, in `Documents/TapeWear_Metrics`. Do not add exported logs or
  archives to the repository.
- **A built APK is committed.** `app/release/` holds `app-release.apk` (17 MB) with its
  metadata and baseline profiles. It was last updated before the TAW-Loc locator was added,
  so it is older than the source. Do not rebuild, replace or delete it without being asked.
- **ABIs.** Debug builds include `arm64-v8a` and `x86_64`; release builds only `arm64-v8a`.
  The release build type minifies and shrinks resources, and `app/proguard-rules.pro` keeps
  the TensorFlow Lite classes.
- **Some `.idea/` files are tracked.** Do not commit incidental changes that Android Studio
  makes to them.

## Writing style

Recent commit subjects are in the imperative and sentence case with no period, for example
"Add configurable TAW-Loc detector backend" and "Tune YOLO NMS threshold". The history also
has one-word subjects such as "model" and "update"; follow the first form.
