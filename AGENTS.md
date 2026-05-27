# AGENTS.md

## Cursor Cloud specific instructions

This is a native Android demo application (AutoScrollLayout) showcasing auto-scrolling text/view effects. It is a single-module Android app with no backend, no network, and no database.

### Environment

- **JDK 8** is required — the Android Gradle Plugin version used is incompatible with JDK 9+.
  - `JAVA_HOME` must point to `/usr/lib/jvm/java-8-openjdk-amd64`
- **Android SDK** is installed at `/opt/android-sdk`.
  - `ANDROID_HOME` must be set to `/opt/android-sdk`
- **SDK Manager** requires JDK 17+ — temporarily set `JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64` when running `sdkmanager`.

### Build / Lint / Test

All Gradle commands require both `ANDROID_HOME` and `JAVA_HOME` exports:

```bash
export ANDROID_HOME=/opt/android-sdk
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
```

| Task | Command |
|------|---------|
| Build debug APK | `./gradlew assembleDebug --no-daemon` |
| Lint | `./gradlew lint --no-daemon` |
| Unit tests | `./gradlew test --no-daemon` |
| Clean | `./gradlew clean --no-daemon` |

APK output: `app/build/outputs/apk/debug/app-debug.apk`

### Key gotchas

- The original repo used JCenter (shut down) and AGP 2.3.3 (no longer available on any repository). These were upgraded to `mavenCentral()` / Google Maven and AGP 3.2.1 respectively.
- The original `gradle.properties` had a local proxy configured (`127.0.0.1:1080`) — this was removed as it blocks all network operations in CI/cloud environments.
- No test source files exist in the repo; `./gradlew test` runs but reports NO-SOURCE.
- This is a UI-only Android app — there is no emulator in the cloud VM, so full end-to-end testing requires deploying the APK to a device or emulator externally.
