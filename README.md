# 🌙 Umbra — Lightweight SoundCloud & YouTube Music Desktop Client

**Umbra** (`weddingcake-1/UmbraClient`) is a fast, lightweight, and responsive desktop music client built with **PyQt6** and **VLC**. It combines unofficial **SoundCloud (`api-v2`)** access with a standalone **YouTube Music** tab (no sign-in required), atmospheric themes, and low-overhead background playback.

---

## ✨ Features

- 🎧 **Dual Sources in One App:**
  - **SoundCloud (`api-v2`):** Search, trending, feed, likes, playlists, track radio, comments, and in-app sign-in.
  - **YouTube Music (No Account Needed):** Search tracks, artists, and albums, save local likes/playlists and pinned artists (`~/.umbra/ytmusic.json`), or paste `youtube.com` / `youtu.be` links directly into search.
  - **Downloads:** Save SoundCloud streams and YouTube Music tracks (`mp3` if `ffmpeg` is in `PATH`, otherwise `m4a`).
- 🎚️ **Sound, Tempo & DJ Decks:** 10-band VLC equalizer with presets and Bass Boost, **Nightcore / Daycore** speed & pitch controls, plus DJ decks (coloring, filter, vocal/instrumental balance, and rhythm effects).
- 🎨 **Themes & Visuals:** Custom palettes and dimmed wallpapers alongside built-in presets with custom splash screens (**2007theme**, **Aerocore**, **Healthcare**, **Tacticore** light/dark, and **Aurora**), visualizer, LRCLIB lyrics, comments, and **Ranks & Achievements** (`★` or `B`).
- 💬 **Discord Rich Presence:** Shows your current track, artist, and playback progress directly in Discord.
- ⚡ **Low Resource Usage & Smoothness Mode:** Frame pacing matched to your monitor refresh rate with automatic background throttling (~200 MB RAM in typical use compared to browser tabs).
- 🌐 **Built-in Web Engine:** Handles SoundCloud authorization, DataDome challenges, likes, and follows smoothly.
- 🏝️ **Mini-Player "Island" & Fullscreen:** Compact overlay inside Umbra or always-on-top on Windows, plus a dedicated fullscreen view.

---

## 📥 Download & Installation

1. Go to the [**Releases**](https://github.com/weddingcake-1/UmbraClient/releases) page.
2. Download the latest `Umbra.exe` (or release archive) and unpack it if needed.
3. Make sure you have [**VLC Media Player (64-bit)**](https://www.videolan.org/vlc/) installed on your PC (or a portable `vlc` folder next to the app).
4. *(Optional)* Add **`ffmpeg`** to your system `PATH` if you want `mp3` exports for YouTube Music downloads.
5. Run `Umbra.exe` and enjoy your music!

---

## ⌨️ Hotkeys

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause |
| `←` / `→` | Seek ±5s |
| `N` / `P` | Next / Previous track |
| `/` | Search |
| `L` | Lyrics (LRCLIB) |
| `C` | Track comments |
| `H` | Hide / show the right "Now Playing" card |
| `U` | Toggle mini-player "island" inside Umbra |
| `Ctrl+Alt+U` | Toggle always-on-top mini-player "island" (`Ctrl+Alt+Shift+U` fallback) |
| `F` / `F11` | Fullscreen mode (`V` — visualizer, `Q` — queue, `L` — lyrics) |
| `B` | Ranks & Achievements |
| `Esc` | Close panel / exit fullscreen |

---

## ☕ Support

If you like Umbra and want to chip in toward development: **[donatello.to/weddingcake](https://donatello.to/weddingcake)** 🖤
