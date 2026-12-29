# LumaCore-Flashlight
# LumaCore Flashlight

**Precision Illumination. Anywhere.**

[https://img.shields.io/badge/Platform-Android%207.0%2B%20(API%2024--35]-2589FF?style=flat-square&logo=android)
[https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin]
[https://img.shields.io/badge/UI-Jetpack%20Compose%20%2B%20Material%203-34A853?style=flat-square]
[https://img.shields.io/badge/Privacy-100%25%20Offline%20%7C%20Zero%20Tracking-FFC83D?style=flat-square]

LumaCore is an original, lightweight, offline-first Android flashlight and multi-mode lighting app built with **Kotlin**, **Jetpack Compose**, **Material 3**, **CameraManager API**, **Preferences DataStore**, and an Android 14+ **Foreground Service**.

---

## Features

- **Physical LED Torch**: Instant one-tap `CameraManager.setTorchMode` activation, `TorchCallback` sync, hardware flash detection, debounce protection, graceful camera-busy handling, and Android 13+ adjustable LED strength (`turnOnTorchWithStrengthLevel`).
- **Screen Flashlight**: Full-screen white or custom-colored display light with dynamic `screenBrightness` control, `FLAG_KEEP_SCREEN_ON`, and tap-to-hide floating controls.
- **SOS Emergency & 8-Level Strobe**: International Morse code SOS pattern (`... --- ...`) with live visual indicator, plus 8 adjustable strobe speed levels (1.0 Hz to 12.5 Hz).
- **Color Studio**: Interactive HSV Compose Canvas color wheel, RGB fine-tuning sliders, hex readout, 8 preset colors (White, Warm White, Red, Green, Blue, Yellow, Purple, Cyan), Reset button, and live preview.
- **Persistent Notification Controls**: Android 14+ `specialUse` foreground service offering **Turn ON/OFF**, **LED/Screen** switch, **Stop** flashing, and **Settings** actions from the notification shade.
- **Customizable Settings (DataStore)**: Status bar toggle, switch sound, vibration feedback, turn ON at startup, turn OFF at exit, remember last mode, restore brightness & color, and Dark/Light/System theme support.

## Screens (10/10)

1. **Splash Screen** — Animated LumaCore beam logo
2. **Onboarding Screen** — 3-page intro pager with Android 13+ notification permission prompt
3. **Main Flashlight Screen** — Battery badge, settings/more menu, LED/Screen switcher, quick SOS/Strobe slider, circular power button, brightness slider, and quick color bar
4. **LED Flashlight Mode** — Hardware capability info and Android 13+ beam strength slider
5. **Screen Light Mode** — Edge-to-edge full-screen light with tap-to-toggle UI
6. **SOS & Strobe Studio** — Normal/SOS/Strobe selector, Morse pulse visualizer, 8-level speed selector, LED/Screen output switcher
7. **Color Studio** — Interactive HSV color wheel, 8 preset chips, RGB sliders, and hex preview
8. **Settings Screen** — Persistent toggles, appearance switcher, Rate/Share/Feedback intents, Privacy Policy dialog, and version readout
9. **About Screen** — Branding, version/build info, and offline privacy pillars
10. **Help & Support Screen** — Live device flash/battery diagnostics and expandable FAQs

## Download & Install (Android)

1. Open the **Releases** tab and download **`LumaCore-debug.apk`** (or extract it from `LumaCore-APK.zip`).
2. Tap the downloaded APK on your Android phone (`minSdk 24` / Android 7.0+).
3. Allow **Install unknown apps** if prompted and tap **Install**.
4. On Android 13+, allow **Notifications** so quick controls appear in the notification shade while the light is active.

## Privacy & Permissions

LumaCore works **100% offline** with no account registration, no ads, and no analytics.

| Permission / API | Purpose |
| --- | --- |
| `CameraManager` (no runtime `CAMERA` permission) | Toggles physical rear LED flash on/off |
| `POST_NOTIFICATIONS` (Android 13+) | Persistent notification controls while active |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` | Keeps torch notification responsive while ON |
| `VIBRATE` | Optional haptic feedback on power button tap |

No `INTERNET`, `LOCATION`, or `READ_CONTACTS` permissions are declared.

## Tech Stack

- **Language & Build**: Kotlin `2.0.21`, AGP `8.7.3`, Gradle `8.9`, JDK `17`
- **UI**: Jetpack Compose BOM `2024.12.01`, Material 3, Navigation Compose `2.8.5`
- **Persistence**: Jetpack Preferences DataStore `1.1.1`
- **SDK Targets**: `compileSdk 35`, `targetSdk 35`, `minSdk 24`

## Build from Source

```bash
# Run unit tests
gradle :app:testDebugUnitTest

# Build Debug APK
gradle :app:assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk

# Build Release App Bundle (after configuring signing)
gradle :app:bundleRelease
# Output: app/build/outputs/bundle/release/app-release.aab
