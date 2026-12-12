# mpv-trimmer (portable)

Portable [mpv-trimmer](https://github.com/OHIOXOIHO/mpv-trimmer) bundle — works on any Windows machine, no ffmpeg install or PATH setup needed.

## What's included

- `mpv/` — ready-to-run portable folder
  - `mpv.exe`
  - `ffmpeg.exe` (bundled next to mpv)
  - `portable_config/scripts/mpv-trimmer.lua` (trimmer script, patched to auto-detect local ffmpeg/mpv)

## Requirements

- None to install (mpv + ffmpeg are included)

## Quick start (Windows portable, no setup)

1. Open the `mpv\` folder.
2. Run `mpv.exe` and open any video/stream.
3. Use the hotkeys below to trim.

That's it — `ffmpeg.exe` is already next to `mpv.exe`, and `portable_config\scripts\mpv-trimmer.lua` is already in place.

### Use on another machine

Copy the whole `mpv\` folder. No ffmpeg install or PATH configuration needed.

### If you update/replace mpv

Keep these together next to the new `mpv.exe`:
- `ffmpeg.exe`
- the `portable_config\` folder

The script auto-detects ffmpeg by checking (in order): the mpv exe folder, common nearby folders (including any `ffmpeg*` folder placed alongside), then PATH as a fallback.

## Quick start (Linux / macOS / existing mpv config)

Copy the script to your mpv scripts directory:

- Linux/macOS: `~/.config/mpv/scripts/mpv-trimmer.lua`
- Windows (non-portable): `%APPDATA%\mpv\scripts\mpv-trimmer.lua`

## Hotkeys

| Hotkey | Action |
| --- | --- |
| `Ctrl+s` | Set start time |
| `Ctrl+e` | Set end time |
| `Ctrl+x` | Cut and save clip |
| `Ctrl+d` | Toggle output directory (source dir / Desktop `mpvstreamcut`) |
| `Ctrl+f` | Toggle output format (MP4/MKV/WebM/GIF) |
| `Ctrl+Alt+0` | Quality: Untouched (stream copy, no subs) |
| `Ctrl+Alt+1` | Quality: High |
| `Ctrl+Alt+2` | Quality: Medium (default) |
| `Ctrl+Alt+3` | Quality: Low |
| `Ctrl+h` | Show help |

## Notes

- **Untouched** mode copies streams without re-encoding (fast). It only works when no subtitles are active; if subs are active the script falls back to a high-quality re-encode to burn them in.
- Active subtitles and subtitle styling/delay are preserved when re-encoding. Active audio track and audio delay are also respected.
- GIF output is video-only.
- Output files are named like: `[name]_[nn]_[start]-[end].[ext]`.
- For frame-accurate selection, pair with a frame-step script (e.g. mpv-frame-stepper).

## License

The bundled `mpv-trimmer.lua` is from https://github.com/OHIOXOIHO/mpv-trimmer and is distributed under the MIT License (see upstream). 
