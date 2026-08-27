# AniZone Viewing Enhancer

[![Install](https://img.shields.io/badge/-Install-%23607f01?style=flat-square)](./AniZone-Viewing-Enhancer.user.js)
[![Report Issue](https://img.shields.io/badge/-Report%20issue-%23c3513b?style=flat-square)](../../issues)

> A userscript that improves AniZone playback with automatic English audio selection, cleaner episode navigation, and two focused viewing layouts.

AniZone Viewing Enhancer adds a compact control bar below the player while preserving AniZone’s existing media controls. It removes unnecessary page clutter, remembers viewing preferences, and works with AniZone’s Vidstack-based player.

## What this script does

- Automatically selects an English audio track when one is available
- Pairs English dubs with AniZone’s Signs/Songs subtitle track when available
- Adds Previous, Next, episode selection, and Options controls below the player
- Replaces the episode sidebar with a full-width viewing layout
- Provides a Normal Enhanced layout with a centered player and visual framing
- Provides a Theater layout that fits the player to the available viewport
- Keeps Theater mode active while moving between episodes
- Supports playback speed and available video-quality selection
- Adds one-click OP/ED chapter skipping when chapter metadata exists
- Can automatically advance to the next episode
- Can hide AniZone’s ad slot and fallback ad-block notice
- Remembers settings in browser local storage

## Layouts

### Normal Enhanced

Normal Enhanced keeps the page scrollable while removing the right-side episode panel and centering the player. The player receives rounded corners, a subtle glow, and a blurred separation from the page background.

### Theater

Theater removes the surrounding page distractions and fits the player into the available viewport. The episode controls remain below the player, while AniZone’s native navigation, hero banner, and episode sidebar are hidden.

The available height is intentionally controlled by a CSS offset so it can be adjusted for different browser chrome, zoom levels, or custom layouts.

## Installation

### 1. Install a userscript manager

Use one of these browser extensions:

- [Violentmonkey](https://violentmonkey.github.io/) (recommended)
- [Tampermonkey](https://tampermonkey.net/)

### 2. Install the script

Open [`AniZone-Viewing-Enhancer.user.js`](./AniZone-Viewing-Enhancer.user.js) from this repository and choose **Raw**, or install it from the repository’s raw-file URL.

Your userscript manager will ask you to confirm the installation.

## Configuration

Click **Options** below the AniZone player to expand the controls.

Available preferences:

- **Prefer English audio** — automatically select an English audio track
- **Use Signs/Songs with English dub** — prefer the dub-friendly subtitle track
- **Auto-next after the episode** — move to the next episode when playback ends
- **Hide the page ad slot** — remove the banner slot and fallback notice
- **Playback speed** — select a speed from 0.25× through 4×
- **Quality** — select Auto or an available video quality
- **Theater** — switch between Normal Enhanced and Theater layouts

Settings are stored locally by the browser for AniZone. They are not sent to a remote service.

## Keyboard shortcuts

The script adds:

- `Shift+E` — re-apply English audio
- `Shift+T` — toggle Theater mode
- `Shift+O` — skip the active OP/ED chapter
- `Shift+P` — previous episode
- `Shift+N` — next episode

AniZone’s existing shortcuts remain available:

- `J` / `L` — seek backward / forward
- `C` — captions
- `F` — fullscreen
- `M` — mute
- `I` — picture-in-picture

## Compatibility notes

- The script is scoped to `anizone.to` and `www.anizone.to`.
- English audio is selected only when AniZone exposes a matching track.
- Subtitle and quality options depend on the tracks supplied by the current video.
- OP/ED skipping depends on chapter cues being present and named in a recognizable way.
- AniZone’s own markup and player implementation can change, which may require selector updates.
- This is a client-side enhancement; it does not download, re-encode, or proxy video.

## Privacy

The script has no external permissions, network requests, or analytics. It runs on AniZone pages and uses browser-local storage only for preferences.

## Support and issues

Bug reports and suggestions should be filed in this repository’s [Issues](../../issues) section.

When reporting a problem, include:

- Browser and userscript manager
- AniZone page URL or series/episode
- Active layout and relevant options
- Console errors, if any
- A screenshot when the issue is visual

## License

MIT License

Copyright © Justin Sellars

