# Installation

## Snap (Recommended)

The easiest way to install Aurora Media Player is via the Snap Store:

```bash
sudo snap install aurora-media-player
```

The snap bundle includes:
- All required GTK4 / libadwaita libraries
- **yt-dlp** for YouTube and streaming URL support
- VA-API hardware decoding support

### Snap Permissions

The snap requests the following permissions:

| Permission | Purpose |
|-----------|---------|
| `audio-playback` | PipeWire / PulseAudio output |
| `home` | Access to `~/Videos`, `~/Music`, `~/Downloads` |
| `removable-media` | USB drives and external disks |
| `opengl` | GPU decoding (VA-API) and OpenGL rendering |
| `network` | HTTP/HTTPS streams and URL playback |
| `unity7` | Session D-Bus for MPRIS media key integration |

---

## Building from Source

See the [[Building from Source]] page for full instructions.

---

## System Requirements

- **OS**: Ubuntu 22.04+ / Fedora 38+ / Arch Linux or any modern GNOME-based distro
- **Display**: Wayland or X11
- **GPU**: Any GPU with OpenGL 3.3+ support (VA-API optional, for hardware decoding)
- **Minimum window size**: 480 × 625 px

---

## First Run

On first launch, Aurora starts with default settings:
- Floating controls (auto-hiding overlay bar)
- System theme
- Volume at 100%

Open a file via **File → Open File…** or drag and drop media directly onto the window.

To restore a previous session (playlist + position), just launch the app — it reopens automatically.
