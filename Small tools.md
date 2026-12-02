# Small tools

Three small tools ship with the desktop. All of them are in `desktop/bin/` and installed to
`~/.local/bin/`.

## mic-toggle

Mutes or unmutes every microphone at once, with feedback you can trust.

```bash
mic-toggle            # toggle
mic-toggle mute
mic-toggle unmute
mic-toggle status     # JSON: overall "muted" plus every source with name, muted, running
```

It lists the PipeWire audio sources from `pw-dump`, flips them with `wpctl set-mute`, and reads
the state back for up to half a second to confirm the change actually happened. The result is a
toast through the shell (`qs -c caelestia ipc call toaster …`) and a short two-tone beep played
with `pw-play` (rising for muted, falling for unmuted). The sounds are generated on first use into
`~/.local/share/sounds/mic-toggle/`. A lock in `$XDG_RUNTIME_DIR` keeps two presses from racing.

If PipeWire does not answer, or a microphone refuses to change, the toast says so instead of
pretending success.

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
