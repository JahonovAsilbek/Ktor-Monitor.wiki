# Privacy and Release Builds

Ktor Monitor records **everything** your client sends and receives, tokens included, and a shake
opens it. It is built for debug and internal builds. This page covers how to keep it there, and how
to hide what should not be seen even in those builds.

## Keeping it out of release builds

### Android

- Depend on both artifacts with `debugImplementation` (or a flavor's configuration such as
  `internalImplementation`).
- Create the monitor in a source set release builds do not compile (`src/debug`), with an empty
  function of the same name in `src/release`. See [Getting Started: Android](Getting-Started-Android).
- `ktor-monitor-ui` adds the `POST_NOTIFICATIONS` permission to the app's manifest. Because a
  release build does not depend on it, the release app does not ask for that permission.

### iOS

- Export `ktor-monitor` only from the framework your debug or internal builds link.
- Keep the Swift lines (`import KtorMonitorUI`, the `extension`, `install`) behind `#if DEBUG`, or
  the condition of your internal builds.

### Verify it

- **Android:** `./gradlew :app:dependencies --configuration releaseRuntimeClasspath | grep ktor-monitor`
  should print nothing.
- **iOS:** a Release build should not link `KtorMonitorUI`.

## Redacting sensitive data

When the monitor runs in builds other people use (QA, internal testers), redact credentials:

```kotlin
KtorMonitor(app) {
    sanitizeHeaders("Authorization", "Cookie", "Set-Cookie", "X-Api-Key")
    redactQueryParameters("access_token", "api_key")
    redactBodyFields("password", "accessToken", "refreshToken", "otp")
}
```

| What | Behaviour |
|---|---|
| Headers | value replaced with `***` (or your placeholder), request and response |
| Query parameters | value replaced in the URL |
| JSON fields | value replaced at any depth, request and response |
| Form fields | value replaced in `application/x-www-form-urlencoded` bodies |
| JSON that cannot be parsed | the body is **not recorded** |
| Multipart, binary, others | recorded as they are |

To not record some calls at all (a payment provider, an analytics SDK), use `filter`.
See [Configuration](Configuration).

## What leaves the device

- **Nothing, on its own.** The monitor has no network access of its own and sends nothing anywhere.
- **Exports** leave the device only when someone shares them. A HAR file holds every recorded
  header and body: treat it like a credential.
- **The notification** shows only its title on the lock screen, and its lines leave out query
  strings.
- **iOS clipboard:** copied text is local to the device and expires after ten minutes.

## Where the history is stored

In a SQLite database in the app's **cache** directory, one per process. The history is disposable:
the system may clear it, and a schema change in a new version starts it afresh.
