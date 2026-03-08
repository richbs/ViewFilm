# CLAUDE.md — ViewFilm

This file provides AI assistants with a comprehensive overview of the ViewFilm Android project, its structure, conventions, and development context.

## Project Overview

ViewFilm is a legacy Android application (circa 2012) that fetches and parses museum object data from the Victoria & Albert Museum public JSON API. It was created as a learning project and represents an early-stage Android app with basic HTTP networking and JSON parsing.

The app is incomplete: it retrieves JSON data from the V&A API and logs it, but does not display results in the UI.

## Repository Structure

```
ViewFilm/
├── src/com/richwerk/viewfilm/
│   ├── ViewFilmActivity.java   # Main Activity — app entry point
│   └── APIWrapper.java         # HTTP client and JSON parser utility
├── res/
│   ├── layout/main.xml         # Single layout: LinearLayout with TextView
│   ├── values/strings.xml      # String resources (app_name, hello)
│   └── drawable-{hdpi,mdpi,ldpi}/ic_launcher.png
├── bin/                        # Build output (APK, DEX, compiled resources)
├── AndroidManifest.xml         # App manifest: permissions, activity declaration
├── project.properties          # Android SDK target (android-7)
├── proguard.cfg                # ProGuard obfuscation configuration
└── README                      # Minimal one-line readme
```

## Technology Stack

| Concern         | Technology                          |
|-----------------|-------------------------------------|
| Language        | Java                                |
| Platform        | Android (API 7 / Android 2.1)      |
| Build system    | Ant (legacy, pre-Gradle)            |
| HTTP client     | Apache HttpClient (`DefaultHttpClient`) |
| JSON parsing    | `org.json.JSONObject`               |
| Obfuscation     | ProGuard                            |
| Logging         | `android.util.Log`                  |

## Key Source Files

### `ViewFilmActivity.java` (src/com/richwerk/viewfilm/)
The sole Activity and application entry point. On `onCreate`:
1. Hardcodes the V&A API URL: `http://www.vam.ac.uk/api/json/museumobject/search`
2. Instantiates `APIWrapper` and calls `api.call(url)` — runs on the main thread (a known issue)
3. Sets the content view to `R.layout.main`

### `APIWrapper.java` (src/com/richwerk/viewfilm/)
HTTP utility class with two methods:
- `call(String url)` — Executes an HTTP GET using `DefaultHttpClient`, reads the response body, parses it as `JSONObject`, and logs using `Log.v("FOO", ...)` and `Log.v("BAR", ...)`
- `stringify(InputStream is)` — Reads an `InputStream` line by line into a `String` using `BufferedReader`

Known issues in this file:
- Network call runs on the main thread (will cause `NetworkOnMainThreadException` on API 11+)
- Uses deprecated `DefaultHttpClient` (removed in API 23+)
- `enc` variable (`"UTF-8"`) is declared but never used
- `android.util.Log` is imported twice
- Catch blocks only call `printStackTrace()` with no user feedback

### `res/layout/main.xml`
A single `LinearLayout` containing one `TextView` that displays the `@string/hello` string resource. No dynamic views are wired up.

### `AndroidManifest.xml`
- Package: `com.richwerk.viewfilm`
- Version: 1.0 (versionCode 1)
- Min SDK: 7
- Single permission: `android.permission.INTERNET`
- Single activity: `.ViewFilmActivity` declared as MAIN/LAUNCHER

## Build System

This project uses the **Ant-based Android build system** (legacy, pre-Gradle). There is no `build.gradle` or `gradlew`.

### Typical build commands (Ant)
```bash
# Debug build
ant debug

# Release build (requires signing keystore)
ant release

# Clean build output
ant clean

# Install to connected device/emulator
ant install
```

The pre-built APK is committed to `bin/ViewFilm.apk`.

> **Note:** Modern Android Studio / Gradle tooling cannot directly open this project without migration. To work with it in Android Studio, use **File > New > Import Project** and select the legacy Ant project, then follow the migration wizard.

## Development Conventions

- **Package naming:** `com.richwerk.viewfilm`
- **Logging tags:** `"FOO"` for HTTP status, `"BAR"` for response body (verbose level)
- **No tests:** The project has no test directory or test infrastructure
- **No CI/CD:** No automated build or test pipelines exist
- **Hardcoded API URL:** The V&A API endpoint is a string literal in `ViewFilmActivity.onCreate`
- **Error handling:** All exceptions are silently swallowed via `printStackTrace()`

## Known Issues and Technical Debt

1. **NetworkOnMainThreadException** — `api.call(url)` runs on the UI thread; on Android 3.0+ (API 11+) this throws a runtime exception. Network calls must be moved to a background thread (e.g., `AsyncTask`, `Thread`, or modern `ExecutorService`/coroutines).
2. **Deprecated HTTP client** — `DefaultHttpClient` was deprecated in API 22 and removed in API 23. Should be replaced with `HttpURLConnection` or OkHttp.
3. **No UI feedback** — API data is fetched and logged but never rendered to the user.
4. **No error UI** — Exceptions are printed to stderr with no user-visible error handling.
5. **Unused variable** — `String enc = "UTF-8"` in `APIWrapper.call()` is declared but never used.
6. **Duplicate import** — `android.util.Log` is imported twice in `APIWrapper.java`.
7. **String concatenation in loop** — `stringify()` builds strings with `+=` inside a loop; should use `StringBuilder`.
8. **HTTP (not HTTPS)** — The API URL uses plain `http://`; modern Android requires HTTPS by default.

## API Integration

The app queries the **Victoria & Albert Museum public API**:

- **Endpoint:** `http://www.vam.ac.uk/api/json/museumobject/search`
- **Method:** GET
- **Response:** JSON object containing museum artifact search results
- **Authentication:** None required
- **Current usage:** Response is fetched, stringified, and parsed into a `JSONObject` but not processed further

## Git History

| Hash      | Message                        | Date        |
|-----------|--------------------------------|-------------|
| `3cd50d3` | JSON Parsing and response reading | 2012-02-16 |
| `27cc612` | Quick change                   | 2012-02-14  |
| `25f24cb` | Initial commit of Android code | 2012-02-14  |
| `630f07b` | First commit                   | 2012-02-14  |

## Guidance for AI Assistants

- This is a **legacy project**. Do not assume Gradle, Kotlin, Jetpack, or modern Android APIs are available unless explicitly adding them.
- Any new Android code targeting API 11+ must **not** run network operations on the main thread.
- If modernizing, suggest migrating to: Gradle build system, `HttpURLConnection` or OkHttp, `AsyncTask` or `ExecutorService` for threading, `RecyclerView` for list display.
- The app is functionally incomplete — the missing piece is wiring the parsed `JSONObject` data into the UI.
- There are no tests to run or lint configurations to satisfy before committing.
