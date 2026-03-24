# Configuration

## Settings Dialog

Open the settings dialog via **File → Settings** or press `Ctrl + ,`.

### Appearance

| Setting | Options | Default |
|---------|---------|---------|
| Theme | System / Light / Dark | System |
| Control bar style | Floating / Fixed | Floating |

**Floating** — controls overlay the video and auto-hide after 2 seconds of mouse inactivity.
**Fixed** — controls are always visible at the bottom of the window.

---

## Persistent State Files

All user data is stored in the standard XDG directories:

| File | Location | Contents |
|------|----------|---------|
| Settings | `~/.config/aurora-media/settings.json` | Theme, volume, UI mode |
| Recent files | `~/.local/share/aurora-media/recent.json` | Up to 10 recent paths + titles |
| Saved playlists | `~/.local/share/aurora-media/url-playlists.json` | Named URL playlists |
| Session | `~/.local/share/aurora-media/session.json` | Last playlist, index, and position |

> Inside a snap, these paths are under `~/snap/aurora-media-player/current/` instead.

---

## Settings File Reference

`settings.json` structure:

```json
{
  "color_scheme": "system",
  "volume": 100.0,
  "muted": false,
  "ui_mode": "floating"
}
```

| Field | Values | Description |
|-------|--------|-------------|
| `color_scheme` | `"system"` `"light"` `"dark"` | App color theme |
| `volume` | `0.0` – `100.0` | Last saved volume level |
| `muted` | `true` / `false` | Last saved mute state |
| `ui_mode` | `"floating"` `"fixed"` | Control bar style |

---

## Screenshots

Screenshots are saved automatically to:

```
~/Pictures/Screenshots/Aurora Media Player/
```

If the `Screenshots` folder doesn't exist:

```
~/Pictures/Aurora Media Player/
```

Files are named `aurora-1.png`, `aurora-2.png`, etc.

---

## Session Restore

On launch, Aurora restores the previous session automatically:
- Reopens the last playlist
- Seeks to the last playback position (if > 1 second)
- Only local files are restored (URL streams are not re-fetched)

To start fresh, close the app, then delete `session.json`.

---

## Recent Files

The 10 most recently played files or streams are tracked and accessible via **File → Recent Files**.

To remove an individual entry, hover over it in the menu and click the **×** button that appears.

Recent files are stored in `recent.json` as an array of `{ "path": "...", "title": "..." }` objects.
