<p align="center">
  <img src="docs/screenshots/shelby-vibecode-4.6-poster.png" alt="Shelby VibeCode V4.6 release poster: V4.6 is here, new features and download link with the home screen and About screen" width="720" />
</p>

<h1 align="center">Shelby VibeCode — Android</h1>

<p align="center">
  An AI coding agent that runs a complete Linux coding environment on the phone itself.<br />
  No desktop. No root. No separate terminal app.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?style=flat-square" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/arch-arm64-555?style=flat-square" alt="arm64" />
  <img src="https://img.shields.io/badge/version-4.6%20build%20460-0A84FF?style=flat-square" alt="Version 4.6 build 460" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;&bull;&nbsp;
  <a href="#whats-new-in-46">What's new</a> &nbsp;&bull;&nbsp;
  <a href="#versions">Versions</a> &nbsp;&bull;&nbsp;
  <a href="#download">Download</a> &nbsp;&bull;&nbsp;
  <a href="#install">Install</a> &nbsp;&bull;&nbsp;
  <a href="#features">Features</a> &nbsp;&bull;&nbsp;
  <a href="#verification">Verification</a>
</p>

---

## Overview

Shelby VibeCode runs a private Linux userland and the agent engine on `127.0.0.1`, kept alive by a foreground service. Chat, plan, build, run commands, edit files and browse from one app.

It ships as a single signed APK for arm64 phones. No root and no external terminal are needed. Pair a computer by QR code when a larger screen and keyboard help.

> **Source status.** Source stays private and opens to everyone at **800 members** in the [Telegram community](https://t.me/flashzingtoolx). Releases carry the signed stable APK only.

## What's new in 4.6

### Added
- **Shelby Auto Jailbreak.** A new switch in Settings. When it is on, the built-in jailbreak prompt that matches the active model is silently prepended to the system prompt before every request. The manual **Jailbreak prompt** editor is unchanged: a 10,000-line native editor with a live line counter, **Restore default**, **Cancel** and **Save**. The connection status line reads `Successfully connected · Let's go break the system, Shelby user`.
- **43-language interface.** 41 translated languages plus English and System default. Switching applies instantly without a restart; **Revert** returns to the previous language and **Reset to English** restores English. Arabic, Urdu, Persian and Hebrew flip the layout to right-to-left. On first launch the app follows the phone's system language.
- **Notification options in the bell panel.** The Home bell opens the translucent glass panel with the **Tasks completed** entry and a direct **Notification options** shortcut. Settings adds a **Notification settings** row that opens Android's notification page for the app.
- **Chat that never locks.** Send always works, including while a run is in progress: follow-up messages queue up and show **Queued** with **Send now**. The input never locks, and **Plan / Build** can be switched at any time.

### Changed
- **One top bar, centred.** Every shared top bar is now one component: back on the left, the title at the exact centre, page actions on the right. Settings, Language, Workspaces, Code, Field Guide, Timeline, Prompt Forge, ShellDeck, Outputs, Studio, Model Hub, Key Vault and every chat header line up on the same centre line.
- **Home top bar stays original.** The home screen keeps its own layout: menu, wordmark, search, notifications bell, Tunnel Guard shield, globe and Settings on one row.
- **One Android notification.** The status-bar notice is now a single **Tasks completed** alert with its exact title, body and sub-line. The **Shelby notifications** switch controls it, and Android 13+ asks for notification permission only when that switch is turned on; if permission is denied, the app opens Android's notification settings.

### Fixed
- **Alignment across the app.** Top bar titles, back buttons and action clusters are centred and consistent on every screen, with no clipping or overlap.
- **Notification controls.** Rows are fully tappable in Settings and in Notification options, and the bell panel keeps its glass look.

### Performance
- **Harder builds.** R8 full mode, resource shrinking and debug-info stripping run on both debug and release builds.
- **Smoother lists and streams.** Virtualized lists, memoized rows and throttled streaming keep long chats and large screens responsive.

### Improved
- **Signed stable APK.** 15.2 MB (15,908,140 bytes), same signing certificate as v1.6, v2.6 and v3.6, installs over the top with app data kept.

## Versions

| Version | Highlights |
| --- | --- |
| [v4.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v4.6) | Centred top bars across the app with the original home bar, Shelby Auto Jailbreak option, 43-language picker with instant switching, chat queueing with Send now, single Tasks completed notice with notification options in the bell panel, and performance work with R8 on both build types. |
| [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) | Multi-country Key Vault (encrypted multi-key store, 331-endpoint catalog), Trace Detail levels, Studio image/video formats, full ShellDeck terminal and mini bar, notification panel, 10,000-line prompt editor, six-second Fast Start tour, reasoning effort and Forge strength, top bar fixes, Copilot sign-in fix, classic V2.6 background with optional glass theme. |
| [v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) | Edge-to-edge model sheet, unified Settings spacing, centred top bar, rebuilt Reset IP panel, notification shade cards, four wallpapers, 53 bundled skills, 40 interface languages, six themes, daily update check. |
| [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6) | First public Android release: local Linux userland, agent chat, Build mode, Skills, Memory, scheduled tasks, in-app browser and backups. |

## Download

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| [`Shelby-Vibecode-4.6-release.apk`](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v4.6/Shelby-Vibecode-4.6-release.apk) | 15.2 MB | `28b5b513603591508b0b2e591baa6a289563e29a71993cc969557a561f8b8a64` |

The [v4.6 release](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v4.6) carries the signed stable APK and its release notes only. Earlier releases: [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6), [v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) and [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6).

### Verify the download

```powershell
Get-FileHash .\Shelby-Vibecode-4.6-release.apk -Algorithm SHA256
```

```bash
sha256sum Shelby-Vibecode-4.6-release.apk
```

Signing certificate SHA-256: `cbdd477ecc328dd96b85b892efee3f25062d134522d75c3d91807dd4d89d44e6`.

## Install

1. Download `Shelby-Vibecode-4.6-release.apk` on the phone.
2. Open it and allow installs from the browser or file manager when asked.
3. Launch **Shelby VibeCode**. It installs over v1.6, v2.6, v3.6 or an earlier 4.6 build with the same package and key, so chats, sign-ins and projects stay.
4. Open **Settings → Intelligence → Model**, connect a provider (including GitHub Copilot) or pick a free model, then start from the home composer.

Installed v1.6, v2.6 and v3.6 builds read v4.6 on their next update check and show the update popup with the V4.6 notes, then download the APK and hand it to the Android installer. The check runs once a day at launch when enabled; **Check for updates** in Settings checks immediately.

The app is distributed as an APK because `targetSdk 28` is required to run the local runtime from app storage. Android 8.0 or newer and an arm64 device are required.

## Requirements

| Requirement | Details |
| --- | --- |
| Host phone | Android 8.0 or newer, `arm64-v8a` CPU |
| Storage | About 16 MB for the APK and roughly 2 GB free after the first launch |
| Network | Wi-Fi or mobile data for first-run setup and model requests |
| Provider | Free model, hosted account, provider sign-in (including GitHub Copilot) or API key |
| Computer | Optional; same network, paired by QR code |

32-bit devices are not supported. The engine is an arm64 Linux userland.

## Permissions

| Permission | Purpose |
| --- | --- |
| `INTERNET` | Providers, update checks, in-app browser |
| `FOREGROUND_SERVICE` | Keeps the local engine alive in the background |
| `POST_NOTIFICATIONS` | The **Tasks completed** notice; requested only when the Shelby notifications switch is turned on |
| `WAKE_LOCK` | Long builds and scheduled work |
| `RECORD_AUDIO` | Voice input |
| `REQUEST_INSTALL_PACKAGES` | In-app updates from Releases |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Stops the system from killing the engine mid-build |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Projects and backups in shared storage |

## Features

| Area | What it does |
| --- | --- |
| **Agent chat** | Conversation and project sessions with steps, commands, diffs, live output and thoughts. Send always works, including mid-run: queued follow-ups show **Queued** with **Send now**, the input never locks, and **Plan / Build** can be switched at any time. Models that expose reasoning variants add an effort control in the model menu (labelled Effort or Reasoning level, depending on the look). |
| **Trace Detail** | Stores one of five labelled levels across restarts: Quiet, Standard, Detailed, Debug or Raw. The screen notes that nothing there changes what the model receives. |
| **Build and changes** | Build mode runs tools and edits files; **Changes** lists each touched file with keep or undo. |
| **Projects** | Long-running work with its own sessions, directory and files. Pick the folder from **+ → Project folder**. |
| **Prompt Forge and Jailbreak prompt** | Four built-in prompt slots plus custom slots (up to 1,000,000 characters each) with Off / Standard / Deep / Maximum strength. The **Jailbreak prompt** editor holds up to 10,000 lines with a live counter and **Restore default**. **Shelby Auto Jailbreak** silently prepends the built-in prompt for the active model to every request. |
| **Languages** | 43 picker entries: 41 translated languages plus English and System default. Switching is instant, **Revert** and **Reset to English** are on the language page, right-to-left layouts are supported, and first launch follows the system language. |
| **Studio** | Image output as PNG, JPG, WEBP, GIF or SVG (raster from Pollinations, SVG a local poster) at four size presets; video as MP4, WEBM, MOV or GIF from a local 640×360, 20 fps, 60-frame poster render, not remote text-to-video. |
| **Skills** | Standard `SKILL.md` folders; import, paste or ask Shelby to write one. Use `/` in chat. |
| **Memory** | Durable facts stored as editable Markdown files. |
| **Scheduled tasks** | Work on a timer, with results waiting in the app. |
| **Browser** | In-app browser with history, find-in-page, reload and deep-search; minimize keeps the page alive. |
| **ShellDeck** | Full terminal screen plus the persistent mini bar above every chat composer with erase, clear, open and back. Commands: `help`, `about`, `tools`, `txt`, `pptx`, `py` when device Python is present, `clear`, and anything else in `/system/bin/sh`. |
| **Providers and Key Vault** | Free models, API keys and provider sign-in methods, including GitHub Copilot device-code sign-in. Key Vault stores many AES-256-GCM-encrypted keys per provider with Failover or Round-robin selection, per-key Test / Copy / enable / Remove, Test all, Remove all and a 331-endpoint Catalog with region filters. |
| **Notifications** | One Android status-bar notice: **Tasks completed**, with its exact title, body and sub-line. The Home bell opens the glass panel with the notice, **Notification options** and **Notification settings**; the permission is requested only from the Shelby notifications switch, and if denied the app opens Android's notification settings. |
| **Themes** | Classic V2.6 background with transparent panels by default; optional liquid-glass theme and six themes. |
| **Fast Start** | Six-second skippable onboarding tour, replayable from the drawer, About or Login; not an install-speed benchmark. |
| **Reset IP** | Shield Tunnel, Proxy and Local lanes, live status, Reset Count, Reset Connected, auto-refresh 15–1440 minutes, IPv6 route and direct proxy. |
| **Backup and updates** | One archive for chats, sign-ins, memory, skills, projects and settings; daily in-app update check. |
| **Pairing** | Point the app at a desktop engine by QR code, `shelby://connect` link, or address and password. |

## Verification

Build 4.6 (460) was checked on a physical arm64 phone (Android 17, 1080 × 2362):

- **Unit tests:** 112 tests in 23 suites, 0 failures, 0 errors, 0 skipped.
- **Release APK:** 15,908,140 bytes, SHA-256 `28b5b513603591508b0b2e591baa6a289563e29a71993cc969557a561f8b8a64`, signed v2 with the v1.6 / v2.6 / v3.6 certificate, zipaligned, no mapping or debug files.
- **Home and top bars:** the home top bar keeps its original layout (menu, wordmark, search, bell, Tunnel Guard shield, globe, Settings); titles sit on the exact centre line across Settings, Language, Workspaces, Code, Field Guide, Timeline, Prompt Forge, ShellDeck, Outputs, Studio, Model Hub, Key Vault and chat.
- **Language:** English → हिन्दी → **Revert** → العربية (right-to-left) → **Reset to English** all applied instantly.
- **Settings:** search for "jailbreak" filters the rows; **Jailbreak prompt** opens the 10,000-line editor with **Restore default / Cancel / Save**; **Shelby Auto Jailbreak** toggles Off and On; **Shelby notifications** toggles Off and On; **Notification settings** opens Android's notification page for the app.
- **Notifications:** the bell panel is translucent glass with the **Tasks completed** entry and **Notification options**; no other notice type is listed.
- **Chat:** a message sent, a follow-up typed mid-run showed **Queued** with **Send now**, stop flushed the queue, **Plan / Build** toggled, and the status line read `Successfully connected · Let's go break the system, Shelby user`.
- **Attach and navigation:** the attach sheet shows Camera, Photos and Files only, Photos opened the system picker, and every drawer screen opened and returned cleanly.
- **Update path:** v1.6, v2.6 and v3.6 installed on the phone each showed the v4.6 update popup with the release notes, and v4.6 reports *"You're on Shelby VibeCode V4.6, build 460. Everything is up to date."*
- **Logs:** no `FATAL EXCEPTION` or ANR entries for `com.shelby.vcode`.

### Limits

- **Model runs:** real model runs and a full GitHub Copilot sign-in need real credentials and browser confirmation; they were not automated here.
- **Update checks:** the app reads public release metadata once a day at launch when enabled, or on **Check for updates**; GitHub does not push an instant popup.
- **First run:** needs a stable connection and about 2 GB free; a dropped download resumes from the partial archive when the app is reopened.
- **Studio:** video is a local on-device poster render at 640×360, 20 fps and 60 frames, not remote text-to-video; SVG images are local posters and raster images depend on Pollinations.
- **Fast Start, reasoning effort and Forge strength:** Fast Start is a six-second onboarding replay, not an install-speed benchmark; reasoning effort and Forge strength are selectable options, not measured speed or accuracy gains.
- **Key Vault:** keys are AES-256-GCM encrypted with a key derived from the app signing certificate; the 331-endpoint catalog is reference data, template rows need placeholders filled, and keys should be tested before use.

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
| `connect-qr.sh` | Optional desktop pairing helper (unchanged from v1.6) |
| `docs/screenshots/` | Reference screenshots from v2.6 and v3.6 |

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
