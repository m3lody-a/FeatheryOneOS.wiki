# Architecture

How the pieces fit together. Everything here is visible in the code; nothing on this page is a
plan.

## Event-driven, files as contracts

Nothing polls in a loop. The pieces are started by events (systemd path units, timers, sockets,
dnf hooks) and talk to each other through small files:

- `~/.local/state/caelestia/scheme.json` is the applied palette. The colour derivation writes it;
  the shell and the per-app theme scripts read it.
- `~/.config/featheryone/settings.json` is the FeatheryOne settings. Only `feathery settings` and
  `feathery palette apply` write it, always validated and swapped atomically. A missing file
  means "all defaults".
- `~/.config/featheryone/capture.list` says what enters the mirror;
  `~/.config/featheryone/backup-private.list` says what the backup adds to it. The mirror
  (`private/mirror/` in the [data root](Configuration)) and the manifests
  (`private/manifests/`) are the state of the system as data.
- `/run/featheryone/snapshots.json` is the snapshot list, refreshed by a system unit and read by
  the status, the phone and the core.
- `~/.local/state/featheryone/*.json` (backup, home backup, capture, shadow history, the
  notification queue) is the shared state of the desktop tools.
- `~/.config/featheryone/manifest.toml` is the desired state for the core: launchers, integrity
  rules, monitor models, the stream bus and the tablet panel.
- `/var/lib/featheryone/firmware.json` is what the boot step measured in the BIOS; the session
  health check only reads it.

## The main flows

- Wallpaper change: Waywallen config changes, the shell's path unit starts `wallpaper-sync`, it
  runs `caelestia-scheme-from-waywallen`, the palette lands in `scheme.json` and every app follows.
- Package change: dnf runs the actions hook, `featheryone-snapshot dnf-hook` takes a `pre-dnf`
  snapshot.
- Hourly: `featheryone-backup.timer` starts `feathery auto`, which captures, archives and runs
  restic when due.
- Games: `hypr-game-monitor` watches the Hyprland socket, starts and stops the replay unit and
  flushes the notification queue on stop. After the core switch, `featheryd` makes the same
  decisions from its own Hyprland connection.
- Game mode: Caelestia's game mode calls `game-mode-hook on|off`, which pauses or resumes Waywallen
  over D-Bus and turns the [liquid glass](Liquid-glass) off and back on.
- Monitors: `featheryd` hears a monitor being added or removed, picks the main and top monitor by
  model and rewrites `~/.config/hypr/monitors.lua`, reloading Hyprland only when something changed.
- Tablet: `featheryd` follows the ADB device list; a tablet with the panel app gets an
  `adb reverse`, a token and the app started. Its requests reach `featheryd` over USB or the local
  network, and the clip, file and system routes are forwarded to the link service over a local
  socket. See [Tablet panel](Tablet-panel).
- Phone: the socket unit wakes `featheryone-link`, which reads the same files and runs the same
  fixed commands as the desktop, through the tailnet only.
- Updates: the check runs `nobara-sync` in a fixed system unit allowed by polkit and writes
  `/var/lib/featheryone/system-updates.json`; the update requested from the phone runs
  `nobara-sync cli --all` the same way.
- Build: `build.py --install` takes a `pre-build` snapshot, then builds each locked component into
  `/usr/local` and verifies it.

## Decisions worth knowing

**The system is the source of truth.** Files stay where they live; the data root keeps copies. The
mirror is not symlinks and not a checkout of your home: several tools write files by replacing
them, which silently turns a symlink into a plain file, and root files need owner and mode, which
symlinks do not carry.

**A plain data root, or a clone.** The data root (`FEATHERYONE_REPO`, default
`~/.local/share/featheryone/system`) is a data directory. Pointing it at a git clone of this
repository adds the git status line to `feathery status`; inside a clone, `private/` is
gitignored, so the mirror (which contains user names, host names and machine details) never
reaches git.

**Timeshift only for the root.** Daily and weekly snapshots come from Timeshift's own schedule.
The tool's own snapshots are tagged `O` (never deleted by Timeshift's own checks), so pruning by
kind is done by `featheryone-snapshot` itself. The home subvolume is not snapshotted; the game
library would hold too much space.

**Backups as one .tar.zst.** The external disk is NTFS, which does not store owner and mode in a
useful way. One archive with a sha256 sidecar can be verified and carried anywhere; 30 generations
are kept per destination.

**Home data with restic.** Documents, videos and photos change differently and add up to tens of
gigabytes. restic keeps versions without duplication, encrypts (the server is another machine)
and verifies integrity; the full set goes to the disk, a smaller set to the server.

**Build from a lock.** `versions.lock` and the patch files decide what gets built; the clones are
caches. Building happens in a clean worktree, so a change that only exists loose in a clone
appears in `verify` instead of disappearing in a checkout.

**One daemon, earned in shadow mode.** The desktop started as small scripts supervised by
systemd. The core collects the same behaviour in one daemon and one binary, but it first runs in
shadow mode and is compared with the scripts. `core/switch.sh` hands it the work and keeps the old
pieces archived, so `--undo` brings them back. Snapshots, updates, the palette and the link service
are still the scripts after the switch.

**One severity scale, script to phone.** Five levels: `info`, `success`, `warning`, `error`,
`critical`. On the PC, `featheryone-notify` maps them to urgency and icon and holds `info` and
`success` while a game is open. The phone service reports the same levels, and the core judges its
own notification decisions against them.

**Updates through nobara-sync itself.** Nobara 44 prepares the system core for the next boot and
installs the rest immediately, with automatic recovery; reimplementing that with dnf would break
on the next updater version. The package check runs `nobara-sync check-updates` in a fixed root
unit started through polkit; the phone only asks for it.

**Rust where a process stays open, or where a key press waits.** `hypr-game-monitor` became Rust
because it runs for the whole session reading the Hyprland event stream, and the Python version
spawned a `hyprctl` per new window. The session shortcuts (`mic-toggle`, `workspace-cycle` and the
rest) moved into the core binary so a key press does not wait for an interpreter to start. The
link service stays Python: it starts on demand, exits when idle, and a rewrite would not pay for
itself. `feathery` (mirror, backups, settings) stays Python.

**The tablet panel lives in the daemon.** The panel server, the ADB watch and the live sources
(PC stats, media, volumes) are part of `featheryd` instead of a new service. The costly sources
only run while a tablet is asking, and the routes that already exist in the link service are
forwarded to it instead of being written twice.
