# Getting Started: Android

This page adds Ktor Monitor to an Android app in three steps. The monitor is a debug tool: the
setup below keeps it out of release builds from the start.

> **Requirements:** Kotlin 2.3+, Ktor 3.6+, minSdk 24. The UI module needs Compose foundation 1.8,
> activity-compose 1.10, core 1.13 and lifecycle 2.8 or later. You do **not** need to use Compose
> in your own app.

## 1. Add the dependencies

Add both artifacts as **debug-only** dependencies:

```kotlin
// app/build.gradle.kts
dependencies {
    debugImplementation("uz.jahonov:ktor-monitor:0.1.6")
    debugImplementation("uz.jahonov:ktor-monitor-ui:0.1.6")
}
```

| Artifact | What it contains |
|---|---|
| `ktor-monitor` | Capture, history (Room), body analysis, exports, view models |
| `ktor-monitor-ui` | Compose screens, the notification, shake to open, sharing |

## 2. Create the monitor in a debug-only source set

Release builds do not compile `src/debug`, so the monitor lives there. Give `src/release` the same
function, doing nothing, so the call site compiles in both variants:

```kotlin
// src/debug/kotlin/com/example/DebugTools.kt
import uz.jahonov.ktormonitor.KtorMonitor
import uz.jahonov.ktormonitor.ui.KtorMonitorUi

fun installDebugTools(app: Application, client: HttpClient) {
    val monitor = KtorMonitor(app)
    monitor.attach(client)
    KtorMonitorUi.install(app, monitor)
}
```

```kotlin
// src/release/kotlin/com/example/DebugTools.kt
fun installDebugTools(app: Application, client: HttpClient) = Unit
```

> Using product flavors (for example an `internal` flavor)? Use that flavor's configuration
> (`internalImplementation`) and source set instead of `debug`.

## 3. Call it from `Application.onCreate`

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        installDebugTools(this, httpClient)
    }
}
```

`KtorMonitorUi.install` must run in `Application.onCreate`, not in an activity: after the process
is killed, the monitor screen or its notification can come back before any of your activities, and
the monitor has to be installed by then.

## Try it

Run the app, make a request, then **shake the device** or **tap the notification**. On Android 13+
the monitor shows a banner asking for notification permission; shaking works without it.

## Common setups

### Several clients

Attach the same monitor to each of them. They share one history.

```kotlin
monitor.attach(apiClient)
monitor.attach(uploadClient)
```

### Retries and token refresh

Attach the monitor **after** any plugin that retries requests (`Auth` with token refresh,
`HttpRequestRetry`). It then records each attempt with its final headers. Because it installs an
`HttpSend` interceptor, attaching it to a client that was built earlier is fine.

### Dependency injection

The API is plain Kotlin, with no DI framework of its own. Create one `KtorMonitor` per app, keep it
for the app's lifetime, and expose it from whatever container you use (Hilt, Koin, manual).

### Multiple processes

`Application.onCreate` runs in every process (a `:remote` service, a push process). Install the
monitor in the main process only.

## Next steps

- [Using the Monitor](Using-the-Monitor): screens, search, filters, sharing
- [Configuration](Configuration): retention, limits, filters, redaction
- [Privacy and Release Builds](Privacy-and-Release-Builds)
