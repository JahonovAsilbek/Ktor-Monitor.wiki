# Using the Monitor

<img src="https://raw.githubusercontent.com/JahonovAsilbek/Ktor-Monitor/master/docs/images/android-filters-light.png" width="240" align="right" alt="Android: filters">

## Ways in

| | Android | iOS |
|---|---|---|
| Shake the device | on by default | on by default (simulator: ⌃⌘Z) |
| Tap the notification | shows the latest calls | shows the latest calls |
| From code | `KtorMonitorUi.open(context)` | `KtorMonitorUI.present()` |
| Inside your own screen | | `KtorMonitorView(bridge:onClose:)` |
| Turn off shake | `install(app, monitor, shakeToOpen = false)` | `install(bridge:shakeToOpen: false)` |

The notification needs notification permission (Android 13+ and iOS). When it is missing, the
monitor shows a banner to ask for it. Shake and the code paths work without it.

## The call list

Each row is **one network attempt**: method, path, host, status, duration and size. The attempts of
one request (a `401`, the token refresh, the retry) are grouped, so you can see exactly what
happened and in which order.

- **Search** matches URLs, methods, status codes and bodies.
- **Filters** narrow the list by host, method, content type, status class (`1xx` to `5xx`, or
  *Failed* for calls with no response, such as a timeout or no connection) and duration
  (`< 200 ms`, `200 ms – 1 s`, `1 – 5 s`, `> 5 s`). Within a filter any chosen value matches;
  across filters all must match.
- **Sort** by newest first, size or duration.
- **Select** several calls to share or delete them together.

## A call

The detail screen has three pages:

| Page | Shows |
|---|---|
| **Summary** | URL, method, status, protocol, timings, sizes, error |
| **Request** | Headers and body as they went out |
| **Response** | Headers and body as they came in |

### Bodies

| Kind | How it shows |
|---|---|
| JSON, XML, HTML | highlighted, formatted, foldable |
| Forms, multipart | one row per field / part |
| CSS, JavaScript, YAML, Markdown | highlighted; Markdown can also render |
| Images | rendered preview |
| Streams and server-sent events | recorded as they arrive |
| Anything else | text, or a hex dump for binary data |

Bodies longer than `maxContentLength` (250 000 bytes by default) are cut; the full size is still
counted and shown. See [Configuration](Configuration).

## Sharing

| Format | Scope | Good for |
|---|---|---|
| **cURL** | one or more calls | replaying a request in a terminal |
| **wget** | one or more calls | the same, with wget |
| **Text** | one or more calls | pasting into a chat or a ticket |
| **Markdown** | one or more calls | issues and pull requests |
| **JSON** | one or more calls | tooling |
| **URL list** | one or more calls | a quick list of endpoints |
| **HAR** | selected calls or the whole history | Chrome DevTools, Charles, Proxyman |

Exports name your app and version (read from the platform, or set with `appName` / `appVersion`).

On iOS, copied text stays on the device and expires after ten minutes, and exported files are
written with file protection and removed once the share sheet closes: an export can hold tokens.

## Clearing the history

From the list's menu, or from code:

```kotlin
scope.launch { monitor.clear() } // suspend; a failure goes to onInternalError
```

The history also trims itself: by age (`retention`) and by count (`maxCalls`).

## Appearance

Light and dark themes follow the system. The monitor has a theme of its own, so your app's theme
never leaks into it, and it adds no Material dependency to your app.
