# Tablet panel

An old Android tablet (Android 5.1 or newer) can sit next to the PC as a control panel: a tab rail
on the left, a media bar fixed at the bottom, and the colours of the current wallpaper. The app is
in `mobile/panel/` (package `one.feathery.panel`), and the PC side is the `featheryone-panel` crate,
run inside `featheryd`.

This is a different app from the [Android app](Android-app) for the phone. The phone talks to the
[link service](Link-service-on-the-PC) over the tailnet; the tablet talks to `featheryd` over USB or
the local network.

## Requirements

- The [core](The-experimental-core) installed and switched to active mode (`core/switch.sh`). The
  panel server only starts in active mode, and only with `[panel] enabled = true` in the manifest
  (the default).
- `adb` on the PC and USB debugging turned on in the tablet.
- The panel app installed on the tablet. A device without the package is ignored.

## Tabs

- **Home**: the open game, CPU, GPU and memory meters, the song playing with its cover, the
  microphone, save a clip, game mode, turn the monitors off (they come back with the mouse or the
  keyboard), and the latest notifications.
- **Audio**: a large cover, media controls, the sound output, per-app volume and the soundboard
  (the `pwsp-cli` slots).
- **Clips**: the saved clips in a grid, and an editor with trim, audio tracks kept separate or
  mixed into one, and trash. The editor plays a light 480p preview that the PC makes once and
  caches.
- **Files**: the PC's folders, with rename, new folder and move to trash.
- **System**: power (power off, reboot, switch to Windows), updates with the progress of each
  phase, a system snapshot, the open windows (close or force close), appearance (light or dark,
  palette, next wallpaper) and the admin actions.

The admin actions are a fixed list in `featheryone-panel/src/admin.rs`: lock the screen, turn off
the monitors, game mode, next workspace, reload Hyprland, restart Caelestia, PipeWire, Waywallen,
the phone service, Bluetooth, the network or Tailscale, fix the HDD and clear old logs. The ones
marked as root go through the core's root service, never through a password typed on the tablet.
Actions that carry a confirmation text in the catalog ask on the tablet first.

## Connecting

**Over USB.** `featheryd` follows the ADB server's device list (`host:track-devices`, no polling).
When a device with the panel package shows up, it runs `adb reverse tcp:47810 tcp:47810`, creates a
token for that device and starts the app with the port, the token and the PC's local addresses as
intent extras. No network is needed.

**Over Wi-Fi.** With `lan = true` (the default), the server also listens on the local network, and
the addresses handed over during the USB setup let the tablet work without the cable afterwards. If
the PC's address changes, the app sends a UDP broadcast `FEATHERY-PANEL?` to the panel port and
`featheryd` answers with `{"service":"featheryone-panel","port":47810}`. Only loopback, private and
link-local IPv4 addresses are accepted; the internet and the tailnet range are refused without an
answer. With `lan = false` the server binds to `127.0.0.1` only and the cable is required.

Every request carries `Authorization: Bearer <token>`. Tokens are 32 random bytes per device,
handed over only through the `am start` extras, and stored on the PC only as a SHA-256 hash in
`~/.local/state/featheryone/panel/devices.json` (mode 0600). Requests are rate limited per token
(`rate_limit`, 30 per second by default).

## The manifest section

```toml
[panel]
enabled = true
port = 47810
package = "one.feathery.panel"
rate_limit = 30
lan = true
```

An invalid port, package or limit makes the whole manifest invalid, with the line of the section in
the error; the daemon keeps the manifest it had.

## Routes on the PC

| Route | What for |
|---|---|
| `GET /v1/state` | live state; `?since=<version>` waits (long-poll) until something changes |
| `GET /v1/media/art` | cover of the song playing |
| `POST /v1/media`, `/v1/mic`, `/v1/volume` | media, microphone and per-app volume |
| `POST /v1/soundboard/play`, `/v1/soundboard/stop` | soundboard |
| `POST /v1/replay/save` | save the last seconds as a clip |
| `GET /v1/admin`, `POST /v1/admin/run` | the admin catalog and running one action |
| `/v1/link/...` | clips, files, power, updates, snapshots, appearance: forwarded to the link service |

The `/v1/link/...` routes are passed to the [link service](Link-service-on-the-PC) through its
local socket `$XDG_RUNTIME_DIR/featheryone-link.sock`. The link service accepts that socket only
from the same user (checked with `SO_PEERCRED`), gives it every scope without pairing, refuses any
request with an `Origin` header and never lets it pair devices. So the link service has to be
installed for the Clips, Files and most of the System tab to work.

The state version only goes up when the state actually changes, so a source that repeats the same
value wakes nobody. The costly sources (PC stats every 2 seconds, MPRIS media, `pactl subscribe`
plus `pw-dump` for volumes and the microphone) only run while a tablet is asking, plus a 10-second grace
period. With no tablet watching, the daemon reads nothing extra. The cover art is served by key: the
real path or URL of the image never leaves the PC.

## On the tablet

Plain Java with Android Views and no libraries, so the APK stays small. The Rubik font is
subset to the characters used and has its hinting removed, because the FreeType in Android 5 did not
draw text with the hinting instructions. The app stops listening when it leaves the screen, and the
screen stays on only while the tablet is charging.

Build with `./gradlew :app:assembleDebug` in `mobile/panel/`. `minSdk` and `targetSdk` are 22.
