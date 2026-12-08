# Windows service and dual boot

`mobile/windows/` is a small Go service for the Windows half of a dual boot. The PC can boot into
Windows on demand; while it runs Windows, the same Android app can still reach it, with the
actions that make sense there.

## What it does

The service, `featheryone-link.exe`, runs as the Windows service "FeatheryOneLink". It listens on
the same port (47800) on the machine's Tailscale addresses and answers the same API version as the
PC service:

- status, audio (volume, mute, output, microphone), session lock, power actions
  (`poweroff`, `reboot`, `linux`);
- the clips view over the Medal recorder's clips folder, files over the Windows filesystem, and
  the system status and versions;
- the same device list and scopes as the Linux side. Devices are not paired on Windows: pairing
  happens on the PC, and the device list is exported to Windows so the same tokens work.

Pairing and routes that only make sense on Linux are refused with a note to pair on the PC first.

The "linux" power action is the interesting one: it sets the one-time boot entry to the Linux
entry (found in the firmware boot list) with `bcdedit /set {fwbootmgr} bootsequence`, saves the
Discord call state through the OS-switch helper when present, and restarts Windows
(`shutdown.exe /r`, or `/s` for power off).

## Install, from the Linux side

`mobile/windows/install.sh` runs on the PC while the Windows drive is mounted:

1. It reads `windows_dir` from `~/.config/featheryone/mobile/link.json`, a folder on the mounted
   C: drive.
2. It cross-compiles the service (`GOOS=windows`) and copies `featheryone-link.exe` and
   `install.ps1` into that folder.
3. It downloads the current Tailscale MSI, verifies its sha256, and puts it in the same folder.
4. It exports the paired devices there with `featheryone-link windows-export`.

At the next Windows login, `install.ps1` runs from that folder and does the Windows-side work:
it installs Tailscale quietly if missing, brings Tailscale up in unattended mode (opening the
login URL in the browser once, and using the hostname from the exported config), installs the
service, and starts it. The service keeps its state under `C:\ProgramData\FeatheryOne\` and reads
the device list from `C:\ProgramData\OsSwitch\featheryone\`.

Useful commands on Windows, from an elevated terminal: `featheryone-link.exe status`,
`… uninstall`, `… sensors` (temperature sensors), `… version`.

## Coming back to Linux

From the phone, the power action "switch to Linux" does the reverse: the Windows service sets the
one-time boot sequence to the Linux entry and reboots. The phone app's confirmation summary also
mentions pressing numpad Enter twice in Windows as a way back; that helper is not part of this
repository.
