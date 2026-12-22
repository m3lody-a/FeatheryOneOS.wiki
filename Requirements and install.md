# Requirements and install

## What the desktop assumes

The tools were written for one machine with these properties. Anything else works only as far as
the code allows it.

- Nobara 44, a Fedora-based distribution, with dnf5 (the snapshot hook uses the dnf5 actions
  plugin directory).
- A btrfs root. `featheryone-snapshot` mounts the top-level subvolume and refuses to run when the
  root filesystem is not btrfs. Timeshift provides the snapshot backend.
- A Hyprland session. Several tools talk to the Hyprland sockets or dispatch through them.
- The Caelestia shell, installed with its CLI through pipx. The colour derivation runs inside the
  pipx caelestia environment.
- Waywallen for wallpapers. The colour tool reads the Waywallen config and its SQLite database.
- PipeWire (`pw-dump`, `wpctl`, `pactl`, `pw-play`) for the audio tools.
- Tailscale, for the phone service and for backups to a server over the tailnet.
- Plain Python 3 and `jq` are checked by `install.sh` before anything is copied.

Optional pieces: `restic` for home backups, `ffmpeg` for the colour derivation and clip handling,
`swappy` and related tools for screenshots, a Windows installation for the dual boot parts.

## Install

```bash
git clone https://github.com/m3lody-a/FeatheryOneOS.git
cd FeatheryOneOS
./install.sh
```

`install.sh` installs the desktop tools for the current user. It copies with `sudo` only the two
things that need root. In detail:

- `desktop/bin/feathery`, `featheryone-nexus-install`, `caelestia-scheme-from-waywallen`,
  `wallpaper-sync`, `featheryone-notify` and `mic-toggle` go to `~/.local/bin`.
- The Nexus page `FeatheryColours.qml` and `nexus-registry.patch` go to
  `~/.local/share/featheryone/nexus/`; the branding files go to `~/.local/share/featheryone/branding/`.
- The user units `featheryone-backup.service`, `featheryone-backup.timer` and
  `featheryone-nexus-install.service` go to `~/.config/systemd/user/`, plus the drop-in
  `wallpaper-sync.service.d/featheryone.conf`.
- With sudo: `desktop/sbin/featheryone-snapshot` to `/usr/local/bin/featheryone-snapshot` and the
  dnf hook to `/etc/dnf/libdnf5-plugins/actions.d/featheryone-snapshot.actions`.
- It enables and starts `featheryone-backup.timer`, and enables
  `featheryone-nexus-install.service` (which runs once after the next login).

`./install.sh --uninstall` removes all of the above and keeps `~/.config/featheryone`.

Before the first backup, set up `~/.config/featheryone/local.json` (see
[Configuration](Configuration)) and create the capture list.

## The sub-installers

Each larger piece has its own installer, none of them run by `install.sh`:

- `mobile/link/install.sh`: the PC service for the phone app. User-level, needs Tailscale
  connected. `mobile/link/install-system.sh` installs its root units and the polkit rule, with
  sudo. See [Link service on the PC](Link-service-on-the-PC).
- `mobile/windows/install.sh`: cross-compiles the Windows service and copies it into the mounted
  Windows drive, together with the Tailscale installer. See
  [Windows service and dual boot](Windows-service-and-dual-boot).
- `desktop/game-monitor/install.sh`: builds the Rust game monitor, installs it to
  `~/.local/bin/hypr-game-monitor` and restarts its user unit, rolling back if the new binary does
  not come up. See [Game monitor](Game-monitor).
- `core/install.sh`: builds and installs the experimental core. Needs cargo and passwordless sudo
  for the install steps (run `sudo -v` first). See [The experimental core](The-experimental-core).

The Android app is built from `mobile/android` with its Gradle wrapper
(`./gradlew :app:assembleDebug`).
