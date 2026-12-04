# 12. Android compileSdk 37 for flutter_local_notifications 23

- Status: accepted
- Date: 2026-12-04

## Context

`flutter_local_notifications` 23.0.0 raised its `compileSdk` to 37 and its Android Gradle plugin to 9.1.1
([changelog](https://pub.dev/packages/flutter_local_notifications/changelog)); `androidx.core:core-ktx` 1.19.0, which it pulls in,
needs 37 too. The app used `flutter.compileSdkVersion`, which is 36 in Flutter 3.50.0, so the Dependabot PR (#102) failed
`:app:checkDebugAarMetadata` in the CodeQL Android build. The project's AGP 9.5.1 and Flutter 3.50.0 already meet the plugin's other
minimums (AGP 9.1.1, Flutter 3.44). The plugin's public Dart API (`initialize`, `show`, `zonedSchedule`, `cancel`) did not change.

## Decision

- Set `compileSdk = 37` explicitly in `android/app/build.gradle.kts`.
- Keep `minSdk` and `targetSdk` on Flutter's defaults. `compileSdk` only decides which APIs we can compile against; it does not change
  runtime behaviour or the devices the app can be installed on.

## Consequences

- The Android build works with `flutter_local_notifications` 23 and `androidx.core` 1.19.
- Developers and CI need the Android API 37 platform; the Android Gradle plugin downloads it when the SDK licences are accepted.
- Follow-up: when a Flutter upgrade makes `flutter.compileSdkVersion` 37 or later, go back to it and mark this ADR superseded.
- 23.0.3/23.0.4 changed iOS/macOS trigger scheduling to the Gregorian calendar, and 23.0.0 denies background activity launches on
  Android 14+. Check pre-scheduled completion and cleaning notifications on devices before releasing (ADR 0003).
