# FAQ

Only questions the code and the docs here actually answer.

## What is this?

One person's Linux desktop (Nobara 44, Hyprland, the Caelestia shell, Waywallen wallpapers) with
the pieces that keep it running collected in one repository: snapshots, backups, a colour system
tied to the wallpaper, a from-source build of Hyprland and friends, a phone app and an
experimental Rust core. See [Home](Home).

## Can I use it on my machine?

You can read it and borrow from it. Running it as is expects Nobara, btrfs, Timeshift, systemd,
Hyprland, Caelestia, Waywallen and Tailscale, and a few paths and unit names are specific to the
machine it was made for. The license for the code here is PolyForm Strict: personal and
noncommercial use is fine, distribution and derivative works are not. Third-party files keep
their own licenses (`THIRD_PARTY_NOTICES.md`).

## Does the experimental core change anything on my system?

Very little until you switch it on. It installs in shadow mode: it observes what the current
scripts do, decides what it would have done, and logs that. Its root service answers read-only
questions but refuses the mutating actions with the plan it would have run. Two parts act from the
start because nothing older does their job: the monitor layout (it writes
`~/.config/hypr/monitors.lua`) and the stream audio bus (a PipeWire virtual source and its links).
`core/switch.sh` turns on active mode, and `core/switch.sh --undo` turns it off again. See
[The experimental core](The-experimental-core).

## Where does my data go?

To your own places only. Backups go to your external disk and your own server over your tailnet.
The phone app talks to the PC over the same tailnet and is refused anywhere else. Nothing in this
repository contacts a third-party service; the update check runs `nobara-sync`, and the Windows
install script downloads the Tailscale installer from the Tailscale site.

## Why is the mirror copies of files instead of symlinks?

Because the system is the source of truth and several tools replace files wholesale, which turns
a symlink into a plain file without warning. Root files also need owner and mode, which symlinks
do not carry. See [Architecture](Architecture).

## Why is the backup a .tar.zst file?

The external disk is NTFS, which does not keep owner and mode in a useful way. One archive with a
sha256 can be verified and copied anywhere. Home data, which is large and versioned, goes to
restic instead.

## Why did capture skip my file?

Three possible reasons, all printed by the command: it is larger than 1 MiB, it looks binary (a
null byte in the first 8 KiB and no `+binary` marker), or it matched a secret rule (private keys,
token patterns, `password =` lines, or a literal from `secret-patterns`). Exclusion patterns and
`secret-allow` are the controls. See [The feathery CLI](The-feathery-CLI).

## Do backups interrupt my games?

No. `feathery auto` sees the replay unit active and postpones to the next hourly run. Information
and success notifications are held back during a game too, and delivered when it closes.

## What happens when the backup disk is not mounted?

The disk destination is skipped without an error. After more than three days without a good
backup on a watched destination, `feathery auto` sends one warning per day. The server can be
marked optional with `backup.serverOptional`.

## What does the phone need?

Tailscale on the PC and on the phone, the link service installed and paired once with a
six-digit code (or auto-pair on the same tailnet). Phones of other Tailscale users cannot connect.
See [Link service on the PC](Link-service-on-the-PC).

## Does the phone work when the PC is on Windows?

Yes, for the parts that make sense there: status, audio, files, clips and the switch back to
Linux. The Windows side is served by a separate small Go service, installed from Linux. See
[Windows service and dual boot](Windows-service-and-dual-boot).

## I see two `feathery` commands. Which is which?

`~/.local/bin/feathery` is the Python CLI for the mirror, backups, settings and palette. The core
installs its own client at `/usr/local/libexec/featheryone/feathery`, for launchers, its status,
its logs and the root service. The wiki pages name the binary whenever it matters.

## How do I remove it all?

`./install.sh --uninstall` for the desktop tools; `--uninstall` (or `--purge` to also forget
paired phones) for the link service; `sudo ./install-system.sh --uninstall` for its root units;
`core/install.sh --uninstall` for the core; `mobile/windows/install.sh` and the service folder
for the Windows part. Config files under `~/.config/featheryone` are kept on purpose; delete them
by hand.
