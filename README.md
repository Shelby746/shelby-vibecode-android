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
- **Key Vault with multi-country API keys.** Store many keys per provider, encrypted at rest with AES-256-GCM under a key derived from the app signing certificate. Pick **Failover** (first healthy key; skips a key that failed in the last five minutes) or **Round-robin** (advances to the next healthy key on each turn, per provider). Each key has **Test** (GET on the base URL plus test path, 8-second budget, reports status, latency and model count), **Copy**, an enable switch and **Remove**, plus **Test all** and **Remove all**. When a provider has vault keys, the selected key is handed to the engine when it changes; with two or more enabled keys, a key-related provider error marks the current key failed, switches to the next healthy key and shows `Key Vault: switched to <label> (<provider>)`.
- **331-endpoint Key Vault Catalog.** The Catalog tab lists 331 endpoints with search and region filters: Europe (84), Asia (81), North America (76), Global (28), Local (20), Middle East (15), Oceania (13), South America (9) and Africa (5). Sixteen provider presets (OpenAI, Anthropic, Google Gemini, OpenRouter, Groq, DeepSeek, Mistral, xAI, Together, Fireworks, Perplexity, Cerebras, Ollama, LM Studio, llama.cpp and Custom endpoint) prefill the base URL, auth type and test path. The catalog is reference data only; template rows need placeholders filled, and keys should be tested before use.
- **Trace Detail levels.** Choose and store one of five labelled levels across restarts: **Quiet** (final answer only), **Standard** (default; steps, tool names and work indicator), **Detailed** (tool input, output size and per-step timing), **Debug** (every event, token count and fallback) or **Raw** (full engine trace, unedited). The screen notes that nothing there changes what the model receives.
- **Studio: image and video formats.** Images come out as **PNG, JPG, WEBP, GIF or SVG** at four size presets (768, 1024 or 1536 px square). Raster images are fetched from Pollinations (Flux) and re-encoded on the device; **SVG is a locally generated poster**. Video comes out as **MP4, WEBM, MOV or GIF** and is a **local on-device frame render**, not remote text-to-video: a moving Shelby poster at **640×360, 20 fps, 60 frames**, labelled "Shelby VibeCode V3.6 · local render" in the picture. MP4/MOV use H.264, WEBM uses VP8, GIF uses the built-in writer, and MOV is the MP4 track with its `ftyp` brand patched to `qt  `. Files save under `Outputs/<date>/`; the last render has **Open** and **Share** actions, and a finished file posts "Image ready" or "Video ready" with an **Open Outputs** action.
- **Full ShellDeck terminal.** `help`/`?`, `about`, `tools`, `txt <name> <text>` (writes a `.txt` into `Outputs/<date>/`), `pptx <title> | line 1 ; line 2` (builds a real `.pptx`), `py` / `py <file.py>` (checks or uses device Python only if present; the APK bundles none), `clear`, and anything else runs in `/system/bin/sh`. Transcript history is mirrored to `filesDir/shelldeck/history.txt`, never seeded and never erased automatically.
- **In-chat ShellDeck mini bar.** A **SHELLDECK** bar sits above the composer in every chat with the latest history line and **erase**, **clear** and **open**; tapping opens the embedded console and **back** collapses it. History survives leaving and reopening a chat.
- **Six-second Fast Start tour.** A skippable six-second V3.6 onboarding tour steps through Brand, Prompt Forge, Key Vault, ShellDeck, Outputs and Ready with a progress percentage and **Open Shelby** / **Skip for now**; replay it from the drawer, About or Login. It is an onboarding replay, not a measured installation-speed benchmark.
- **Reasoning effort and Prompt Forge strength.** Models that expose reasoning variants get an effort control in the model menu - labelled **Effort** or **Reasoning level** depending on the active layout - offering **Default** plus the model's own variants such as low, medium, high and max. High and max appear as "Thinks longer, answers slower" in the Reasoning level sheet, and the Effort page notes "Higher effort means more thorough responses, but takes longer and uses your limits faster." Prompt Forge keeps four built-in slots plus custom slots (up to 1,000,000 characters per slot; `.txt` drafts under `filesDir/forge/`) and adds a strength dial: **Off** (sends no slot text), **Standard**, **Deep** (plan-first pass and final self-check) and **Maximum** (decomposition, alternative paths and a full audit pass; slowest, most thorough). These are options, not measured speed or accuracy claims.
- **Notification panel.** The Home bell (unread badge, 99+ cap) opens a glass sheet below the top bar with an unread summary, **All / Runs / System / Downloads** filters, **Mark all read**, per-item action buttons and dismiss, **Clear all**, and a shortcut to Notification options. Opening the panel marks everything read after 1.6 seconds. Only important alerts are kept - failed runs, finished background runs, usage limits and generated files - capped at 40 entries and never seeded. Options cover **Shelby notifications** (the Android permission is requested only from that switch), **Live activity**, Android notification settings, **Sound on completion**, **Token progress bar**, **Answer when finished** and **Chimes**.
- **Jailbreak prompt editor.** The 10,000-line Unrestricted mode prompt uses a fullscreen native multi-line editor with a live `n / 10,000 lines` counter. Typing or pasting past 10,000 lines is clamped and shows "Limited to 10,000 lines - extra lines were left out."; **Save** clamps again, **Restore default** brings back the built-in prompt, and saving a blank prompt falls back to the default. When enabled and non-blank, the prompt is sent with each request as part of the system instructions.
- **GitHub Copilot sign-in.** The connect sheet reads the provider's sign-in methods, fills the active form fields (deployment type, enterprise URL when needed) and starts the device-code flow with the method ID the engine expects. It polls until sign-in completes.
- **Project folder in the + sheet.** Pick a workspace or create a new one from **+ → Project folder**. Choosing another folder for an open chat moves that session on the engine to the selected directory.

### New
- **Classic background by default.** V3.6 opens on the V2.6 background with transparent panels.
- **Optional liquid-glass theme.** A glass look with backdrop blur, dim and a motion toggle can be enabled in Settings; it stays off unless chosen.
- **Navigation bar and top bar fixes.** Every shared top bar shows the `Shelby VibeCode V3.6` brand line above the page title (chat draws the same line in its custom centre slot), measures the title against the bar itself so it sits on the true centre line, keeps the back/navigation cluster on the left and page actions on the right, and puts the global search icon first in the action cluster. The drawer's V3.6 layout groups Prompt Forge, ShellDeck, Workspaces, Outputs, Studio, Model Hub and Key Vault under **VibeCode V3.6**; Timeline, Trail, Field Guide, Control Device, Add-ons, Chimes, Trace Detail and Fast Start under **Shelf**; and Notifications and Settings under **System**, each with its own icon. The home wordmark auto-sizes to stay on one row at 360 dp.
- **Composer polish.** Microphone moved slightly right; send moved up. The + sheet holds attachments plus the session rows (Project folder, Permission, Mode).
- **Raised home dock.** The top bar always shows **Shelby VibeCode V3.6**.
- **Original V2.6 artwork.** Logos stay unchanged; V3.6 opens on the V2.6 background with transparent panels, and glass stays optional.

### Fixed
- **GitHub Copilot HTTP 500.** "OAuth method not found" is gone; the flow uses the method and fields the provider exposes.
- **Duplicate background-run notices.** The live activity card and system notification no longer report the same finished run.
- **Session move errors.** A rejected folder change now shows an error instead of failing silently.
- **Jailbreak prompt editing and truncation.** The native editor handles large prompts with scrolling and selection, counts lines live, clamps past 10,000 lines while typing or pasting and again on save, and restores the built-in prompt when reset or saved blank.
- **Top bar alignment, icons and text.** Brand line and title placement, left/right cluster alignment, search-icon order and drawer icons/labels are consistent across screens.
- **Notification panel placement and behaviour.** The panel opens below the top bar, marks items read automatically, filters by type, supports per-item actions and dismiss, and exposes Clear all and Notification options.

### Improved
- **Important-only notifications.** Only failed runs, finished background runs, usage limits and generated files are sent; no noise notices.
- **Signed stable APK.** 13.4 MB (14,023,776 bytes), same signing certificate as v1.6 and v2.6, installs over the top with app data kept. No rebuild or APK replacement for this documentation update.

## Versions

| Version | Highlights |
| --- | --- |
| [v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6) | Multi-country Key Vault (encrypted multi-key store, 331-endpoint catalog), Trace Detail levels, Studio image/video formats, full ShellDeck terminal and mini bar, notification panel, 10,000-line prompt editor, six-second Fast Start tour, reasoning effort and Forge strength, top bar fixes, Copilot sign-in fix, classic V2.6 background with optional glass theme. |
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
| `POST_NOTIFICATIONS` | Failed runs, finished background runs, usage limits and generated files; requested only when the Shelby notifications switch is turned on |
| `WAKE_LOCK` | Long builds and scheduled work |
| `RECORD_AUDIO` | Voice input |
| `REQUEST_INSTALL_PACKAGES` | In-app updates from Releases |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Stops the system from killing the engine mid-build |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Projects and backups in shared storage |

## Features

| Area | What it does |
| --- | --- |
| **Agent chat** | Conversation and project sessions with steps, commands, diffs, live output and thoughts. Models that expose reasoning variants add an effort control in the model menu (labelled Effort or Reasoning level, depending on the look). |
| **Trace Detail** | Stores one of five labelled levels across restarts: Quiet, Standard, Detailed, Debug or Raw. The screen notes that nothing there changes what the model receives. |
| **Build and changes** | Build mode runs tools and edits files; **Changes** lists each touched file with keep or undo. |
| **Projects** | Long-running work with its own sessions, directory and files. Pick the folder from **+ → Project folder**. |
| **Prompt Forge and Unrestricted mode** | Four built-in prompt slots plus custom slots (up to 1,000,000 characters each) with Off / Standard / Deep / Maximum strength; the Jailbreak prompt editor holds up to 10,000 lines with a live counter and Restore default. |
| **Studio** | Image output as PNG, JPG, WEBP, GIF or SVG (raster from Pollinations, SVG a local poster) at four size presets; video as MP4, WEBM, MOV or GIF from a local 640×360, 20 fps, 60-frame poster render, not remote text-to-video. |
| **Skills** | Standard `SKILL.md` folders; import, paste or ask Shelby to write one. Use `/` in chat. |
| **Memory** | Durable facts stored as editable Markdown files. |
| **Scheduled tasks** | Work on a timer, with results waiting in the app. |
| **Browser** | In-app browser with history, find-in-page, reload and deep-search; minimize keeps the page alive. |
| **ShellDeck** | Full terminal screen plus the persistent mini bar above every chat composer with erase, clear, open and back. Commands: `help`, `about`, `tools`, `txt`, `pptx`, `py` when device Python is present, `clear`, and anything else in `/system/bin/sh`. |
| **Providers and Key Vault** | Free models, API keys and provider sign-in methods, including GitHub Copilot device-code sign-in. Key Vault stores many AES-256-GCM-encrypted keys per provider with Failover or Round-robin selection, per-key Test / Copy / enable / Remove, Test all, Remove all and a 331-endpoint Catalog with region filters. |
| **Notifications** | Important-only alerts for failed runs, finished background runs, usage limits and generated files. The Home bell opens a panel with All / Runs / System / Downloads filters, Mark all read, per-item actions and dismiss, Clear all and Notification options. The app keeps at most 40 entries. |
| **Themes** | Classic V2.6 background with transparent panels by default; optional liquid-glass theme and six themes. |
| **Fast Start** | Six-second skippable V3.6 onboarding tour, replayable from the drawer, About or Login; not an install-speed benchmark. |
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
- **Release APK:** 14,023,776 bytes, SHA-256 `d9cd47f3e076dc713a8f43a163da8676b89b2f165ae855ae27979941f8e5f690`, signed with the v2.6 certificate. The published v3.6 release still carries this one asset; this documentation update did not rebuild or replace it.

### Limits

- Release protection is R8 full mode with class repackaging and source-file renaming. It is obfuscation, not encryption.
- Real model runs and a full GitHub Copilot sign-in need real credentials and browser confirmation; they were not automated here.
- Update checks read public release metadata. The app checks once a day at launch when enabled, or on **Check for updates** in About; GitHub does not push an instant popup.
- The first run needs a stable connection and about 2 GB free; a dropped download resumes from the partial archive when the app is reopened.
- The device checks above are the verified set; the newest Key Vault, Studio, Trace Detail, Fast Start and notification-panel paths are documented from source and were not re-checked on a device for this documentation-only update.
- **Studio:** Video is a local on-device poster render at 640×360, 20 fps and 60 frames, not remote text-to-video; SVG images are local posters and raster images depend on Pollinations. The image size labels 1024×1536 and 1536×1024 request a 1536 px square image.
- **Fast Start, reasoning effort and Forge strength:** Fast Start is a six-second onboarding replay, not an install-speed benchmark; reasoning effort and Forge strength are selectable options, not measured speed or accuracy gains.
- **Key Vault:** keys are AES-256-GCM encrypted with a key derived from the app signing certificate; the 331-endpoint catalog is reference data, template rows need placeholders filled, and keys should be tested before use.
- **Trace Detail:** stores the selected level across restarts; the five labels are its displayed descriptions, and no chat-filtering effect is claimed here.
- **Notifications:** the Home bell panel keeps at most 40 important alerts; the Android notification permission is requested only when the Shelby notifications switch is turned on.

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
