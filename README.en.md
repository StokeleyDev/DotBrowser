![Dot Browser](.github/media/cover.jpg)

[Русский](README.md) · **English**

# Dot Browser for Android

**An NDot-styled browser with six palettes and gesture controls.** NDot 55 draws the DOT wordmark, home-screen clock, and counters. Dot-matrix icons, rounded controls, and a red accent give the Classic palette its look.

Android 8.0 or later · arm64-v8a

## Themes and palettes

Choose **System**, **Light**, or **Dark** mode, then pick a palette. **Dot Classic** uses a red accent, **Monochrome** uses black and white, and **Bauhaus Tri-Color** combines red, blue, and yellow. The other options are **Cobalt Blue**, **Industrial Yellow**, and **Signal Orange**.

![Dot Browser settings showing six palettes in dark mode, with Dot Classic selected.](.github/media/palettes.png)

*The screenshot shows the palette names used in the Google Play build.*

## Browser features

| Feature | What you can do |
| --- | --- |
| **Tabs and gestures** | Switch tabs with a swipe, group tabs, and tune gesture sensitivity by screen zone. |
| **Privacy** | Browse in incognito, block ad requests, and allow ads on selected sites. |
| **Search** | Type an address or search query, use voice search, or scan a QR code. |
| **Page tools** | Open Reader mode, translate a page, search within it, or save it. |
| **Downloads** | Manage the download queue and set how many files can download at once. |

## Interface

![Dot Browser gallery showing the home screen, voice search, and bottom navigation](.github/media/en/gallery.gif)

[Home screen](.github/media/en/start.png) · [Voice search](.github/media/en/search.png) · [Quick access](.github/media/en/navigation.png)

## Tab gestures

| Gesture | Default action |
| --- | --- |
| Swipe left or right on the bottom bar | Switch to the adjacent tab |
| Swipe up on the tab bar | Open the tab list |
| Swipe down on the tab bar | Close the current tab |

You can adjust gesture sensitivity independently for the top, bottom, left, right, and center of the screen.

## Installation

Open `app-direct-release.apk` on a 64-bit ARM Android device and confirm the installation. The separate `play` build produces an Android App Bundle (AAB) for distribution through Google Play.

## Architecture

The Android interface uses Kotlin and Jetpack Compose. Android WebView renders pages. The app calls the Rust core through JNI to process gestures, parse URLs, and filter requests.

## Links

- [Privacy Policy](https://stokeleydev.github.io/DotBrowser/privacy-policy.html)
- [Releases](https://github.com/StokeleyDev/DotBrowser/releases)
