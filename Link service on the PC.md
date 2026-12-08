# Link service on the PC

`mobile/link/` is the PC half of the phone app: `featheryone-link`, a small HTTP service in
Python using only the standard library. systemd starts it when the phone knocks on the socket and
it exits after a minute of idleness, so nothing stays resident.

## Model

- It runs as your user, never as root, and never calls `sudo`. The few things that need root are
  separate system units, each allowed by one polkit rule.
- It listens only on the tailnet: the socket unit binds the Tailscale addresses of the PC (port
  47800). A peer outside the tailnet, or a device belonging to another Tailscale user, is refused.
  Requests with a browser `Origin` header are refused as well.
- The same socket unit also listens on a local Unix socket, `$XDG_RUNTIME_DIR/featheryone-link.sock`
  (mode 0600). That is how the [tablet panel](Tablet-panel) reaches the service: `featheryd`
  forwards the panel's `/v1/link/...` requests there. See below.
- Every route has a scope: `read`, `control`, `power`, `files.read`, `files.write`. A paired device
  carries a subset of these.
- Actions that change the machine follow a two-step confirm: `prepare` returns a summary and a
  nonce valid for 30 seconds, `execute` consumes the nonce. Rate limits apply per device, and
  actions are limited hardest.
- No route runs a command from the network. Each route calls fixed programs with validated
  arguments, without a shell.

## Install

```bash
cd mobile/link
./install.sh                 # user part: service, CLI wrapper, socket unit
sudo ./install-system.sh "$USER"   # root part: helper units, polkit rule, dnf hook
```

The user install copies the package to `~/.local/share/featheryone/link/`, writes
`~/.local/bin/featheryone-link` and the units `featheryone-link.service` and
`featheryone-link.socket` (listening on the tailnet IPs and on the local socket). It needs Tailscale connected. The system
install copies six small root scripts to `/usr/local/libexec/featheryone/` and their units to
`/etc/systemd/system/` (bootnext set and clear, snapshot export, snapshot create, update, update
check, update revalidate, plus one restart unit per service), installs the polkit rule
`/etc/polkit-1/rules.d/60-featheryone-mobile.rules` and a dnf actions hook for update
revalidation. `--uninstall` and `--purge` remove it, with or without the paired devices.

## Pairing and devices

```bash
featheryone-link pair        # prints a six-digit code, valid for 2 minutes
featheryone-link devices     # id, name, node, scopes, paired date, last seen
featheryone-link scopes <id> [+files.write|-power]
featheryone-link revoke <id>
featheryone-link auto-pair [on|off]
featheryone-link check       # tailscale IPs, unit, tools, file permissions
```

Paired devices live in `~/.config/featheryone/mobile/devices.json` (private permissions, checked
by `check`). Auto-pairing is on by default for Android and only for devices of the same tailnet
owner; the option and its OS list live in `~/.config/featheryone/mobile/link.json`.

## The API, briefly

`GET /v1/ping`, pairing routes, and then, per scope:

- status: `GET /v1/status` collects everything the Home screen shows: connection and OS, the
  applied theme and colours, audio, replay, shell and waywallen state, the game window, CPU and
  memory, disks, backup health (read from `feathery status --json`), and the problems recorded by
  the pc-health tool under `~/.local/state/pc-health/`.
- audio: volume, mute, output and microphone (mic through `mic-toggle`).
- session: lock.
- replay: state and save.
- appearance: wallpaper list, preview and apply (from the Waywallen database), theme light/dark
  and palette mode (written through `feathery palette apply`, so the change follows the normal
  chain).
- power actions: `poweroff`, `reboot`, `windows`. The Windows switch runs the same scripts the
  desktop uses: sync the OS switch state, save the Discord call state, set the next boot to the
  Windows Boot Manager through the `featheryone-bootnext-windows.service` unit, then reboot
  through logind; if the reboot is refused, the bootnext entry is cleared again.
- system: status, snapshots (from `/run/featheryone/snapshots.json`, written by
  `featheryone-snapshot-status.service`), versions, update state and actions, service restarts,
  manual snapshot. The update runs `nobara-sync` through the fixed system unit; the update check
  writes `/var/lib/featheryone/system-updates.json`.
- clips: list, thumbnails, stream, export, trash, confirmed delete, frame strip, and a trim editor
  (ffmpeg with VAAPI when available). `GET /v1/clips/{id}/preview` (scope `files.read`) returns a
  light preview for the tablet's clip editor: 480p at 30 fps, H.264 baseline, every audio track
  mixed into one AAC track, encoded on the GPU through VAAPI when available. It is made once per
  clip and cached.
- files: roots (mounted volumes under `/run/media`, plus the Windows C: drive when mounted at
  `/mnt/windows`), list, search, stat, thumbnails, content with range support, recent, upload,
  mkdir, rename, copy, move, trash; long operations are tasks with progress.

## The local socket

Connections on `featheryone-link.sock` come from the PC itself. The service checks the peer's uid
with `SO_PEERCRED` and refuses another user. A local caller needs no pairing and gets every scope,
but it cannot pair devices, a request with an `Origin` header is refused (so no web page can use
this path), and it has its own rate limits: 20 requests per second (burst 40), and 2 actions per
second.

## Dual boot

When `windows_dir` is set in `link.json` (a folder on the mounted Windows drive),
`featheryone-link windows-export` writes the paired devices there, so the
[Windows service](Windows-service-and-dual-boot) can authenticate the same phones, and
`switch-windows` performs the switch to Windows in a transient unit.
