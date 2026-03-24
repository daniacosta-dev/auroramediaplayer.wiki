# Aurora Media Player

A modern, clean media player for Linux — built with Rust, GTK4, libadwaita, and mpv.

---

## Features

### Playback
- Video and audio playback in all common formats (MP4, MKV, AVI, MOV, WebM, MP3, FLAC, OGG, AAC, and more)
- Hardware-accelerated decoding via VA-API
- Adjustable playback speed from 0.25× to 2×
- Buffering indicator for network streams
- Podcast mode

### Streaming & URLs
- Paste any YouTube, Twitch, or direct HTTP/HTTPS media URL
- Powered by **yt-dlp** for broad site support
- M3U/M3U8 playlist URL support — automatically fetched and expanded
- Buffering spinner with stall detection

### Playlist & Files
- Drag-and-drop files, folders, and M3U playlists onto the window
- Playlist sidebar with track numbers and durations
- Shuffle mode with intelligent ordering
- Repeat modes: None / Repeat Playlist / Repeat One
- Drag-and-drop reordering of playlist items
- URL playlists saved by name for quick reload

### UI / UX
- **Floating controls** — overlay bar with auto-hide after 2 seconds (default)
- **Fixed controls** — always-visible bottom bar
- Fullscreen mode with auto-hiding cursor and controls
- Double-click video to toggle fullscreen
- Single-click video to play/pause
- Responsive layout — sidebar collapses on narrow windows
- Light / Dark / Follow System theme

### Subtitles & Chapters
- External subtitle file support (SRT, ASS, SSA, VTT, SUB, SUP)
- Chapter markers on the seek bar
- Audio track and subtitle track selection

### Audio
- Audio-only view with artist, album, and track title from file metadata
- Waveform visualizer for audio playback
- Volume and mute state persisted across sessions

### Screenshots
- Capture the current video frame
- Saved automatically to `~/Pictures/Screenshots/Aurora Media Player`

### System Integration
- **MPRIS** support — media keys, taskbar, and lock screen integration
- **Session restore** — remembers the last playlist, track, and position
- Recent files tracking (up to 10 entries)

---

## Quick Start

### Install via Snap (Recommended)
```bash
sudo snap install aurora-media-player
```

### Build from Source
See [[Building from Source]] for full instructions.

---

## Navigation

| Page | Description |
|------|-------------|
| [[Installation]] | Snap install, system packages, and first run |
| [[Building from Source]] | Developer build guide |
| [[Keyboard Shortcuts]] | All keyboard shortcuts reference |
| [[Configuration]] | Settings, file locations, and persistent state |
| [[Supported Formats]] | Video, audio, subtitle, and stream formats |

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Rust (Edition 2021) |
| UI Framework | GTK4 + libadwaita |
| Media Engine | libmpv |
| URL Streaming | yt-dlp |
| MPRIS / D-Bus | zbus |
| Packaging | Snap (core24) |

---

## Links

- [Report an Issue](https://github.com/daniacosta-dev/aurora-media-player/issues)
- [Source Code](https://github.com/daniacosta-dev/aurora-media-player)
- [License — GPL-3.0](https://github.com/daniacosta-dev/aurora-media-player/blob/main/LICENSE)
