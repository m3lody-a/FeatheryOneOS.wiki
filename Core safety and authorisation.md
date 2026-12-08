# Core safety and authorisation

The core runs in two halves: a session daemon as your user, and one root service with a fixed
action list. This page is about the root half: what it can do, who may ask, and what actually
acts while the core is experimental (in shadow mode it does not).

## The socket

- `featheryd-root.socket` (system unit) listens on `/run/featheryone/root.sock`, owned by root
  with your login group, mode 0660. It is removed when the socket stops. The service only starts
  through this socket; it refuses to run by hand.
- `featheryd-root.service` starts on the first connection and exits after 30 seconds with
  nothing to do. It runs with `NoNewPrivileges=yes`, `PrivateTmp=yes` and `ProtectHome=read-only`.

## Who may ask

`/etc/featheryone/root.toml` (written by the installer) names one user and uid. A connection is
authorized when the peer is root or that uid; anyone else gets `unauthorized`. Every request is
logged with the caller's uid, pid and executable path.

## The actions

The service speaks a small JSON protocol (schema 1, one request per line, one reply per line).
The actions are fixed, and there is no way to pass a command:

- `ping`: version, mode, running jobs.
- `boot.status`: the parsed `efibootmgr` output (current, next, timeout, order, entries).
- `boot.next-windows`: find the "Windows Boot Manager" entry and set it as the one-time next boot
  (`efibootmgr -q --bootnext <id>`).
- `boot.clear-next`: clear the one-time next boot (`efibootmgr -q --delete-bootnext`).
- `service.restart <bluetooth|rede|tailscale>`: restart `bluetooth.service`, `NetworkManager.service`
  or `tailscaled.service` through the systemd manager on the system bus, waiting for the job to
  finish (with a 90-second deadline).
- `jobs` and `attach <job>`: list and follow running actions, including their progress lines.

Mutating actions run one at a time per group (boot actions form one group, service restarts
another); a second request for the same group is answered with `busy`. The programs run with a
wiped environment, a fixed PATH, a C locale and a 30-second deadline.

The client side is `feathery root …` from the core binary:

```
feathery root ping
feathery root boot.status
feathery root boot.next-windows
feathery root boot.clear-next
feathery root service.restart bluetooth
feathery root jobs
feathery root attach <job>
```

## What can act, and what only logs

Read-only actions (`ping`, `jobs`, `attach`, `boot.status`) always work. The mutating actions
(`boot.next-windows`, `boot.clear-next`, `service.restart`) are refused while the service runs in
shadow mode, and the refusal carries the plan of what would have run, for example
`efibootmgr -q --bootnext <Windows Boot Manager entry>`. The same applies to the boot unit: its
step would preselect Hyprland in the login greeter, and in shadow mode it logs the line it would
write and touches nothing.

The switch to a live mode is a manual decision, taken after
[the shadow criterion is met](The-experimental-core): the daemon and the root service accept
`--active`, the installed units do not pass it, and only `core/switch.sh` adds it (to the user
unit, `featheryd-root.service` and `featheryd-boot.service`). `core/switch.sh --undo` removes it
again.

## The polkit boundary of the phone service

For comparison, the phone service needs root for its own helpers and gets it differently: each
helper is a fixed system unit (bootnext, snapshot export, snapshot create, update, update check,
restarts), and the polkit rule `/etc/polkit-1/rules.d/60-featheryone-mobile.rules` allows starting
exactly those units for your user, nothing else. The phone service itself runs as your user and
never escalates. The core's root service replaces this pattern with the socket and the fixed
action list above, once it is trusted.
