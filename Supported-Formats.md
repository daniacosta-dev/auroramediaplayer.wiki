# Supported Formats

Aurora Media Player uses **mpv** as its playback engine, which means it supports virtually any format that mpv supports. The lists below cover the most common formats with first-class support.

---

## Video

| Format | Extensions |
|--------|-----------|
| MPEG-4 | `.mp4`, `.m4v` |
| Matroska | `.mkv` |
| AVI | `.avi` |
| QuickTime | `.mov` |
| WebM | `.webm` |
| Flash Video | `.flv` |
| Windows Media | `.wmv` |
| MPEG-2 Transport Stream | `.ts` |

---

## Audio

| Format | Extensions |
|--------|-----------|
| MP3 | `.mp3` |
| FLAC | `.flac` |
| Ogg Vorbis | `.ogg` |
| Opus | `.opus` |
| AAC | `.aac`, `.m4a` |
| WAV | `.wav` |
| Windows Media Audio | `.wma` |

---

## Playlists

| Format | Extensions | Notes |
|--------|-----------|-------|
| M3U | `.m3u` | Local files and HTTP URLs |
| M3U8 | `.m3u8` | Extended M3U, IPTV streams |

M3U files support `#EXTINF` metadata for channel/track titles.
M3U URLs are fetched automatically over the network when pasted in the URL dialog.

---

## Subtitles

| Format | Extensions |
|--------|-----------|
| SubRip | `.srt` |
| Advanced SubStation Alpha | `.ass`, `.ssa` |
| MicroDVD | `.sub` |
| WebVTT | `.vtt` |
| PGS (Blu-ray) | `.sup` |

Load an external subtitle file via **File → Load Subtitle File…** or `Ctrl + T`.

---

## Streaming & URLs

Aurora supports direct playback of streaming URLs via **yt-dlp**:

| Source | Example |
|--------|---------|
| YouTube | `https://www.youtube.com/watch?v=...` |
| Twitch | `https://www.twitch.tv/...` |
| Direct HTTP/HTTPS media | `https://example.com/video.mp4` |
| M3U playlist URLs | `https://example.com/playlist.m3u` |
| IPTV streams | Any M3U with HTTP stream entries |

Paste URLs via **File → Open URL or Playlist…** or `Ctrl + U`.

---

## Hardware Decoding

Aurora uses **VA-API** for hardware-accelerated video decoding when available (`hwdec=auto-safe`). Supported codecs depend on your GPU driver:

| API | Typical GPU support |
|-----|-------------------|
| VA-API | Intel, AMD (Mesa), NVIDIA (recent drivers) |
| Software fallback | Any GPU — always available |

Hardware decoding is enabled automatically and falls back to software silently if unsupported.
