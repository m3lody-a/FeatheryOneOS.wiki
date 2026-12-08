# FeatheryOne

FeatheryOne is one person's Linux desktop, put together as one system. The base is Nobara 44 (a
Fedora-based distribution) running Hyprland, with the Caelestia shell and Waywallen wallpapers. The
colours of the current wallpaper reach the bar, the terminal, GTK and Qt apps, Steam and Discord
through one shared colour scheme.

This repository holds the pieces that keep that desktop running:

- snapshots and backups (Timeshift snapshots, a versioned mirror of configuration files, external
  archives, restic for home data)
- a reproducible build of Hyprland, Quickshell and friends from a lock file
- a colour settings page inside the shell, with an optional [liquid glass](Liquid-glass)
  transparency
- a small Android app that checks on and controls the PC over a tailnet
- a [tablet panel](Tablet-panel): an old Android tablet next to the PC, over USB or Wi-Fi
- an experimental core in Rust that first runs in shadow mode (it decides and logs, without
  acting) and can then be switched on to take over from the scripts

## Honest scope

This was made for one machine. It is published because it may be useful to read or borrow from. If
you want to run it, expect to adapt paths, monitor names, unit names and tool choices to your own
system. Parts of it assume Nobara, btrfs, Timeshift, systemd and the Caelestia shell.
[The experimental core](The-experimental-core) installs in shadow mode and is compared against the
scripts it replaces; `core/switch.sh` hands it the work, and `core/switch.sh --undo` gives it back.
The tablet panel needs the core in active mode.

## Where to start

- [[Requirements and install]]: what you need and what `install.sh` does.
- [[Configuration]]: the config files under `~/.config/featheryone`.
- [[The feathery CLI]]: mirror, backups, settings and palette from the terminal.
- [[Snapshots and backups]]: what gets saved, where, and when.
- [[Recovery]]: how to go back when something breaks.

## Layout of the repository

- `desktop/`: user tools (`bin`, `sbin`, the Nexus page and patch under `nexus`, systemd units,
  the dnf hook, branding, the game monitor).
- `build/`: `build.py`, `versions.lock` and the source patches.
- `core/`: the Rust workspace (crates `featheryone`, `featheryone-root`, `featheryone-session`,
  `featheryone-health`, `featheryone-integrity`, `featheryone-dualboot`, `featheryone-stream`,
  `featheryone-panel`, `featheryd`), its systemd units, the manifest, `switch.sh`,
  `glass-build.sh` and the PipeWire configuration of the stream bus.
- `mobile/link/`: the PC-side service for the Android app.
- `mobile/windows/`: the Windows-side service for the dual boot.
- `mobile/android/`: the Android app.
- `mobile/panel/`: the tablet panel app.
- `install.sh`: installs the desktop tools for the current user.

The code that is mine is under the PolyForm Strict license, see `LICENSE.md`. Files that come from
other projects keep their own licenses, listed in `THIRD_PARTY_NOTICES.md`.
