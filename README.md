<div align="center">
  <img src="assets/app_icon.png" width="120" alt="Math Gym app icon" />

  <h1>Math Gym</h1>

  <p><strong>Train your brain! Mental math &amp; speed drills.</strong></p>

  <p>
    A focused Flutter trainer for multiplication tables, squares, cubes, powers,
    square roots, fractions, and timed practice.
  </p>

  <p>
    <img alt="Version 1.0.2+3" src="https://img.shields.io/badge/version-1.0.2%2B3-1F7FA3" />
    <img alt="Android API 24+" src="https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&logoColor=white" />
    <img alt="Flutter 3.50" src="https://img.shields.io/badge/Flutter-3.50-02569B?logo=flutter&logoColor=white" />
    <img alt="Dart 3.14" src="https://img.shields.io/badge/Dart-3.14-0175C2?logo=dart&logoColor=white" />
  </p>
</div>

---

## Features

- **Study tables** — multiplication tables from 1 to 50.
- **Squares, cubes, and powers** — quick reference grids for fast recall.
- **Square roots** — practice from √1 to √10,000.
- **Fractions** — fraction-to-decimal tables for everyday math.
- **Timed practice** — speed quizzes with saved best times and progress.
- **14 languages** — English, Hindi, Bengali, Telugu, Marathi, Tamil,
  Gujarati, Kannada, Malayalam, Punjabi, Spanish, French, German, and Arabic.
- **Themes that fit you** — light/dark mode and five accent colors.
- **Offline-first** — themes, language, Pro status, and practice history stay on
  the device.
- **In-app updates** — download the next signed release and open Android's
  installer without leaving the app.
- **No accounts, ads, analytics, or trackers.**

## Download

1. Open the [latest release](../../releases/latest).
2. Download the universal APK, for example `Math-Gym-1.0.2-release.apk`.
3. Allow installs from your browser or file manager when Android asks.
4. Install and start training.

The universal APK supports `arm64-v8a`, `armeabi-v7a`, and `x86_64`.

> If a debug-signed build is already installed, uninstall it first. Android will
> not install a release APK signed with a different key over it.

## What's new in 1.0.2

- In-app update checks can download the signed APK and open Android's installer.
- New About screen with version, privacy/local-data details, update check, and
  open-source licenses.
- Added a localized app description under the home-screen title.
- Removed personal/indie-developer messaging from the Pro screen.
- Smaller UI and text fixes, plus a version bump to `1.0.2+3`.

## Privacy

Math Gym is designed to work without an account or a backend.

- Theme, language, Pro demo status, and practice history are stored locally in
  `SharedPreferences`.
- Internet access is used only for update checks and downloads you start.
- No accounts, ads, analytics, trackers, or personal data collection.
- Android backup is disabled so a restored device does not bring back stale
  progress or settings.
- **Pro** is a local demo unlock in this build. No payment is processed and
  there is no server-side entitlement check.

## Build from source

### Requirements

- Flutter 3.50.1+ with Dart 3.14+
- JDK 17
- Android SDK platform 36
- Android SDK build-tools 36.1.0

### Commands

```bash
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

The APK is written to `build/app/outputs/flutter-apk/app-release.apk`.

## Release signing

`android/key.properties` and `android/app/math-gym-release.jks` hold the local
release key. Both are git-ignored. Keep a safe backup: losing the key means
future releases cannot update an installed copy, and leaking it lets someone
else sign a malicious update with the same identity.

If the key files are missing, the build falls back to the debug key so local
builds still work, but such an APK must not be distributed.

## Updates

The app checks the latest GitHub release through the GitHub REST API. When a
newer tag is published, the update dialog shows the release notes and offers
**Download &amp; Install**. The APK is downloaded to the app cache, checked, then
handed to Android's package installer. Android asks once to allow installs from
Math Gym (`REQUEST_INSTALL_PACKAGES`); the installer still checks that the new
APK uses the same signing key as the installed copy.

Publish a release with a tag such as `v1.0.2` and attach the signed APK as a
release asset. If the release has no trusted APK asset, the update dialog falls
back to opening the release page.

## Security notes

- No cleartext HTTP traffic is allowed; all network calls use HTTPS.
- Permissions are `INTERNET` and `REQUEST_INSTALL_PACKAGES` (only for an
  explicit in-app update install).
- Updates never install silently. The download URL must belong to this
  repository's releases, redirects are limited to GitHub hosts, the APK ZIP
  header is checked, and the SHA-256 digest is verified when GitHub provides
  one.
- Practice history is stored locally in `SharedPreferences`.



```
