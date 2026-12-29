# PopLeap

**A dozen Mac apps, built as one.**

Pure native Swift & AppKit productivity suite for Apple Silicon Macs (`macOS 14+`, Apple Notarized, zero Electron, zero WebView). Turn on only the modules you need — disabled modules consume zero background overhead.

[![PopLeap Preview](https://popleap.app/popleap/assets/web/og-home-en.png)](https://popleap.app/)

- **Website**: [popleap.app](https://popleap.app/) ([中文官网](https://popleap.app/zh/))
- **Releases**: [GitHub Releases](https://github.com/popleap/popleap/releases/latest)
- **Issues & Feedback**: [GitHub Issues](https://github.com/popleap/popleap/issues)
- **Free Local Browser Tools**: [popleap.app/tools](https://popleap.app/tools/) (Screenshot Redactor, MOV to GIF, Mouse Polling Rate & Scroll Bounce Test)

> Formerly known as **LiteBar**. Existing LiteBar users upgrading to PopLeap v1.0+ have their settings, clipboard history, notes, shelf, and license automatically and non-destructively migrated on first launch.

## Quick Install

```bash
brew install --cask popleap/tap/popleap
```

Or download the latest Apple-notarized `.dmg` / `.zip` directly from [popleap.app](https://popleap.app/) or [GitHub Releases](https://github.com/popleap/popleap/releases/latest).

## Modular Toolkit (12 Built-in Utilities)

| Module | What it does |
| --- | --- |
| **Menu Bar Organizer** | Drag extra icons into a clean dropdown panel and keep your menu bar focused |
| **App Launcher** | Jump straight to any app with a couple of keystrokes (supports Pinyin initials) |
| **Leader Key Command Mode** | SpaceVim-style single-letter commands without global shortcut conflicts |
| **Smart Capture & Callouts** | Press Space to snap cleanly to buttons, cards, or windows; add callouts, crop long shots, or pin to screen |
| **60fps Hardware Recording** | Hardware-accelerated 60fps capture with a built-in timeline to trim pauses into MP4 or GIF |
| **Drag-to-Shake File Shelf** | Shake a dragged file to summon a floating shelf for batch moves, instant ZIPs, or quick image compression & EXIF stripping |
| **Clipboard History** | Searchable history for text, images, and files with automatic password skipping |
| **Local-First Quick Notes** | Markdown notes & checklists synced directly to a local folder, zero cloud lock-in |
| **Option-Tab Window Switcher** | Live window thumbnails to jump straight to the exact window |
| **Smooth Mouse Scrolling** | Independent external mouse wheel inertia & direction reversal (leaves trackpad untouched) |
| **Finder Quick Actions** | Compress photos, convert PNG/JPG, or strip EXIF metadata directly from Finder or the shelf |
| **CLI & AI Agent Control** | JSON-first `popleap` CLI (`popleap --llm`) built for terminal automation, Claude Code, and Codex |

## Pricing

- **14-day full free trial** — starts on first launch, no account or card required (30 days with a friend invite).
- **$19.99 one-time lifetime license** (¥68 in China) — up to 5 personal Macs, offline use after activation, self-serve device transfer, no subscriptions.

## CLI & AI Agent Integration

```bash
popleap --help
plp status --json
popleap --llm
popleap skill install --target all
```
