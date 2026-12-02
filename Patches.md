# Patches

Two source patches ship in `build/patches/` and are applied by the build (see
[Building Hyprland from source](Building-Hyprland-from-source)). A third patch, for the Caelestia
shell, is different in kind and described on [Wallpaper colours](Wallpaper-colours).

## hyprland-screenshare-ds-stale.patch

Applies to Hyprland, in `CScreenshareManager::isOutputDSBlocked`
(`src/managers/screenshare/ScreenshareManager.cpp`).

Direct scanout is blocked while a screenshare session shares that monitor and a frame is still
pending. Upstream also requires the session to be of the workspace-share type before a pending
shared frame blocks. The patch drops that extra condition.

Why: a shared frame is only copied on a composed commit. A stale session, one where no copy
happened for 500 ms, kept blocking direct scanout even though no frame was coming. With a
fullscreen direct-scanout client on that monitor, its next frame would wait forever. With the
patch, a stale session no longer blocks, and the screen keeps updating.

## xdph-reset-dmabuf-retries-on-resize.patch

Applies to xdg-desktop-portal-hyprland, in the screencopy portal
(`src/portals/Screencopy.cpp` and `Screencopy.hpp`).

The portal counts renegotiation attempts for DMA-BUF streams and gives up on the fallback after a
budget of retries. Upstream did not distinguish why a renegotiation happened. The patch records
the last width, height and format that triggered one; when a new frame arrives with a different
size or format, which means the window was resized and the negotiation is starting over, the retry
counter resets. The budget stays reserved for what it was meant for: a consumer that keeps
rejecting the offered modifiers.

Without it, resizing a shared window a few times could exhaust the retries and force the stream
onto a worse path even though nothing was wrong with the buffers.

## The Caelestia patch

`desktop/nexus/nexus-registry.patch` modifies two files of the Caelestia shell (its page
registries) to register the FeatheryOne Colours page. It is not applied by `build.py`; the
`featheryone-nexus-install` tool applies and reverts it in the shell clone, and it is
re-applied after every shell update by its systemd unit. It is distributed under the shell's
license (GPLv3), see `THIRD_PARTY_NOTICES.md`.
