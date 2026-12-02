# Troubleshooting

Failure modes the tools themselves report, and what each one means. For getting data back, see
[Recovery](Recovery).

## feathery

- `repository not found: <path> (set FEATHERYONE_REPO)`: the data root has no capture list. Set
  `FEATHERYONE_REPO` to the data root (or clone) or create `~/.config/featheryone/capture.list`.
- `another FeatheryOne backup is already running; this run was skipped`: a backup holds the lock
  (`~/.local/state/featheryone/backup.lock`). A manual `backup` or `home-backup` waits; `auto`
  simply returns.
- `backup disk: FAILED: disk not mounted` or `server off the tailnet`: expected behaviour, not an
  error; the next hourly run retries. A `sha256 mismatch` line means the copy on that destination
  is not trustworthy; the next run replaces it.
- status says `snapshots: the list in /run/featheryone/snapshots.json is missing or older than 10
  min`: start `featheryone-snapshot-status.service` (it refreshes the file) or check the snapshot
  tool with `sudo featheryone-snapshot list`.
- `capture` prints `POSSIBLE SECRET` lines: nothing was copied for those files. Review them and,
  if they are clean, list them in `~/.config/featheryone/secret-allow`.

## featheryone-snapshot

- `the root is not btrfs; nothing to do`: snapshots need a btrfs root.
- `create …: timeshift did not answer in 180 s`: Timeshift was busy; the tool already retried once.
  Check `systemctl status timeshift` and the log at `/var/log/featheryone-snapshot.log`.
- `path too broad or relative`: `restore-path` refuses top directories like `/usr` or `/etc` as a
  whole. Restore a deeper path, or use Timeshift's full restore.
- After `restore-path --yes` on `/usr/local` or `/usr/lib`, `ldconfig` already ran; if a program
  still misbehaves, log out and back in.

## Colours

- The palette did not change after a wallpaper change: either
  [palette.mode](Configuration) is `fixed` (`wallpaper-sync` says so), or the wallpaper has no
  usable frame (the derivation prints "Only blank frames …; palette unchanged"). Try another
  wallpaper.
- `sem quadro da paleta ainda` (no palette frame yet): switch the wallpaper once so a frame
  gets captured, then preview again.
- The Nexus page is missing after a shell update: the `featheryone-nexus-install.service` unit
  runs once per boot; `systemctl --user start featheryone-nexus-install.service` or run the tool
  by hand. If it refuses with "update still pending", reboot first, as it says.
- `The Nexus registries changed upstream and the patch does not apply cleanly`: redo
  `nexus-registry.patch` against the current registries. Nothing was changed.

## Game monitor and replay

- The replay did not start with the game: the window was probably not recognised as a game (a
  launcher, an unmapped window, or a Steam app id on the non-game list). `journalctl --user -u
  hypr-game-monitor` shows what it routed. Games launched through the core's launchers always
  carry `HYPR_GAME=1`.
- The replay stopped 20 seconds after alt-tabbing out: that is the stop grace; bring the game
  window back to keep it recording.
- `mic-toggle` says `The microphone did not change at all`: PipeWire confirmed the sources but the
  mute did not stick; check `pw-dump` and whether another tool unmutes them.

## Phone and link service

- `featheryone-link check` fails: it prints exactly what is wrong (tailscale IPs changed versus
  the socket unit, missing tool, wrong permissions on `devices.json`). After changing your
  tailnet, re-run `mobile/link/install.sh`.
- The app says "not paired" or "forbidden": pair again (`featheryone-link pair`), or check the
  device's scopes with `featheryone-link scopes <id>`.
- The pairing code expired: codes last two minutes; ask for a new one.
- `rate_limited`: too many requests; the app retries by itself.
- `Unknown host`: the app is not reaching the PC over the tailnet address (check the Tailscale
  state on both sides).

## Core

- `systemctl --user status featheryd.service` is dead: `journalctl --user -u featheryd.service -b`
  shows why; the most common causes are a manifest the parser rejects (the daemon keeps the
  previous one and logs the error; `feathery manifest check` finds the line) or a missing
  `XDG_RUNTIME_DIR`.
- `feathery doctor` (the core binary at `/usr/local/libexec/featheryone/feathery`) checks the
  whole installation: binary ownership, the root config, the root socket, the manifest and the
  game state, and prints a fix for each problem it finds.
- The root service refuses everything with an invalid config message: `/etc/featheryone/root.toml`
  is missing or wrong; re-run the core installer.
- `shadow: would …` answers from `feathery root boot.next-windows` and friends: not an error.
  The root service is in shadow mode; see
  [Core safety and authorisation](Core-safety-and-authorisation).

## Build

- `component(s) outside the lock`: a name that is not in `versions.lock`.
- `verify` errors: `clone at … ≠ lock …` (the clone moved; `lock-refresh` to accept it, or
  checkout the pinned commit), `local change WITHOUT a patch file` (the clone has edits nobody
  declared; make a patch or reset them), `patch … not applied in the clone`, or a failed install
  check (the version on disk is not the one the lock built).
- `could not take the pre-build snapshot: nothing was installed`: the snapshot tool failed; look
  at its log before retrying.
