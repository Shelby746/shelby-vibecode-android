<p align="center">
  <img src="docs/screenshots/shelby-vibecode-5.6-banner.png" alt="Shelby VibeCode V5.6 — new wallpapers, Context theme, Liquid glass, voice input, Refresh IP and cleaner notifications" width="880" />
</p>

<h1 align="center">Shelby VibeCode — Android</h1>

<p align="center">
  An AI coding agent that runs a complete Linux coding environment on the phone itself.<br />
  No desktop. No root. No separate terminal app.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?style=flat-square" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/arch-arm64-555?style=flat-square" alt="arm64" />
  <img src="https://img.shields.io/badge/version-5.6%20build%20560-0A84FF?style=flat-square" alt="Version 5.6 build 560" />
  <img src="https://img.shields.io/github/downloads/Shelby746/shelby-vibecode-android/total?style=flat-square&label=downloads&color=6C5CE7" alt="Downloads" />
  <img src="https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square" alt="MIT license" />
</p>

<p align="center">
  <a href="../../releases">Releases</a> &nbsp;&bull;&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;&bull;&nbsp;
  <a href="#whats-new-in-56">What's new</a> &nbsp;&bull;&nbsp;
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

## Screenshots

<p align="center">
  <img src="docs/screenshots/shelby-vibecode-5.6.png" alt="Shelby VibeCode V5.6 on Android: home screen with the default Shelby artwork wallpaper, and the About screen with Check for updates" width="760" />
</p>

<p align="center">
  <sub>Home and About on Shelby VibeCode V5.6 — Android 17, 1080 × 2362.</sub>
</p>

<details>
<summary>Earlier screenshots</summary>

- [v4.6 combined screenshot](docs/screenshots/shelby-vibecode-4.6.png) and [v4.6 release poster](docs/screenshots/shelby-vibecode-4.6-poster.png)
- [v3.6 screenshot](docs/screenshots/shelby-vibecode-3.6.png)
- [v2.6 screenshot](docs/screenshots/shelby-vibecode-2.6.png)

</details>

## What's new in 5.6

### Added

- **New wallpapers.** Shelby artwork stays the default, joined by **11 dark wallpapers**, **9 live drifting wallpapers** and photos from the device — all in one picker. The old generated gradient wallpapers are gone.
- **Context theme.** A second look for the whole app: solid black-and-white panels over your chosen wallpaper. **Liquid glass** remains available for translucent panels and readable text on every screen. The Context panel shows five tiles — **Instructions**, **Conversation**, **Attachments**, **Tools** and **Memory** — with a request-budget gauge.
- **Usage details on the chat screen.** A token bar shows request usage and context share while you chat, and the Context panel breaks the request down by section.
- **Voice recognition by language.** Bengali (`bn-IN`), Tamil (`ta-IN`) and Hindi join the existing languages for dictation, voice mode and read-aloud. **Auto** follows the phone and app language.
- **Refresh IP from the chat bar.** **Refresh IP now (unlimited)** plus **Auto refresh: Off / 5 / 15 / 30 / 60 min**. On a usage or rate limit, Shelby VibeCode refreshes the connection one at a time and resends the task automatically, up to **20 attempts** per task.
- **Real videos in chat.** Video clips are generated from your prompt: keyframes set the scene, then on-device camera motion renders the clip at **640×360, 20 fps, 96 frames, H.264**.
- **AMOLED true black.** A true-black option under **Theme**, with **Glass Skins** and **Backdrop** rows for the glass look.
- **Better Settings search.** Multi-word queries such as `reduce motion`, `liquid glass` and `context theme` now find their rows.
- **Clearer errors and a working watchdog.** Error cards explain what went wrong and what to do next; a slow card appears at **25 seconds** and a stuck task is stopped at **90 seconds**.

### Fixed

- **Token burning.** Why did tokens burn so fast in v4.6? Because the hidden Auto Jailbreak prompt was silently added to every request. In V5.6 the hidden prompt set is retired: only visible, user-controlled instructions are sent, the system prompt is capped at **1,500 tokens** and injected **once per session**, requests stay within a **24,000-token** budget, history keeps the **last 6 turns**, summaries are capped at **400 tokens**, output at **2,048 tokens**, and thinking is off for trivial turns, **1,024** for normal turns and **4,096** for heavy build/debug/search turns. A fresh greeting now uses about **269 tokens** instead of **20,345** in v4.6.
- **"Provider blocked the response".** When a provider blocks a reply, Shelby VibeCode automatically falls back to the next configured model and resends your message, with **Try another model** still available. Usage and rate limits are classified separately and handled by automatic IP refresh and resend.
- **Notifications, real-time only.** Normal replies such as "hi" never notify. Only **errors**, **usage-limit notices** and **update notices** appear. Failed tasks read **Task was not completed**; cancelled tasks and budget refusals never notify. Entries older than **10 minutes** are dropped and their system copies are cancelled. Active channels are **Errors** (high), **Updates** and **Alerts**; the old **Tasks completed** channel, rows and notices are removed. The bell filters are **All / Errors / Updates**.
- **Reduce motion.** The switch now stops wallpaper drift and liquid light, glass flow, touch light, wordmark shimmer and sweep, pulse dot, voice ring, usage-ring entrance and press-scale animations, and takes effect immediately.
- **Touch animations on static glass.** With Reduce motion off, static glass panels show the lit rim, pool of light and water shader under your finger.
- **Context theme wallpapers.** The chosen wallpaper now stays visible behind the solid black-and-white panels, and the "like the Context panel" wording is gone.
- **Chat top bar.** The session title is always visible and centred. The search button and the extra plus/new-chat icon are removed; the right side holds only **Refresh IP** and **Context**. New chat stays in the drawer.
- **Alignment, animation and smoothness.** Cleaner spacing and alignment across screens, lighter glass, calmer transitions and smoother scrolling.

### Removed

- Unwanted chat notifications and the old **Tasks completed** notification channel.
- The extra plus/new-chat icon from the chat bar.
- Old generated gradient wallpapers from the wallpaper picker.
- Old glass style rows from Appearance settings.
- The automatic prompt overload from **Auto Jailbreak** (retired in 5.6).
- The "like the Context panel" wording.

### Performance

- **Harder builds.** R8 full mode, repackaging, source-file renaming, resource shrinking and debug-info stripping run on both debug and release builds.
- **Lighter requests.** A smaller system prompt and per-session injection cut token use on every turn, and thinking is skipped for simple messages.
- **Smoother lists and streams.** Virtualized lists, memoized rows and throttled streaming keep long chats and large screens responsive.

## Versions

| Version | Highlights |
| --- | --- |
| [v5.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v5.6) | 11 dark and 9 live wallpapers, Context theme over your wallpaper, Liquid glass, AMOLED true black, token-burning fix with a 1,500-token prompt and 24,000-token budget, provider-block fallback, real-time error/usage/update notifications, Refresh IP from the chat bar with 20-attempt resend, Bengali/Tamil/Hindi voice, real prompt-based videos, Reduce motion and static-glass touch feedback, multi-word Settings search. |
| [v4.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v4.6) | Centred top bars across the app with the original home bar, 43-language picker with instant switching, chat queueing with Send now, single Tasks completed notice, and R8 on both build types. |
| [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) | Multi-country Key Vault, Trace Detail levels, Studio image/video formats, full ShellDeck terminal and mini bar, notification panel, 10,000-line prompt editor, six-second Fast Start tour, reasoning effort and Forge strength, top bar fixes and classic V2.6 background with optional glass theme. |
| [v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) | Edge-to-edge model sheet, unified Settings spacing, centred top bar, rebuilt Reset IP panel, notification shade cards, four wallpapers, 53 bundled skills, 40 interface languages, six themes, daily update check. |
| [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6) | First public Android release: local Linux userland, agent chat, Build mode, Skills, Memory, scheduled tasks, in-app browser and backups. |

## Download

| Artifact | Size | SHA-256 |
| --- | --- | --- |
| [`Shelby-Vibecode-5.6.apk`](https://github.com/Shelby746/shelby-vibecode-android/releases/download/v5.6/Shelby-Vibecode-5.6.apk) | 16.5 MB | `533427a07a5906a6836a8411f7026a4f73b98f551aaf3da44c0858d029372670` |

The [v5.6 release](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v5.6) carries the signed stable APK and its release notes only. Earlier releases: [v4.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v4.6), [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6), [v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6) and [v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6).

### Verify the download

```powershell
Get-FileHash .\Shelby-Vibecode-5.6.apk -Algorithm SHA256
```

```bash
sha256sum Shelby-Vibecode-5.6.apk
```

Signing certificate SHA-256: `cbdd477ecc328dd96b85b892efee3f25062d134522d75c3d91807dd4d89d44e6`.

## Install

1. Download `Shelby-Vibecode-5.6.apk` on the phone.
2. Open it and allow installs from the browser or file manager when asked.
3. Launch **Shelby VibeCode V5.6**. It installs over v1.6, v2.6, v3.6 or v4.6 with the same package and key, so chats, sign-ins, wallpapers and projects stay.
4. Open **Settings → Intelligence → Model**, connect a provider or pick a free model, then start from the home composer.

Installed v1.6, v2.6, v3.6 and v4.6 builds read v5.6 on their next update check and show the update popup with the V5.6 notes, then download the APK and hand it to the Android installer. The check runs once a day at launch when enabled; **Check for updates** in **About** checks immediately.

The app is distributed as an APK because `targetSdk 28` is required to run the local runtime from app storage. Android 8.0 or newer and an arm64 device are required.

## Requirements

| Requirement | Details |
| --- | --- |
| Host phone | Android 8.0 or newer, `arm64-v8a` CPU |
| Storage | About 17 MB for the APK and roughly 2 GB free after the first launch |
| Network | Wi-Fi or mobile data for first-run setup, model requests and update checks |
| Provider | Free model, hosted account, provider sign-in or API key |
| Computer | Optional; same network, paired by QR code |

32-bit devices are not supported. The engine is an arm64 Linux userland.

## Permissions

| Permission | Purpose |
| --- | --- |
| `INTERNET` | Providers, update checks, IP refresh, in-app browser |
| `FOREGROUND_SERVICE` | Keeps the local engine alive in the background |
| `POST_NOTIFICATIONS` | Error, usage-limit and update notices; requested only when notifications are turned on |
| `WAKE_LOCK` | Long builds and scheduled work |
| `RECORD_AUDIO` | Voice input and voice mode |
| `REQUEST_INSTALL_PACKAGES` | In-app updates from Releases |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Stops the system from killing the engine mid-build |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Projects, photos and backups in shared storage |

## Features

| Area | What it does |
| --- | --- |
| **Agent chat** | Conversation and project sessions with steps, commands, diffs, live output and thoughts. The session title stays centred in the chat bar; Refresh IP and Context are the only actions on the right. A token bar shows request usage, and Send always works, including mid-run: queued follow-ups show **Queued** with **Send now**, and Plan / Build can be switched at any time. |
| **Context panel** | Five tiles — Instructions, Conversation, Attachments, Tools and Memory — plus a request-budget gauge. It renders as solid black-and-white panels in Context theme or as translucent glass with Liquid glass, and your chosen wallpaper stays visible behind it. |
| **Token budget and thinking** | System prompt capped at 1,500 tokens and sent once per session; 24,000-token request budget; last 6 turns kept; summaries up to 400 tokens; output up to 2,048 tokens. Thinking is off for trivial turns, 1,024 tokens for normal turns and 4,096 tokens for heavy build, debug, search and file work. |
| **Providers and fallback** | Free models, API keys and provider sign-in methods. When a provider blocks a reply, Shelby VibeCode tries the next configured model automatically and offers **Try another model**. Usage and rate limits are classified separately and trigger automatic IP refresh and resend. |
| **Refresh IP** | From the chat bar: **Refresh IP now (unlimited)** and **Auto refresh: Off / 5 / 15 / 30 / 60 min**. On a usage limit the connection refreshes one at a time and the task is resent automatically, up to 20 attempts. Shield Tunnel, Proxy and Local lanes, live status, Reset Count, Reset Connected and IPv6 route live in Tunnel Guard. |
| **Build and changes** | Build mode runs tools and edits files; **Changes** lists each touched file with keep or undo. |
| **Projects** | Long-running work with its own sessions, directory and files. Pick the folder from **+ → Project folder**. |
| **Prompt Forge and Jailbreak prompt** | Four built-in prompt slots plus custom slots (up to 1,000,000 characters each) with Off / Standard / Deep / Maximum strength. The **Jailbreak prompt** editor holds up to 10,000 lines with a live counter and **Restore default**; when enabled it is sent once per session inside the 1,500-token cap. The hidden **Auto Jailbreak** prompt set is retired in 5.6. |
| **Languages** | 43 picker entries: 41 translated languages plus English and System default. Switching is instant, **Revert** and **Reset to English** are on the language page, right-to-left layouts are supported, and first launch follows the system language. |
| **Voice** | Dictation, voice mode and read-aloud with **Auto** (follows phone and app language), Bengali, Tamil, Hindi, Russian, English, Ukrainian, Belarusian, Kazakh, German, French, Spanish, Italian, Polish, Portuguese, Turkish, Chinese, Japanese, Korean, Arabic and Urdu. |
| **Wallpapers** | Shelby artwork as the default, 11 dark wallpapers, 9 live drifting wallpapers and photos from the device — all in one picker. |
| **Themes and motion** | Context theme, Liquid glass, Glass Skins and Backdrop rows, and AMOLED true black under Theme. **Reduce motion** stops wallpaper drift, liquid light, glass flow, touch light, wordmark shimmer and sweep, pulse dot, voice ring, usage-ring entrance and press scale. With Reduce motion off, static glass panels show the lit rim, pool of light and water shader under your finger. |
| **Notifications** | Real-time only. Normal replies never notify; only errors, usage-limit notices and update notices appear. Failed tasks read **Task was not completed**; cancelled tasks and budget refusals never notify. Entries older than 10 minutes are dropped and their system copies cancelled. Channels: **Errors** (high), **Updates** and **Alerts**; the old Tasks completed channel is removed. The bell filters **All / Errors / Updates**. |
| **Errors and watchdog** | Clear error cards with recovery actions. A slow card appears at 25 seconds; a stuck task is stopped at 90 seconds. |
| **Studio** | Image output as PNG, JPG, WEBP, GIF or SVG at four size presets; video as MP4, WEBM, MOV or GIF — keyframes from your prompt with on-device camera motion at 640×360, 20 fps, 96 frames, H.264. |
| **Skills** | Standard `SKILL.md` folders; import, paste or ask Shelby to write one. Use `/` in chat. |
| **Memory** | Durable facts stored as editable Markdown files. |
| **Scheduled tasks** | Work on a timer, with results waiting in the app. |
| **Browser** | In-app browser with history, find-in-page, reload and deep-search; minimize keeps the page alive. |
| **ShellDeck** | Full terminal screen plus the persistent mini bar above every chat composer with erase, clear, open and back. Commands: `help`, `about`, `tools`, `txt`, `pptx`, `py` when device Python is present, `clear`, and anything else in `/system/bin/sh`. |
| **Key Vault** | Multiple keys per provider with Failover or Round-robin selection, per-key Test / Copy / enable / Remove, Test all, Remove all and a 331-endpoint Catalog with region filters. |
| **Trace Detail** | Stores one of five labelled levels across restarts: Quiet, Standard, Detailed, Debug or Raw. The screen notes that nothing there changes what the model receives. |
| **Fast Start** | Six-second skippable onboarding tour, replayable from the drawer, About or Login; not an install-speed benchmark. |
| **Backup and updates** | One archive for chats, sign-ins, memory, skills, projects and settings; daily in-app update check with update notices. |
| **Pairing** | Point the app at a desktop engine by QR code, `shelby://connect` link, or address and password. |

## Verification

Build 5.6 (560) was checked on a physical arm64 phone (Android 17, 1080 × 2362):

- **Unit tests:** 123 tests, 0 failures, 0 errors, 0 skipped.
- **Release APK:** 17,255,340 bytes (16.5 MB), SHA-256 `533427a07a5906a6836a8411f7026a4f73b98f551aaf3da44c0858d029372670`, versionCode 560 / versionName 5.6, label **Shelby VibeCode V5.6**, signed with the same certificate as v1.6–v4.6, not debuggable, R8 full mode with resource shrinking.
- **Token usage:** a fresh greeting used 269 tokens total (system 268, user 1) instead of 20,345 in v4.6; the system prompt is sent once per session.
- **Reduce motion:** 0 changed pixels over 4 seconds with Reduce motion on; 282 changed pixels with it off.
- **Touch feedback:** holding a finger on a static glass panel changed 117,069 pixels in the composer area (lit rim, pool of light, water shader).
- **Context theme:** the wallpaper stayed visible behind the solid black-and-white panels on Home and Settings.
- **Chat bar:** session title centred, no search or plus/new-chat icon; the right side holds only Refresh IP and Context.
- **Refresh IP:** the dialog shows Refresh IP now (unlimited), Auto refresh Off / 5 / 15 / 30 / 60 min and the 20-attempt note; a manual refresh returned a new address.
- **Notifications:** a normal "hi" reply posted 0 system notifications; the bell panel showed 0 notifications with All / Errors / Updates filters; Android notification categories listed Alerts, Errors (high) and Updates, with Tasks completed removed.
- **Settings search:** `reduce motion` and `liquid glass` found their rows.
- **Wallpapers:** 11 dark and 9 live wallpapers listed with the default Shelby artwork; older generated gradients removed.
- **Debug build:** `app-debug.apk` (package `com.shelby.vcode.debug`, same certificate, R8 + resource shrinking) installs alongside the release build and runs on its own ports, so both apps can run together.
- **Logs:** no `FATAL EXCEPTION` or ANR entries for `com.shelby.vcode`.

### Limits

- **Model runs:** paid-provider 400/429/500 and network failures and the 20-attempt automatic IP-refresh loop were verified by unit tests and code paths, not forced live.
- **Live failure notice:** a live "Task was not completed" system notification was not forced because airplane mode did not cut the active connection; normal replies were verified to post nothing.
- **Voice read-aloud:** Bengali and Tamil recognition and read-aloud are wired to the system speech engine; installed voice packs were not live-tested for read-aloud.
- **Update checks:** the app reads public release metadata once a day at launch when enabled, or on **Check for updates**; GitHub does not push an instant popup.
- **First run:** needs a stable connection and about 2 GB free; a dropped download resumes from the partial archive when the app is reopened.
- **Studio:** video is a local on-device render at 640×360, 20 fps and 96 frames, not remote text-to-video; SVG images are local posters and raster images depend on the image service.
- **Fast Start:** a six-second onboarding replay, not an install-speed benchmark.
- **Key Vault:** keys are stored with a key derived from the app signing certificate; the 331-endpoint catalog is reference data, template rows need placeholders filled, and keys should be tested before use.
- **Pairing:** the desktop helper prints a QR code; camera QR decoding was not live-tested.
- **Build hardening:** R8 full mode, repackaging, source-file renaming, resource shrinking and keyed bundled assets. An installable Android app remains executable on the device.

## FAQ

<details>
<summary>Why did tokens burn so fast in v4.6?</summary>

The hidden Auto Jailbreak prompt was being added to every request. In V5.6 that hidden prompt set is retired: the system prompt is capped at 1,500 tokens and sent once per session, the request budget is 24,000 tokens, history keeps the last 6 turns, and thinking is skipped for trivial turns. A fresh greeting now uses about 269 tokens instead of 20,345.
</details>

<details>
<summary>Why didn't my normal reply send a notification?</summary>

Notifications are real-time and exception-only. Normal replies never notify. Only errors, usage-limit notices and update notices appear, and failed tasks read "Task was not completed".
</details>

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
| `docs/screenshots/shelby-vibecode-5.6.png` | Combined Home + About screenshot (2208 × 2362) |
| `docs/screenshots/shelby-vibecode-5.6-banner.png` | V5.6 release banner (1280 × 720) |
| `docs/screenshots/` | Reference screenshots from v2.6, v3.6 and v4.6 |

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
