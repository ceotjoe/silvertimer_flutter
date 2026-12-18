# Changelog

All notable changes to SilverTimer are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- `flutter_local_notifications` 22.3.3 → 23.0.4. Android now compiles against API 37 (`compileSdk = 37`), which the plugin and `androidx.core` 1.19 require; `minSdk` and `targetSdk` are unchanged (ADR 0012).

## [2.4.2] - 2026-11-16

Maintenance release: Flutter SDK and dependency updates, CI and artwork; no changes to app behaviour.

### Changed

- Dependency updates: `go_router` 17.3 → 18.1.4, `flutter_riverpod` 3.4.3 → 3.5.0, `riverpod_annotation` 4.0.7 → 4.0.8, `riverpod_generator` 4.0.9 → 4.0.10, `drift` 2.35.2 → 2.35.4, `drift_dev` 2.35.1 → 2.35.3, `sqlite3` 3.7.1 → 3.9.1, `flutter_local_notifications` 22.3.2 → 22.3.3; fastlane 2.241.1 → 2.241.2; `ruby/setup-ruby` 1.333.0 → 1.338.0; Gradle wrapper 9.8.1 → 9.9.1 and the Android Gradle plugin.
- Flutter 3.50.0 is now the pinned SDK in all workflows; Material and Cupertino come from the new `material_ui` and `cupertino_ui` packages (ADR 0011).
- CodeQL `init` and `analyze` actions bumped to 4.39.3 together; Dependabot now groups `github/codeql-action/*` so they never diverge.

### Fixed

- Release workflow: Ruby pinned to 3.3.13 (was 3.3.6); `ubuntu-latest` is now Ubuntu 26.04, where only the latest patch of each Ruby series is built, so the Android job failed at `setup-ruby`.

### Added

- App Store product page header (3840×1646) and search results (3840×2560) artwork and the Google Play feature graphic (1024×500) in English and German, opaque RGB PNGs, with their generator script in `design/app-store-art/`.

## [2.4.1] - 2026-10-25

Maintenance release: tooling, CI, documentation and dependency updates; no changes to app behaviour.

### Added

- `docs/` index and architecture decision records: an ADR template and ADRs 0001–0010 documenting existing decisions (state management and navigation, the wall-clock-anchored timer, persistence, pure calculation logic, SPM-only iOS/macOS, GPL-3.0-or-later, release automation, branching and merge policy, supply-chain pinning). The PR template and CONTRIBUTING ask for an ADR when a significant decision is made.
- Community files: `CODEOWNERS`, a pull request template with a Definition of Done, bug report / feature request / translation issue forms (blank issues disabled; security reports go to private vulnerability reporting), `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` (Contributor Covenant 2.1), aligned with the sibling Tideline and FoxGrid projects.
- `.github/dependabot.yml`: weekly updates for pub (minor/patch grouped), GitHub Actions (workflows and the local `setup-flutter` action) and Gradle, monthly for the Bundler/fastlane gems. The Flutter version pinned in `FLUTTER_VERSION` is not covered and must still be bumped by hand.
- **CI workflow** (`.github/workflows/ci.yml`) running on every pull request and push to `main`: dependency resolution with `--enforce-lockfile`, a generated-code freshness check (`tool/check_generated.sh`: `build_runner` + `flutter gen-l10n` must leave no diff), a formatting check of hand-written Dart files (`tool/check_format.sh`), `flutter analyze --fatal-infos --fatal-warnings`, and `flutter test`.
- Local composite action `.github/actions/setup-flutter` that installs a pinned Flutter release (3.47.7) with SDK and pub caches, shared with the sibling Tideline project's setup.

### Fixed

- Release workflow: Ruby is now pinned to 3.3.6 via `.ruby-version` (read by `setup-ruby`); the Android and iOS jobs failed at `bundle install` because `excon 1.7.2` requires Ruby ≥ 3.3 and 3.2 was hard-coded.

### Changed

- `CLAUDE.md` rewritten in the structure used by Tideline: Workflow, Architecture rules, i18n rules, code style, Versioning, Documentation with a docs map, supply-chain rules, a Definition of Done and a command list. Reasons now live in `docs/adr/`; it also records the squash-merge branching flow, the SPM-only rule and the four-language ARB rule.
- **Branching model:** the long-lived `dev` branch is retired. Work happens on short-lived branches that are squash-merged into `main` (merge commits and rebase merges are disabled, branches are deleted on merge). CodeQL now runs on pull requests into `main` only. Documented in `CLAUDE.md`.
- Dependency updates (Dependabot group, regenerated code committed): `drift` 2.34.4 → 2.35.2, `drift_dev` 2.34.0 → 2.35.1, `flutter_riverpod` 3.3.2 → 3.4.3, `riverpod_annotation` 4.0.3 → 4.0.7, `riverpod_generator` 4.0.4 → 4.0.9, `freezed` 3.2.6-dev.1 → 4.0.1 (stable; generated `*.freezed.dart` reformatted), `mockito` 5.6.4 → 5.8.1, `flutter_local_notifications` 22.3.0 → 22.3.2, `package_info_plus` 10.2.1 → 10.2.2, `shared_preferences` 2.5.5 → 2.5.6, `sqlite3` 3.5.2 → 3.7.1, `timezone` 0.11.1 → 0.11.2, `url_launcher` 6.3.2 → 6.3.3.
- **Release automation consolidated** into a single `.github/workflows/release.yml`, started by pushing a `vX.Y.Z` tag. It checks the tag against the `pubspec.yaml` version and the `CHANGELOG.md` section, then builds and publishes web (GitHub Pages), Android (Play Store internal track) and iOS (TestFlight), and finally creates the GitHub release with the CHANGELOG section as notes. Running it manually (_Run workflow_) is a dry run unless the new **publish** checkbox is ticked on a tag: it builds everything, publishes nothing, and never waits for approval (fastlane skips uploads when `DRY_RUN=true`). On tag runs the store jobs use the `production` environment, so a required reviewer there gates each release. Process and secrets: new `docs/release.md`.
- `scripts/` renamed to `tool/` (`bump_version.sh`, `take_screenshots.sh`), matching the sibling projects. `bump_version.sh` now prints the PR-then-tag steps.
- All GitHub Actions in every workflow are now pinned to full commit SHAs (with the version in a trailing comment), so a moved tag cannot change what runs. `actions/checkout` moves from v4 to v7.0.1 to match CI.
- Deploy, CodeQL and screenshot workflows install Flutter through the local `setup-flutter` action at the pinned version (`FLUTTER_VERSION` in each workflow's `env`, currently 3.47.7) instead of `subosito/flutter-action` on the moving `stable` channel. When bumping Flutter, update that value in all workflows.
- Reformatted `test/shared/widgets/app_width_constraint_test.dart`, the only hand-written file that was not `dart format` clean.

### Removed

- Unused `cupertino_icons` dependency (nothing in the app referenced `CupertinoIcons`; the app's Cupertino widgets and colors come from Flutter's own `cupertino.dart`).
- `bump-version.yml`, `create-release-tag.yml`, `deploy-web.yml`, `deploy-ios.yml` and `deploy-android.yml`, replaced by `release.yml`. The auto-tag workflow is gone because a tag pushed with `GITHUB_TOKEN` never started the deploy workflows (they were being run by hand); tag releases yourself as described in `docs/release.md`.

### Security

- Bumped `fastlane` from 2.237.0 to 2.241.0, which lifts its `rubyzip` pin and lets the transitive `rubyzip` gem move from 2.4.1 to 3.7.0, fixing a path traversal vulnerability (Dependabot alert #14, high severity, patched in 3.4.0). `fastlane` only runs in CI/local release tooling, not in the shipped app. Other gems in `Gemfile.lock` (e.g. `aws-sdk-*`) were updated transitively.

## [2.4.0] - 2026-09-15

### Changed

- **Web and macOS** now letterbox the app to a phone-width column (max 480 logical px, centered, `colorScheme.surfaceContainer` backdrop) instead of stretching phone-designed layouts to the full browser/window width. Implemented as a single `AppWidthConstraint` wrapper (`lib/shared/widgets/app_width_constraint.dart`) in `MaterialApp.router`'s `builder`, gated on `kIsWeb` / `TargetPlatform.macOS`. iOS, Android, Windows, and Linux are unaffected.
- **Web/PWA app icon** now matches the Liquid Glass droplet + clock redesign shipped for iOS/macOS in 2.3.0, instead of the old flat rainbow "Ag" icon. Since Icon Composer's `.icon` format has no web equivalent, `web/favicon.png` and `web/icons/*.png` are rasterized from a new flat SVG fallback (`design/app-icon/web-fallback/`) built from the same gradient colors as `AppIcon.icon/icon.json`. Android's launcher icon is still the old flat design.
- CodeQL workflow now triggers on `pull_request` only (targeting both `main` and `dev`, plus the existing weekly schedule) instead of `push` + `pull_request`. The old config double-ran both scans (one on `ubuntu-latest`, one on the pricier `macos-latest` Swift job) whenever a commit landed on `dev` while a `dev → main` PR was open, and never scanned PRs into `dev` at all. Added a `concurrency` group so repeated pushes to an open PR don't stack up either.

### Security

- Bumped the transitive `json` gem (via `fastlane`) from 2.19.2 to 2.21.2, fixing [GHSA-x2f5-4prf-w687](https://github.com/advisories/GHSA-x2f5-4prf-w687) (CVE-2026-54696, low severity): a heap out-of-bounds write in `JSON.dump(obj, io)`'s IO-streaming path. `fastlane` only runs in CI/local release tooling, not in the shipped app.

## [2.3.0] - 2026-09-15

### Changed

- Upgraded the Flutter framework from 3.44.6 to **3.47.2** (Dart 3.12.2 → **3.13.2**). Dart SDK constraint raised to `^3.13.0`. `dart format` reflows to the updated `dart_style`; localizations and `build_runner` outputs regenerated under the new toolchain.
- **Android** toolchain migrated to the Flutter 3.47 verified stack: Android Gradle Plugin 8.11.1 → **9.1.0**, Gradle 8.14 → **9.3.1**, Kotlin Gradle Plugin 2.2.20 → **2.4.0**. The removed `kotlinOptions {}` DSL is replaced by the top-level `kotlin { compilerOptions { jvmTarget } }` block; core-library desugaring and the release signing config are unchanged.
- **Android** `compileSdk` and `targetSdk` are now **36** (Android 16) — meets Google Play's 2026 target-API requirement — and `minSdk` is now **24** (Android 7.0), up from 21. **Android 5.0–6.0 (API 21–23) is no longer supported.**
- **iOS** minimum deployment target raised from **13.0 to 15.0** (Flutter 3.47's supported floor). **iOS 13 and 14 are no longer supported.** Built with Xcode 26 / the iOS 26 SDK.
- **macOS** minimum deployment target raised from **10.15 to 12.0** (Flutter 3.47's supported floor).
- Dependency bumps within existing constraints: `audioplayers` 6.7.1 → 6.8.1, `drift` 2.34.0 → 2.34.4, `drift_flutter` 0.3.0 → 0.3.1, `flutter_local_notifications` 22.0.1 → 22.3.0, `go_router` 17.3.0 → 17.5.0, `package_info_plus` 10.1.0 → 10.2.1, `json_serializable` 6.14.0 → 6.14.1, plus transitive updates.
- **App icon** (iOS + macOS) redesigned for Liquid Glass: replaced the flat `AppIcon.appiconset` (rainbow gradient background, "Ag" text, baked-in metallic bevel) with an Icon Composer `AppIcon.icon` — layered droplet + clock glyph with system-applied specular/blur and Default/Dark/Mono appearance variants. Source layers in `design/app-icon/`. Android and web icons are unchanged.

### Removed

- Deleted the orphaned `lib/core/services/live_activity_service.dart`: it imported the `live_activities` package (never declared in `pubspec.yaml`) and was referenced nowhere, so it only broke `flutter analyze`. Revisit iOS Live Activities from git history when the feature is actually built.

### Known issues

- `audioplayers_android` and `package_info_plus` still apply the Kotlin Gradle Plugin, so `android.builtInKotlin` stays `false` for now (Flutter warns but builds succeed). Resolving this needs the deferred breaking dependency upgrades (`go_router` 18, `freezed` 4, `flutter_riverpod` 3.4).

## [2.2.0] - 2026-07-18

### Added

- Device database: maintain a personal library of electrolysis generators (name, current in mA, auto polarity switching flag) under a new "Manage Devices" screen (`/devices`), reachable from a device picker on the Calculator screen. Ships with 3 seeded generic devices (5mA/10mA/20mA), fully user-editable/deletable.
- Selecting a device on the Calculator screen sets its current automatically; a "Custom" option preserves manual mA entry. The last-selected device (or "Custom") is remembered across app restarts.
- Devices with auto polarity switching enabled skip the electrode-cleaning-reminder alarms for that timer run.
- History entries now record a snapshot of the device used (name, current, auto polarity) at completion time, shown in the session list — accurate even if the device is later edited or deleted.

### Security

- Bumped `faraday` (1.10.5 → 1.10.6) and `excon` (0.112.0 → 1.6.0) in `Gemfile.lock`, fixing Dependabot alerts for [CVE-2026-54297](https://github.com/ceotjoe/silvertimer_flutter/security/dependabot/11) (high — uncontrolled recursion DoS in Faraday's nested query parameter decoder) and [CVE-2026-54171](https://github.com/ceotjoe/silvertimer_flutter/security/dependabot/12) (moderate — Excon's redirect follower failed to redact sensitive headers). Both are transitive `fastlane` dependencies used only for release tooling, not shipped in the app.

## [2.1.5] - 2026-07-12

### Fixed

- App failed to start on release builds (2.1.4/40): AGP's resource shrinker stripped `ic_notification` since it's only referenced from Dart, causing `NotificationService.initialize()` to throw `PlatformException(invalid_icon)` before `runApp()` — added `android/app/src/main/res/raw/keep.xml` with `tools:keep` to protect it

## [2.1.4] - 2026-06-19

### Fixed

- Android edge-to-edge display now works correctly on all devices (resolves Play Store warning): updated launch/normal theme parents to `Theme.AppCompat` and added explicit `WindowCompat.setDecorFitsSystemWindows` call in `MainActivity`
- Black screen on startup on Android 14 (API 34): `WindowCompat.setDecorFitsSystemWindows` was called after `super.onCreate()`, causing a window re-layout after Flutter attached its view; moved to before `super.onCreate()`

## [2.1.3] - 2026-06-16

### Fixed

- `CupertinoNavigationBar` now respects dark mode via `_CupertinoAdaptiveNavigationBar` wrapper that reads `Theme.of(context).colorScheme`
- Hardcoded colours in timer screen causing low contrast in dark mode: progress ring background uses `surfaceContainerHighest`, cleaning countdown uses `colorScheme.tertiary`, tick marks use theme-aware light/dark colours
- Completion dialog icon and MaterialBanner icon now use `colorScheme.primary` instead of hardcoded white
- iOS timer screenshot was missing because `find.widgetWithIcon(FilledButton)` does not match `CupertinoButton`; fixed with `Key('start_timer_button')` + `find.byKey()`
- Tap crosshair visible in screenshots; `_decayCrosshair()` pumps 8 frames before each capture
- `timeDilation` reset to `1.0` at end of test body to satisfy `_verifyInvariants` assertion
- `TimerController._onTick` guards `ref.mounted` before state writes, preventing `UnmountedRefException` after provider disposal
- frameit `_framed.png` files now replace originals; PNG alpha removed with correct dark background colour via ImageMagick

## [2.1.2] - 2026-06-15

### Fixed

- `SettingsController` async setters now guard state writes with `ref.mounted` check, preventing `UnmountedRefException` after provider disposal (visible during screenshot test teardown)
- Notification permission dialog suppressed during screenshot captures via `--dart-define=SCREENSHOT_MODE=true`

### Changed

- Screenshot lane updated to current hardware: iPhone 17 Pro Max, iPad Pro 13-inch (M5), Pixel 10 Pro; iPhone 14 Plus and Android tablet device removed
- Android locale switching replaced with rootless per-app locale API (`cmd locale set-app-locales`) — works on Play Store system images
- Added `scripts/take_screenshots.sh` as a single local entry point for both iOS and Android screenshot generation
- Generated screenshot images excluded from version control (`.gitignore`); `Framefile.json` and `title.strings` retained

## [2.1.1] - 2026-06-15

### Fixed

- Alarm could not be dismissed when the timer completed while the user was on a different tab: `WidgetsBindingObserver` moved from `TimerScreen` to `AppScaffold` so `onAppResumed()` fires regardless of the active tab
- Added a global `MaterialBanner` in `AppScaffold` that appears on timer completion and provides a "Done" button visible from any tab, stopping the looping alarm without requiring navigation to the Timer tab
- Completion dialog changed to `barrierDismissible: true` so it can be dismissed even if its navigator context becomes stale after a tab switch

### Added

- Liquid Glass support (Steps 1 & 2): platform detection helper and frosted glass navigation bar for iOS and macOS
- `GlassNavigationBar` widget: `BackdropFilter` blur + semi-transparent surface, animated icon/label switching, dark mode aware
- `AppScaffold` now renders a full-bleed body with the glass bar floating on top on Apple platforms; Material `NavigationBar` unchanged on Android/web
- Liquid Glass Step 3: `adaptiveAppBar` factory returns `CupertinoNavigationBar` on iOS/macOS and Material `AppBar` on all other platforms; applied to all five screens
- Liquid Glass Step 4: `GlassCard` widget with `BackdropFilter` blur and semi-transparent tint on iOS/macOS; falls back to Material `Card` elsewhere; applied to `ResultCard`
- Liquid Glass Step 5: `AdaptiveFilledButton` and `AdaptiveOutlinedButton` render `CupertinoButton` on iOS/macOS; `AdaptiveTextFormField` and `AdaptiveTextField` render Cupertino-styled filled inputs on iOS/macOS; applied to calculator, timer, and settings screens
- Liquid Glass Step 6: `AppCupertinoColors` with `CupertinoDynamicColor` constants replace all hardcoded brightness checks in glass widgets; colors now resolve automatically for light/dark mode via the system semantic color system

### Changed

- macOS window opens in portrait mode (390×844) with iPhone-sized min/max constraints for a phone-like experience
- Removed CocoaPods integration from macOS and iOS; all plugins now use Swift Package Manager (faster builds)
- Fixed Dependabot security alerts: bumped jwt (→3.2.0) and addressable (→2.9.0) in Gemfile.lock; activesupport alerts resolved by CocoaPods removal

### Changed

- Bumped 25 transitive and direct dependencies to latest compatible versions (Tier 1 patch/minor upgrades): audioplayers 6.7.1, cupertino_icons 1.0.9, shared_preferences 2.5.5, and assorted transitive packages
- Upgraded all Tier 2 major dependencies: drift 2.34, drift_flutter 0.3, freezed 3.x, json_annotation 4.12, json_serializable 6.14, flutter_riverpod 3.x, riverpod_annotation/generator 4.x, go_router 17.x, flutter_local_notifications 22.x, timezone 0.11, package_info_plus 10.x, build_runner 2.15, sqlite3_flutter_libs 0.6
- Migrated notification_service.dart to flutter_local_notifications v22 named-parameter API (show/zonedSchedule/initialize); removed deprecated UILocalNotificationDateInterpretation
- Replaced StateProvider with NotifierProvider in timer_controller.dart (StateProvider removed in Riverpod v3)
- Removed redundant flutter_riverpod imports in files that already import riverpod_annotation
- Removed explicit kotlin-android Gradle plugin from app/build.gradle.kts; Kotlin is now provided by the Flutter Gradle Plugin (built-in Kotlin migration)

## [2.1.0] - 2026-03-18

### Added

- Fastlane integration for Android and iOS CI/CD pipelines — replaces raw
  shell scripts with `upload_to_play_store` and `upload_to_testflight` for
  richer error output and more reliable codesigning

### Changed

- CI codesigning switched to manual style (`CODE_SIGN_STYLE = Manual`) in
  Xcode project; certificate and provisioning profile injected via GitHub
  Secrets at build time
- CocoaPods added to Gemfile so `pod` is available in the Ruby 3.2
  environment used by Fastlane — fixes "CocoaPods broken" error in CI

### Fixed

- `build.gradle.kts` unresolved `java.util` / `java.io` references and
  deprecated `jvmTarget` DSL corrected
- Android versionCode aligned to 35 to match existing Play Store history
- Provisioning profile UUID extraction now uses a temp file instead of
  piping to PlistBuddy (pipe seek not supported)
- Fastfile `sh()` commands prefixed with `cd ..` to run from project root
- AAB upload path corrected to absolute `ROOT`-based path

## [2.0.1] - 2026-03-18

### Added

- Android and iOS CI/CD workflows deploying AAB to Play Store internal track
  and IPA to TestFlight on every push to `main`
- `ios/ExportOptions.plist` for App Store IPA export

### Changed

- Android `applicationId` changed to `com.it_web_service.silvertimer` to match
  existing Play Store listing
- iOS and macOS bundle identifier changed to `com.ITWebService.SilverTimer` to
  match existing App Store listing
- Android `MainActivity.kt` moved to new package `com.it_web_service.silvertimer`
- Settings screen: unit labels (PPM / mA) moved to the left of their input fields
  for cleaner alignment; both fields now display integer values only
- Settings screen: theme selector centred
- Settings screen: version number now reads dynamically from `package_info_plus`
  instead of being hardcoded
- Typical current range hint updated from "0.5–3 mA" to "5–40 mA" across all
  four locales (EN, DE, FR, ES)
- Default first-launch values updated: Water Volume 500 ml, Target Concentration
  25 PPM
- Fixed: settings values (PPM, mA) were not persisted when navigating away without
  dismissing the keyboard — now saved in `dispose()`
- Fixed: `build.gradle.kts` imports and deprecated `jvmTarget` DSL corrected for
  compatibility with current Kotlin Gradle plugin
- CLAUDE.md: versioning and documentation rules strengthened; absolute script path
  added

## [2.0.0] - 2026-03-18

### Added

- Info tab (4th navigation tab) with About screen: app name, live version number,
  app icon, author credit ("by Jörg Holzapfel"), and link to hosted help page
- Multilingual help page at `/silvertimer_flutter/help/` with automatic browser
  language detection redirecting to EN, DE, FR, or ES sub-pages; manual language
  switcher on every page; shared CSS (`help.css`)
- `package_info_plus` integration — version number on Info screen always reflects
  the actual installed build
- `url_launcher` integration — help link opens in the system browser

### Changed

- App display name corrected to "SilverTimer" on all platforms (was
  "silvertimer_flutter" on Android, "Silvertimer Flutter" on iOS,
  "silvertimer_flutter" on macOS)
- Alarm-clock notifications upgraded: separate high-priority alarm channel with
  `AudioAttributesUsage.alarm`, `AndroidScheduleMode.alarmClock` (bypasses Doze),
  `InterruptionLevel.timeSensitive` on iOS/macOS (bypasses Focus/DND), looping
  in-app alarm sound via `audioplayers`, full-screen intent on lock screen
- Version bump tooling added: `scripts/bump_version.sh`, GitHub Actions
  `bump-version.yml` workflow, auto-tagging step in `deploy-web.yml`
- `CHANGELOG.md` introduced

## [1.0.0] - 2026-03-18

### Added

- Faraday's Law calculator: enter water volume (mL or L), electrode current (mA),
  and target PPM concentration to compute the required electrolysis run time
- Circular countdown timer with wall-clock anchoring — stays accurate when the app
  is backgrounded, screen is locked, or device is restarted
- Electrode cleaning reminders: configurable interval (5–30 min), scheduled as
  OS notifications so they fire even when the app is backgrounded or killed
- Alarm-clock completion notification using `AlarmManager.setAlarmClock()` on
  Android (bypasses Doze mode) and `InterruptionLevel.timeSensitive` on iOS/macOS
  (bypasses Focus/DND); looping in-app alarm sound via `audioplayers`
- Session history persisted with Drift/SQLite; every completed run is auto-saved
- Settings screen: light/dark/system theme, default PPM, current (mA), volume unit,
  notification toggle, cleaning alarm enable/interval
- Full localisation in English, German, French, and Spanish (`flutter gen-l10n`)
- Info screen showing live app version (`package_info_plus`), app icon, author
  credit, and link to the hosted help page
- Multilingual help page hosted on GitHub Pages (`/help/`) with automatic browser
  language detection (EN, DE, FR, ES) and a manual language switcher
- iOS, Android, macOS, and Web (PWA) build targets
- Custom SilverTimer app icon across all platforms
- GitHub Actions workflow deploying Flutter web to GitHub Pages on every push
  to `main`

[Unreleased]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.4.2...HEAD
[2.4.2]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.4.1...v2.4.2
[2.4.1]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.1.5...v2.2.0
[2.1.5]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.1.4...v2.1.5
[2.1.4]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.1.3...v2.1.4
[2.1.3]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.1.0...v2.1.1
[2.0.1]: https://github.com/ceotjoe/silvertimer_flutter/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/ceotjoe/silvertimer_flutter/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/ceotjoe/silvertimer_flutter/releases/tag/v1.0.0
