<p align="center">
  <img src="docs/screenshots/shelby-vibecode-2.6.png" alt="Shelby Vibecode: home composer on the left, About screen on the right" width="720" />
</p>

<h1 align="center">Shelby Vibecode - Android</h1>

<p align="center">
  An AI coding agent that runs a complete Linux coding environment on the phone itself.<br />
  No desktop, no root, no separate terminal app.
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
  <a href="#features">Features</a> &nbsp;&bull;&nbsp;
  <a href="#download">Download</a> &nbsp;&bull;&nbsp;
  <a href="#install">Install</a> &nbsp;&bull;&nbsp;
  <a href="#requirements">Requirements</a> &nbsp;&bull;&nbsp;
  <a href="#community">Community</a> &nbsp;&bull;&nbsp;
  <a href="#faq">FAQ</a>
</p>

---

## Overview

Shelby Vibecode unpacks a private Linux userland and starts the agent server on
`127.0.0.1`, kept alive by a foreground service. The phone is the computer: chat,
plan, build, run commands, edit files, browse the web and ship work without a
desktop.

The app ships as a single APK, needs no root, and needs no external terminal. A
computer running the same engine can be paired by QR code or by hand when a
larger screen and keyboard are wanted.

> **Source gate.** The full source is not published yet. It unlocks for everyone
> when the community reaches **800 members** on
> [Telegram](https://t.me/flashzingtoolx). Until then this repository carries the
> signed APK, a screenshot and the documentation only.

## What's new in 3.6

**GitHub Copilot sign-in fixed.**
Connecting GitHub Copilot no longer stops on HTTP 500 ("OAuth method not found").
The connect sheet reads the provider's sign-in methods from the local engine,
fills only the active form fields (deployment type, enterprise URL when needed)
and starts the device-code flow with the method ID the server actually exposes.
The sheet polls until sign-in completes.

**Project folder moved into the + sheet.**
The composer no longer carries a folder chip. **+ -> Project folder** opens the
folder picker with every known workspace, the session count per folder, the
current folder marked, and **New project folder**. Picking another folder for an
open chat moves that session on the engine to the new directory; a rejected move
shows the error instead of failing silently.

**ShellDeck mini terminal in every chat.**
A compact **SHELLDECK mini** bar sits just above the composer. It shows the latest
history line and offers **erase**, **clear** and **open**; tapping the label
expands the embedded console with **back**. History stays on disk, is shared with
the ShellDeck screen and is never erased automatically.

**Unrestricted mode up to 10,000 lines.**
The unrestricted-mode prompt editor is fullscreen, shows a live line counter and
accepts up to 10,000 lines.

**Classic background by default, glass on request.**
V3.6 opens on the V2.6 background with transparent panels. The optional
liquid-glass look (backdrop blur, dim and a motion toggle) is enabled in Settings
and stays off unless chosen. All builds keep the original V2.6 logo artwork.

**Notifications: important only.**
Only finished background runs, failed runs, usage limits and generated files are
sent. A shared options sheet in the notification panel and on the Notifications
screen controls what is sent.

**Smaller changes**
- Composer: microphone moved slightly right, send moved up; the + sheet holds
  Camera, Photos, Files and the session rows (Project folder, Permission, Mode).
- Home dock raised; the top bar always shows **Shelby VibeCode V3.6**.
- Duplicate background-run notification removed when the live activity card is
  already showing the run.
- Update check: once a day at start, app-only, from this repository's releases.

### Version history

- **v1.6** — First public Android release: local Linux userland, agent chat,
  Build mode, Skills, Memory, scheduled tasks, in-app browser and backups.
- **v2.6** — Model sheet stops at the sheet edge, unified Settings spacing
  rhythm, centred top bar, rebuilt Reset IP Limit panel, notification shade
  cards, four new wallpapers, 53 bundled skills, 40 interface languages, six
  themes, daily update check.
- **v3.6** — GitHub Copilot sign-in fix, project folder in the + sheet,
  ShellDeck mini terminal in chats, 10,000-line unrestricted prompt, classic
  default background with optional glass theme, notification options,
  important-only notices, composer polish.

## Features

| Area | What it does |
| --- | --- |
| **Agent chat** | Plain conversation and project sessions in one interface. Agent work collapses into a summary line that opens into steps, commands, live output, diffs and thoughts. |
| **Build and changes** | Build mode runs tools and edits files. **Changes** lists every touched file with keep or undo per file. |
| **Projects** | Long-running work with its own sessions, directory and files. The project folder picker lives in the composer's + sheet. |
| **Skills** | Regular `SKILL.md` folders. Import from another assistant, paste instructions, or ask Shelby to write one. Type `/` in a chat to use one. |
| **Memory** | Durable facts stored as Markdown files you can read and edit. |
| **Scheduled tasks** | Work on a timer, with results waiting in the app. |
| **Search** | Home search filters sessions, messages and memory. Settings search filters the settings page itself. |
| **Browser** | Links open in an in-app browser with history, find-in-page, reload and a deep-search action. Minimize keeps the page and scroll position alive. |
| **ShellDeck terminal** | Full ShellDeck screen from the drawer and dock, plus a persistent mini bar above the composer in every chat with the latest line preview, erase, clear, open and back. History stays on disk until erased manually. |
| **Providers and GitHub Copilot** | Free models, API keys and provider sign-in methods read from the engine; GitHub Copilot device-code sign-in with deployment type selection and automatic polling. |
| **Notifications** | Important-only: finished background runs, failed runs, usage limits and generated files, with shared options in the notification panel and Notifications screen. |
| **Phone tools** | Optional bridge for notifications, reminders, clipboard, camera, file save and share. Every tool can be switched off. |
| **Themes** | Classic V2.6 background with transparent panels by default; optional liquid-glass look with backdrop blur, dim and motion toggle; six themes and wallpapers. |
| **Reset IP** | Shield Tunnel, Proxy and Local lanes, VISIBLE IP / REGION / BRIDGE / SESSION, Reset Count, Reset Connected, Auto refresh 1-1440 minutes (15/30/60 presets), proxy address, IPv6 route, direct proxy, block when disconnected, manual Refresh address. No rotation history. |
| **Backup and updates** | One file carries chats, sign-ins, memory, skills, projects and settings. The in-app updater checks Releases once a day and installs over the top. |
| **Device pairing** | Point the app at an engine on a computer by QR code, a `shelby://connect` link, or a typed address and password. |

## Download

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| [`Shelby-Vibecode-3.6-release.apk`](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v3.6/Shelby-Vibecode-3.6-release.apk) | 13.4 MB | `d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690` |

The [v3.6 release](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6)
carries the signed stable APK only and its changelog. Earlier releases:
[v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) and
[v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6).

`connect-qr.sh`, the optional desktop helper, is unchanged from
[v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6). The app
works without it.

### Verify a download

```powershell
Get-FileHash .\Shelby-Vibecode-3.6-release.apk -Algorithm SHA256
```

On Linux or macOS:

```bash
sha256sum Shelby-Vibecode-3.6-release.apk
```

The release APK is signed with the Shelby Vibecode key (SHA-256 certificate
`cbdd477ecc328dd96b85b892efee3f25062d134522d75c3d91807dd4d89d44e6`). Android
rejects an update signed with a different key.

## Install

1. Download `Shelby-Vibecode-3.6-release.apk` on the phone.
2. Open it and allow installs from the browser or file manager when Android asks.
3. Launch **Shelby Vibecode**. It installs over an earlier build with the same
   package and signing key (v1.6, v2.6 or an earlier 3.6 build), so chats,
   sign-ins and projects stay.
4. Open **Settings -> Intelligence -> Model**, connect a provider (including
   GitHub Copilot) or choose a free model, then start a chat from the home
   composer.

Updates install over the top from inside the app: existing v1.6 and v2.6 installs
see the v3.6 release on their next update check and show the update popup, then
download the APK and hand it to the Android installer. Installing a newer APK from
Releases by hand keeps app data too.

> The app is distributed as an APK, not through Google Play, because `targetSdk
> 28` is required to execute the local runtime from app storage. Android 8.0 or
> newer and an arm64 device are required.

## Requirements

| Requirement | Notes |
| --- | --- |
| Host phone | Android 8.0 or newer, `arm64-v8a` CPU |
| Storage | 13.4 MB for the APK and roughly 2 GB free after the first launch |
| Network | Wi-Fi or mobile data for the first-run setup and for model requests |
| Provider | A free model, the hosted account, or an API key for a compatible provider |
| Desktop pairing | Optional. The computer runs the same engine and is reachable on the same network |

32-bit devices are not supported. The engine is an arm64 Linux userland and will
not start on `armeabi-v7a`.

## Permissions

| Permission | Purpose |
| --- | --- |
| `INTERNET` | Model providers, update checks, in-app browser |
| `FOREGROUND_SERVICE` | Keeps the local engine alive while the app is in the background |
| `POST_NOTIFICATIONS` | Finished background runs, failed runs, usage limits and generated files (only when notifications are enabled) |
| `WAKE_LOCK` | Long builds and scheduled work |
| `RECORD_AUDIO` | Voice input in the composer |
| `REQUEST_INSTALL_PACKAGES` | In-app updates from Releases |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Stops the system from killing the engine mid-build |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Project files and backups in shared storage |

## Pair a computer

The helper starts an engine on the computer with a fresh password and prints a
QR code. On the phone: **Code -> Add device -> Scan QR code**, or open the
`shelby://connect` link it prints.

```bash
curl -fsSL https://github.com/Shelby746/shelby-vibecode-android/releases/download/v1.6/connect-qr.sh | sh
PORT=4500 NAME=Laptop sh connect-qr.sh
```

The phone and the computer must be on the same network. Stop with `Ctrl+C`.

## What is in this repository

| Path | Contents |
| --- | --- |
| `README.md` | This document |
| `LICENSE` | MIT license |
| `docs/screenshots/shelby-vibecode-2.6.png` | Home composer and About screen, side by side |
| `connect-qr.sh` | Desktop helper for QR pairing |

This repository distributes the signed APK and its documentation. Releases carry
the stable APK only; the Android source, the signing key and build mappings are
not published here.

## Community

<p align="center">
  <a href="https://t.me/flashzingtoolx"><strong>Join the Telegram community -></strong></a>
</p>

Release notes, builds and support live in **[t.me/flashzingtoolx](https://t.me/flashzingtoolx)**.
The full source unlocks for everyone at **800 members**.

## Verification

Build 3.6 (360) was checked on a physical arm64 phone (Android 17, 1080 x 2362):

- Unit tests: 107 tests, 0 failures, 0 errors, 0 skipped.
- `adb install -r` printed `Success` over v2.6; app data kept, `dumpsys package`
  reports `versionName=3.6`, `versionCode=360`. The release package launches with
  0 crash-buffer entries.
- Home: V2.6 background with transparent panels, top bar `Shelby VibeCode V3.6`,
  raised dock, no folder chip on the composer bar.
- + sheet: attachment row (Camera, Photos, Files) and SESSION rows (Project
  folder, Permission, Mode). Project folder opens the picker inside the sheet;
  picking another folder moved the open session on the engine (`GET /api/session`
  returned the new directory) and the sheet label updated.
- ShellDeck: the mini bar sits above the composer by default, expands to the
  embedded console, collapses with `back`; `echo` ran and returned `exit 0`; the
  preview survived navigation to Home, Timeline, Trail and back to the chat.
- GitHub Copilot: the connect sheet lists the provider's sign-in methods and the
  device-code request answers HTTP 200 with a user code and verification URL
  (full sign-in needs the user to enter the code on GitHub).
- Release asset: 14,023,776 bytes, SHA-256
  `d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690`, signed with
  the same certificate as v2.6.
- In-app updater: the live release list selects `v3.6`; both the v1.6 and v2.6
  APKs carry the same updater endpoint (`releases?per_page=10`, `tag_name`,
  `browser_download_url`). Comparing `v3.6` against `1.6` and `2.6` yields an
  available update; `3.6` is up to date. The downloaded release asset SHA-256
  matches the GitHub digest.

### Limits

- Release protection is R8 full mode with class repackaging and source-file
  renaming. That is obfuscation, not encryption. An installed APK is always
  readable by the Android runtime.
- Real model runs, key-backed provider tests and a full end-to-end GitHub Copilot
  sign-in need real credentials and a browser confirmation; they were not
  automated here.
- The in-app update check reads public release metadata; hosting rate limits can
  delay a check. The automatic check runs once a day at start when enabled;
  **Check for updates** in About checks immediately.
- The first run needs a stable connection. A dropped download leaves setup
  incomplete until it is retried.

## Troubleshooting

### Installation is blocked

Android blocks APKs from unknown sources by default. Allow the browser or file
manager under **Install unknown apps**, then open the APK again.

### The first run does not finish

Keep the app in the foreground on Wi-Fi and check free space (about 2 GB). If the
download stalls, reopen the app; setup resumes from the partial archive. Grant the
battery-optimization exemption when the app offers it, otherwise the system can
stop the engine mid-setup.

### The engine is not reachable

Open the app once so the foreground service starts, then retry. For a paired
computer, confirm the address and port, that `connect-qr.sh` is still running, and
that both devices are on the same network.

### An update will not install

Updates must be signed with the same key as the installed build. If Android
refuses the APK, uninstall the old build first - that removes app data, so take a
backup from **Settings -> Intelligence -> Local engine -> Backup & move**.

### The scanner does not read the code

Use **Add device** and type the address and password instead. The QR code must be
shown on the computer that runs the engine, at a readable size.

## FAQ

<details>
<summary>Does the phone need root?</summary>

No. The engine runs as the app's own user inside a private Linux userland, with no
root and no system modifications.
</details>

<details>
<summary>Does it need a PC?</summary>

No. The engine, files, terminal and browser all run on the phone. A computer is
optional and only used when you pair the app with an engine on the same network.
</details>

<details>
<summary>Where is the source code?</summary>

Not published yet. It unlocks for everyone when the Telegram community reaches
800 members. This repository carries the signed APK and documentation until then.
</details>

<details>
<summary>Why is the app not on Google Play?</summary>

The local runtime is executed from app storage, which needs `targetSdk 28`. Google
Play requires a newer target for new listings, so the APK is distributed directly
from Releases.
</details>

<details>
<summary>Which models can I use?</summary>

Free models, the built-in hosted account, device sign-in for supported providers
(including GitHub Copilot), or your own API key for any compatible provider. The
picker sits in the composer and in **Settings -> Intelligence -> Model**.
</details>

<details>
<summary>Does it work offline?</summary>

The engine, files, terminal and projects are local. Model requests go to the
provider you configure, so answers need that provider to be reachable.
</details>

<details>
<summary>Can I move to a new phone?</summary>

Yes. **Settings -> Intelligence -> Local engine -> Backup & move** writes one archive
with chats, sign-ins, memory, skills, projects and settings. Restore it on the new
device after installing the same or a newer build.
</details>

## License

MIT - see [LICENSE](LICENSE). Copyright (c) 2026 Shelby.

Bundled open-source components keep their own licenses. The local engine is
downloaded on first launch under its own terms.

---

<p align="center">
  <sub>Android &middot; arm64 &middot; local-first AI coding &middot; developed by Shelby</sub><br />
  <a href="https://github.com/Shelby746/shelby-vibecode-android">Repository</a> &nbsp;&middot;&nbsp;
  <a href="https://github.com/Shelby746/shelby-vibecode-android/releases">Releases</a> &nbsp;&middot;&nbsp;
  <a href="https://t.me/flashzingtoolx">Telegram</a>
</p>
