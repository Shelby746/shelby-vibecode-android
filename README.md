# Shelby Vibecode

**Your phone is the computer.**

Shelby Vibecode is an Android AI coding agent that runs a complete coding environment on the device itself — a private Linux userland, a local agent server, and a native true-black interface. Chat, plan, build, run commands, edit files, browse the web and ship work without a desktop.

Developed by **Shelby**.

<p align="center">
  <img src="docs/screenshots/home.png" width="19%" alt="Home">
  <img src="docs/screenshots/chat.png" width="19%" alt="Chat">
  <img src="docs/screenshots/settings.png" width="19%" alt="Settings">
  <img src="docs/screenshots/tips.png" width="19%" alt="Tips">
  <img src="docs/screenshots/browser.png" width="19%" alt="Browser">
</p>
<p align="center">
  <img src="docs/screenshots/theme.png" width="19%" alt="Themes">
  <img src="docs/screenshots/about.png" width="19%" alt="About">
</p>

| | |
|---|---|
| **Version** | 1.6 (build 103) |
| **Package** | `com.shelby.vcode` |
| **Platform** | Android 8.0+ · arm64 |
| **Size** | ~6 MB APK · ~2 GB free space after first launch |
| **License** | MIT |

---

## Download

| File | Purpose |
|---|---|
| `Shelby-Vibecode-1.6.apk` | Signed release build — install this one |

Get the latest build from [Releases](https://github.com/Shelby746/shelby-vibecode-android/releases).

## Community

<p align="center">
  <a href="https://t.me/flashzingtoolx"><strong>Join the Telegram community →</strong></a>
</p>

Join **[t.me/flashzingtoolx](https://t.me/flashzingtoolx)** for release notes, builds and support.

The full source code is **not published yet**. It unlocks for everyone when the Telegram community reaches **800 members**. Until then this repository carries the documentation, screenshots and release builds only.

## Install

1. Download the release APK to the phone.
2. Open it and allow installs from this source when Android asks.
3. Launch **Shelby Vibecode**. The first run downloads the Linux userland and the local engine, so keep Wi-Fi on and leave the app in the foreground until setup finishes.
4. Open **Settings → Intelligence → Model**, connect a provider or choose a free model, then start a chat.

Updates install over the top from inside the app. Keep the same signing key between releases; Android rejects an update signed with a different key.

> Android 8.0 or newer and an arm64 device are required. The app is distributed as an APK, not through Google Play, because `targetSdk 28` is needed to execute the local runtime from app storage.

## Highlights

### A black-glass interface built for the phone
True-black AMOLED canvas, translucent liquid-glass panes with lit hairline rims, serif display type and restrained motion. The composer sits directly above a fixed four-door dock — **Projects**, **Code**, **Tips**, **Scheduled** — and moves with the keyboard while the dock stays planted. A wallpaper picked from the gallery sits under the glass without touching the app icon.

### Three themes, one design language
- **True black — AMOLED**: the default, pure black with cool glass.
- **Light mode**: warm paper white for daylight.
- **Mid blue glass**: a deep navy canvas with a sky accent.

### Chat and code in one place
Plain conversations and project sessions share the same UI. Agent work appears as a single summary line that opens into steps, commands and output, diffs, and thoughts. Command output streams live, and **Changes** lets you keep or undo each edited file.

### A real engine on the phone
The app unpacks a private Linux userland and starts the agent server on `127.0.0.1`, kept alive by a foreground service. No root, no separate terminal app, no laptop. You can also point the app at an engine running on a computer on the same network, by QR code or by hand.

### Providers and models
Free models, a built-in account for the hosted plans, device sign-in for supported providers, or your own API key for any compatible provider. A model picker lives in the composer and in Settings.

### Search that reaches everything
- **Home search** opens Recents with the field focused and filters sessions, messages and memory.
- **Settings search** filters the settings page itself, section by section, and shows a clear empty state when nothing matches.

### A browser that stays open
Links open in an in-app browser with history, find-in-page, reload, and a deep-search action that hands the page to Shelby for comparison and citation. **Minimize** sends the app to the background without destroying the page — reopen it and the same site, scroll position and history are still there.

### Projects, skills and memory
- Projects hold long-running work with their own sessions and files.
- Skills are regular `SKILL.md` folders: import from another assistant, paste instructions, or ask Shelby to write one. Type `/` in a chat to use one.
- Memory keeps durable facts as Markdown files you can read and edit.
- Scheduled tasks run work on a timer, with results waiting in the app.

### Phone tools
An optional bridge lets the agent show notifications, set reminders, read and fill the clipboard, take a photo, and save or share files. Every tool can be switched off.

### Backup and updates
**Settings → Intelligence → Local engine → Backup & move** saves chats, sign-ins, memory, skills, projects and settings into one file. The in-app updater checks Releases and installs a new build in one tap.

## First-run checklist

- [ ] Install the APK and open the app.
- [ ] Wait for the engine setup to finish on Wi-Fi.
- [ ] Connect a provider in **Settings → Intelligence → Model**.
- [ ] Pick a theme in **Settings → Appearance → Theme**.
- [ ] Send a first message from the home composer.

## Release integrity

- The published APK is signed and verified before upload.
- The release page carries the APK and a `SHA-256` checksum alongside it.
- The release build runs R8 in full mode with code shrinking, resource shrinking, class repackaging and source-file renaming.
- That is obfuscation, not encryption. It removes readable names and package layout; it does not make the DEX unreadable.
- Build mappings and signing material stay private and are never published.

## Verification

This build was checked on a physical arm64 phone (Android 14, 1080 × 2362):

- `:app:compileDebugKotlin` and `:app:testDebugUnitTest` pass.
- Signed release APK installs over the previous build, launches, and keeps its data.
- Home, composer, dock, Settings search, About, Projects, Code, Tips and Scheduled were exercised on device.
- **Code → Add device → Scan QR** opens the camera, and the `shelby://connect` link path is handled by the app.
- The release APK is signed and verified.

### Limits

- Release protection is R8 obfuscation and resource shrinking, not encryption.
- The local engine needs ~2 GB free and an arm64 CPU; 32-bit devices are not supported.
- A live camera QR decode still needs a second screen or a printed code; the scanner UI and the link handler are covered.
- The in-app update check reads public release metadata; hosting rate limits can delay a check.

## Roadmap

| Milestone | Status |
|---|---|
| 1.6 signed release | shipped |
| Telegram community | open |
| Full source release | at 800 members |
| 1.7 | planned |

## License

The app's own code is released under the MIT License once the source unlocks. See [LICENSE](LICENSE).

Bundled open-source components keep their own licenses. The local engine is downloaded on first launch under its own terms.

---

**Developed by Shelby** · [Shelby Vibecode](https://github.com/Shelby746/shelby-vibecode-android) · [Telegram](https://t.me/flashzingtoolx)
