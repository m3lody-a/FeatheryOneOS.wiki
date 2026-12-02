# Files on your system

Where everything lives, for restoring, cleaning up or understanding a message. Paths with `~` are
your user's; the rest need root.

## ~/.local/bin (installed by the installers)

| File | From | What it is |
|---|---|---|
| `feathery` | `desktop/bin` | the main CLI |
| `wallpaper-sync` | `desktop/bin` | palette regeneration entry point |
| `caelestia-scheme-from-waywallen` | `desktop/bin` | wallpaper to palette derivation |
| `featheryone-notify` | `desktop/bin` | notification wrapper |
| `mic-toggle` | `desktop/bin` | microphone mute with feedback |
| `featheryone-nexus-install` | `desktop/bin` | Nexus page integrator |
| `hypr-game-monitor` | `desktop/game-monitor` | game/replay watcher |
| `featheryone-link` | `mobile/link` | PC service CLI for the phone app |

## ~/.local/share/featheryone

- `system/`: the default [data root](Configuration) (`FEATHERYONE_REPO`): the mirror under
  `private/mirror/` and the manifests under `private/manifests/`. Point `FEATHERYONE_REPO` at a
  clone to relocate it.
- `nexus/`: `FeatheryColours.qml` and `nexus-registry.patch`, installed by `install.sh` for the
  Nexus integrator.
- `branding/`: logos and banner.
- `link/`: the phone service package (installed by `mobile/link/install.sh`).

## ~/.config/featheryone

- `local.json`: backup destinations (`disk_mount`, `server`, `server_home`).
- `settings.json`: the settings, written only by the CLI.
- `capture.list`, `backup-private.list`: what the mirror and the archive keep.
- `secret-patterns`, `secret-allow`: tuning for the secret scan during capture.
- `restic-password`: the restic password.
- `manifest.toml`: the core's launchers and options.
- `mobile/`: `devices.json` (paired phones) and `link.json` (phone service options, among them
  `windows_dir` for the dual boot).

## ~/.local/state/featheryone

- `backup.json`, `home-backup.json`: last result per backup destination.
- `capture.json`: the last capture.
- `shadow.json`: the core's shadow history.
- `notify-queue`: notifications held back during a game.
- `staging/`: the two newest backup archives.
- `restore-backups/<timestamp>/`: what `feathery restore --yes` replaced.
- `backup.lock`: the backup mutex.

## ~/.config/systemd/user (units)

- `featheryone-backup.service`, `featheryone-backup.timer` (hourly backup check).
- `featheryone-nexus-install.service` (runs once after a shell update).
- `wallpaper-sync.service.d/featheryone.conf` (drop-in: the trigger marker).
- `featheryone-link.service`, `featheryone-link.socket` (phone service, tailnet port 47800).
- `featheryd.service` (the core daemon).

## Outside home

- `/usr/local/bin/featheryone-snapshot`: the snapshot tool (root).
- `/etc/dnf/libdnf5-plugins/actions.d/featheryone-snapshot.actions`: the pre-dnf hook.
- `/usr/local/libexec/featheryone/`: `featheryd` and the `feathery` symlink (the core); the phone
  service helper scripts (`featheryone-bootnext`, `featheryone-snapshot-export`,
  `featheryone-update`, `featheryone-update-check`, `featheryone-update-revalidate`,
  `featheryone-restart`).
- `/etc/systemd/system/`: `featheryd-root.socket`, `featheryd-root.service`,
  `featheryd-boot.service` (core) and the phone helper units
  (`featheryone-bootnext-windows.service`, `featheryone-bootnext-clear.service`,
  `featheryone-snapshot-status.service`, `featheryone-snapshot-mobile.service`,
  `featheryone-update.service`, `featheryone-update-check.service`,
  `featheryone-update-revalidate.service`, `featheryone-restart-*.service`).
- `/etc/featheryone/root.toml`: the uid authorized on the root socket.
- `/etc/polkit-1/rules.d/60-featheryone-mobile.rules`: the phone service's fixed units.
- `/etc/dnf/libdnf5-plugins/actions.d/featheryone-update-revalidate.actions`: update
  revalidation hook.
- `/run/featheryone/root.sock` (the root socket), `/run/featheryone/snapshots.json` (the snapshot
  list), `/var/lib/featheryone/system-updates.json` (the update state).
- `/var/log/featheryone-snapshot.log`.
- The daemon socket: `$XDG_RUNTIME_DIR/featheryone/featheryd.sock`.

## Read but not owned by this repo

- `~/.config/waywallen/config.toml`, `~/.local/share/waywallen/waywallen-v2.db` (wallpaper
  state), `~/.local/state/caelestia/scheme.json` (the applied palette),
  `~/.config/quickshell/caelestia/` (the shell clone that hosts the Nexus page),
  `~/.config/gsr-replay/replay.conf` (replay buffer settings),
  `~/.local/state/desktop-auto-update/pending.json` and `~/.local/state/pc-health/problems.json`
  (read by the status and the phone service).
- `~/Videos/Clips` (the clip library shown on the phone).
- On the Windows drive: the service folder set by `windows_dir`, `C:\ProgramData\OsSwitch\featheryone\`
  (the exported device list) and `C:\ProgramData\FeatheryOne\` (the service state).
- `/mnt/windows`: where the Windows drive must be mounted to appear in the phone's file roots.
