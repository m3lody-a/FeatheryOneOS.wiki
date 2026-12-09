# Small tools

Two small tools ship with the desktop, in `desktop/bin/` and installed to `~/.local/bin/`:
`featheryone-notify` and `wallpaper-sync`. The keyboard shortcuts live in the
[core](The-experimental-core) binary and are listed at the end.

## featheryone-notify

One wrapper for desktop notifications, used by the other tools.

```bash
featheryone-notify warning "Title" "Body text"
featheryone-notify info "Title" "Body" --app FeatheryOne --icon featheryone
featheryone-notify --flush
```

Levels: `info`, `success`, `warning`, `error`, `critical`. Each maps to a notify-send urgency and
a default icon, and every notification carries the level back as the `x-featheryone-level` hint,
so other tools (the phone service, the core) can read the severity.

While a game is running (the `gsr-replay.service` user unit is active), `info` and `success`
notifications are not shown. They are appended to a queue file at
`~/.local/state/featheryone/notify-queue` and sent when the game monitor calls
`featheryone-notify --flush` after the game closes.

The [game monitor](Game-monitor) and the [experimental core](The-experimental-core) both know this
behaviour; the game monitor flushes the queue when the replay stops.

## wallpaper-sync

The glue between a wallpaper change and the palette. See
[Wallpaper colours](Wallpaper-colours) for the full chain. The user unit drop-in
`wallpaper-sync.service.d/featheryone.conf` sets `WALLPAPER_SYNC_TRIGGER=path` so the script knows
when it was started by the shell's own path watcher, and in that case it respects
`palette.mode: fixed`.

## Shortcuts in the core

These are subcommands of the single `featheryd` binary, picked by the name it is called with.
`core/switch.sh` puts links with these names in `~/.local/bin`, so the Hyprland binds keep
calling the same names.

### mic-toggle

Mutes or unmutes every microphone at once, with feedback you can trust.

```bash
mic-toggle            # toggle
mic-toggle mute
mic-toggle unmute
mic-toggle status     # JSON: overall "muted" plus every source
```

Every physical input (`Audio/Source`) is muted on the PipeWire node, so no app gets the audio, even
those that show no muted state. The soundboard's virtual microphone is left alone: the voice stops,
the sounds keep going. After the change it reads the state back with `wpctl get-volume` (the value
WirePlumber uses) for up to half a second. The result is a toast through the shell and a short
two-tone beep played with `pw-play`; both report what PipeWire actually has, not what was asked.
The tones are generated on first use into `~/.local/share/sounds/mic-toggle/`. A lock in
`$XDG_RUNTIME_DIR` keeps two presses from reading the same state and cancelling each other.

### workspace-cycle

On the monitor under the mouse, moves to the next workspace that is not showing on another
monitor, bringing it to this monitor, and announces which one through a Caelestia toast. The cycle
covers the workspaces the bar shows (1 up to `bar.workspaces.shown` in Caelestia's `shell.json`),
empty ones included, plus any that exist beyond them.

### hdr-toggle

Switches the main monitor between default SDR (`srgb`) and 10-bit HDR (`hdredid`), writing a
session-only snippet under `$XDG_RUNTIME_DIR/featheryone-hdr.lua` (read by `hyprland.lua` on every
reload so each login starts back in SDR) and showing a Caelestia toast (`hdr-toggle
[toggle|on|off|status]`).

### game-mode-hook and glass

`game-mode-hook on|off` is what FeatheryOne adds to Caelestia's game mode: it pauses Waywallen and
turns the liquid glass off while the mode lasts. `glass apply` and `glass palette` drive the
transparency setting. Both are described on [Liquid glass](Liquid-glass).

### The rest

`hypr-peek-desktop`, `hypr-window-audio`, `swappy-screenshot`, `gsr-replay`, `gsr-replay-saved`,
`hypr-monitor main|top`, `os-switch`, `os-switch-sync`, `discord-vc` and `pc-health` are the
core versions of the scripts with the same names; see [The experimental core](The-experimental-core).
