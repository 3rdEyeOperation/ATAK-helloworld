# Deployment Guide — Sideload & TAK Marketplace (Play Store)

This document covers both distribution channels for the ATAK-helloworld plugin:

| Channel | Audience | Signing key | How users install |
|---------|----------|-------------|-------------------|
| **Sideload (debug)** | Developers / testers | TAK community debug keystore | ADB or ATAK Plugin Manager from a file |
| **TAK Marketplace (Play Store)** | End users of ATAK-CIV | TAK.gov production certificate (applied by TAK.gov) | Google Play, inside ATAK-CIV |

> **ATAK CIV plugins are not self-published to Google Play.**
> You submit a signed APK to TAK.gov; they re-sign it with the production certificate and publish it through their managed Google Play developer account.
> You do **not** need a Google Play developer account of your own.

---

## Build type quick reference

| Goal | Command | APK output path | Notes |
|------|---------|-----------------|-------|
| Local dev / testing | `./gradlew assembleCivDebug` | `app/build/outputs/apk/civ/debug/` | Debug key, no R8 |
| Clean + rebuild debug | `./scripts/build-sideload.sh --clean` | `app/build/outputs/apk/civ/debug/` | Runs `gradlew clean` first |
| TAK Marketplace | `./scripts/build-release.sh --flavor civ` | `app/build/outputs/apk/civ/release/` | Release key, R8 enabled |
| Release + clean | `./scripts/build-release.sh --flavor civ --clean` | `app/build/outputs/apk/civ/release/` | Runs `gradlew clean` first |

---

## Quick-reference scripts

| Script | Purpose |
|--------|---------|
| `scripts/build-sideload.sh` | Build a debug APK (optionally installs via ADB) |
| `scripts/build-release.sh` | Build a release APK ready for TAK.gov submission |

Run either script with `--help` for full usage.

---

## Part 1 — Sideload (developer / debug build)

### 1.1 Prerequisites

- **JDK 17** — [Eclipse Temurin](https://adoptium.net/) recommended
- **Android SDK** with API level 34 — set `sdk.dir` in `local.properties`
- **ATAK-CIV 5.7.0 SDK files** placed in the correct locations:

```
app/libs/
├── main.jar                    ← ATAK SDK classes
└── atak-gradle-takdev.jar      ← TAK Gradle plugin

app/libs/atak-civ/              ← created manually (gitignored)
└── android_keystore            ← TAK community signing keystore
```

Obtain the SDK from [ATAK-SDK](https://github.com/3rdEyeOperation/ATAK-SDK) or [tak.gov](https://tak.gov).

Create `local.properties` at the repo root:

```
sdk.dir=/path/to/your/Android/Sdk
```

### 1.2 Build the debug APK

```bash
# CIV flavour (civilian — most common)
./gradlew assembleCivDebug

# MIL flavour
./gradlew assembleMilDebug

# GOV flavour
./gradlew assembleGovDebug
```

Or use the helper script:

```bash
./scripts/build-sideload.sh               # builds civDebug
./scripts/build-sideload.sh --flavor mil  # builds milDebug
./scripts/build-sideload.sh --install     # builds civDebug + installs via ADB
./scripts/build-sideload.sh --clean       # clean then build civDebug
```

**Output APK location:**

```
app/build/outputs/apk/civ/debug/
  └── ATAK-Plugin-ATAK-helloworld-<version>-<date>-5.7.0-civ-debug.apk
```

### 1.3 Signing — debug builds

The signing keystore is resolved from two locations (checked in order):

1. `app/libs/atak-civ/android_keystore` — local developer copy from the SDK
2. `app/build/android_keystore` — CI path, decoded from `ATAK_KEYSTORE_B64` secret

Copy the keystore from the ATAK SDK to option 1 for local development.

The keystore credentials are the community standard (`tnttnt` / `wintec_mapping`) and are
embedded in `app/build.gradle`'s `signingConfigs` block. They are **not** secret.

### 1.4 Install on a device

**Option A — via ADB (fastest for iterative development)**

```bash
APK=$(find app/build/outputs/apk/civ/debug -name '*.apk' | head -1)
adb install -r "$APK"
```

**Option B — via ATAK Plugin Manager (no USB cable needed)**

1. Copy the APK to the device (USB, cloud storage, or `adb push`).
2. In ATAK open **hamburger menu → Settings → Manage Plugins**.
3. Tap **+** and navigate to the APK file.
4. ATAK loads the plugin immediately — no reboot required.

---

## Part 2 — TAK Marketplace / Play Store (release build)

### 2.1 How TAK Marketplace publishing works

```
Developer machine                  TAK.gov                 Google Play
     │                               │                          │
     │  1. Build civRelease APK      │                          │
     │  2. Submit APK + metadata ───>│                          │
     │                               │  3. Review (1–4 weeks)   │
     │                               │  4. Re-sign with prod    │
     │                               │     certificate          │
     │                               │  5. Publish ────────────>│
     │                               │                          │
     │                               │                 Users install via
     │                               │                 Google Play inside
     │                               │                 ATAK-CIV
```

### 2.2 Bump the version before every submission

Bump `PLUGIN_VERSION` in `app/build.gradle` for each public release:

```groovy
// app/build.gradle  (line ~11)
ext.PLUGIN_VERSION = "1.1.0"   // ← increment for every TAK.gov submission
```

`versionCode` is auto-generated from the git commit count by `gradle/typst.gradle`.

Commit and tag the version bump before building:

```bash
git add app/build.gradle
git commit -m "chore: bump PLUGIN_VERSION to 1.1.0"
git tag v1.1.0
git push origin main --tags
```

### 2.3 Build the release APK

```bash
# Direct Gradle command
./gradlew assembleCivRelease -Datak.proguard.mapping=/dev/null

# Helper script (recommended — checks prerequisites and prints submission instructions)
./scripts/build-release.sh                        # civRelease
./scripts/build-release.sh --flavor mil           # milRelease
./scripts/build-release.sh --clean                # clean then civRelease
./scripts/build-release.sh --clean --skip-tests   # clean, skip tests, civRelease
```

**Output APK location:**

```
app/build/outputs/apk/civ/release/
  └── ATAK-Plugin-ATAK-helloworld-<version>-<date>-5.7.0-civ-release.apk
```

### 2.4 Submit to TAK Marketplace

1. Create a free account at **[tak.gov](https://tak.gov)** if you do not already have one.
2. Navigate to **Developers → Plugin Submission**.
3. Fill in the submission form:

   | Field | Value |
   |-------|-------|
   | Plugin name | Hello World |
   | Package name | `com.atakmap.android.helloworld.plugin` |
   | ATAK API version | `com.atakmap.app@5.7.0.CIV` |
   | Min ATAK version | 5.7.0 |
   | APK file | the `civRelease` APK from step 2.3 |
   | Short description | ATAK Hello World plugin demonstrating all major extension points |

4. TAK.gov reviews the plugin (typically 1–4 weeks), re-signs with the production cert, and publishes to Google Play.

---

## Part 3 — Certificate & signing guide

### 3.1 Keystore details

| Property | Value |
|----------|-------|
| File name | `android_keystore` |
| Key alias | `wintec_mapping` |
| Store password | `tnttnt` |
| Key password | `tnttnt` |
| Key algorithm | RSA 2048 |

These are the community standard for ATAK plugin development and are distributed with the public ATAK SDK.

### 3.2 Encode the keystore for CI (GitHub Actions)

```bash
# Linux (GNU base64)
base64 -w0 android_keystore > /tmp/keystore.b64

# macOS (BSD base64)
base64 -i android_keystore -o /tmp/keystore.b64
```

Add the contents as the `ATAK_KEYSTORE_B64` repository secret:
**GitHub → Settings → Secrets and variables → Actions → New repository secret**

| Secret name | Content |
|-------------|---------|
| `ATAK_KEYSTORE_B64` | base64-encoded `android_keystore` |
| `ATAK_MAIN_JAR_B64` | base64-encoded `app/libs/main.jar` |
| `ATAK_TAKDEV_JAR_B64` | base64-encoded `app/libs/atak-gradle-takdev.jar` |

---

## Part 4 — CI / GitHub Actions

Two workflows ship in `.github/workflows/`:

| Workflow | Trigger | What it does |
|----------|---------|--------------|
| `build.yml` | push / PR to `main` | Decodes secrets → runs unit tests → assembles `civDebug` → uploads APK artifact |
| `release.yml` | push of a `v*` tag | Decodes secrets → assembles `civRelease` → creates GitHub Release with APK attached |

### 4.1 Required repository secrets

| Secret | How to produce |
|--------|---------------|
| `ATAK_MAIN_JAR_B64` | `base64 -w0 app/libs/main.jar` |
| `ATAK_TAKDEV_JAR_B64` | `base64 -w0 app/libs/atak-gradle-takdev.jar` |
| `ATAK_KEYSTORE_B64` | `base64 -w0 android_keystore` (see §3.2) |

### 4.2 Trigger a release build from CI

```bash
vim app/build.gradle          # increment PLUGIN_VERSION
git add app/build.gradle
git commit -m "chore: bump version to 1.1.0"
git tag v1.1.0
git push origin main --tags   # triggers release.yml
```

The release workflow creates a GitHub Release and attaches the signed `civRelease` APK.
Download it from the release page and upload to TAK.gov.

---

## Part 5 — Readiness checklist

- [ ] `PLUGIN_VERSION` in `app/build.gradle` has been incremented
- [ ] A `v*` tag has been pushed **or** a local `civRelease` APK has been built with `build-release.sh`
- [ ] The APK builds without lint errors (`lint.abortOnError = true`)
- [ ] The plugin loads and functions correctly on a physical device with ATAK-CIV 5.7.0+
- [ ] Screenshots and description are up to date for the TAK.gov submission form
- [ ] `bundle.storeArchive.enable = false` is present in `app/build.gradle` (already set)
- [ ] `plugin-api` metadata in `AndroidManifest.xml` matches the target ATAK version

---

## Part 6 — Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `main.jar not found` | SDK jar not placed | See §1.1 |
| `atak-gradle-takdev.jar not found` | takdev jar not placed | See §1.1 |
| `ATAK signing keystore not found` | Keystore not at expected path | See §3.1 |
| Plugin not shown in ATAK | Wrong signing cert | Use the TAK community `android_keystore` |
| Plugin crashes on load | ATAK / plugin version mismatch | Ensure ATAK version ≥ 5.7.0 on the device |
| CI build fails: secret not found | Repository secret not configured | Add all three secrets listed in §4.1 |
| `Android Gradle plugin requires Java 17` | Wrong JDK | Set `JAVA_HOME` to JDK 17 or add `org.gradle.java.home` to `gradle.properties` |

---

## Reference

| Resource | URL / path |
|----------|-----------|
| TAK.gov developer portal | https://tak.gov |
| ATAK-SDK repository | https://github.com/3rdEyeOperation/ATAK-SDK |
| CI build workflow | `.github/workflows/build.yml` |
| CI release workflow | `.github/workflows/release.yml` |
| Community debug keystore | `ATAK-SDK/atak-civ/android_keystore` |
