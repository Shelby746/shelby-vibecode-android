<p align="center">
  <img src="docs/screenshots/shelby-vibecode-3.6.png" alt="Shelby Vibecode V3.6: home screen on the left, About and update screen on the right" width="720" />
</p>

<h1 align="center">Shelby Vibecode — Android</h1>

<p align="center">
  A complete AI coding environment on your phone.<br />
  No desktop. No root. No separate terminal app.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?style=flat-square" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/arch-arm64-555?style=flat-square" alt="arm64" />
  <img src="https://img.shields.io/badge/version-3.6%20build%20360-0A84FF?style=flat-square" alt="Version 3.6 build 360" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;&bull;&nbsp;
  <a href="#whats-new-in-36">What's new</a> &nbsp;&bull;&nbsp;
  <a href="#versions">Versions</a> &nbsp;&bull;&nbsp;
  <a href="#download">Download</a> &nbsp;&bull;&nbsp;
  <a href="#install">Install</a> &nbsp;&bull;&nbsp;
  <a href="#features">Features</a> &nbsp;&bull;&nbsp;
  <a href="#verification">Verification</a>
</p>

---

## Overview

Shelby Vibecode runs a private Linux userland and the agent engine on `127.0.0.1`, kept alive by a foreground service. Chat, plan, build, run commands, edit files and browse from one app.

It ships as a single signed APK for arm64 phones. No root and no external terminal are needed. Pair a computer by QR code when a larger screen and keyboard help.

> **Source status.** Source stays private and opens to everyone at **800 members** in the [Telegram community](https://t.me/flashzingtoolx). Releases carry the signed stable APK only.

## What's new in 3.6

### Added
- **GitHub Copilot sign-in.** The connect sheet reads the provider's sign-in methods, fills the active form fields and starts the device-code flow with the method ID the engine expects. It polls until sign-in completes.
- **Project folder in the + sheet.** Pick a workspace or create a new one from **+ → Project folder**. Choosing another folder for an open chat moves that session on the engine.
- **ShellDeck mini terminal.** A compact **SHELLDECK mini** bar sits above the composer in every chat with the latest line, erase, clear and open. History stays on disk and is never auto-erased.
- **Notification options.** Shared controls live in the notification panel and the Notifications screen.
- **10,000-line unrestricted prompt.** Fullscreen editor with a live line counter.

### New
- **Optional liquid-glass theme.** Backdrop blur, dim and motion toggle in Settings. Off unless selected.
- **Composer refinements.** Microphone sits slightly right; send sits higher. The + sheet holds attachments plus Project folder, Permission and Mode.
- **Raised home dock.** The top bar always shows **Shelby VibeCode V3.6**.
- **Original V2.6 artwork.** Logos and classic background stay unchanged; V3.6 opens on that background with transparent panels.

### Fixed
- **GitHub Copilot HTTP 500.** "OAuth method not found" is gone; the flow uses the method and fields the provider exposes.
- **Duplicate background-run notices.** The live activity card and system notification no longer report the same finished run.
- **Session move errors.** A rejected folder change now shows an error instead of failing silently.

### Improved
- **Important-only notifications.** Only finished background runs, failed runs, usage limits and generated files are sent.
- **Signed stable APK.** Same signing key as v1.6 and v2.6, installs over the top and keeps app data.

## Versions

| Version | Highlights |
| --- | --- |
| [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) | GitHub Copilot sign-in, Project folder in the + sheet, ShellDeck mini terminal in chats, 10,000-line prompt, classic default background with optional glass theme, notification options, composer refinements. |
| [v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) | Edge-to-edge model sheet, unified Settings spacing, centred top bar, rebuilt Reset IP panel, notification shade cards, four wallpapers, 53 bundled skills, 40 interface languages, six themes, daily update check. |
| [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6) | First public Android release: local Linux userland, agent chat, Build mode, Skills, Memory, scheduled tasks, in-app browser and backups. |

## Download

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| [`Shelby-Vibecode-3.6-release.apk`](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v3.6/Shelby-Vibecode-3.6-release.apk) | 13.4 MB | `d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690` |

The [v3.6 release](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) carries the signed stable APK and its changelog only. Earlier releases: [v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) and [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6).

### Verify the download

```powershell
Get-FileHash .\Shelby-Vibecode-3.6-release.apk -Algorithm SHA256
```

```bash
sha256sum Shelby-Vibecode-3.6-release.apk
```

Signing certificate SHA-256: `cbdd477ecc328dd96b85b892efee3f25062d134522d75c3d91807dd4d89d44e6`.

## Install

1. Download `Shelby-Vibecode-3.6-release.apk` on the phone.
2. Open it and allow installs from the browser or file manager when asked.
3. Launch **Shelby Vibecode**. It installs over v1.6, v2.6 or an earlier 3.6 build with the same package and key, so chats, sign-ins and projects stay.
4. Open **Settings → Intelligence → Model**, connect a provider (including GitHub Copilot) or pick a free model, then start from the home composer.

Installed v1.6 and v2.6 builds read v3.6 on their next update check and show the update prompt, then download the APK and hand it to the Android installer. The check runs once a day at launch when enabled; **Check for updates** in About checks immediately.

The app is distributed as an APK because `targetSdk 28` is required to run the local runtime from app storage. Android 8.0 or newer and an arm64 device are required.

## Requirements

| Requirement | Details |
| --- | --- |
| Phone | Android 8.0+, arm64-v8a |
| Storage | 13.4 MB for the APK; about 2 GB free after first launch |
| Network | Wi-Fi or mobile data for first-run setup and model requests |
| Provider | Free model, hosted account, provider sign-in (including GitHub Copilot) or API key |
| Computer | Optional; same network, paired by QR code |

32-bit devices are not supported. The engine is an arm64 Linux userland.

## Permissions

| Permission | Purpose |
| --- | --- |
| `INTERNET` | Providers, update checks, in-app browser |
| `FOREGROUND_SERVICE` | Keeps the local engine alive in the background |
| `POST_NOTIFICATIONS` | Finished runs, failures, usage limits and generated files, only when notifications are enabled |
| `WAKE_LOCK` | Long builds and scheduled work |
| `RECORD_AUDIO` | Voice input |
| `REQUEST_INSTALL_PACKAGES` | In-app updates from Releases |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Stops the system from killing the engine mid-build |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Projects and backups in shared storage |

## Features

| Area | What it does |
| --- | --- |
| **Agent chat** | Conversation and project sessions with steps, commands, diffs, live output and thoughts. |
| **Build and changes** | Build mode runs tools and edits files; **Changes** lists each touched file with keep or undo. |
| **Projects** | Long-running work with its own sessions, directory and files. Pick the folder from **+ → Project folder**. |
| **Skills** | Standard `SKILL.md` folders; import, paste or ask Shelby to write one. Use `/` in chat. |
| **Memory** | Durable facts stored as editable Markdown files. |
| **Scheduled tasks** | Work on a timer, with results waiting in the app. |
| **Browser** | In-app browser with history, find-in-page, reload and deep-search; minimize keeps the page alive. |
| **ShellDeck** | Full terminal screen plus the persistent mini bar above every chat composer with erase, clear, open and back. |
| **Providers** | Free models, API keys and provider sign-in methods, including GitHub Copilot device-code sign-in. |
| **Notifications** | Important-only notices for finished background runs, failures, usage limits and generated files. |
| **Themes** | Classic V2.6 background with transparent panels by default; optional liquid-glass theme and six themes. |
| **Reset IP** | Shield Tunnel, Proxy and Local lanes, live status, Reset Count, Reset Connected, auto-refresh 15–1440 minutes, IPv6 route and direct proxy. |
| **Backup and updates** | One archive for chats, sign-ins, memory, skills, projects and settings; daily in-app update check. |
| **Pairing** | Point the app at a desktop engine by QR code, `shelby://connect` link, or address and password. |

## Verification

Build 3.6 (360) was checked on a physical arm64 phone (Android 17, 1080 × 2362):

- **Unit tests:** 107 tests, 0 failures, 0 errors, 0 skipped.
- **Install:** `adb install -r` printed `Success` over v2.6; `versionName=3.6`, `versionCode=360`; 0 crash-buffer entries.
- **Home and composer:** V2.6 background with transparent panels, top bar `Shelby VibeCode V3.6`, raised dock, no folder chip on the composer bar.
- **+ sheet:** Project folder opens the picker inside the sheet; picking another folder moved the open session on the engine and updated the sheet label.
- **ShellDeck:** mini bar above the composer, expands to the embedded console, collapses with `back`; `echo` returned `exit 0`; preview survived navigation.
- **GitHub Copilot:** connect sheet lists provider sign-in methods; the device-code request returned HTTP 200 with a user code and verification URL (full sign-in needs the code entered on GitHub).
- **Update path:** the About screen shows "You're on the newest version". The public release feed selects v3.6; comparing against 1.6 and 2.6 gives an available update, and 3.6 is up to date. The downloaded asset SHA-256 matches the GitHub digest.
- **Release APK:** 14,023,776 bytes, SHA-256 `d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690`, signed with the v2.6 certificate.

### Limits

- Release protection is R8 full mode with class repackaging and source-file renaming. It is obfuscation, not encryption.
- Real model runs and a full GitHub Copilot sign-in need real credentials and browser confirmation; they were not automated here.
- Update checks read public release metadata. The app checks once a day at launch when enabled, or on **Check for updates** in About; GitHub does not push an instant popup.
- The first run needs a stable connection and about 2 GB free; a dropped download resumes from the partial archive when the app is reopened.

## FAQ

<details>
<summary>Does the phone need root?</summary>

No. The engine runs as the app's own user inside a private Linux userland.
</details>

<details>
<summary>Does it need a computer?</summary>

No. Engine, files, terminal and browser run on the phone. A computer is optional for pairing.
</details>

<details>
<summary>Where is the source code?</summary>

Private. It unlocks for everyone at 800 members in the Telegram community. Releases carry the signed APK only.
</details>

<details>
<summary>How do I move to a new phone?</summary>

Open **Settings → Intelligence → Local engine → Backup & move**, save the archive, install the same or newer build on the new phone and restore.
</details>

<details>
<summary>Why is it not on an app store?</summary>

The local runtime executes from app storage, which requires `targetSdk 28`. It is distributed directly from Releases.
</details>

## Pair a computer

The helper starts an engine on the computer with a fresh password and prints a QR code. On the phone: **Code → Add device → Scan QR code**, or open the `shelby://connect` link it prints.

```bash
curl -fsSL https://github.com/Shelby746/shelby-vibecode-android/releases/download/v1.6/connect-qr.sh | sh
PORT=4500 NAME=Laptop sh connect-qr.sh
```

Both devices must be on the same network. Stop with `Ctrl+C`.

## Repository contents

| Path | Contents |
| --- | --- |
| `README.md` | This document |
| `LICENSE` | MIT license |
| `docs/screenshots/shelby-vibecode-3.6.png` | Home screen and About / update screen |
| `connect-qr.sh` | Optional desktop pairing helper (unchanged from v1.6) |

Releases carry the signed APK only. Source, signing keys and build mappings are not published here.

## Community

<p align="center">
  <a href="https://t.me/flashzingtoolx"><strong>Join the Telegram community →</strong></a>
</p>

Release notes, builds and support: **[t.me/flashzingtoolx](https://t.me/flashzingtoolx)**. Source unlocks at **800 members**.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 Shelby.

Bundled open-source components keep their own licenses. The local engine is downloaded on first launch under its own terms.

---

<p align="center">
  <sub>Android &middot; arm64 &middot; local-first AI coding &middot; developed by Shelby</sub><br />
  <a href="https://github.com/Shelby746/shelby-vibecode-android">Repository</a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/Shelby746/shelby-vibecode-android/releases">Releases</a> &nbsp;&middot;&nbsp;
  <a href="https://t.me/flashzingtoolx">Telegram</a>
</p>
