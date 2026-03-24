# Building from Source

## Prerequisites

### Rust Toolchain
Install Rust via [rustup](https://rustup.rs):
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### System Dependencies

**Ubuntu / Debian:**
```bash
sudo apt install \
  libmpv-dev \
  libgtk-4-dev \
  libadwaita-1-dev \
  pkg-config \
  build-essential
```

**Fedora:**
```bash
sudo dnf install \
  mpv-devel \
  gtk4-devel \
  libadwaita-devel \
  pkg-config
```

**Arch Linux:**
```bash
sudo pacman -S \
  mpv \
  gtk4 \
  libadwaita \
  pkg-config \
  base-devel
```

---

## Build

```bash
git clone https://github.com/daniacosta-dev/aurora-media-player
cd aurora-media-player
cargo build --release
```

The compiled binary will be at `target/release/aurora-media`.

---

## Run

```bash
cargo run --release
```

Or run the compiled binary directly:
```bash
./target/release/aurora-media
```

---

## Development Mode

For faster iteration during development, run without `--release`:
```bash
cargo run
```

### Logging

Enable verbose logging with the `RUST_LOG` environment variable:

```bash
RUST_LOG=debug cargo run
```

Available log levels: `error`, `warn`, `info`, `debug`, `trace`

---

## Project Structure

```
aurora-media-player/
├── app/
│   ├── src/
│   │   ├── main.rs           # Entry point
│   │   ├── app.rs            # Application setup
│   │   ├── mpris.rs          # MPRIS D-Bus server
│   │   ├── state.rs          # Shared playback state
│   │   ├── player/
│   │   │   ├── mpv.rs        # libmpv wrapper
│   │   │   ├── pipeline.rs   # PlayerCommand / RepeatMode enums
│   │   │   └── render.rs     # OpenGL render context
│   │   ├── library/
│   │   │   └── scanner.rs    # Directory media scanner
│   │   └── ui/
│   │       ├── window.rs     # Main window and event loop
│   │       ├── headerbar.rs  # Header bar, menus, settings dialog
│   │       ├── controls.rs   # Seek bar and playback controls
│   │       ├── video_area.rs # OpenGL drawing area
│   │       └── playlist.rs   # Sidebar playlist panel
│   └── build.rs              # gresource compilation
├── data/
│   ├── resources/
│   │   ├── style.css         # Custom stylesheet
│   │   └── icons/
│   └── io.github.daniacosta_dev.AuroraMediaPlayer.metainfo.xml
├── snap/
│   └── snapcraft.yaml        # Snap packaging
└── Cargo.toml
```

---

## Snap Build

To build the snap package locally:

```bash
sudo snap install snapcraft --classic
snapcraft
```

This produces an `.snap` file you can install with:
```bash
sudo snap install --dangerous aurora-media-player_*.snap
```
