# Launcher3 (KitKat) — Standalone Gradle Build

Standalone Gradle build for AOSP KitKat **Launcher3** (including `WallpaperPicker` and `BackupProtos` protobuf-nano generation), buildable from the command line without Android Studio.

## Prerequisites

- **JDK 17** (`java` / `javac` in `PATH` or `JAVA_HOME` set)
- **Android SDK** (no Android Studio required) with:
  - Platform: `platforms;android-25`
  - Build Tools: `build-tools;35.0.0`
  - Platform Tools (`adb`, optional, for installing/testing)
- **Internet access** on the first build so Gradle can download plugins and dependencies (`com.android.tools.build:gradle`, `com.google.protobuf:protobuf-gradle-plugin`, `protoc`, `support-v13`, and `protobuf-javanano`).

> No global Gradle installation is needed—use the included Gradle wrapper (`./gradlew`).

## SDK Configuration

Point Gradle to your Android SDK using **either**:

1. `local.properties` in the project root (already configured for `/media/pc/data/android-sdk`, gitignored):
   ```properties
   sdk.dir=/media/pc/data/android-sdk
   ```
2. Or the `ANDROID_HOME` environment variable:
   ```bash
   export ANDROID_HOME=/media/pc/data/android-sdk
   ```

If your SDK is missing `android-25` or `build-tools;35.0.0`, install them with `sdkmanager`:
```bash
$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager "platforms;android-25" "build-tools;35.0.0"
```

## Building

From the `Launcher3` directory:

- **Debug APK**:
  ```bash
  ./gradlew assembleDebug
  ```
  Output: `build/outputs/apk/debug/Launcher3-debug.apk`

- **Release APK** (unsigned unless you add a signing config in `build.gradle`):
  ```bash
  ./gradlew assembleRelease
  ```
  Output: `build/outputs/apk/release/Launcher3-release-unsigned.apk`

- **Clean build**:
  ```bash
  ./gradlew clean assembleDebug
  ```

## Installing & Testing via ADB

Install on a connected device or emulator (e.g., `emulator-5554`):
```bash
adb -s emulator-5554 install -r build/outputs/apk/debug/Launcher3-debug.apk
```

Launch directly:
```bash
adb -s emulator-5554 shell am start -n com.android.launcher3.kitkat/com.android.launcher3.Launcher
```

Or press the **Home** button on the device/emulator to select Launcher3 from the Home app chooser.

## Notes on the Standalone Gradle Setup

- **Side-by-side Application ID**: `build.gradle` sets `applicationId 'com.android.launcher3.kitkat'` and uses `${applicationId}` / `BuildConfig.APPLICATION_ID` for provider authorities and permissions so the APK installs alongside a preinstalled system `com.android.launcher3` (e.g., on Android 7.1). To build with the original package ID, change `applicationId` in `build.gradle`.
- **Protobuf (`protos/backup.proto`)**: Automatically compiled into `com.android.launcher3.backup.BackupProtos` using `com.google.protobuf` Gradle plugin with the `javanano` builtin.
- **Modern SDK & AAPT2 compatibility**:
  - Replaced removed `android.util.FloatMath` calls with `java.lang.Math` (required on Android 6.0+ / API 23+).
  - Replaced legacy AOSP `<add-resource>` tags and duplicate `WallpaperPicker` resource entries for `aapt2`.
  - Updated XML `xmlns:launcher` declarations from `http://schemas.android.com/apk/res-auto/com.android.launcher3` to `http://schemas.android.com/apk/res-auto`.

## Screenshots

<p>
  <img src="screenshots/workspace.png" alt="Workspace" width="260" />
  <img src="screenshots/drawer.png" alt="App Drawer" width="260" />
</p>
