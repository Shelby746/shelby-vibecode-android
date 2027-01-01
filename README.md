<h1 align="center">Shelby VibeCode — Android</h1>

<p align="center">
  An AI-powered coding agent that runs a complete Linux development environment directly on your Android phone. Code, build, execute, debug, and manage projects with powerful AI assistance — all from one application. No desktop, no root access, and no separate terminal app required.<br />
  Your entire development workspace, right in your pocket.
</p>

<p align="center">
  <strong>Version 6.6</strong> · Android 8.0+ · arm64 · MIT license
</p>

<p align="center">
  <a href="https://github.com/Shelby746/shelby-vibecode-android/releases">Releases</a> ·
  <a href="#whats-new-in-66">What's new</a> ·
  <a href="#installation">Install</a> ·
  <a href="#features">Features</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## Overview

Shelby VibeCode runs a private Linux userland and agent engine on 127.0.0.1, kept active by a foreground service. You can chat, plan, build, run commands, edit files and browse from a single app.

The app ships as a signed APK for arm64 phones. You can optionally pair a computer by QR code for a larger screen and keyboard.

**Source availability:** The source code is currently private. It will be opened to everyone when the [Telegram community](https://t.me/flashzingtoolx) reaches 800 members. Releases currently contain the signed stable APK only.

## What's New in 6.6

Happy New Year 2027. This release includes:

- **Transparent blur background:** Lightly blurred panels let your wallpaper show through.
- **Smoother motion:** Calmer transitions across screens, sheets and menus, with Reduce motion support.
- **GitHub integration:** Clone, commit, push and manage pull requests, issues and releases.
- **Remote devices:** Add phones and computers by command, QR code or address.
- **Download tools manager:** Install Python, Git, Node.js, compilers and media tools.
- **ShellDeck terminal:** Full-screen and in-chat terminal with saved history.
- **Creative and team tools:** Prompt library, Image studio and team helpers.

## Installation

1. Download Shelby_VibeCode_V6.6.apk from the [v6.6 release](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v6.6).
2. Open the file and, when prompted, allow installation from your browser or file manager.
3. Launch **Shelby VibeCode**. Installing over an earlier version keeps your app data.
4. Go to **Settings → Intelligence → Model**, then connect a provider or select a free model.

The app checks for updates once a day at launch when enabled. To check immediately, use **About → Check for updates**.

## Requirements

- **Device:** Android 8.0 or newer, arm64-v8a CPU
- **Storage:** About 2 GB free for first-launch setup
- **Network:** Wi-Fi or mobile data for setup, model requests and updates
- **Provider:** Free model, hosted account, provider sign-in or API key
- **Computer:** Optional; must be on the same network for pairing

32-bit devices are not supported.

## Features

- **Agent chat:** Streaming replies, tool steps, commands, diffs and live output
- **Linux engine:** On-device Ubuntu environment with a local agent server
- **Projects:** Separate project folders, files and session history
- **Providers and keys:** Multiple providers, in-chat model switching and a key vault
- **Custom instructions:** Instructions for new chats and global AGENTS.md preferences
- **GitHub tools:** Commits, pushes, pull requests, issues and releases
- **Themes and motion:** 12 interface looks, wallpapers, blur panels, Reduce motion and Low GPU mode
- **Languages and voice:** 42 interface languages, voice input and read-aloud
- **Studio:** Prompt library, image and short video generation
- **Skills:** SKILL.md folders, slash commands, MCP servers and plugins
- **Memory and tasks:** Saved facts, user profile and scheduled tasks
- **Browser:** Tabs, bookmarks, downloads, find in page and desktop mode
- **ShellDeck:** Full-screen terminal and in-chat terminal panel
- **Phone tools:** Opt-in notifications, reminders, clipboard, camera and file saving
- **Backup and updates:** Data backup, restore and in-app updates
- **Pairing:** Connect computers and phones by QR code, link or address

## Pair a Computer

Run the following on your computer:

```bash
curl -fsSLO https://github.com/Shelby746/shelby-vibecode-android/releases/download/v1.6/connect-qr.sh
PORT=4500 NAME=Laptop sh connect-qr.sh
```

The helper starts an engine with a new password and prints a QR code. On your phone, select **Code → Add device → Scan QR code**, or open the printed shelby://connect link.

Both devices must be on the same network. Press Ctrl+C to stop the helper.

## Permissions

- **INTERNET:** Providers, update checks, IP refresh and in-app browser
- **FOREGROUND_SERVICE:** Keeps the local engine running in the background
- **POST_NOTIFICATIONS:** Error, usage-limit and update notices, when enabled
- **WAKE_LOCK:** Long builds and scheduled tasks
- **RECORD_AUDIO:** Voice input and voice mode
- **REQUEST_INSTALL_PACKAGES:** In-app updates
- **REQUEST_IGNORE_BATTERY_OPTIMIZATIONS:** Prevents the system from stopping long builds
- **READ_EXTERNAL_STORAGE / WRITE_EXTERNAL_STORAGE:** Projects, photos and backups in shared storage

## Version History

- **[v6.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v6.6):** Blur background, smoother motion, GitHub integration, download tools manager, ShellDeck terminal, Prompt library and Image studio
- **[v5.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v5.6):** New wallpapers and themes, lower token usage, provider fallback, revised notifications, Refresh IP, Bengali, Tamil and Hindi voice, video generation
- **[v4.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v4.6):** Centred top bars, 43-language picker, chat queueing and completion notices
- **[v3.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v3.6):** Key Vault, Trace Detail, Studio formats, ShellDeck, notification panel and prompt editor
- **[v2.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v2.6):** Updated model sheet and Settings, 53 bundled skills, 40 languages, six themes and daily update checks
- **[v1.6](https://github.com/Shelby746/shelby-vibecode-android/releases/tag/v1.6):** First public release with local Linux userland, agent chat, Skills, Memory, browser and backups

## FAQ

<details>
<summary>Why didn't a normal reply send a notification?</summary>

Normal replies do not trigger notifications. Only errors, usage-limit notices and update notices are shown.
</details>

<details>
<summary>Does the phone need root access?</summary>

No. The engine runs as the app's own user inside a private Linux userland.
</details>

<details>
<summary>Is a computer required?</summary>

No. The engine, files, terminal and browser all run on the phone. Pairing a computer is optional.
</details>

<details>
<summary>Where is the source code?</summary>

It is currently private and will be opened when the Telegram community reaches 800 members.
</details>

<details>
<summary>How do I move to a new phone?</summary>

Go to **Settings → Intelligence → Local engine → Backup & move** and save the archive. Install the same or a newer version on the new phone, then restore it.
</details>

<details>
<summary>Why is the app not on an app store?</summary>

The local runtime executes from app storage, which requires targetSdk 28. The app is therefore distributed through GitHub Releases.
</details>

## Community

Join the [Telegram community](https://t.me/flashzingtoolx) for release notes, builds and support.

## License

MIT. See [LICENSE](LICENSE). Copyright © 2026 Shelby.

Bundled open-source components retain their own licenses. The local engine is downloaded on first launch under its own terms.

---

<p align="center">
  <sub>Android · arm64 · Local-first AI coding · Developed by Shelby</sub><br />
  <a href="https://github.com/Shelby746/shelby-vibecode-android">Repository</a> ·
  <a href="https://github.com/Shelby746/shelby-vibecode-android/releases">Releases</a> ·
  <a href="https://t.me/flashzingtoolx">Telegram</a>
</p>
