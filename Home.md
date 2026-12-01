# Ktor Monitor

**An in-app inspector for the HTTP calls of a [Ktor](https://ktor.io) client**, for Kotlin
Multiplatform and Android apps. Shake the device or tap the notification, and every call your app
made opens in a native screen, with its headers, bodies, timings and errors.

[![Maven Central](https://img.shields.io/maven-central/v/uz.jahonov/ktor-monitor?label=Maven%20Central)](https://central.sonatype.com/namespace/uz.jahonov)
[![CI](https://github.com/JahonovAsilbek/Ktor-Monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/JahonovAsilbek/Ktor-Monitor/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/JahonovAsilbek/Ktor-Monitor/blob/master/LICENSE)
![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS-lightgrey)

<p>
  <img src="https://raw.githubusercontent.com/JahonovAsilbek/Ktor-Monitor/master/docs/images/android-list-light.png" width="200" alt="Android: the list of calls">
  <img src="https://raw.githubusercontent.com/JahonovAsilbek/Ktor-Monitor/master/docs/images/android-detail-dark.png" width="200" alt="Android: a response, dark theme">
  <img src="https://raw.githubusercontent.com/JahonovAsilbek/Ktor-Monitor/master/docs/images/ios-list-dark.png" width="200" alt="iOS: the list of calls, dark theme">
  <img src="https://raw.githubusercontent.com/JahonovAsilbek/Ktor-Monitor/master/docs/images/ios-detail-light.png" width="200" alt="iOS: a response">
</p>

## At a glance

| | |
|---|---|
| **Platforms** | Android (Compose), iOS (SwiftUI) |
| **Artifacts** | `uz.jahonov:ktor-monitor`, `uz.jahonov:ktor-monitor-ui`, Swift package `KtorMonitorUI` |
| **Current version** | `0.1.6` |
| **Requires** | Kotlin 2.3+, Ktor 3.6+, Android minSdk 24, iOS 16+ |
| **License** | Apache 2.0 |

## Why Ktor Monitor

- **One monitor for both platforms.** Capture, history, search and exports are shared Kotlin; the
  screens are native on each platform.
- **It sees what really went over the network.** Every attempt is its own row: a `401`, the token
  refresh and the retry show as three calls, each with the headers that actually went out.
- **Streams are not a blind spot.** Streamed bodies and server-sent events are recorded as they
  arrive, without consuming them for the app.
- **It never gets in the app's way.** A failure inside the monitor never fails, delays or changes
  the app's call, and never crashes the app.
- **Light on your app.** No Material, no DI framework, no logging library.
- **Shareable.** Any call as cURL, wget, text, Markdown or JSON; the whole history as **HAR**.

## Where to start

| I want to… | Read |
|---|---|
| Add it to an Android app | [Getting Started: Android](Getting-Started-Android) |
| Add it to a Kotlin Multiplatform app with iOS | [Getting Started: iOS](Getting-Started-iOS) |
| Learn the screens, search, filters and sharing | [Using the Monitor](Using-the-Monitor) |
| Change retention, limits, filters | [Configuration](Configuration) |
| Hide tokens and keep it out of release builds | [Privacy and Release Builds](Privacy-and-Release-Builds) |
| Understand how capture and the iOS bridge work | [How It Works](How-It-Works) |
| Fix something that doesn't work | [Troubleshooting](Troubleshooting) |
| Build the library or run the samples | [Contributing](Contributing) |

## Not to be confused with

The Maven group is `uz.jahonov`. Another library with a similar name exists
(`ro.cosminmihu.ktor:ktor-monitor`); the two are unrelated.
