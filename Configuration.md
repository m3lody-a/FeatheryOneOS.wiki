# Configuration

Everything the tools read lives under `~/.config/featheryone/`. Missing files mean defaults, and
the defaults describe the behaviour the desktop already had.

## FEATHERYONE_REPO: the data root

The feathery CLI and the core resolve their data root from the `FEATHERYONE_REPO` environment
variable. The default is `~/.local/share/featheryone/system`. The data root is a plain data
directory, not a repository checkout: it holds the mirror of your configuration files under
`private/mirror/` and the system manifests under `private/manifests/`.

If you point `FEATHERYONE_REPO` at a git clone of this repository instead, the same layout is used
inside the clone and `feathery status` adds a line with the git state of the clone (changed files
and last commit). The `private/` folder inside a clone is gitignored, so the mirror and the
manifests never land in git.

## local.json: backup destinations

`~/.config/featheryone/local.json` names the two backup destinations. All keys are optional; the
backup works fully only once they exist.

```json
{
  "disk_mount": "/run/media/youruser/yourdisk",
  "server": "user@host",
  "server_home": "/home/user"
}
```

- `disk_mount`: mount point of the external disk. Archives go to `Backups/FeatheryOne/`, the
  restic home backup to `Backups/restic-home`. When the disk is not mounted, the disk destination
  is skipped without an error.
- `server`: an ssh target on your tailnet. Archives go to `backups/featheryone/`, the restic home
  backup to `backups/restic-home`. When Tailscale reports the server offline, the backup does not
  even try.
- `server_home`: the home directory on the server, used to build the restic path.

## settings.json: the FeatheryOne settings

`~/.config/featheryone/settings.json` holds the settings. Do not edit it by hand: the `feathery`
CLI validates every value and rewrites the file atomically.

```bash
feathery settings schema     # every key, accepted values and default
feathery settings get        # current values
feathery settings set palette.mode fixed
feathery settings reset palette.mode
```

The keys:

- `palette.mode`: `dynamic` (the palette follows the wallpaper), `fixed` (changing the wallpaper
  keeps the palette), `custom` (the palette comes from `palette.customSeed`). Default `dynamic`.
- `palette.variant`: `auto`, or one of the Material You variants `tonalspot`, `vibrant`,
  `expressive`, `content`, `fidelity`, `fruitsalad`, `rainbow`, `neutral`, `monochrome`. `auto`
  means content for colourful wallpapers and neutral for near-grey ones. Default `auto`.
- `palette.lightDark`: `auto`, `light` or `dark`. Default `auto`.
- `palette.multicolor`: `true` or `false`. With `true`, the secondary and tertiary colours come
  from the other accents of the wallpaper (content variant, without a custom colour). Default
  `true`.
- `palette.customSeed`: a `#rrggbb` colour used when `palette.mode` is `custom`. Default
  `#7c5cff`.
- `appearance.terminalIcon`: `holi` (FeatheryOne's own terminal icon in the bar, painted with the
  palette) or `padrao` (Caelestia's terminal symbol). The shell switches at once. Default `holi`.
- `appearance.glass`: `padrao` (plain transparency, window opacity only, no GPU cost) or `liquido`
  (the [liquid glass](Liquid-glass)). Applied at once through `glass apply`. Default `padrao`.
- `backup.serverOptional`: `true` makes the server a spare destination. Failures there do not
  raise the overdue-backup warning, and the phone app marks the server as optional. The disk
  destination stays watched. Default `false`.

Details and the Nexus page are on [Wallpaper colours](Wallpaper-colours).

## capture.list: what goes into the mirror

`~/.config/featheryone/capture.list` lists the files the mirror keeps. One path per line. Empty
lines and lines starting with `#` are skipped. `~` is expanded. Glob patterns work; `**` walks
directories recursively and hidden files are included. A line starting with `!` is an exclusion
pattern. A path followed by ` +binary` may contain binary content. `@gitlocal REPO NAME` exports
the uncommitted work of a local git repository as patches.

A minimal working example:

```
# ~/.config/featheryone/capture.list
~/.config/hypr/hyprland.conf
~/.config/hypr/*.conf
!~/.config/hypr/*.bak
~/.local/bin/mic-toggle
~/.local/bin/my-wallpaper.png +binary
@gitlocal ~/src/my-shell-things my-shell-things
```

Capture rules: files larger than 1 MiB are skipped. A file with a null byte in its first 8 KiB
counts as binary and is skipped unless its line has `+binary`. A fixed set of patterns is always
excluded, among them `*.bak`, `*.save`, `*~`, `*.tmp`, `*/__pycache__/*`, `*.pyc`, `*/.git/*`,
`*.keystore`, `*.jks` and `*.apk`. Files that look like secrets (private keys, API tokens,
`password = "..."` lines) are skipped with a warning. Full behaviour: [The feathery CLI](The-feathery-CLI).

Two files tune the secret scan, both optional:

- `~/.config/featheryone/secret-patterns`: one literal string per line. Each occurrence in a
  captured file skips the file.
- `~/.config/featheryone/secret-allow`: one path per line. These paths skip the secret scan
  (use this for files you have checked yourself).

## backup-private.list: extra files in the backup archive

`~/.config/featheryone/backup-private.list` uses the same format as `capture.list`. Each listed
file that lives under your home directory is added to the backup archive next to the data root,
as `private/<relative path>`. Directories are not walked; list files or glob patterns.

## restic-password

`~/.config/featheryone/restic-password` holds the restic password for the home backups. Without it
`feathery home-backup` does nothing. Keep a copy of this file somewhere else too: without it the
backups cannot be opened.

## manifest.toml: the core's desired state

`~/.config/featheryone/manifest.toml` configures the [core](The-experimental-core). The installer
writes the repository copy (`core/manifest.toml`) there on first install and keeps an existing file
untouched. Check it with `feathery manifest check`. A section left out uses the defaults in
`crates/featheryone/src/manifest.rs`.

- `[[launcher]]` and `[[launcher.route]]`: named launchers that replace wrapper scripts (what to
  run, environment changes, idle inhibition, own systemd unit, script injection through the Node
  inspector) and the links each one takes over.
- `[notify]`: the notification app name and the game unit (`gsr-replay.service` by default).
- `[monitors]`: `main` and `top`, monitor models (never connectors). Empty `main` means the monitor
  with the highest refresh rate.
- `[session]`: optional session parts; today only `tf2_focus_guard` (off by default).
- `[health]`: `safe_restart`, the user units the health check may restart.
- `[integrity]`: `rpm_verify` (packages checked daily with `rpm -V`) and the `[[integrity.rule]]`
  list.
- `[dual_boot]`: `windows_mount`, `windows_user`, `discord_devtools_port`, and optionally `hdd` and
  `hdd_letter` for a shared NTFS disk. The mount points are checked against `/etc/fstab`.
- `[stream]`: the stream audio bus: `enabled`, `bus`, `exclude`, `exclude_roles`,
  `system_capture`. Per-app choices made with `feathery stream include|exclude|reset APP` are kept in
  `~/.local/state/featheryone/stream.json`.
- `[panel]`: the [tablet panel](Tablet-panel): `enabled`, `port` (47810), `package`
  (`one.feathery.panel`), `rate_limit` (requests per second per token, 30) and `lan` (also listen on
  the local network, default `true`).

A new valid manifest replaces the running one as soon as the file changes; an invalid one is
refused and the daemon keeps the one it had.

## The phone service

`~/.config/featheryone/mobile/` holds the link service state: `devices.json` (paired devices,
private permissions) and `link.json` (service options, among them `windows_dir` for the dual
boot, `windows_host`, `auto_pair`, the clip track labels, an extra `medal_dir` clip source, and
blocked file paths). See [Link service on the PC](Link-service-on-the-PC).
