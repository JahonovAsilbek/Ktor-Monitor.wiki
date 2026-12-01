# Getting Started: iOS (Kotlin Multiplatform)

On iOS the monitor has two halves:

- **The core** (`uz.jahonov:ktor-monitor`), a Kotlin library that lives in your shared module, next
  to your `HttpClient`. It records the calls and keeps the history.
- **The UI** (`KtorMonitorUI`), a Swift package with the SwiftUI screens.

A one-line Swift `extension` connects the two. See [How It Works](How-It-Works#the-ios-bridge)
for why.

> **Requirements:** Kotlin 2.3+, Ktor 3.6+, iOS 16+, devices and Apple silicon simulators
> (`iosArm64`, `iosSimulatorArm64`). Intel simulators are not supported. The `@retroactive`
> keyword below needs Xcode 16; drop it on older versions.

## 1. Depend on the core and export it

In the shared module, add the core as an `api` dependency **and** `export` it from the iOS
framework, so Swift can see `KtorMonitorBridge`:

```kotlin
// shared/build.gradle.kts
kotlin {
    listOf(iosArm64(), iosSimulatorArm64()).forEach {
        it.binaries.framework {
            baseName = "Shared"
            export("uz.jahonov:ktor-monitor:0.1.6")
        }
    }
    sourceSets.commonMain.dependencies {
        api("uz.jahonov:ktor-monitor:0.1.6")
    }
}
```

**SQLite:** the history uses the sqlite3 your app already links, never a copy of its own. The
framework asks for the system library (`-lsqlite3`) by itself. An app that links SQLCipher keeps
using SQLCipher, which provides the same functions. There is nothing to add in Xcode.

## 2. Create the monitor in `iosMain`

```kotlin
// shared/src/iosMain/kotlin/com/example/Monitor.kt
import uz.jahonov.ktormonitor.KtorMonitor
import uz.jahonov.ktormonitor.KtorMonitorBridge

object Monitor {
    private val monitor = KtorMonitor()
    val bridge = KtorMonitorBridge(monitor)

    fun attach(client: HttpClient) = monitor.attach(client)
}
```

Call `Monitor.attach(client)` wherever your shared code builds its `HttpClient` for iOS. The
[configuration block](Configuration) works the same as on Android: `KtorMonitor { retention = ... }`.

## 3. Add the Swift package

In Xcode: **File → Add Package Dependencies…**, enter

```
https://github.com/JahonovAsilbek/Ktor-Monitor
```

pick version **`0.1.6`** (always the same version as the Kotlin artifacts) and add the
**`KtorMonitorUI`** product to your app target.

## 4. Connect and install

```swift
import Shared
import SwiftUI
#if DEBUG
import KtorMonitorUI

// The one line that connects the Kotlin bridge to the SwiftUI package.
extension KtorMonitorBridge: @retroactive KtorMonitorUIBridge {}
#endif

@main
struct MyApp: App {
    init() {
        #if DEBUG
        KtorMonitorUI.install(bridge: Monitor.shared.bridge)
        #endif
    }

    var body: some Scene {
        WindowGroup { ContentView() }
    }
}
```

## Try it

Run the app, make a request and **shake the device**. In the simulator use
**Device → Shake** (⌃⌘Z).

## Opening it your own way

| | |
|---|---|
| Present it over the app from code | `KtorMonitorUI.present()` |
| Embed it in your own screen | `KtorMonitorView(bridge: bridge, onClose: { ... })` |
| Turn off shake to open | `KtorMonitorUI.install(bridge: bridge, shakeToOpen: false)` |

`KtorMonitorView` adapts to the size class: on iPad and other wide layouts it shows the list and
the selected call side by side.

## Apps with their own notification delegate

If your app sets its own `UNUserNotificationCenterDelegate`, forward the monitor's notification to
it, otherwise a tap on it will not open the monitor:

```swift
func userNotificationCenter(_ center: UNUserNotificationCenter,
                            didReceive response: UNNotificationResponse) async {
    if await KtorMonitorUI.handleNotificationResponse(response) { return }
    // ... your own handling
}

func userNotificationCenter(_ center: UNUserNotificationCenter,
                            willPresent notification: UNNotification) async -> UNNotificationPresentationOptions {
    if let options = KtorMonitorUI.presentationOptions(for: notification) { return options }
    // ... your own options
    return [.banner, .sound]
}
```

## Next steps

- [Using the Monitor](Using-the-Monitor)
- [Configuration](Configuration)
- [Privacy and Release Builds](Privacy-and-Release-Builds)
