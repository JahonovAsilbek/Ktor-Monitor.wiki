# Troubleshooting

## No calls show up

- Check that `attach(client)` runs on **the client the app actually uses**. Apps often build more
  than one; attach the monitor to each.
- Check that a `filter { ... }` does not drop them.
- Check that `isActive` is not `false`.
- Set `onInternalError` to log, and look for failures of the monitor itself:
  ```kotlin
  onInternalError = { Log.w("KtorMonitor", "monitor failure", it) }
  ```

## A retry shows the old token

The monitor is attached **before** the plugin that refreshes the token. Attach it after `Auth`,
`HttpRequestRetry` or your own retry logic.

## No notification

- On Android 13+ and on iOS the app needs notification permission. The monitor shows a banner in
  its own screen to ask for it.
- Check that `showNotification` is not `false`.
- On iOS, if your app has its own `UNUserNotificationCenterDelegate`, forward responses to
  `KtorMonitorUI.handleNotificationResponse(_:)` and presentation to
  `KtorMonitorUI.presentationOptions(for:)`. See
  [Getting Started: iOS](Getting-Started-iOS#apps-with-their-own-notification-delegate).

Shake to open works without notification permission.

## Shaking does nothing

- **Simulator:** use **Device → Shake** (⌃⌘Z). On the Android emulator use
  *Extended controls → Virtual sensors* and move the device.
- Check that `shakeToOpen` was not set to `false`.
- **Android:** `KtorMonitorUi.install` must be called in `Application.onCreate`.

## The monitor opens empty after the app was killed (Android)

`KtorMonitorUi.install` was called from an activity instead of `Application.onCreate`. The monitor
screen and the notification can come back before any of your activities; install the monitor in
`Application.onCreate`.

## Calls appear twice, or in the wrong process (Android)

`Application.onCreate` runs in every process of your app. Install the monitor in the main process
only.

## `KtorMonitorBridge` is unknown in Swift

The framework must `export("uz.jahonov:ktor-monitor:<version>")`, **and** the dependency must be
`api`, not `implementation`. See [Getting Started: iOS](Getting-Started-iOS#1-depend-on-the-core-and-export-it).

## `@retroactive` does not compile

`@retroactive` needs Xcode 16. On older Xcode, write
`extension KtorMonitorBridge: KtorMonitorUIBridge {}`.

## The Swift package and the Kotlin side disagree

Use **the same version** for the Swift package and the `uz.jahonov` artifacts. Each release tags
the repository with the version published to Maven Central.

## The iOS app does not link on an Intel simulator

Intel simulators are not supported. Use an Apple silicon Mac, or a device.

## A JSON body is missing

You redact body fields, and that body could not be parsed (it was cut at `maxContentLength`, or it is
not valid JSON). Such a body is not recorded at all, so that nothing unredacted is stored. Raise
`maxContentLength` if the body was cut.

## A body is cut short

Bodies are kept up to `maxContentLength` bytes (250 000 by default); the full size is still shown.
Raise the limit in the [configuration](Configuration).

## Still stuck?

Open an [issue](https://github.com/JahonovAsilbek/Ktor-Monitor/issues) with the library version,
Ktor version, platform, and what `onInternalError` reports.
