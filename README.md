# cutefish-mac-setup

A reproducible “Mac-like” desktop setup for **Cutefish Linux**, packaged so it can be copied to another machine/tablet or baked into an image.

This repo contains the exact customizations currently used on the source system, including later tweaks (dock size/tint, wallpaper, font sizes, pinned apps, Spotlight shortcut).

## What it applies

- **Appearance**: `WhiteSur-dark` icon theme, `macOS Cursor Set`, Inter font, dark mode, translucency/glass, colored window controls, wallpaper (keeps your current one if present).
- **Dock**: bottom position, larger Mac-like icon sizes, magnification, glass tint, pinned app list.
- **Launchpad**: cleaned app order; duplicate apps hidden with user-level `NoDisplay` overrides.
- **Window controls**: GTK close/minimize/maximize buttons on the left, consistent `WhiteSur-Dark` GTK3/GTK4 theme, continuous (superellipse) corners.
- **Hot corners + shortcuts**: Top-left Mission Control, top-right Show Desktop, bottom-left Launchpad, bottom-right Lock; `Meta+Space` Spotlight, `Meta+Ctrl+N` Night Shift, `Meta+Ctrl+D` Do Not Disturb.
- **Spotlight**: app + file search, safe calculator (Enter copies result), URL opening, Google search.
- **macOS-like feel**: weekday in menu-bar clock, overlay scrollbars, natural mouse scrolling, soft macOS-inspired sound theme with login chime.
- **Optional Time Machine**: `~/bin/mac-time-machine` (installed to `~/.local/bin`) makes deduplicated, versioned home snapshots to an external drive, daily via a user systemd timer.
- **Optional Apple-style boot** (`apple-boot-install.sh`, requires root): replaces the Plymouth boot splash with a black Apple-logo + progress bar theme, plays a boot chime via ALSA, and turns the auto-boot GRUB setup into an 8-second dual-boot menu (e.g. Windows + Cutefish) with a matching minimal theme.
- **Missing app icons**: Clock, Overview, Preview, qcomicbook.
- **Optional Oasis browser**: PyQt6 unified-toolbar browser with pill URL bar, compact tabs, bookmarks bar + manager (Ctrl+Shift+O), launcher icon, Launchpad order and Dock pin (`install.sh` installs it by default; `--without-browser` skips it).

Duplicate apps are **hidden**, not uninstalled. Removing symlinks from `/Applications` can be undone by Cutefish; the `NoDisplay` overrides are the durable part.

## Repo contents

```text
cutefish-mac-setup.sh   # main apply/revert script
install.sh              # copies bundled assets, then applies the setup
apple-boot-install.sh   # optional root installer for Apple-style boot + dual-boot GRUB
bundle.sh               # builds a transferable tar.gz
assets/                 # themes, icons, cursor, wallpapers, fonts, helpers, boot assets
README.md               # this file
```

Bundled assets:

- `WhiteSur-Dark` GTK theme
- `WhiteSur-dark` icon theme
- `macOS Cursor Set`
- Inter fonts
- Wallpapers: `Desert 6`, `Mojave Day`, `Color Burst 1`
- `cutefish-spotlight` helper
- `mac-control-toggle`, `mac-sound-generator`, `mac-time-machine` helpers
- `mac-startup-chime.desktop` autostart entry
- `assets/apple-boot/` Plymouth splash, GRUB theme, boot chime WAV and asset generator
- `assets/browser/` Oasis Python prototype, Qt 6 C++ version, native `cutefish-toolkit` + `cutefish-webkit` skeleton, `.desktop`, icon and [README](assets/browser/README.md)

## Use on a Linux tablet running Cutefish

1. Copy this repo to the tablet (clone or extract the tarball from `bundle.sh`).
2. Open a terminal in the repo directory.
3. Run:

   ```bash
   ./install.sh
   ```

4. Log out and back in once.

`install.sh` copies assets into your `$HOME` and then runs:

```bash
./cutefish-mac-setup.sh --apply
```

A timestamped backup is written to:

```text
~/.config/cutefish-setup-backups/<timestamp>/
```

## Apply without copying assets

If the tablet already has the themes/cursor/fonts installed:

```bash
./cutefish-mac-setup.sh --apply
```

## Revert

Restore from the newest backup made on that machine:

```bash
./cutefish-mac-setup.sh --revert
```

Or restore from a specific backup:

```bash
./cutefish-mac-setup.sh --revert /path/to/backup
```

## Oasis browser (optional)

`install.sh` installs `~/.local/bin/oasis` (PyQt6), the
`oasis.desktop` launcher, an SVG oasis icon, and pins it to the
Dock/Launchpad. Pass `--without-browser` to skip it, or
`./cutefish-mac-setup.sh --with-browser` to enable it separately.

Requires Python Qt WebEngine bindings: `sudo apt install python3-pyqt6.qtwebengine`
(or `pip install PySide6 PySide6-Addons`; the script supports both).

Also included under `assets/browser/`:

- `oasis.cpp` + `CMakeLists.txt` — C++/Qt 6 version (needs `qt6-base-dev qt6-webengine-dev`).
- `native/` — compile-tested C++ skeleton using the real WebKit-based
  `cutefish-webkit` + `cutefish-toolkit` (Skia/DMA-BUF), for a true first-party
  Cutefish browser.

See [assets/browser/README.md](assets/browser/README.md) for the architecture
fact-check and build instructions.

## Apple-style boot splash + dual-boot GRUB menu (optional, requires sudo)

This changes system boot files (`/usr/share/plymouth/themes`, `/etc/plymouth`, `/etc/default/grub.d`, `/boot/grub`, `/etc/systemd/system`), backs them up to `/root/apple-boot-backup-<timestamp>/`, rebuilds the initramfs and GRUB config, and disables the login chime so it doesn't play twice:

```bash
cd ~/cutefish-mac-setup
sudo ./apple-boot-install.sh
```

Then reboot. You'll get a black Apple-logo boot splash with a thin progress bar, an F♯-major boot chime over ALSA, and an 8-second GRUB menu with Windows and Cutefish entries.

To revert:

```bash
sudo ./apple-boot-install.sh --uninstall
```

## Build a transfer tarball

From the parent directory of this repo:

```bash
cd ..
./cutefish-mac-setup/bundle.sh
```

This creates:

```text
cutefish-mac-setup.tar.gz
cutefish-mac-setup.tar.gz.sha256
```

On the tablet:

```bash
tar -xzf cutefish-mac-setup.tar.gz -C ~
cd ~/cutefish-mac-setup
./install.sh
```

## Prerequisites

- Cutefish desktop on Linux.
- The apps in the pinned list installed if you want all dock icons to resolve (missing ones are skipped).
- About 90 MB free for the bundled assets.

The script warns but continues if optional assets are missing.

## Push to GitHub

This local repo was prepared without GitHub CLI configured. To publish it from your own machine:

```bash
git remote add origin git@github.com:<your-user>/cutefish-mac-setup.git
git branch -M main
git push -u origin main
```

If you prefer HTTPS, use:

```bash
git remote add origin https://github.com/<your-user>/cutefish-mac-setup.git
```

## Notes

- No license file has been added yet, so the repo is “all rights reserved” by default. Add one before publishing if you want others to reuse it.
- Commit author is set locally to a placeholder (`skoote <skoote@users.noreply.github.com>`). Adjust before pushing if needed:

  ```bash
  git config user.name "Your Name"
  git config user.email "you@github.com"
  git commit --amend --reset-author
  ```
