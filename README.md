# EQ File Manager for Linux

A two-panel file manager – fast, keyboard driven, no installation as root.

**[Download the latest version](https://github.com/boreckye/eqfm-linux/releases/latest)** ·
[Version history](CHANGELOG.md)

This is the Linux version of **EQ File Manager LITE** (free for personal, non-commercial use – see
[LICENSE](LICENSE)). The Windows version is in [eqfm-lite](https://github.com/boreckye/eqfm-lite).

## Features

- two panels, keyboard driven: F3 view, F4 edit, F5 copy, F6 move, F7 new folder, F8 delete
- each panel as a list or as thumbnails with the icons of your icon theme and previews of pictures (menu View)
- copying and moving in the background; asks on conflicts, never overwrites or deletes without confirmation
- delete goes to the Trash (freedesktop); clipboard with files (cut, copy, paste); right-click menu with *Open with*
- drag and drop between the panels, from other programs into the window and out of the window (X11 / XWayland)
- ZIP and 7z archives (with AES-256 passwords), file viewer, Markdown preview with Mermaid diagrams, Word document
  (.docx) preview, file comparison, folder synchronization, search, multi-rename with a preview
- plugins; each runs in a separate process
- dark and light theme; English, Czech, Slovak and German

## Installation

```
tar xzf eqfm-<version>-linux-x86_64.tar.gz
cd eqfm-<version>-linux-x86_64
./install.sh
```

The installer needs no administrator rights: it installs into `~/.local` (the program in `~/.local/share/eqfm`, a
link in `~/.local/bin`, an entry in the applications menu). To remove the program delete those files.

Requirements: Linux x86_64 with a graphical session and graphics with OpenGL 2.0 (the window opens through X11;
on Wayland through XWayland – set `EQFM_WAYLAND=1` to use Wayland instead, dragging files out of the window then
does not work). Optional helpers: `xclip` or `wl-clipboard` (clipboard), `zenity` or `kdialog` (file dialogs).

Settings are kept next to the program (`~/.local/share/eqfm`) when it is writable, otherwise in `~/.config/EQFileManager`.

## Bugs and ideas

Report bugs and ideas in [Issues](https://github.com/boreckye/eqfm-linux/issues). Security issues **not**
publicly – see [SECURITY.md](SECURITY.md).
