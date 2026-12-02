# Game monitor

`desktop/game-monitor/` is a small Rust program, `hypr-game-monitor`, that watches the Hyprland
event socket and reacts to game windows. It exists because the replay buffer should record
exactly while a game is open, and game windows belong on one screen.

## What it does

For every window Hyprland opens, it decides whether it is a game:

- The window class is `steam_app_<digits>` (a Steam game), except a short list of Steam app ids
  that are tools rather than games.
- Or the class is one of a few known game wrappers, or Hyprland itself labels the window content
  type as a game.
- Or the process environment names a game: `SteamGameId` or `SteamAppId` (except the non-game
  ids), `HYPR_GAME=1` (what the core's launchers set), or a `LUTRIS_GAME_UUID`.

Launchers are never games (Steam, the Steam web helper, Lutris, Heroic, Prism Launcher), nor are
unmapped windows, and TF2's "Loader Authentication" window is explicitly excluded.

When a game window appears, the monitor:

- moves it to the monitor whose model matches `--main-model` (into that monitor's active
  workspace, following the window) and tags it `+pc-game`;
- starts the replay buffer (`systemctl --user --no-block start gsr-replay.service`) if it was not
  running.

When the last game window closes and a grace period (default 20 seconds, `--stop-grace`) passes
without a new one, it stops the replay and calls `featheryone-notify --flush`, which delivers the
notifications that were held back during the game.

## Running it

```
hypr-game-monitor --main-model "<monitor model>" [--notify featheryone-notify] [--stop-grace 20] [--systemctl systemctl]
```

`--main-model` is required and is compared against the `model` field of Hyprland's monitor list;
run `hyprctl monitors` to see yours. The monitor model is the only per-machine value. The program
runs against the Hyprland sockets in `$XDG_RUNTIME_DIR/hypr/<signature>/` and needs
`HYPRLAND_INSTANCE_SIGNATURE` set, which a user unit provides.

## Install

`desktop/game-monitor/install.sh` runs the tests and a release build, installs the binary to
`~/.local/bin/hypr-game-monitor` and restarts the `hypr-game-monitor.service` user unit. If the
new version does not come up within a second, the previous binary is restored. The unit file
itself is not part of this repository; it only needs `ExecStart` with the arguments above and the
Hyprland session environment.
