# The feathery CLI

`feathery` (from `desktop/bin/feathery`, installed at `~/.local/bin/feathery`) is the one command
for the mirror, the backups, the settings and the palette. It is a Python script with no daemon
behind it.

## The data root

The data root is resolved from the `FEATHERYONE_REPO` environment variable and defaults to
`~/.local/share/featheryone/system`. It is a plain data directory holding the mirror
(`private/mirror/`) and the manifests (`private/manifests/`). If you point `FEATHERYONE_REPO` at a
git clone of this repository, the same layout lives inside the clone, `feathery status` adds the
git state of the clone, and nothing inside `private/` is tracked, because that folder is
gitignored.

## Commands

```
feathery status [--json] [--only parts]
feathery capture [--dry-run]
feathery drift
feathery backup [--only disco|servidor] [--no-capture]
feathery auto
feathery restore PATH… [--yes]
feathery snapshot ARGS…
feathery home-backup [--only disco|servidor]
feathery home-snapshots
feathery palette preview|apply [key=value …]
feathery settings [get [KEY] | set KEY VALUE [--no-apply] | reset KEY | schema]
```

- `status`: one screen with the snapshots, the last good backup per destination, the mirror drift,
  the git state (when the data root is a clone), the pending desktop auto-update and the build
  verify summary. `--json` prints the same data as stable JSON (parts: `backup`, `home_backup`,
  `snapshots`, `auto_update`, `git`, comma-separated with `--only`). The phone service and the
  core read this JSON.
- `capture`: updates the mirror and the manifests (below).
- `drift`: what changed on the system since the last capture. Same as `capture --dry-run`.
- `backup` / `auto` / `home-backup` / `home-snapshots`: see [Snapshots and backups](Snapshots-and-backups).
- `restore`: puts mirror files back, described below.
- `snapshot`: shortcut to `sudo featheryone-snapshot`, same arguments.
- `palette` and `settings`: see [Wallpaper colours](Wallpaper-colours) and
  [Configuration](Configuration).

## capture

For each entry of `~/.config/featheryone/capture.list` the file is read (with `sudo -n cat` as a
fallback for unreadable system files) and copied into the mirror if it differs. Rules:

- Files under your home go to `private/mirror/home/<relative path>`; anything else goes to
  `private/mirror/system/<absolute path>`. Symlinks are stored as symlinks.
- A file larger than 1 MiB is skipped. A file with a null byte in its first 8 KiB counts as binary
  and is skipped unless its line ends with `+binary`.
- Always excluded, on top of the `!` patterns: `*.bak-*`, `*.bak`, `*.save`, `*.save.*`, `*~`,
  `*.tmp`, `*/__pycache__/*`, `*.pyc`, `*/.git/*`, `*.keystore`, `*.jks`, `*.apk`.
- Each file is scanned for secrets (private keys, GitHub, Slack, Discord, AWS and Google tokens,
  `password =` style lines, plus the literals from
  `~/.config/featheryone/secret-patterns`). A hit skips the file and names the rule and line;
  paths in `~/.config/featheryone/secret-allow` bypass the scan.
- Executable files keep their executable bit in the mirror. Owner, group and mode of system files
  are recorded in `private/mirror/system.meta.json`.
- Files that disappear from the list are pruned from the mirror (deferred when some path could
  not be read).

After the mirror, the manifests under `private/manifests/` are refreshed: one text file per topic
(`packages-all.txt`, `packages-userinstalled.txt`, `key-versions.txt`, `repos.txt`, `flatpak.txt`,
`pipx.txt`, `uv-tools.txt`, `npm-global.txt`, `services-system.txt`, `services-user.txt`, `opt.txt`,
`steam-compat-tools.txt`, `steam-compat-mapping.txt`, `hardware.txt`), each produced by a fixed
shell command. The run state is written to `~/.local/state/featheryone/capture.json`.

### The capture list format

One path per line, `~` expanded, `#` comments, globs supported (`**` recursive, hidden files
included). `!` starts an exclude pattern. `@gitlocal REPO NAME` exports the uncommitted work of a
local git repository. A minimal working example:

```
# ~/.config/featheryone/capture.list
~/.config/hypr/hyprland.conf
~/.config/hypr/*.conf
!~/.config/hypr/*.bak
~/.local/bin/mic-toggle
~/.local/bin/my-wallpaper.png +binary
@gitlocal ~/src/my-shell-things my-shell-things
```

The `@gitlocal` line stores, under `private/mirror/patches/<name>/`, a `BASE.txt` with the remote,
the HEAD commit and the last upstream commit, a `local.diff` with the uncommitted changes
(including binary diffs), and the untracked files under `untracked/`. Untracked files go through
the same size, binary and secret checks.

## restore

```bash
feathery restore ~/.config/hypr/hyprland.conf        # dry run: prints a unified diff
feathery restore ~/.config/hypr --yes
```

Arguments are real paths or mirror paths, and a directory expands to its files. Without `--yes`
nothing is written. With `--yes` the current version of every changed file is first copied to
`~/.local/state/featheryone/restore-backups/<timestamp>/`, then the mirror content is written
back. System files are installed with `sudo install`, using the owner, group and mode from
`system.meta.json`; home files are written directly with the recorded mode.

## status --json

The JSON has `schema: 1`, the local time and a `warnings` list, then one object per part. The
snapshot list comes from `/run/featheryone/snapshots.json`, refreshed by the
`featheryone-snapshot-status.service` unit; when that file is missing or older than 10 minutes the
`snapshots` part is null and a warning explains it. The backup parts name the destinations
`disco` and `servidor` with `last_ok`, `last_error` and `optional`; the home part adds the covered
bytes and the last restic check result. The git part carries the clone's last commit and its
changed-file counts. The [experimental core](The-experimental-core) builds the same JSON itself and
compares the two in shadow mode.
