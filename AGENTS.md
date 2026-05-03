# AGENTS.md

## Project overview

ATAK-helloworld is the official ATAK Hello World plugin, derived from the
[ATAK-SDK helloworld sample](https://github.com/3rdEyeOperation/ATAK-SDK/tree/main/samples/helloworld).
It demonstrates all major plugin extension points: lifecycle, map component,
drop-down receiver, map overlay, OpenGL layers, AIDL service, notifications,
speech-to-text, heatmap, routes, recyclerview, content provider, and more.

The build system follows the pattern established in
[TAK-UV-PRO](https://github.com/3rdEyeOperation/TAK-UV-PRO):
buildscript in root `build.gradle`, `apply plugin` style in `app/build.gradle`,
and Linux-focused toolchain documentation.

---

## Toolchain requirements

| Tool | Required version | Notes |
|------|-----------------|-------|
| JDK | 17 (Temurin recommended) | Must be default or set via `JAVA_HOME` / `gradle.properties` |
| Android SDK | API 34+, build-tools 34.x | Set `sdk.dir` in `local.properties` |
| ATAK-CIV SDK | 5.7.0 | Proprietary — see *ATAK SDK* section below |
| Git | any | Used by `gradle/typst.gradle` for version naming |

> **Note:** Gradle 8.13 is downloaded automatically by the wrapper on first run — no separate Gradle install needed.

---

## ATAK SDK

The ATAK-CIV SDK is **not** included in this repo (gitignored). It must be
provided externally. Place these four files into `app/libs/atak-civ/`:

```
app/libs/atak-civ/
├── main.jar                           # ATAK public API JAR
├── atak-gradle-takdev.jar             # ATAK Gradle build plugin
├── android_keystore                   # Demo signing keystore (well-known credentials)
└── proguard-civ-release-mapping.txt   # Optional: ProGuard apply-mapping (for release builds)
```

Obtain the SDK from the [ATAK-CIV GitHub releases](https://github.com/TAK-Product-Center/atak-civ/releases)
or from [tak.gov](https://tak.gov).

> **The keystore credentials are well-known public values (`tnttnt` / `wintec_mapping`).**
> They are safe for debug/dev builds but not for commercial distribution.

---

## Local config files (gitignored)

### `local.properties` (required)

Create this file at the repo root before building:

```
sdk.dir=/opt/android-sdk
```

Replace the path with your Android SDK location.

### `gradle.properties` (committed — safe defaults)

The committed `gradle.properties` has shared flags. If Gradle does not
automatically pick up JDK 17, add the JDK path:

```bash
# Linux (OpenJDK / Temurin):
echo "org.gradle.java.home=/usr/lib/jvm/temurin-17-jdk-amd64" >> gradle.properties
```

See `gradle.properties.example` for all platforms.

---

## Environment variables for Gradle commands

```bash
export ANDROID_HOME=/opt/android-sdk
export ANDROID_SDK_ROOT=/opt/android-sdk
export JAVA_HOME=/usr/lib/jvm/temurin-17-jdk-amd64
```

Set these before running any `./gradlew` command, or add them to your shell profile.

---

## Build

```bash
# Fast local build — civDebug only (skips mil/gov/release variants)
./gradlew assembleCivDebug -PlocalDev=true

# Full debug build (all flavours)
./gradlew assembleCivDebug

# Release (minified, ProGuard/R8) build
./gradlew assembleCivRelease
```

**APK output location:**
```
app/build/outputs/apk/civ/debug/ATAK-Plugin-ATAK-helloworld-*.apk
app/build/outputs/apk/civ/release/ATAK-Plugin-ATAK-helloworld-*-civ-release.apk
```

### ProGuard apply-mapping for release builds

The `app/proguard-gradle.txt` uses `-applymapping <atak.proguard.mapping>`.

`build.gradle` sets this automatically:
1. Uses `app/libs/atak-civ/proguard-civ-release-mapping.txt` if present (official ATAK mapping).
2. Falls back to `tools/empty-atak-applymapping.txt` (empty placeholder) so the build completes.

The empty placeholder is suitable for development/CI smoke tests. For a
production-quality release, obtain the official mapping from the ATAK SDK.

---

## Lint

```bash
./gradlew lintCivDebug
```

---

## Tests

There are no unit or instrumentation tests in this repo currently.
The only automated checks are lint and the Gradle build itself.

---

## Install on device

```bash
adb install -r app/build/outputs/apk/civ/debug/ATAK-Plugin-ATAK-helloworld-*.apk
```

Then open ATAK → Menu → Tools → **Hello World**.

---

## Device debugging (ADB)

List connected devices:

```bash
adb devices
```

Target one device when multiple are connected (`-s SERIAL`):

```bash
adb -s SERIAL install -r app/build/outputs/apk/civ/debug/ATAK-Plugin-ATAK-helloworld-*.apk
```

Restart ATAK only:

```bash
adb -s SERIAL shell am force-stop com.atakmap.app.civ
adb -s SERIAL shell monkey -p com.atakmap.app.civ 1
```

---

## Plugin debugging (Android Studio)

Plugins run **inside the ATAK process** — not as a separate app.

1. Install the debug plugin APK and start ATAK on the device.
2. In Android Studio: **Run → Attach Debugger to Android Process**.
3. Select the ATAK process: **`com.atakmap.app.civ`**.
4. Enable **Show all processes** if ATAK doesn't appear.
5. Set debugger type to **Java** if attach appears to do nothing.

---

## Logcat (plugin debugging)

```bash
adb -s SERIAL logcat -v time "*:S" HelloWorldMapComponent:D HelloWorldDropDownReceiver:D
```

---

## Full wipe (ATAK + plugin data reset)

```bash
adb -s SERIAL shell am force-stop com.atakmap.app.civ
adb -s SERIAL shell pm clear --user 0 com.atakmap.app.civ
adb -s SERIAL shell rm -rf /sdcard/Android/data/com.atakmap.app.civ
adb -s SERIAL shell rm -rf /sdcard/ATAK
# Clear plugin sandbox only:
adb -s SERIAL shell pm clear --user 0 com.atakmap.android.helloworld.plugin
```

---

## Notes

- Gradle 8.13 is downloaded by the wrapper on first run — no manual install needed.
- JDK 17 is required by Android Gradle Plugin 8.8.2; JDK 21+ will fail the build.
  Point Gradle at JDK 17 via `org.gradle.java.home` in `gradle.properties` or via `JAVA_HOME`.
- `local.properties` is gitignored. `gradle.properties` is tracked with non-secret defaults.
- The ATAK keystore (`android_keystore`) uses well-known credentials (`tnttnt`/`wintec_mapping`) —
  safe for debug/dev, not for production releases.
- The ATAK plugin namespace is `com.atakmap.android.helloworld.plugin`.
  The plugin entry point is `HelloWorldLifecycle` in that package.
