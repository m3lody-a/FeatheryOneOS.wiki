# Wallpaper colours

The colours of the desktop come from the current Waywallen wallpaper. One derivation turns the
wallpaper into a Material You palette, saves it where the shell reads it, and every app follows.

## The chain

1. Waywallen records the current wallpaper in `~/.config/waywallen/config.toml`
   (`global.last_wallpaper`).
2. `wallpaper-sync` (installed at `~/.local/bin/wallpaper-sync`) runs
   `caelestia-scheme-from-waywallen`, up to five times in case the wallpaper changed mid-derivation.
   When the shell's wallpaper service triggers it, it first checks
   [palette.mode](Configuration): with `fixed` the palette is left alone.
3. `caelestia-scheme-from-waywallen` finds the wallpaper file in the Waywallen database
   (`~/.local/share/waywallen/waywallen-v2.db`), extracts one frame with ffmpeg (for images, a
   seek into videos, or a composed frame for Waywallen scenes), and runs the palette generation
   inside the pipx caelestia environment. The frame is kept at
   `~/.cache/caelestia/waywallen-frame.png`.
4. The palette lands in `~/.local/state/caelestia/scheme.json`. The Caelestia shell reads it live,
   and the per-app theme scripts pick it up from there, which is how the colours reach the bar,
   the terminal, GTK and Qt apps, Steam and Discord.

Extra behaviour of the derivation, on top of what the shell does by itself:

- It picks extra accents from the wallpaper (in the content variant) so the secondary and tertiary
  colours differ from the primary one, unless `palette.multicolor` is off or a custom colour is
  set.
- It honours the [settings](Configuration): a fixed variant, forced light or dark, a custom seed
  colour, or a fixed palette that ignores wallpaper changes.
- `--preview` prints the would-be palette as JSON without applying anything (this is what
  `feathery palette preview` and the Nexus page use). `--fullres PATH` writes the extracted frame
  to a file.
- A lock file (`~/.cache/caelestia/waywallen-palette.lock`) keeps two derivations from running at
  once. If the content variant fails, it falls back to the shell's own wallpaper command.

## The settings

```bash
feathery palette preview variant=vibrant lightDark=dark
feathery palette apply mode=custom customSeed=#3a7bd5
feathery settings get
feathery settings schema
```

`preview` shows the colours the options would give, without saving or applying anything. `apply`
saves all given options at once and regenerates the palette a single time, through the same path
a wallpaper change uses, so the change reaches every app. The keys are on the
[Configuration](Configuration) page.

## The Nexus page

The settings also have a GUI: the "FeatheryOne Colours" page inside the shell's settings hub
(Nexus, under Appearance). The page is `desktop/nexus/FeatheryColours.qml`; it reads
`~/.config/featheryone/settings.json`, shows the applied palette next to a preview of the options
being chosen, and writes only through `feathery palette apply`. It offers the same modes, variants,
light/dark and multicolour options, plus preset seed colours for the custom mode.

### How it is integrated

The shell is a git clone at `~/.config/quickshell/caelestia`, and the page is not part of it, so
two files ship the integration:

- `featheryone-nexus-install` copies `FeatheryColours.qml` into
  `modules/nexus/pages/feathery/` of the clone and applies `nexus-registry.patch`, which adds the
  page to the two page registries (`PageRegistry.qml` and `PageCompRegistry.qml`).
- The user unit `featheryone-nexus-install.service` runs it once, a minute after login, when a
  Caelestia update has landed and the page is not integrated yet. It disables itself after.

The installer is careful: it refuses to run while a Caelestia update is still pending for the next
boot or while a game is running, it checks that the patch applies cleanly first, it restarts the
shell and reads its log, and if the shell does not come up clean it reverts the page and the
patch. `featheryone-nexus-install --remove` undoes the integration on demand.

The "Dark theme" switch on the shell's own Wallpaper and style page only lasts until the next
wallpaper change. The options on the FeatheryOne page are the permanent ones.
