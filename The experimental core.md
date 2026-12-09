# The experimental core

`core/` is a Rust workspace that collects the small scripts, units, watchers and hooks of the
desktop into one daemon, one root service and a manifest of the desired state. It is still
experimental. It installs in **shadow mode**: it watches the same inputs as the scripts, decides
what it would do and records whether that matches what the scripts did, without acting. A separate
step, `core/switch.sh`, turns on **active mode**, where the core does the work and the pieces it
replaces are archived. That step is reversible with one command.

A few parts have nothing older to compare with, so they act in both modes: the monitor layout and
the stream audio bus (below).

## The crates

- `featheryone`: the library. Manifest parser, status JSON, notification model, shadow history,
  the protocol, root actions, game rules, monitor roles, firmware state, logging to the journal.
- `featheryone-root`: the privileged side: a fixed set of root actions behind a socket and the boot
  steps. See [Core safety and authorisation](Core-safety-and-authorisation).
- `featheryone-session`: the session helpers: games and the replay buffer, notification sounds, the
  tray, the COSMIC app bridge, Bluetooth pairing, and the shortcuts (`mic-toggle`,
  `hypr-peek-desktop`, `hypr-window-audio`, `swappy-screenshot`, `workspace-cycle`,
  `game-mode-hook`, `glass`, `hdr-toggle`).
- `featheryone-health`: the PC health check (disks, SMART, btrfs, NTFS volumes, GPU, failed units,
  journal, crashes, firmware), the safe fixes and the report read by `feathery doctor` and the phone.
- `featheryone-integrity`: the integrity rules of the manifest (symlinks, copied files, patches,
  injections, a browser CDM copy, theme files, icon reloads, JSON pruning), checked on events and
  put back when they drift, plus a daily read-only check of every rule and `rpm -V` over the
  packages listed in `[integrity] rpm_verify`.
- `featheryone-dualboot`: the Linux/Windows switch and the state that goes with it (`os-switch`,
  `os-switch-sync`, `discord-vc`), plus the Node inspector injection used by the launchers.
- `featheryone-stream`: the stream audio bus.
- `featheryone-panel`: the server for the [tablet panel](Tablet-panel).
- `featheryd`: the daemon and the client tools. One binary, installed at
  `/usr/local/libexec/featheryone/featheryd`, with a `feathery` symlink next to it. The name it is
  called with decides what runs: `featheryd` is the daemon (`featheryd root` the root service,
  `featheryd root boot` the boot steps), `feathery` is the CLI, a session tool name runs that tool,
  and any other name is a launcher from the manifest.

## The units

- `featheryd.service` (user): the daemon, started with the graphical session.
- `featheryd-root.socket` and `featheryd-root.service` (system): the root service, started by the
  socket on first call, exiting on its own when idle.
- `featheryd-boot.service` (system): the boot steps, before the login screen. Two steps today:
  `login.default-session` preselects the Hyprland session in the login greeter, and `firmware`
  checks what the BIOS delivered on this boot (below). A failing step is logged and does not block
  the boot or the other steps.

All three run without `--active` until the switch.

## What the daemon watches

It is a single-threaded event loop. Idle, it does not wake up.

- The manifest at `~/.config/featheryone/manifest.toml`, reloaded on every change. A new valid
  version replaces the current one; an invalid one is refused and the current one stays.
- The status sources (backup state, the desktop auto-update list, `settings.json`,
  `/run/featheryone/snapshots.json`): it builds its own status JSON and compares it with the Python
  `feathery status --json`.
- Notifications on the session D-Bus: whether each one would have been queued (a game is open) or
  shown, and with which urgency.
- The game unit (by default `gsr-replay.service`) and the Hyprland event socket: game windows, the
  launchers seen in the process chain, and the game decisions of the old game monitor.
- The tray, the integrity rules (inotify on each rule's files), the health round (every 6 hours and
  on events), and the units of the old root helpers.

In shadow mode every comparison goes to `~/.local/state/featheryone/shadow.json` as clean, a
difference (with the detail) or undetermined, with a 30-day history.

```bash
/usr/local/libexec/featheryone/feathery shadow report
```

The report prints the history, today's counts, the streak of full days without a difference, and
whether the switch criterion is met: three clean days in a row.

## Parts that act in both modes

- **Monitor layout.** On every monitor added or removed, the daemon picks the main and the top
  monitor by model (`[monitors]` in the manifest; when empty, the main one is the monitor with the
  highest refresh rate), ignoring transient virtual outputs (`FALLBACK`/`HEADLESS`), and writes
  `~/.config/hypr/monitors.lua` with each monitor's best mode (native resolution at the highest
  refresh rate). Hyprland is reloaded only when a role or a mode changes; when it does, Waywallen
  reconnects at the final resolution (keeping its paused state during game mode) and workspaces 1
  and 2 are placed on the main and secondary monitors. A monitor that is turned off does not move
  the roles. `hyprland.lua` has to load that file.
- **Stream audio bus.** A virtual source `feathery_stream` (declared in
  `~/.config/pipewire/pipewire.conf.d/60-feathery-stream.conf`, with a WirePlumber rule in
  `61-feathery-stream.conf`). The apps chosen for a screen share get a second set of links into the
  bus, next to their normal path to the speakers, so nothing is rerouted and local listening gets
  no extra latency. Voice and soundboard apps (`[stream] exclude`, plus the `phone`,
  `communication`, `notification` and `event` roles) never go in. Browsers that capture "system
  audio" (`[stream] system_capture`) are pointed at the bus instead.

```bash
feathery stream            # what goes into a share now
feathery stream exclude APP
feathery stream include APP
feathery stream reset APP
feathery stream test       # silent self-test of the bus
```

## The switch

```bash
core/switch.sh            # turn on active mode
core/switch.sh --status   # done or not, and since when
core/switch.sh --undo     # put everything back
core/switch.sh --reapply  # restore active mode after a core/install.sh
```

The switch refuses to run while a game or the replay is running, or while `feathery doctor` reports
errors. Then it:

- archives the user units it replaces (when they exist) and disables them;
- replaces the session tool names in `~/.local/bin` (`mic-toggle`, `hypr-peek-desktop`,
  `hypr-window-audio`, `swappy-screenshot`, `gsr-replay`, `gsr-replay-saved`, `os-switch`,
  `os-switch-sync`, `discord-vc`, `pc-health`, `hypr-monitor`, `workspace-cycle`,
  `game-mode-hook`, `glass`, `hdr-toggle`) with links to the single binary, keeping what was there;
- points the D-Bus activation of `org.kde.StatusNotifierWatcher`,
  `org.freedesktop.FileManager1` and `com.system76.CosmicSettingsDaemon` at `featheryd.service`;
- moves the NTFS repair out of the mount units (the daemon watches the mounts and asks the root
  service);
- adds `--active` to the three units and restarts the daemon. If it does not come up, the switch
  undoes itself.

Everything it moved goes to `~/.local/share/featheryone/troca/`. The tray, the COSMIC bridge and
Bluetooth pairing move to the core at the next login, because the old pieces still hold those
D-Bus names until then. The snapshots, updates, palette and link service keep running on the
current tools after the switch.

## Firmware check at boot

A power loss can reset the BIOS without anyone noticing. On every boot the `firmware` step reads
the memory speed, Resizable BAR, Secure Boot, the boot order and the board clock, compares them
with what it learned as normal and writes `/var/lib/featheryone/firmware.json`. In active mode it
fixes the boot order on the spot. The rest can only be detected: the session health check reads
the file and sends a warning with the steps to fix it, and a clock that went back in time suggests
replacing the board battery. After changing the BIOS on purpose, accept the new state:

```bash
/usr/local/libexec/featheryone/feathery root firmware.accept
```

## The core CLI

The binary called as `feathery`:

- `status [--json] [--only parts]`, `doctor`, `log`, `notify`
- `launch NAME [args]`: start an app as the manifest defines it
- `manifest check [file]`, `shadow report`
- `root ...`: see [Core safety and authorisation](Core-safety-and-authorisation)
- `integrity check` (run the rules, each finding with the command that fixes it) and
  `integrity capture` (write the `.patch` files from the current diff of a patched repository)
- `stream ...` (above)
- `monitor main|top`: the connector currently in that role (also reachable as `hypr-monitor`)

Logs go to the journal under the identifier `featheryd`, with `FEATHERY_MODULE` and
`FEATHERY_EVENT` fields; `feathery log` filters them.

## Launchers

`[[launcher]]` entries in the manifest replace small wrapper scripts. Each behaviour is a field:
`exec` or `exec_from_args`, `args`, `env`, `env_default`, `env_append`, `unset`, `via` (apply this
launcher's environment and continue to another one), `inhibit_idle` (hold the screen saver inhibit
while the app runs), `detach`, `start_first` (start the app clean before handing it arguments),
`no_new_privs` (run in its own systemd unit), `if_missing` (the error shown when the program is not
there) and `inspect_inject`.

`inspect_inject` is for Electron apps that load a remote site: the launcher starts the app with
`--inspect` on a random loopback port and injects a local script through the Node inspector, so
styling and layout fixes survive the app's own updates without touching the AppImage.

`[[launcher.route]]` sends links for given hosts to a launcher, with path patterns and validated
variables.

## Install

`core/install.sh` runs the workspace tests and the link service's tests, builds, checks the
manifest, then installs the binary, the user unit, the stream bus configuration, the manifest (a
first install copies the repository's `manifest.toml`; an existing file is never overwritten), the
root service units and `/etc/featheryone/root.toml`. It keeps the mode the switch left
(`switch.sh --reapply`). It verifies that the daemon came up and that the root service answers a
ping and a boot status check, and rolls back when either fails. Inside a Hyprland session it also
builds the [liquid glass](Liquid-glass) plugin and runs `glass apply`. It needs passwordless sudo
for its install steps, so run `sudo -v` first. `--uninstall` removes everything but keeps the
manifest.
