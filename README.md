<p align="center">
  <img src="docs/screenshots/shelby-vibecode-2.6.png" alt="Shelby Vibecode 2.6: home composer on the left, About screen on the right" width="720" />
</p>

<h1 align="center">Shelby Vibecode - Android</h1>

<p align="center">
  An AI coding agent that runs a complete Linux coding environment on the phone itself.<br />
  No desktop, no root, no separate terminal app.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?style=flat-square" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/arch-arm64-555?style=flat-square" alt="arm64" />
  <img src="https://img.shields.io/badge/version-2.6%20build%20260-0A84FF?style=flat-square" alt="Version 2.6 build 260" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;&bull;&nbsp;
  <a href="#whats-new-in-26">What's new</a> &nbsp;&bull;&nbsp;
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

## What's new in 2.6

**The model list stops at the sheet edge.**
**More models** now opens in a fully expanded sheet, the list takes every remaining
pixel and ends exactly on the sheet edge. No half-cut row, no black band under the
list, nothing left on screen until Back. Rows no longer draw under the system
navigation bar: the sheet pads the bar and the keyboard itself.

**Every page follows one spacing rhythm.**
Settings is the reference: uppercase section labels 6 dp under the top bar, one
glass group per section, uniform 58 dp rows, consistent bottom clearance.
Connectors, Providers, Recents, Code, Projects, Tips, Scheduled and Artifacts were
rebuilt on it.

**Top bar, centred.**
History · **Shelby Vibecode V2.6** · search · Reset IP · browser · Settings as one
centred cluster. No dead band after the wordmark, nothing clips at 360 dp.

**Reset IP Limit, rebuilt - every lane and every option.**
The panel opens on **Reset IP Limit** with a live card: **VISIBLE IP**, **REGION**, **BRIDGE**,
**SESSION** and the current status line.

- **Reset Count** - how many addresses this session has changed.
- **Reset Connected** - one switch that engages the tunnel, with the live status under it.
- **Auto refresh IP** - Off, every **15**, **30** or **60** minutes, or a custom interval from
  **1 to 1440** minutes.
- **Path mode** - **Shield Tunnel** (the bundled MASQUE tunnel on the phone), **Proxy** (an HTTP or
  SOCKS proxy you provide), or **Local** (the phone's own connection).
- **Proxy address** - `http://host:port` or `socks5://host:port`.
- **IPv6 route** - also asks the tunnel for an IPv6 gateway.
- **Direct proxy** - bootstraps the tunnel without an inherited proxy.
- **Block when disconnected** - calls stop instead of falling back to the bare network.
- **Refresh address** - asks the tunnel for a new outbound address on demand.

There is **no rotation history**: the panel only ever shows the address in use right now. The old
WARP-style wording is gone; **IPv6 route** and **Direct proxy** describe what the tunnel actually
does. Every control lives in Settings, and the home top bar keeps a shield door into the same
panel.

**Smaller changes**
- Prompt library removed everywhere.
- Agent picker removed: Mode is Plan or Build only.
- Permissions: **Allow all tools** sticks after reopening the screen.
- Notification shade cards rebuilt: dark card with accent rule, live step, session
  and progress; a check card and a tone when a run finishes.
- Four new wallpapers and a grid picker; the wallpaper applies without leaving
  Settings.
- 53 bundled skills in glass cards.
- 40 interface languages, including right-to-left Arabic and Urdu.
- Guard popup, final-only answers, token bar in Settings only, liquid glass toggle,
  six themes.
- Update check: once a day, app-only, from this repository's releases.

## Features

| Area | What it does |
| --- | --- |
| **Agent chat** | Plain conversation and project sessions in one interface. Agent work collapses into a summary line that opens into steps, commands, live output, diffs and thoughts. |
| **Build and changes** | Build mode runs tools and edits files. **Changes** lists every touched file with keep or undo per file. |
| **Projects** | Long-running work with its own sessions, directory and files. |
| **Skills** | Regular `SKILL.md` folders. Import from another assistant, paste instructions, or ask Shelby to write one. Type `/` in a chat to use one. |
| **Memory** | Durable facts stored as Markdown files you can read and edit. |
| **Scheduled tasks** | Work on a timer, with results waiting in the app. |
| **Search** | Home search filters sessions, messages and memory. Settings search filters the settings page itself. |
| **Browser** | Links open in an in-app browser with history, find-in-page, reload and a deep-search action. Minimize keeps the page and scroll position alive. |
| **Phone tools** | Optional bridge for notifications, reminders, clipboard, camera, file save and share. Every tool can be switched off. |
| **Themes** | True black - AMOLED, light mode, mid blue glass, graphite, terminal and paper. A gallery wallpaper sits under the glass. |
| **Reset IP** | Shield Tunnel, Proxy and Local lanes, VISIBLE IP / REGION / BRIDGE / SESSION, Reset Count, Reset Connected, Auto refresh 1-1440 minutes (15/30/60 presets), proxy address, IPv6 route, direct proxy, block when disconnected, manual Refresh address. No rotation history. |
| **Backup and updates** | One file carries chats, sign-ins, memory, skills, projects and settings. The in-app updater checks Releases and installs over the top. |
| **Device pairing** | Point the app at an engine on a computer by QR code, a `shelby://connect` link, or a typed address and password. |

## Download

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| [`Shelby-Vibecode-2.6-release.apk`](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v2.6/Shelby-Vibecode-2.6-release.apk) | 13.2 MB | `316216da41ad227c4091657d109ea9661678f6ca2f06411f22408266f3422889` |

The [v2.6 release](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6)
carries the signed APK and its changelog.

`connect-qr.sh`, the optional desktop helper, is unchanged from
[v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6). The app
works without it.

### Verify a download

```powershell
Get-FileHash .\Shelby-Vibecode-2.6-release.apk -Algorithm SHA256
```

On Linux or macOS:

```bash
sha256sum Shelby-Vibecode-2.6-release.apk
```

The release APK is signed with the Shelby Vibecode key (SHA-256 certificate
`cbdd477ecc328dd96b85b892efee3f25062d134522d75c3d91807dd4d89d44e6`). Android
rejects an update signed with a different key.

## Install

1. Download `Shelby-Vibecode-2.6-release.apk` on the phone.
2. Open it and allow installs from the browser or file manager when Android asks.
3. Launch **Shelby Vibecode**. It installs over an earlier build with the same
   package and signing key, so chats, sign-ins and projects stay.
4. Open **Settings -> Intelligence -> Model**, connect a provider or choose a free
   model, then start a chat from the home composer.

Updates install over the top from inside the app, or by installing a newer APK
from Releases. Both paths keep app data.

> The app is distributed as an APK, not through Google Play, because `targetSdk
> 28` is required to execute the local runtime from app storage. Android 8.0 or
> newer and an arm64 device are required.

## Requirements

| Requirement | Notes |
| --- | --- |
| Host phone | Android 8.0 or newer, `arm64-v8a` CPU |
| Storage | 13.2 MB for the APK and roughly 2 GB free after the first launch |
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
| `POST_NOTIFICATIONS` | Engine status, scheduled results, approvals |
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

This repository distributes the signed APK and its documentation. It does not
contain the Android source, the signing key or build mappings.

## Community

<p align="center">
  <a href="https://t.me/flashzingtoolx"><strong>Join the Telegram community -></strong></a>
</p>

Release notes, builds and support live in **[t.me/flashzingtoolx](https://t.me/flashzingtoolx)**.
The full source unlocks for everyone at **800 members**.

## Verification

Build 2.6 (260) was checked on a physical arm64 phone (Android 17, 1080 x 2362):

- `adb install -r` printed `Success` over the previous build; app data kept,
  `dumpsys package` reports `versionName=2.6`, `versionCode=260`.
- The release package launches, no entries in the crash buffer.
- Home top bar: history, wordmark at 16 sp, search, Reset IP, browser, Settings on
  one centre line at 360 dp.
- Code page, Projects, Tips, Scheduled, Recents, Artifacts, Connectors and
  Providers all use the Settings spacing rhythm.
- `aapt dump badging`: package `com.shelby.vcode`, label "Shelby Vibecode" in every
  locale.
- The APK is signed and verified before upload.

### Limits

- Release protection is R8 full mode with class repackaging and source-file
  renaming. That is obfuscation, not encryption. An installed APK is always
  readable by the Android runtime.
- The in-app update check reads public release metadata; hosting rate limits can
  delay a check.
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

Free models, the built-in hosted account, device sign-in for supported providers,
or your own API key for any compatible provider. The picker sits in the composer
and in **Settings -> Intelligence -> Model**.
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
  <sub>Android · arm64 · local-first AI coding · developed by Shelby</sub><br />
  <a href="https://github.com/Shelby746/shelby-vibecode-android">Repository</a> &nbsp;·&nbsp;
  <a href="https://github.com/Shelby746/shelby-vibecode-android/releases">Releases</a> &nbsp;·&nbsp;
  <a href="https://t.me/flashzingtoolx">Telegram</a>
</p>
