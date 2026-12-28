# MonoFLAC Remote (Android)

Native Kotlin + Jetpack Compose Android remote control and audio streaming companion app for **MonoFLAC / appMusic** ([desktop repository](https://github.com/67219010009-boop/appMusic)).

## Features

- **Remote Control & Audio Streaming:** Switch seamlessly between **PC output** (control playback on desktop) and **Phone output** (stream audio directly to Android with Media3 ExoPlayer), with live position mirroring.
- **Multi-Route Connectivity:** Works over **LAN**, **Tailscale**, and **Tunnel** (HTTPS) with automatic route fallback and Play-Services-free **QR code pairing** (CameraX + ZXing).
- **120 FPS Apple Music-Style Lyrics:** Hardware-accelerated Skia `Canvas` rendering with exponential spring scrolling, feathered syllable sweep, float-up, and interlude indicators.
- **Persistent Background Playback:** Foreground `MediaSessionService` with full lock-screen & notification controls (play/pause, seek, previous/next, shuffle, repeat mode).
- **Spatial 3D & Dolby Atmos Sync:** Compact `Spatial 3D` toggle in `NowPlayingTab` (when in PC mode) syncing `spatial_enabled` with the desktop player's binaural `SpatialDSP`, plus clean Atmos badge display.
- **Playlist Browsing:** Preserves scroll position across track changes with a docked `MiniPlayerBar` above bottom navigation.

## Prebuilt APK

Download **`MonoFLAC-Remote-android.apk`** from the repository root and install it on Android 8.0+ (`minSdk 26`, `targetSdk 34`).

## Build & Test

Requires JDK 17 and the Android SDK (`ANDROID_HOME` or `local.properties`).

```bash
./gradlew testDebugUnitTest --no-daemon
./gradlew assembleRelease --no-daemon
```

The release APK is generated at `app/build/outputs/apk/release/app-release.apk`.

## Desktop App

This repository was split from the desktop repository:
- https://github.com/67219010009-boop/appMusic
