# Snapshots and backups

Four layers, each with its own tool. `feathery status` shows the state of all of them.

## 1. Timeshift snapshots (system)

`featheryone-snapshot` (installed as `/usr/local/bin/featheryone-snapshot`, runs as root, re-execs
itself with `sudo -n`) drives Timeshift. Snapshots created by the tool carry the comment
`featheryone:<kind> <note>`, and pruning only touches snapshots with such comments.

```bash
featheryone-snapshot create manual "before touching hyprland.conf"
featheryone-snapshot list
featheryone-snapshot list --json
featheryone-snapshot prune pre-dnf
featheryone-snapshot restore-path <snapshot> /etc/environment [--yes]
```

- Kinds and how many are kept: `pre-dnf` 5, `pre-build` 5, `pre-restore` 3, `manual` 10. Pruning
  runs right after each create.
- The tool reads snapshots by mounting the btrfs top-level (subvolume id 5) read-only under
  `/run/featheryone-top.<pid>` and reading `info.json` from
  `timeshift-btrfs/snapshots/<name>/`. It refuses to run when the root is not btrfs.
- `restore-path` is a dry run by default and prints an rsync itemised change list. With `--yes`
  it takes a `pre-restore` snapshot first, then rsyncs (`-aHAX --delete`) the paths back. Broad
  paths are refused; `ldconfig` runs when something under `/usr/local` or `/usr/lib` changed.
- Log: `/var/log/featheryone-snapshot.log`.

### The dnf hook

`/etc/dnf/libdnf5-plugins/actions.d/featheryone-snapshot.actions` makes dnf5 run
`featheryone-snapshot dnf-hook` before every transaction (host-only, errors do not block the
transaction). It creates a `pre-dnf` snapshot and notes the dnf command line in the comment.

## 2. The configuration mirror

`feathery capture` copies the files listed in `~/.config/featheryone/capture.list` into the mirror
under the data root: files under your home go to `private/mirror/home/<relative path>`, system
files to `private/mirror/system/<absolute path>`. Owner, group and mode of system files are kept
in `private/mirror/system.meta.json` so a restore can put them back. The same run refreshes the
manifests under `private/manifests/` (installed packages, enabled services, flatpaks, repos,
kernel and driver versions, hardware list and more, one text file each).

Details, limits and the list format: [The feathery CLI](The-feathery-CLI).

## 3. External archives

`feathery backup` runs a capture, then writes one `.tar.zst` archive with the whole data root plus
the files from `~/.config/featheryone/backup-private.list`, and copies it to both destinations:

- `disco`: the external disk named by `disk_mount` in `~/.config/featheryone/local.json`, under
  `Backups/FeatheryOne/`. Skipped while the disk is not mounted.
- `servidor`: the ssh server from `local.json`, under `backups/featheryone/`. Not attempted when
  Tailscale reports it off the tailnet.

Each copy is verified with sha256. The last 30 generations are kept per destination, and the two
newest archives stay in `~/.local/state/featheryone/staging/`. A single run takes an flock on
`~/.local/state/featheryone/backup.lock`, so two backups cannot overlap; a second run waits or
exits.

`feathery backup --only disco` backs up one destination; `--no-capture` skips the capture step.

### The timer

The user timer `featheryone-backup.timer` starts `featheryone-backup.service` 15 minutes after
boot and then hourly (plus up to 3 minutes of random delay). The service runs `feathery auto`,
which:

- backs up each destination whose last good copy is older than 23 hours;
- postpones everything while a game is running (the `gsr-replay.service` user unit is active)
  until the next hourly run;
- skips the server when it is off the tailnet and records the reason;
- runs the restic home backup when due;
- sends one warning per day through `featheryone-notify` when a watched destination has had no
  good backup for more than 3 days. The server does not count when
  [backup.serverOptional](Configuration) is set.

## 4. Home data with restic

```bash
feathery home-backup [--only disco|servidor]
feathery home-snapshots
```

Two restic repositories: the external disk (`<disk_mount>/Backups/restic-home`, full file list) and
the server (`sftp:<server>:<server_home>/backups/restic-home`, smaller list). The file lists
(`include.txt`, `essential.txt`) and the shared exclude list (`exclude.txt`) live in
`~/.config/featheryone/home-backup/`. The password comes
from `~/.config/featheryone/restic-password`. Each run tags the snapshot `featheryone` and the
host name, keeps 7 daily, 4 weekly and 12 monthly snapshots (forget with prune every 6 days) and
runs an integrity check on 5 percent of the data every 28 days.
