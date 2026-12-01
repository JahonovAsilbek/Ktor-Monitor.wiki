# How It Works

This page is for readers who want to know what the monitor does inside their app, or who want to
contribute. You do not need it to use the library.

## Modules

| Module | Kind | Contents |
|---|---|---|
| `ktor-monitor` | KMP library (Android, `iosArm64`, `iosSimulatorArm64`) | capture, history, body analysis, exports, view models, the iOS bridge |
| `ktor-monitor-ui` | Android library | Compose screens, activity, notification, shake, sharing |
| `KtorMonitorUI` | Swift package (`ios/KtorMonitorUI`) | SwiftUI screens, notification, shake, share sheet |
| `sample`, `sample-shared`, `ios/Sample` | samples | Android and iOS apps making the same calls |

**Logic is shared, UI is native.** Capture, storage, exports, body analysis and the screens' view
models are written once in Kotlin. Android draws them with Compose, iOS with SwiftUI; both show the
same screens with the same behaviour.

```
            ┌──────────────── your app ────────────────┐
            │                                           │
 HttpClient ──► HttpSend interceptor ──► write queue ──► SQLite (cache dir)
            │          (capture)                          │
            │                                     view models (Kotlin)
            │                                       │            │
            │                              Compose screens   KtorMonitorBridge ── JSON ──► SwiftUI screens
            │                                (Android)              (iOS)
            └───────────────────────────────────────────┘
```

## Capture

`attach(client)` installs an **`HttpSend` interceptor** on the client. Interceptors run around each
network attempt, so when the monitor is attached after plugins that retry (auth refresh,
`HttpRequestRetry`), it records every attempt with the headers that actually went out. The attempts
of one request share a group, which the list shows together.

- **Bodies are copied as they stream**, without consuming them for the app.
- **Server-sent events** are copied inside the engine, through its response adapter.
- **Writes go through one queue.** A streaming body is written a few times a second, not once per
  chunk, so heavy traffic does not turn into heavy disk work.
- **Failures stay inside.** Any exception in capture, storage or parsing goes to `onInternalError`;
  the app's call is never failed, delayed or changed.

## Storage

- **Room KMP**, one database per process, in the **cache directory**: the history is disposable.
- A schema change starts the history afresh instead of migrating.
- Body columns come last, so list queries never read bodies.
- **The system's SQLite is used on both platforms**, never a bundled copy. On iOS a bundled copy
  would export its own `sqlite3_*` symbols and take over the app's SQLite or SQLCipher. The iOS
  driver is a small one of the library's own, over a binding to only the functions it needs; the
  framework links `-lsqlite3` automatically.

## The iOS bridge

A Kotlin library reaches Swift only through the **app's own framework** (`Shared` or whatever you
named it), whose name a prebuilt Swift package cannot know. And the monitor has to live in that
framework, next to the app's `HttpClient`.

So the SwiftUI package imports **no Kotlin at all**. It talks to the monitor through a protocol of
strings and closures:

```swift
public protocol KtorMonitorUIBridge: AnyObject {
    var isNotificationEnabled: Bool { get }
    func openList(onState: @escaping (String) -> Void, onEffect: @escaping (String) -> Void) -> String
    func openCall(callId: String, onState: @escaping (String) -> Void, onEffect: @escaping (String) -> Void) -> String
    func observeNotification(onUpdate: @escaping (String) -> Void) -> String
    func send(sessionId: String, event: String)
    func close(sessionId: String)
    func clear()
}
```

Each open screen is a **session**: Kotlin sends its states and effects as JSON, and Swift sends user
events back as JSON. The Kotlin class `KtorMonitorBridge` has exactly these members, which is why
one line connects them:

```swift
extension KtorMonitorBridge: @retroactive KtorMonitorUIBridge {}
```

The JSON contract is pinned by **fixtures** in
`ios/KtorMonitorUI/Tests/KtorMonitorUITests/Fixtures`: the Kotlin tests write them, the Swift tests
decode them, and CI fails when they drift. Message kinds a newer Kotlin side sends are skipped by an
older Swift side instead of breaking it. Still, always use **the same version** for the Swift
package and the Kotlin artifacts.

## Public API

`explicitApi()` is on. What apps use:

| Type | Platform |
|---|---|
| `KtorMonitor`, `KtorMonitorConfig`, `Retention` | Android, iOS |
| `KtorMonitorUi` | Android |
| `KtorMonitorBridge` | iOS (Kotlin) |
| `KtorMonitorUI`, `KtorMonitorView`, `KtorMonitorUIBridge` | iOS (Swift) |

Types marked `@InternalKtorMonitorApi` are public only so the monitor's own modules can use them.
They may change in any release; do not opt in to them from an app. The core's ABI is recorded in
`ktor-monitor/api` and checked in CI.

## Known limits

- Capturing server-sent events relies on Ktor internals, which may change in a minor Ktor release.
- Search in bodies ignores letter case for Latin letters only, and does not see bodies in encodings
  other than UTF-8.
- WebSocket frames are not recorded.
- Intel iOS simulators are not supported.
