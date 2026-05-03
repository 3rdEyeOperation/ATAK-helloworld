# AGENTS.md

## Project overview

ATAK-helloworld is the official ATAK Hello World plugin, derived from the
[ATAK-SDK helloworld sample](https://github.com/3rdEyeOperation/ATAK-SDK/tree/main/samples/helloworld).

Build system follows the pattern established in
[ATAK-BallisticCalc](https://github.com/3rdEyeOperation/ATAK-BallisticCalc):
buildscript inside `app/build.gradle`, `plugins{}/apply{}` style, shell scripts in
`scripts/`, deployment guide in `docs/DEPLOY.md`, and GitHub Actions in `.github/workflows/`.

Linux build guidance is drawn from
[TAK-UV-PRO](https://github.com/3rdEyeOperation/TAK-UV-PRO).

---

## Toolchain requirements

| Tool | Required version | Notes |
|------|-----------------|-------|
| JDK | 17 (Temurin recommended) | Must be default or set via `JAVA_HOME` / `gradle.properties` |
| Android SDK | API 34+, build-tools 34.x | Set `sdk.dir` in `local.properties` |
| ATAK-CIV SDK | 5.7.0 | Proprietary — see *ATAK SDK* section below |
| Git | any | Used by `gradle/typst.gradle` for version naming |

> Gradle 8.13 is downloaded automatically by the wrapper on first run — no separate Gradle install needed.

---

## ATAK SDK file layout

The ATAK-CIV SDK is **not** included in this repo (gitignored as `app/libs/*.jar`).
Obtain from [ATAK-SDK](https://github.com/3rdEyeOperation/ATAK-SDK) or [tak.gov](https://tak.gov).

```
app/libs/
├── main.jar                    ← ATAK SDK classes (compileOnly in build)
└── atak-gradle-takdev.jar      ← ATAK Gradle build plugin

app/libs/atak-civ/              ← create this directory manually
└── android_keystore            ← TAK community signing keystore (local dev)
```

For CI, the JARs are decoded from repository secrets to `app/libs/` and the keystore to
`app/build/android_keystore`. See `docs/DEPLOY.md §3` and `.github/workflows/`.

> **Keystore credentials (community standard, not secret):**
> Key alias: `wintec_mapping` / Password: `tnttnt`

---

## Local config files (gitignored)

### `local.properties` (required)

```
sdk.dir=/opt/android-sdk
```

### JDK 17 path (if not auto-detected)

```bash
# Linux (OpenJDK / Temurin):
echo "org.gradle.java.home=/usr/lib/jvm/temurin-17-jdk-amd64" >> gradle.properties
```

See `gradle.properties.example` for macOS and Windows paths.

---

## Environment variables

```bash
export ANDROID_HOME=/opt/android-sdk
export ANDROID_SDK_ROOT=/opt/android-sdk
export JAVA_HOME=/usr/lib/jvm/temurin-17-jdk-amd64
```

---

## Build

```bash
# Fast local debug build
./gradlew assembleCivDebug

# Using helper script (validates prerequisites, supports --install / --flavor)
./scripts/build-sideload.sh
./scripts/build-sideload.sh --install          # build + ADB install
./scripts/build-sideload.sh --flavor mil       # MIL flavour
./scripts/build-sideload.sh --clean --install  # clean + build + install

# Release (R8/ProGuard, TAK Marketplace)
./scripts/build-release.sh
./scripts/build-release.sh --clean
./scripts/build-release.sh --skip-tests
```

**APK output locations:**
```
app/build/outputs/apk/civ/debug/ATAK-Plugin-ATAK-helloworld-*.apk
app/build/outputs/apk/civ/release/ATAK-Plugin-ATAK-helloworld-*-civ-release.apk
```

---

## Lint

```bash
./gradlew lintCivDebug
```

---

## Tests

```bash
./gradlew test
```

---

## Install on device

```bash
APK=$(find app/build/outputs/apk/civ/debug -name '*.apk' | head -1)
adb install -r "$APK"
```

Or via ATAK → Menu → Settings → Manage Plugins → **+**.

---

## Device debugging (ADB)

```bash
# List connected devices
adb devices

# Target a specific device
adb -s SERIAL install -r "$APK"

# Restart ATAK
adb shell am force-stop com.atakmap.app.civ
adb shell monkey -p com.atakmap.app.civ 1
```

---

## Plugin debugging (Android Studio)

Plugins run **inside the ATAK process**.

1. Install debug APK and start ATAK on device.
2. Android Studio: **Run → Attach Debugger to Android Process**.
3. Select **`com.atakmap.app.civ`** (enable *Show all processes* if not visible).
4. Set debugger type to **Java**.

---

## Logcat

```bash
adb logcat -v time "*:S" HelloWorldMapComponent:D HelloWorldDropDownReceiver:D
```

---

## Notes

- JDK 17 is required; JDK 21+ fails with AGP 8.8.2.
- `local.properties` is gitignored. `gradle.properties` is tracked with safe defaults.
- `app/libs/*.jar` is gitignored — place SDK JARs there but don't commit them.
- `app/libs/atak-civ/android_keystore` is NOT a JAR — it can be committed if desired.
- The plugin namespace is `com.atakmap.android.helloworld.plugin`.
- The plugin entry point is `HelloWorldLifecycle` in that package.
- Full deployment guide: `docs/DEPLOY.md`.
