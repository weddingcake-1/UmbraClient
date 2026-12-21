<div align="center">

<img src="https://github.com/user-attachments/assets/9cb9482d-a8ed-490c-a847-f7f175cb7be8" width="120" height="120" alt="Umbra Logo" />

# 🌙 Umbra

**Lightweight SoundCloud & YouTube Music Desktop Client**  
*Fast, responsive desktop player built with **PyQt6** and **VLC** — dual sources, DJ decks, atmospheric themes, and low RAM usage.*

[![Releases](https://img.shields.io/badge/Download-Releases-7c3aed?style=for-the-badge&logo=github)](https://github.com/weddingcake-1/UmbraClient/releases)
[![VLC](https://img.shields.io/badge/Engine-VLC%2064--bit-ff8800?style=for-the-badge&logo=vlcmediaplayer)](https://www.videolan.org/vlc/)
[![Support](https://img.shields.io/badge/Support-Donatello-ec4899?style=for-the-badge&logo=ko-fi)](https://donatello.to/weddingcake)

<br />

<img src="https://github.com/user-attachments/assets/3fbab920-7e5a-44ba-88f6-0f546a916df6" width="100%" alt="Umbra — Made For You Section" />

<br />

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/f96066fc-2bf2-4741-9127-c4795ef94a31" width="100%" alt="Umbra — Home Section" />
      <sub><b>Home</b> — stats, streak, activity &amp; quick picks</sub>
    </td>
    <td width="50%" align="center">
      <img src="https://github.com/user-attachments/assets/dc90f3a1-e4f3-4b5e-945c-5659f5c3ed74" width="100%" alt="Umbra — Theme Customisation" />
      <sub><b>Themes</b> — presets, palettes &amp; live accent tuning</sub>
    </td>
  </tr>
</table>

</div>

---

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">

### 🎧 Dual Sources &amp; Downloads
- **SoundCloud (`api-v2`):** Search, trending, feed, likes, playlists, track radio, comments, and in-app sign-in.
- **YouTube Music (No Account Needed):** Search tracks, artists, and albums, save local likes/playlists and pinned artists (`~/.umbra/ytmusic.json`), or paste `youtube.com` / `youtu.be` links straight into search.
- **Offline Exports:** Save SoundCloud streams and YouTube Music tracks (`mp3` with `ffmpeg` in `PATH`, otherwise `m4a`).

### 🎚️ Sound, Tempo &amp; DJ Decks
- 10-band VLC equalizer with presets and **Bass Boost**.
- **Nightcore / Daycore** speed &amp; pitch controls.
- DJ decks with coloring, filter, vocal/instrumental balance, and rhythm effects.

### 🌐 Built-in Web Engine
- Smooth SoundCloud authorization, DataDome challenges, likes, and follows.

  </td>
  <td width="50%" valign="top">

### 🎨 Themes &amp; Visuals
- Custom palettes and dimmed wallpapers alongside built-in presets with custom splash screens (**2007theme**, **Aerocore**, **Healthcare**, **Tacticore** light/dark, and **Aurora**).
- Visualizer, LRCLIB lyrics, comments, and **Ranks &amp; Achievements** (`★` or `B`).

### ⚡ Performance &amp; Presence
- **Low Resource Usage:** Frame pacing synced to monitor refresh rate with automatic background throttling (~200 MB RAM in typical use).
- **Discord Rich Presence:** Live track, artist, and playback progress in Discord.

### 🏝️ Mini-Player "Island" &amp; Fullscreen
- Compact overlay inside Umbra or always-on-top on Windows, plus a dedicated fullscreen mode.

  </td>
</tr>
</table>

---

## 📥 Download &amp; Installation

1. Open the [**Releases**](https://github.com/weddingcake-1/UmbraClient/releases) page.
2. Download the latest `Umbra.exe` (or release archive) and extract it if needed.
3. Install [**VLC Media Player (64-bit)**](https://www.videolan.org/vlc/) (or place a portable `vlc` folder next to the app).
4. *(Optional)* Add **`ffmpeg`** to `PATH` for `mp3` exports on YouTube Music downloads.
5. Run `Umbra.exe`.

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
| `B` | Ranks &amp; Achievements |
| `Esc` | Close panel / exit fullscreen |

---

## ☕ Support

If you enjoy **Umbra** and want to support development:

<a href="https://donatello.to/weddingcake">
  <img src="https://img.shields.io/badge/Donate%20on-Donatello-18181b?style=for-the-badge&logo=heart&logoColor=ec4899" alt="Donatello" />
</a>
