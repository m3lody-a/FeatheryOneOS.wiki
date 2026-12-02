# Building Hyprland from source

The desktop runs Hyprland, Quickshell and their dependencies built from source into `/usr/local`,
because the packaged versions lack fixes or features the desktop needs. The build is driven by one
lock file so it can be repeated and checked.

The build tool is `build/build.py` in the repository clone.

## The lock file

`build/versions.lock` lists every component in build order. Each entry has the source (a git
repository with a pinned commit, or a tarball with a sha256), the build system with its flags, the
patch files it needs, and a check that says how to verify what is installed. A few entries are
marked differently:

- `cloned-only`: present in the lock for reference, never built.
- `managed`: updated by another tool (the Caelestia shell and CLI, which the desktop auto-update
  handles), so the build leaves them alone.

The current lock covers: hyprwayland-scanner, hyprutils, hyprlang, hyprcursor, hyprgraphics,
hyprland-protocols, hyprwire, Lua 5.5 (tarball), aquamarine, hyprtoolkit, Hyprland, hypridle,
xdg-desktop-portal-hyprland, Quickshell, libcava, m3shapes. Two source patches are applied, one
on Hyprland and one on the portal (see [Patches](Patches)).

## Commands

```bash
cd build
./build.py verify                  # every component: clone at the pinned commit, patches applied, install check
./build.py verify --summary        # one line per state
./build.py verify Hyprland          # one component
./build.py plan Hyprland            # the exact commands a build would run
./build.py build hyprutils hyprlang … [--install] [--destdir DIR] [--jobs N]
./build.py lock-refresh Hyprland    # move a clone's HEAD into the lock
./build.py clean                    # remove the build worktrees
```

- `build` always needs the component names, in any order; the lock order decides the build order.
- The build happens in a clean git worktree under `build/.worktrees/<name>-<commit>`, created from
  the local clone and reset before use, so a change that only exists loose in the clone shows up
  in `verify` instead of quietly disappearing.
- With `--install`, the tool first takes a `pre-build` Timeshift snapshot (through
  `featheryone-snapshot`) and refuses to install if that fails. Each install runs with sudo, then
  `ldconfig`, then the component's own check (`pkg-config --modversion`, a `--version` command or
  a file path). To undo: `featheryone-snapshot list`, then
  `featheryone-snapshot restore-path <snapshot> /usr/local --yes`.
- `--destdir` installs into a staging directory instead of the system, for inspection.
- `lock-refresh` records the current HEAD of a clone as the new pinned commit and sets the lock's
  `updated` date. It reminds you to review the flags, patches and checks of what you moved.

## verify

`verify` compares the world against the lock and is the honest answer to "is the running system
still the one the lock describes":

- the clone exists and sits at the pinned commit;
- each patch file exists and is applied in the clone;
- every changed file in the clone is accounted for by a patch; anything else is an error;
- the installed check passes (the right pkg-config version, the right `--version` output, the
  expected file).

Exit code 1 when anything failed. `feathery status` runs `verify --summary` to print the last
line of it.

The clones under `build/` are caches: the lock and the patch files are the source of truth. That
is also why the Caelestia shell entry in the lock points at the shell clone at
`~/.config/quickshell/caelestia` and says "managed": its updates come from the desktop auto-update
tool, not from here.
