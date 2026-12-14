# XIAOMI-iOS

An iOS-inspired Android experience prototype for Xiaomi 14T (Android 16 / HyperOS 3).

> This project recreates selected iOS-like visual patterns. It is not iOS and does not replace the Android operating system.

## Current prototype

- Kotlin + Jetpack Compose
- Edge-to-edge full-screen preview
- Initial home-screen concept with app tiles and dock
- No root, bootloader unlock, firmware flashing, or privileged system changes

## Build

GitHub Actions builds a debug APK on pushes to `main`.

1. Open the **Actions** tab.
2. Select **Android CI**.
3. Open the latest successful run.
4. Download the `xiaomi-ios-debug` artifact.
5. Extract the APK and install it on a test device.

## Local development

Requirements: JDK 17 and Android SDK Platform 36 / Build Tools 36.0.0.

Run:

```bash
gradle :app:assembleDebug
```

APK output:

`app/build/outputs/apk/debug/app-debug.apk`

## Safety

The first milestone is an ordinary installable app. Keep the stock launcher available. Do not grant Accessibility, notification access, overlay, or device-admin permissions unless a feature explicitly needs them and the permission is understood. No root or bootloader modifications are required for the prototype.

## Roadmap

- [x] Initial Compose app structure
- [x] First home-screen visual prototype
- [x] Cloud debug APK workflow
- [ ] Refine iOS-inspired icons, typography, spacing and wallpaper
- [ ] Add interactive pages and widgets
- [ ] Optional launcher role, with easy return to HyperOS launcher
- [ ] Carefully evaluate system integrations one at a time
