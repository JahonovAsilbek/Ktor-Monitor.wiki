# Contributing

Bug reports, ideas and pull requests are welcome.

- **Bugs and ideas:** [Issues](https://github.com/JahonovAsilbek/Ktor-Monitor/issues). Include the
  library version, Ktor version, platform, and steps to reproduce.
- **Pull requests:** keep them focused, with tests for behaviour changes.

## Requirements

- **JDK 17**
- **Android SDK** (for the Android modules and sample)
- **Xcode** on an Apple silicon Mac (for iOS)

## Project layout

| Path | Contents |
|---|---|
| `ktor-monitor/` | the KMP core |
| `ktor-monitor-ui/` | the Android UI |
| `ios/KtorMonitorUI/` | the Swift package (`Package.swift` is at the repository root, where SwiftPM looks) |
| `sample/`, `sample-shared/`, `ios/Sample/` | sample apps |
| `docs/` | design notes and screenshots |

## Building and testing

```bash
# Kotlin tests (JVM host and iOS simulator), public API check, lint, Android sample
./gradlew :ktor-monitor:testAndroidHostTest :ktor-monitor:iosSimulatorArm64Test \
          checkKotlinAbi :ktor-monitor-ui:lintDebug :sample:assembleDebug

# Swift package tests
xcodebuild test -scheme KtorMonitorUI \
  -destination 'platform=iOS Simulator,name=iPhone 16' CODE_SIGNING_ALLOWED=NO
```

These are the same steps CI runs on every pull request.

- **Public API.** If you change the public API on purpose, update the ABI dump in
  `ktor-monitor/api` with `./gradlew updateKotlinAbi` and commit it.
- **iOS bridge contract.** If you change the JSON the bridge sends, rewrite the fixtures with
  `./gradlew :ktor-monitor:testAndroidHostTest -PrecordFixtures` and commit
  `ios/KtorMonitorUI/Tests/KtorMonitorUITests/Fixtures`. CI fails when the committed fixtures differ
  from what the Kotlin tests produce, and the Swift tests decode those same files.

## Running the samples

- **Android:** `./gradlew :sample:installDebug`
- **iOS:** open `ios/Sample/Sample.xcodeproj` and run the `Sample` scheme. On a device, pick your
  team and change the bundle identifier first. Its build phase runs Gradle, which needs a JDK that
  Xcode can find (`JAVA_HOME`, or `/usr/libexec/java_home`).

Both samples make calls against [httpbin.org](https://httpbin.org) that show each kind of body and
failure.

## Design principles

Changes are easier to accept when they keep to these:

1. **The monitor never hurts the app.** No failure inside it may fail, delay or change the app's
   call, or crash the app.
2. **Logic shared, UI native.** Behaviour goes into the Kotlin core; the screens only draw it.
3. **Light dependencies.** No Material, no DI framework, no logging library. Library dependencies are
   kept at low minimum versions, since they become the minimums of every app that uses it.
4. **Nothing redacted by default**, but redaction always available.

## Releases

The version lives in `gradle.properties` (`VERSION_NAME`). Pushing a tag `v<VERSION_NAME>` runs the
release workflow: it checks the tag against the version, runs the tests and the API check, publishes
to Maven Central and creates a GitHub release. The same tag is the Swift package's version, so both
halves of the iOS bridge always come out together.
