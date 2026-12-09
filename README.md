## os-fm

os-fm is a two-panel console file manager in a single bash script —
deliberately smaller than mc or Far: just the basic file operations,
intuitive folder navigation, and an inline preview pane that pages text
files and, for media, displays mpv within the panel. No install, no
config; run it in any terminal.

*Started as a fork of shfm (Dylan Araps) and reworked into a separate
project; some of the terminal and file-operation code is still derived
from it.*

> Status **Alpha** (v26.12). Interfaces and CLI flags may change.

#### Features

- Two panels with quick navigation, type-ahead search and a separate
  source and destination panel for file operations.
- The essential file operations — rename, edit, copy, move, create,
  trash or delete permanently — plus a shell in the current directory.
- Inline preview: a built-in pager for text (first 256 KB, scrolling,
  copy a line to the clipboard) and mpv video/audio/images fitted into
  the preview panel.
- Multi-file selection; copy and move run in the background with
  progress, pause and abort.
- Copies are staged and committed with atomic renames, so aborting
  before the commit leaves the destination untouched.
- Trash through gio when available, otherwise a local trash folder; open
  the current file in its associated application.

#### Demo
![screenshot](demo/os-fm.png)

<p>
  <img src="demo/os-fm_1.png" alt="screenshot" width="49%">
  <img src="demo/os-fm_2.png" alt="screenshot" width="49%">
</p>

#### Run
```shell
curl -O https://raw.githubusercontent.com/pcpropalo/os-fm/main/os-fm
chmod +x os-fm
./os-fm [starting dir]
```

#### Dependencies

Not all of them are in your distribution's base set; install the missing
ones separately:

Required:

- `bash`
- coreutils (`cp`, `mv`, `rm`, `mkdir`) — present everywhere

Optional:

- `mpv` — media preview (video/audio/images).
- `python3` — needed by the mpv preview IPC.
- `xdotool` — size and position the mpv window within the panel.
- `gio` (glib2) — move to trash; otherwise files are moved into the local
  trash directory.
- `wl-copy` (Wayland) or `xclip` (X11) — copy a path or a preview line to
  the clipboard.
- `xdg-open` — open a file in its OS application; override with
  `OSFM_OPEN`.

#### Usage / Options

```
os-fm [-h] [starting dir]
  -h    show usage and environment variables
```

#### Desktop integration

To launch from the menu, save the text below as
`~/.local/share/applications/os-fm.desktop` and replace
**`/absolute/path/to/...`** with the real full path — `~` and relative
paths are not expanded in `Exec`. If the entry does not appear, log out
and back in.

```ini
[Desktop Entry]
Type=Application
Name=os-fm
Comment=Two-panel console file manager
Exec=/absolute/path/to/os-fm %f
Icon=system-file-manager
Terminal=true
Categories=System;FileTools;FileManager;
MimeType=inode/directory;
```

#### Configuration

No config file — the accent color, the file opener and the mpv preview
title and padding are in the `Settings` block at the top of the script;
edit in place. The accent color and opener can also be set through
environment variables listed by `-h`.

#### License
MIT — see [LICENSE](LICENSE).
