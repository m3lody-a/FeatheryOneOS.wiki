# Liquid glass

An optional transparency mode for the desktop, drawn by the
[hyprglass](https://github.com/hyprnux/hyprglass) Hyprland plugin. Transparent windows get a lens
edge that bends and reflects what is behind them, with a sharp middle, and the Caelestia bar,
panels and notifications get a clean glass without the lens. The tint follows the palette.

## Choosing it

The setting is `appearance.glass` in `settings.json`:

- `padrao` (default): the plain transparency, window opacity only. The plugin is not even loaded,
  so it costs nothing.
- `liquido`: the liquid glass.

Change it on the FeatheryOne colours page in the shell (the transparency section, applied
immediately, without the palette's Apply button), or from the terminal:

```bash
feathery settings set appearance.glass liquido
```

`feathery settings set` runs `glass apply` after the value changes (unless `--no-apply` is given).

## What `glass apply` does

`glass` is one of the session tools in the [core](The-experimental-core) binary, reached through a
link named `glass` in `~/.local/bin`.

- Writes `~/.local/state/featheryone/glass.lua`: the plugin presets, the tint taken from
  `colours.surface` in `~/.local/state/caelestia/scheme.json`, light or dark from the palette mode,
  and the exceptions. The file only acts when the plugin is loaded, so `hyprland.lua` can always
  load it (`pcall(dofile, ...)`).
- Writes `~/.local/state/featheryone/kitty-glass.conf`, which `kitty.conf` includes: background
  opacity 0.75 with liquid glass, only a comment otherwise. Running kitty windows reload with
  `SIGUSR1`.
- Loads or unloads the plugin (`hyprctl plugin load|unload`) from
  `~/.local/share/featheryone/plugins/hyprglass.so`.
- Reloads the Hyprland config (`hyprctl reload config-only`) and, when liquid glass is active,
  applies the glass Lua with `hyprctl eval`. In game mode the plugin is unloaded so plain
  transparency is used and Caelestia re-applies its game-mode options on the config reload.

`glass palette` is the light version for palette changes: it rewrites only the tint and theme and
reapplies them if the plugin is loaded, without a config reload and without touching kitty.

Fullscreen windows and the untitled floating XWayland windows (menus and tooltips of Steam and
Electron apps) are tagged `hyprglass_disabled`: the effect on them drew a rectangle around the
shadow. Opaque windows are skipped by the plugin itself.

## Game mode

Caelestia's game mode calls `game-mode-hook on|off` (through a local patch to its `GameMode.qml`,
kept by an integrity rule in the manifest). On `on`, Waywallen is paused over D-Bus (`Pause`) and
`glass apply` unloads `hyprglass`, switching back to plain transparency. On `off`, Waywallen
resumes and `glass apply` brings liquid glass back if `appearance.glass` is set to `liquido`.

## Building the plugin

`core/glass-build.sh` builds the plugin for the Hyprland that is running. It reads the Hyprland
commit from `hyprctl version -j`, finds the matching hyprglass commit in the plugin's own
`hyprpm.toml`, builds it in `~/src/hyprglass` (or `$FEATHERYONE_SRC/hyprglass`) and installs
`hyprglass.so` in `~/.local/share/featheryone/plugins/`, with a stamp file so it only rebuilds when
Hyprland or the pin changes.

```bash
core/glass-build.sh          # build if Hyprland or the pin changed
core/glass-build.sh --force  # build again anyway
```

`core/install.sh` runs it (inside a Hyprland session) and then `glass apply`. When hyprglass has no
version for the running Hyprland yet, nothing changes and the colours page stays on the plain
transparency. If `glass apply` finds no plugin file, it says so and points at `glass-build.sh`.
