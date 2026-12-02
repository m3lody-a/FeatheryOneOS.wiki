# Recovery

How to go back when something breaks. `feathery status` shows in one place the snapshots, the
backups, the mirror and the build state, so start there.

## What exists

- Root snapshots of the btrfs subvolume `@` through Timeshift: the daily and weekly ones from
  Timeshift's own schedule, plus one before every dnf transaction (`pre-dnf`), one before every
  install from the build tool (`pre-build`), one before every partial restore (`pre-restore`) and
  manual ones. `featheryone-snapshot list` shows them all. See
  [Snapshots and backups](Snapshots-and-backups).
- The configuration mirror under the [data root](Configuration), refreshed by `feathery capture`
  before every backup and by hand whenever you want.
- External backup archives (`.tar.zst`, sha256 checked) of the data root plus private files, 30
  generations on the external disk and 30 on the server.
- Home data with restic: the full set on the external disk, a smaller set on the server.

Not covered: `/boot`, the downloads folder, the game library and caches.

## A config file or script broke

If the file is in the mirror:

```bash
feathery restore ~/.config/hypr/hyprland.conf        # shows the diff only
feathery restore ~/.config/hypr/hyprland.conf --yes  # applies; the current version is kept aside
```

For any system file, from a snapshot:

```bash
featheryone-snapshot list
featheryone-snapshot restore-path <snapshot> /etc/environment          # dry run
featheryone-snapshot restore-path <snapshot> /etc/environment --yes     # snapshots first, then restores
```

Paths that are too broad (`/`, `/usr`, `/etc` and other top directories) are refused. For those
there is the full restore below.

## A build broke Hyprland or the shell

At the login screen, pick the Plasma session or switch to a TTY (Ctrl+Alt+F3), then put
`/usr/local` back to the snapshot taken before the build:

```bash
featheryone-snapshot list | grep pre-build
featheryone-snapshot restore-path <snapshot> /usr/local --yes
```

## A dnf transaction broke something

One package: `sudo dnf history undo <id>`. Several files: `restore-path` with the `pre-dnf`
snapshot. The whole root:

```bash
sudo timeshift --restore --snapshot '<name>' --skip-grub
```

`/boot` is not part of the snapshot, so after restoring the whole root you may have to pick an
older kernel in the GRUB menu, one that already existed at the snapshot date.

## A Nobara update broke the boot

Pick the recovery entry that the Nobara updater created in the GRUB menu. It keeps its own
snapshot and boot files until the new boot is confirmed.

## The system does not boot

1. Try another kernel in GRUB. With Secure Boot on, only kernels signed by keys enrolled in the
   MOK boot; the rescue entry usually is not signed.
2. From a live Fedora stick, swap the subvolume for a snapshot:

```bash
sudo mount -o subvolid=5 /dev/<btrfs-partition> /mnt
sudo mv /mnt/@ /mnt/@broken
sudo btrfs subvolume snapshot /mnt/timeshift-btrfs/snapshots/<name>/@ /mnt/@
sudo umount /mnt
```

This works because the root is mounted by subvolume name. Delete `@broken` only after the system
has booted fine.

## Restore from the external backup

```bash
tar --zstd -xf featheryone-<host>-<date>.tar.zst
sha256sum -c featheryone-<host>-<date>.tar.zst.sha256
```

The archive contains the data root as `FeatheryOne/` (mirror and manifests) and the extra private
files under `private/`, laid out like your home directory.

## Restore home files (restic)

The password is `~/.config/featheryone/restic-password`, and a copy of it is inside every external
archive. Without it the data does not open.

```bash
export RESTIC_PASSWORD_FILE=~/.config/featheryone/restic-password
restic -r <repository> snapshots
restic -r <repository> restore latest --target /tmp/restored --include ~/Documents
restic -r <repository> mount /tmp/restic   # browse all versions
```

Restore into a separate folder and copy back only what you need.
