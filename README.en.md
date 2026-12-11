<div align="center">

# WindowTint

**Tell your windows apart at a glance in Mission Control.**
*在 Mission Control 里，一眼认出哪个窗口是哪个应用。*

🌐 [简体中文](./README.md) · **English**

[![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS-1c1b18?style=flat-square)](#30-second-quickstart)
[![Permissions](https://img.shields.io/badge/permissions-none-2ea44f?style=flat-square)](#privacy--security)
[![Mouse](https://img.shields.io/badge/mouse-through-d97757?style=flat-square)](#privacy--security)
[![Objective-C](https://img.shields.io/badge/Objective--C-AppKit-1c1b18?style=flat-square)](#architecture)
[![Version](https://img.shields.io/badge/version-0.3.0-6a9bcc?style=flat-square)](https://github.com/Melinda-Mel/windowtint/releases)
[![Stars](https://img.shields.io/github/stars/Melinda-Mel/windowtint?style=flat-square&color=d97757)](https://github.com/Melinda-Mel/windowtint/stargazers)

**Native macOS menu bar app · Mouse-through · Zero permissions · No screen reading · No network**

</div>

<div align="center">

```
┌──────────────────────────────────────────────────┐
│  Mission Control                                 │
│                                                  │
│  ╔═════════════════════╗  ╔════════════════════╗  │
│  ║ 飞书            🔵  ║  ║ GOOGLE CHROME   🔴 ║  │
│  ╚═════════════════════╝  ╚════════════════════╝  │
│                                                  │
│  ╔═════════════════════╗  ╔════════════════════╗  │
│  ║ 微信            🟢  ║  ║ CODEX / CHATGPT 🟩 ║  │
│  ╚═════════════════════╝  ╚════════════════════╝  │
└──────────────────────────────────────────────────┘
```

<sub>Colored borders and names appear only in Mission Control and hide as soon as you return to your desktop.</sub>

</div>

---

## Contents

- [Why you need it](#why-you-need-it)
- [30-second quickstart](#30-second-quickstart)
- [Highlights](#highlights)
- [Preset colors](#preset-colors)
- [Privacy & security](#privacy--security)
- [Architecture](#architecture)
- [Build & customize](#build--customize)
- [Download packages](#download-packages)
- [Release status](#release-status)
- [FAQ](#faq)
- [License](#license)

## Why you need it

Anyone who keeps a dozen windows open on a Mac has lived this:

- You open **Mission Control** to switch to the right window, but every thumbnail looks the same — Feishu, Chrome, WeChat and WPS are all just rectangles, so you guess;
- To confirm a window is the one you think it is, you switch to it, discover it isn't, and switch back;
- Even users with a window manager have the same problem: the layout can be tidy, but you still **can't tell which window is which**.

WindowTint solves exactly that one thing: **it adds a colored border and a name to every window in Mission Control**. No tiling, no shortcut hijacking, no layout changes — everything else works exactly as before.

## 30-second quickstart

1. Download [WindowTint-0.3.0-macos.zip](dist/WindowTint-0.3.0-macos.zip) and unzip it.
2. Double-click **`install.command`** in the same folder. It installs the app into `~/Applications` and sets it to launch at login — no admin password, no Accessibility or Screen Recording permission.
3. Open Mission Control (swipe up on the trackpad, or use your shortcut) and look at the colored borders and names.

A small icon appears in the menu bar, where you can temporarily **turn borders off / on** or **quit** WindowTint.

> If macOS blocks the app on first launch, make sure you trust the download and right-click the app → **Open**.

## Highlights

| Capability | What it does |
| --- | --- |
| 🎨 **Colored borders** | One color per app — Feishu, browsers, WeChat, WPS and AI apps are all instantly distinguishable. |
| 🏷️ **Window names** | The app name is drawn on the border, readable even on tiny thumbnails. |
| 👆 **Mouse-through** | The overlay never intercepts clicks; your mouse goes exactly where it should. |
| 🪟 **No button overlap** | Borders are inset, so the red/yellow/green buttons and window content stay uncovered. |
| 🫥 **Mission Control only** | Hides automatically when you return to normal desktop use. |
| 🎛️ **Menu bar toggle** | Turn borders off / on anytime, or quit the app. |
| 🧠 **Stable colors for unknown apps** | Apps without a preset get a color derived from their bundle identifier, plus their system name. |
| 🔒 **Zero permissions** | No Accessibility, no Screen Recording, no reading of screen content. |

## Preset colors

Built-in presets (from the `styles` dictionary in `WindowTint.m`):

| App | Label | Color |
| --- | --- | --- |
| Codex / ChatGPT (same app) | `CODEX / CHATGPT` | Green |
| Claude | `CLAUDE` | Orange |
| WorkBuddy | `WORKBUDDY` | Blue |
| Feishu | `飞书` | Bright blue |
| WeChat | `微信` | Green |
| Doubao | `豆包` | Blue |
| Google Chrome | `GOOGLE CHROME` | Red |
| Finder | `访达` | Indigo |
| WPS Office | `WPS OFFICE` | Red |

Apps without a preset get a stable color picked from a palette by bundle identifier, and the name the system reports. **Codex and ChatGPT are the same app (same bundle identifier)**, so they share one name and color.

## Privacy & security

- **Zero permissions**: no Accessibility, no Screen Recording, no system authorization of any kind.
- **Public window metadata only**: window position, size and owning app are read through public system APIs to draw the borders.
- **No content reading**: no screen content, keyboard input, clipboard, files or account information.
- **No network**: the app makes no network requests and stores or uploads nothing.
- **No interception**: the overlay sets `ignoresMouseEvents`, so mouse events pass straight through to the real window.

## Architecture

```
CGWindowListCopyWindowInfo (public system API)
            │  window position / size / owning app
            ▼
     detect entering Mission Control (windows shrink)
            │
            ▼
  borderless, non-activating, mouse-through NSPanel
            │  one per window, drawing a colored border + name
            ▼
   refreshed by CVDisplayLink; hides when windows expand
```

- **Pure Objective-C + AppKit**, one file [`WindowTint.m`](./WindowTint.m) (~400 lines), compiled directly with `clang`.
- **`CGWindowListCopyWindowInfo`** lists on-screen windows and reads only public position and ownership data.
- **`CVDisplayLink`** follows the display refresh to update overlays; hides immediately when Mission Control exits.
- **`NSPanel`** is borderless, non-activating and `ignoresMouseEvents`, so it never steals focus or clicks.
- **A LaunchAgent** (`com.ilenia.windowtint`) starts the app at login and keeps it alive.

## Build & customize

Requires macOS and Xcode Command Line Tools:

```sh
chmod +x build-app.sh package-release.sh install.command
./build-app.sh
open WindowTint.app
```

- To add an app name and fixed color, edit the `styles` dictionary in `WindowTint.m`.
- To regenerate both share packages, run `./package-release.sh`.
- The app itself is just a `.app` directory; `WindowTint.app` is in `.gitignore` so it is never committed by accident.

## Download packages

| File | For | Contents |
| --- | --- | --- |
| [`WindowTint-0.3.0-macos.zip`](dist/WindowTint-0.3.0-macos.zip) | Mac users who just want to use it | App, install command, Chinese readme |
| [`WindowTint-0.3.0-source.zip`](dist/WindowTint-0.3.0-source.zip) | People who want to change colors or contribute | Full source, build and packaging scripts |

## Release status

The app is currently signed locally with an ad-hoc signature; it has not been signed with an Apple Developer ID or notarized by Apple. It is suitable for downloading from this repo, building yourself, or trying as a technical user. Before a broader release to general users, Developer ID signing and notarization are recommended.

This is not a Codex Skill: it is a native macOS app that must keep running to create window overlays in Mission Control.

## FAQ

<details>
<summary><b>Why does it only show in Mission Control?</b></summary>

Borders would be noisy during normal work. WindowTint detects when you enter Mission Control from the window-shrink animation, draws borders and names only for those few seconds, and hides them as soon as you return to the desktop.
</details>

<details>
<summary><b>Does it need Screen Recording or Accessibility permission?</b></summary>

No. It only reads window position, size and owning app through public system APIs. It never reads screen contents or listens to input.
</details>

<details>
<summary><b>Does it block clicks or window buttons?</b></summary>

No. The overlay is mouse-through and the border is drawn inset, so the red/yellow/green buttons and window content are unaffected.
</details>

<details>
<summary><b>Does it conflict with window managers like Rectangle or Magnet?</b></summary>

No. WindowTint doesn't take over shortcuts or move windows; it only labels them in Mission Control.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

Quit WindowTint from the menu bar icon, then delete:

```sh
rm -rf ~/Applications/WindowTint.app
rm -f ~/Library/LaunchAgents/com.ilenia.windowtint.plist
```

It won't launch at login again.
</details>

## License

[MIT](./LICENSE) © 2026 Melinda — use it, change it, share it; just keep the copyright notice.
