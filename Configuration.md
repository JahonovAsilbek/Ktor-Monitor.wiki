# Configuration

The monitor is configured once, when it is created. Every option is optional: the defaults record
everything and redact nothing.

```kotlin
// Android
val monitor = KtorMonitor(app) {
    retention = Retention.OneDay
    maxCalls = 500
    sanitizeHeaders("Authorization", "Cookie", "Set-Cookie")
    redactQueryParameters("access_token")
    redactBodyFields("password", "refreshToken")
    filter { request -> request.url.host != "analytics.example.com" }
    onInternalError = { error -> Log.w("KtorMonitor", error) }
}

// iOS (in iosMain)
val monitor = KtorMonitor {
    retention = Retention.OneDay
}
```

## Options

| Option | Type | Default | Description |
|---|---|---|---|
| `isActive` | `Boolean` | `true` | `false` records nothing and shows no notification |
| `retention` | `Retention` | `OneHour` | How long a call is kept |
| `maxCalls` | `Int` | `1000` | Most calls kept (at least 1); the oldest go first |
| `maxContentLength` | `Int` | `250000` | Bytes kept per body (at least 0); the rest is counted, not stored |
| `showNotification` | `Boolean` | `true` | The notification with the latest calls |
| `appName` | `String?` | from the platform | App name in exports (HAR `creator`, JSON `app`) |
| `appVersion` | `String?` | from the platform | App version in exports |
| `onInternalError` | `(Throwable) -> Unit` | ignore | Failures of the monitor itself |

### Retention

| Value | Period |
|---|---|
| `Retention.OneHour` | 1 hour |
| `Retention.OneDay` | 1 day |
| `Retention.OneWeek` | 7 days |
| `Retention.Forever` | never expires (still limited by `maxCalls`) |

Calls that expired while the app was not running are removed at start-up.

## Choosing what to record

```kotlin
filter { request -> request.url.host != "analytics.example.com" }
filter { request -> !request.url.encodedPath.startsWith("/health") }
```

`filter` receives Ktor's `HttpRequestBuilder`. With no filter, every call is recorded; with
several, a call is recorded when **any** of them accepts it.

## Redaction

| Function | Replaces |
|---|---|
| `sanitizeHeaders(vararg names, placeholder = "***")` | values of these request and response headers, any letter case |
| `sanitizeHeader(placeholder = "***") { name -> ... }` | values of every header the predicate accepts |
| `redactQueryParameters(vararg names)` | values of these URL query parameters, any letter case |
| `redactBodyFields(vararg names)` | JSON keys at any depth, and `application/x-www-form-urlencoded` fields, in both bodies |

```kotlin
sanitizeHeader { name -> name.startsWith("X-Api-", ignoreCase = true) }
sanitizeHeaders("Authorization", placeholder = "<redacted>")
```

Rules worth knowing:

- **Nothing is redacted by default.** Against a development backend, the tokens are usually what
  you want to see.
- A JSON body that should be redacted but **cannot be parsed** (cut at `maxContentLength`, or
  malformed) is **not recorded at all**, rather than recorded unredacted.
- Multipart and other bodies are recorded **as they are**.

More in [Privacy and Release Builds](Privacy-and-Release-Builds).

## Internal errors

The monitor never lets its own failures (the database, a parser, the UI) reach your app's call.
They go to `onInternalError`, which ignores them by default. Log them while integrating:

```kotlin
onInternalError = { error -> Log.w("KtorMonitor", "monitor failure", error) }
```

## Turning it off

Options are read once, when the monitor is created. To switch recording off for a build or a
tester, decide before creating it, for example from a flag of your own:

```kotlin
val monitor = KtorMonitor(app) { isActive = debugSettings.networkMonitorEnabled }
```
