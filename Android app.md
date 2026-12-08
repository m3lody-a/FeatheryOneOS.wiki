# Android app

`mobile/android/` is an Android app (Kotlin, Jetpack Compose, application id `dev.featheryone.mobile`)
for an Android phone. It shows the state of the PC and controls a fixed set of things, over the
tailnet, only when paired. It talks to the [link service](Link-service-on-the-PC) on the PC, or to
the [Windows service](Windows-service-and-dual-boot) when the PC is booted into Windows.

It is not the [tablet panel](Tablet-panel). The panel is a separate, much smaller app
(`mobile/panel/`, package `one.feathery.panel`) for an old tablet that sits next to the PC; it
talks to the core daemon over USB or the local network, not over the tailnet.

## Screens

The bottom navigation has four tabs:

- **Home**: the PC status (connection, the open game and when it started, the applied theme,
  audio and replay, backup health, memory, disks, GPU, CPU usage and temperature, failed services
  and pending updates, plus the recorded hardware problems) and a row of quick controls: replay
  save, microphone mute, session lock, light/dark theme, next/previous wallpaper, volume, and the
  power actions (power off, reboot, switch to Windows). Each power action shows a summary and asks
  for confirmation; a recording replay is called out as "anything not saved is lost".
- **Clips**: the game clips saved on the PC (`~/Videos/Clips`), with the game labels, thumbnails,
  streaming playback, permanent delete (with confirmation), and a trim editor that produces a new
  clip.
- **Files**: the file roots the service exposes (mounted drives and, when present, the Windows C:
  drive), browsing, previews and thumbnails, search, upload, and rename, copy, move and trash,
  with a transfers screen for progress.
- **System**: system status, the Timeshift snapshots on the PC, versions (kernel, Hyprland, GPU
  driver), the update state, and maintenance actions with confirmation: run the system update,
  check for updates, create a snapshot, restart Bluetooth, network or Tailscale.

Further screens: **Appearance** (pick and apply a wallpaper from the Waywallen library), **Settings**
(the paired PC, the device's own scopes, licences, and the "follow PC colours" option), and the
pairing screen.

## Pairing

The phone pairs once, per PC:

- In the app, tap Pair and type the six-digit code shown by `featheryone-link pair` on the PC (or
  delivered by a desktop notification when the phone requests pairing). The code is valid for two
  minutes.
- With auto-pair enabled on the PC (the default for Android), a phone on the same tailnet owned by
  the same user pairs without a code.
- The PC stores the device with a token and a set of scopes; the app stores host name, device id
  and token, with the token encrypted under a key in the Android keystore.

## Details worth knowing

- All traffic stays on the tailnet: the app connects to the PC's Tailscale addresses, and the
  service refuses anything outside the tailnet or from another user's devices.
- The app can follow the PC's colour palette (the "follow PC colours" setting, on by default): it
  reads the applied scheme from the PC and themes itself with it.
- Three quick settings tiles exist (replay save, microphone mute, session lock) and they talk to
  the PC directly from the tile.
- When the phone has no VPN connection, the app asks the Tailscale app to bring the VPN up (a
  broadcast to the Tailscale app, at most every 30 seconds).
- The DNS layer only accepts addresses inside the tailnet, so a host name that resolves elsewhere
  simply fails to connect.
- Notification permission is only requested when a transfer starts.
- The app can be used against the Windows side of a dual boot: the same API is answered there with
  the actions that make sense on Windows.

Building: `./gradlew :app:assembleDebug` in `mobile/android/`. Min SDK 29.
