# The experimental core

`core/` is a Rust workspace that is meant to replace the collection of small scripts with one
daemon and a library of the same behaviours. It is experimental and it is not in charge yet. Say
this plainly: the desktop still runs on the tools in `desktop/` and `mobile/link/`. The core
observes them and logs what it would have done. It does not act. This is called shadow mode, and
everything the installer starts runs in it.

## The crates

- `featheryone`: the library. The manifest parser, the status JSON, the notification model, the
  shadow history, the protocol, the root actions, logging to the journal.
- `featheryone-root`: the privileged service: a fixed set of root actions behind a socket, and the
  boot steps. See [Core safety and authorisation](Core-safety-and-authorisation).
- `featheryone-session`: Rust implementations of the small session tools (mic toggle, the desktop
  peek, window audio, screenshots, the replay buffer, notification sounds, the tray, Bluetooth
  pairing, the file dialog bridge).
- `featheryd`: the daemon and the client tools. One binary, installed at
  `/usr/local/libexec/featheryone/featheryd`, with a `feathery` symlink next to it; how it behaves
  depends on the name it is called with.

## The units

- `featheryd.service` (user): the daemon, started with the graphical session.
- `featheryd-root.socket` and `featheryd-root.service` (system): the root service, started by the
  socket on first call, exiting on its own when idle.
- `featheryd-boot.service` (system): the boot steps, before the login screen. Its one step today
  preselects the Hyprland session in the login greeter; in shadow mode it logs what it would
  write and changes nothing.

## What the daemon does in shadow mode

It watches the same inputs the scripts act on and records whether it would have done the same
thing:

- the manifest at `~/.config/featheryone/manifest.toml` (reloaded on every change; launchers
  defined per name, with environment, routes and idle inhibition);
- the status sources (`~/.local/state/featheryone/backup.json`, `home-backup.json`, the desktop
  auto-update pending list, `~/.config/featheryone/settings.json` and
  `/run/featheryone/snapshots.json`): when one changes, it waits two seconds, builds its own
  status JSON and runs the Python `feathery status --json`, comparing the two;
- notifications on the session D-Bus: for every Notify call it judges whether it would have
  queued it (a game is open) or shown it, and whether the urgency matches the level;
- the game unit (from the manifest, by default `gsr-replay.service`): its active state is the
  core's game state, and state changes near a notification make the comparison "undetermined"
  instead of wrong;
- the tray: StatusNotifier registrations are compared with what the core would host;
- window events from the Hyprland socket: an opened window is compared with the manifest's
  launchers, following the process chain (up to 16 hops) and the environment;
- root activity: when the helper units from the phone service finish (bootnext, service
  restarts), it compares the result with what its own root service would have answered, and
  checks the firmware boot state the same way.

Every comparison is recorded in `~/.local/state/featheryone/shadow.json` as clean, a difference
(with the detail) or undetermined, with a 30-day history and the recent differences capped.

```bash
/usr/local/libexec/featheryone/feathery shadow report
```

This prints the history, today's counts, the number of full days in a row without a difference,
and whether the switch criterion is met: three full clean days. When it is not met, it says so
with the current streak and the criterion. Until then, the core stays in shadow mode.

## The core CLI

The same binary as `feathery` gives the core its own client commands: `launch NAME [args]`
(start an app as the manifest defines it), `notify`, `doctor`, `root …` (see
[Core safety and authorisation](Core-safety-and-authorisation)), `log`, `status`, `shadow report`
and `manifest check [file]`. The session tool implementations are reached by calling the binary
under the matching name (for example `mic-toggle`), which is how they could replace the scripts
without any configuration change. None of this is wired into the session while the core is in
shadow mode.

Logs go to the journal under the identifier `featheryd`, with `FEATHERY_MODULE` and
`FEATHERY_EVENT` fields; `feathery log` filters them.

## Install

`core/install.sh` runs the workspace tests and the link service's tests, builds, checks the
manifest, then installs: the binary, the user unit, the manifest (a first install copies the
repository's `manifest.toml` to `~/.config/featheryone/`; an existing file is never overwritten),
the root service units and `/etc/featheryone/root.toml`. It verifies that the daemon came up and
that the root service answers a ping and a boot status check, and rolls everything back when
either fails. It needs passwordless sudo for its install steps, so run `sudo -v` first;
`--uninstall` removes everything but keeps the manifest.
