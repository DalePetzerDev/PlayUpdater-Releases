# PlayUpdater — Releases

Installable APKs for **PlayUpdater**, which makes Google Play actually check for and install app updates on **Android 16+**. At the first unlock after each interval, PlayUpdater opens the Play Store's update page, taps **Update all**, and returns you to your app. No root, no PC, no Shizuku.

> **This repository contains release binaries and install notes only. No source code lives here.** The source is maintained in a private repository.

## Download

- **Latest release:** [github.com/DalePetzerDev/PlayUpdater-Releases/releases/latest](https://github.com/DalePetzerDev/PlayUpdater-Releases/releases/latest)
- **All releases:** [github.com/DalePetzerDev/PlayUpdater-Releases/releases](https://github.com/DalePetzerDev/PlayUpdater-Releases/releases)

## Current build — v1.1.0

| | |
| --- | --- |
| File | `PlayUpdater-1.1.0.apk` |
| Size | 4.9 MB (5,110,443 bytes) |
| SHA-256 | `1c9607c7c6e308a2e44e38e413763318aedb44fdfb777378208fdeb2de2f5dab` |
| Package | `com.dale.playupdater` |
| Version | 1.1.0 (versionCode 2) |
| Android | 16+ (minSdk 36, targetSdk 36) |
| Build type | Release-signed (APK Signature Scheme v2) |
| Signing certificate SHA-256 | `5c91557af6320065fffd1b1cb99e3b327416b178e515595863c8fc786b20f14b` |

### Install

**On a phone**

1. Open the [latest release page](https://github.com/DalePetzerDev/PlayUpdater-Releases/releases/latest) on an Android 16+ device.
2. Download `PlayUpdater-1.1.0.apk` (or the newer version offered).
3. Allow installation from that source when Android asks, then open **PlayUpdater**.
4. Follow the setup card in the app: turn on the PlayUpdater accessibility service. If Android greys out the toggle, open **App info → ⋮ → Allow restricted settings** first.
5. Recommended: set battery usage for **PlayUpdater** and **Play Store** to **Unrestricted**.
6. Tap **Check for updates now** to test it. Keep Play Store's own auto-update enabled too.

**With adb**

```powershell
adb install -r PlayUpdater-1.1.0.apk
```

Verify the download:

```powershell
Get-FileHash PlayUpdater-1.1.0.apk -Algorithm SHA256
# 1C9607C7C6E308A2E44E38E413763318AEDB44FDFB777378208FDEB2DE2F5DAB
```

### What it does

- **Scheduled Play Store updates.** At the first unlock after the interval (1, 3, 6, 12 or 24 hours; default 6), PlayUpdater opens Play Store's updates screen, taps **Update all**, handles **See details** and the **Use data** prompt when they appear, then returns you to your app. Limits: Wi-Fi only (default on), charging only (default off).
- **Manual checks.** **Check for updates now** runs immediately. The result line and log show what happened; if Play Store's layout ever changes, the log records the text that was on screen.
- **Self-updates.** The **App updates** card checks this public repository for a newer release. If one exists, PlayUpdater shows release notes and an **Update now** button. It downloads the APK, verifies the SHA-256 hash, package name, signing certificate and version, then opens Android's installer. The upgrade runs in place and keeps your settings, schedule and logs. Android asks you to confirm the install.
- **Update notification.** One notification is posted per new release version — also while the app is in the background when the accessibility service is on (checked every 12 hours). Tapping it opens PlayUpdater with the update prompt. Notifications can be enabled from the **App updates** card.

### Permissions

- `ACCESS_NETWORK_STATE` — honor the "Only on Wi-Fi" option and skip background update checks when offline.
- `INTERNET` — check `api.github.com` for the latest release and download its APK from `github.com`.
- `POST_NOTIFICATIONS` — the one-per-release update notification.
- `REQUEST_INSTALL_PACKAGES` — hand the verified update APK to Android's package installer (you still confirm every install).

Play Store automation reads the Play Store screen only while a check is running. No account data is collected, and nothing is sent to any server other than GitHub for update checks and APK downloads.

### Good to know

- The APK is self-signed and not distributed through Google Play, so Play Protect may warn about an unknown app on first install.
- Play Store's UI labels can change in a future Play Store version. When that happens, the app logs the screen text it saw next to `Couldn't find the Update all button`; a PlayUpdater update can adapt to it.
- Some Play Store rows need manual approval or aren't eligible for **Update all**. Apps installed from outside Play Store are not updated by Play Store.
- If you force-stop PlayUpdater, Android 16 disables its accessibility service; re-enable it in Accessibility settings.
