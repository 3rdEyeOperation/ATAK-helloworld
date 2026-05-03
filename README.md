# ATAK Hello World Plugin

The official ATAK Hello World plugin, derived from the
[ATAK-SDK helloworld sample](https://github.com/3rdEyeOperation/ATAK-SDK/tree/main/samples/helloworld).

Demonstrates all major ATAK plugin extension points and serves as a full-featured
starting point for new plugin development.

---

## Features

| Feature | Description |
|---------|-------------|
| **Plugin lifecycle** | `HelloWorldLifecycle` — ATAK plugin entry point |
| **Map component** | `HelloWorldMapComponent` — registers receivers and overlays |
| **Drop-down panel** | `HelloWorldDropDownReceiver` — main UI drop-down |
| **Map overlay** | `HelloWorldMapOverlay` — custom map layer |
| **OpenGL layer** | `GLSpecialMarker` — custom OpenGL marker rendering |
| **AIDL service** | `ExampleAidlService` — inter-process communication example |
| **Notifications** | `NotificationService` — foreground notification integration |
| **Speech-to-text** | `SpeechToActivity` — voice input integration |
| **Heatmap** | Sample heatmap layer on the ATAK map |
| **Routes** | Route creation and event listener example |
| **RecyclerView** | Scrollable list inside a drop-down panel |
| **Content provider** | `BirthProvider` — Android content provider example |
| **Preference fragment** | `HelloWorldPreferenceFragment` — plugin settings page |
| **Camera activity** | `CameraActivity` — camera integration |
| **Widget** | `HelloWorldWidget` — map widget example |
| **Location provider** | `HelloworldLocationProvider` — custom GPS/location source |
| **Sample layer** | `SampleLayer` — custom map tile/vector layer |
| **Importer** | Custom data file importer |
| **NavStack** | Navigation stack integration |

---

## Architecture

```
app/src/main/java/com/atakmap/android/helloworld/
├── plugin/
│   ├── HelloWorldLifecycle.java        ← ATAK plugin entry point (IPlugin)
│   └── HelloWorldTool.java             ← Toolbar button / nav badge
├── HelloWorldMapComponent.java         ← Registers all receivers and overlays
├── HelloWorldDropDownReceiver.java     ← Main UI drop-down panel
├── HelloWorldMapOverlay.java           ← Map overlay registration
├── GLSpecialMarker.java                ← OpenGL custom marker
├── heatmap/                            ← Heatmap layer
├── image/                              ← Image processing utilities
├── importer/                           ← Custom data importer
├── layers/                             ← Custom map layers
├── menu/                               ← Custom context menus
├── navstack/                           ← Navigation stack integration
├── notification/                       ← NotificationService
├── recyclerview/                       ← RecyclerView drop-down example
├── routes/                             ← Route creation & events
├── samplelayer/                        ← SampleLayer custom layer
├── sender/                             ← CoT sender example
├── service/                            ← ExampleAidlService (AIDL IPC)
├── speechtotext/                       ← SpeechToActivity
├── tools/                              ← Plugin tool helpers
├── utils/                              ← Utilities
└── view/                               ← Custom views
```

---

## Building & Deploying

> **Full instructions:** see **[docs/DEPLOY.md](docs/DEPLOY.md)**

### Quick start

1. **Place the ATAK SDK files**

   ```
   app/libs/
   ├── main.jar                    ← ATAK SDK classes (obtain from ATAK-SDK or tak.gov)
   └── atak-gradle-takdev.jar      ← TAK Gradle plugin (same source)

   app/libs/atak-civ/
   └── android_keystore            ← TAK community debug signing keystore
   ```

   Create `local.properties` at the repo root:
   ```
   sdk.dir=/path/to/your/Android/Sdk
   ```

2. **Build a debug APK (sideload)**

   ```bash
   ./scripts/build-sideload.sh               # CIV debug build
   ./scripts/build-sideload.sh --install     # build + install via ADB
   ./scripts/build-sideload.sh --flavor mil  # MIL flavour
   ```

3. **Or invoke Gradle directly**

   ```bash
   ./gradlew assembleCivDebug
   ```
   Output: `app/build/outputs/apk/civ/debug/ATAK-Plugin-*.apk`

4. **Deploy to device (ADB)**

   ```bash
   APK=$(find app/build/outputs/apk/civ/debug -name '*.apk' | head -1)
   adb install -r "$APK"
   ```
   Or use **ATAK → Settings → Manage Plugins → +** to load from file.

### Build a release APK (TAK Marketplace)

```bash
./scripts/build-release.sh                      # civRelease
./scripts/build-release.sh --clean              # clean first
./scripts/build-release.sh --skip-tests         # skip tests
```

### CI / GitHub Actions

| Workflow | Trigger |
|----------|---------|
| `build.yml` | Every push / PR to `main` — builds debug APK |
| `release.yml` | Push of a `v*` tag — builds release APK and creates GitHub Release |

Required repository secrets (base64-encoded):

| Secret | File |
|--------|------|
| `ATAK_MAIN_JAR_B64` | `app/libs/main.jar` |
| `ATAK_TAKDEV_JAR_B64` | `app/libs/atak-gradle-takdev.jar` |
| `ATAK_KEYSTORE_B64` | `android_keystore` |

Trigger a release:
```bash
git tag v1.0.0 && git push origin v1.0.0
```

---

## Using the plugin

Once installed on a device running ATAK-CIV 5.7.0+:

1. Open ATAK.
2. Tap the **hamburger menu (☰) → Hello World** — or tap the Hello World tool button in the
   navigation bar.
3. The Hello World drop-down panel opens showing all feature demonstrations.
4. Long-press any map marker to see the custom context menu and `GLSpecialMarker` rendering.
5. Navigate to **hamburger menu → Settings → Manage Plugins** to enable/disable the plugin
   without reinstalling.

---

## Prerequisites

| Tool | Required version |
|------|-----------------|
| JDK | 17 (Temurin recommended) |
| Android SDK | API 34+, build-tools 34.x |
| ATAK-CIV | 5.7.0+ (on device) |
| ATAK-CIV SDK | 5.7.0 (for building) |

See [AGENTS.md](AGENTS.md) for Linux-specific toolchain setup and debugging instructions.

---

## License

Apache 2.0 — see [LICENSE](LICENSE) (to be added).

---

## References

- [ATAK-SDK helloworld sample](https://github.com/3rdEyeOperation/ATAK-SDK/tree/main/samples/helloworld)
- [TAK-UV-PRO](https://github.com/3rdEyeOperation/TAK-UV-PRO) — Linux build system reference
- [ATAK-BallisticCalc](https://github.com/3rdEyeOperation/ATAK-BallisticCalc) — build script & deploy reference
- [tak.gov](https://tak.gov) — TAK Marketplace submission portal
