# Mullion

A small macOS menu-bar app that moves and resizes the focused window with global keyboard
shortcuts: halves, maximize, moving a window between screens, and your own presets placed on a
10 × 10 grid. Every action is idempotent — pressing the same shortcut twice leaves the window
where it is, with no cycling through sizes. Placements respect the Dock and the menu bar, and
target the screen the window is already on.

## Install

```sh
brew install --cask vhpoet/tap/mullion
```

Or download `Mullion-<version>.dmg` from the
[Releases page](https://github.com/vhpoet/mullion-releases/releases) and drag Mullion into Applications.
The app is signed and notarized, so macOS opens it without a Gatekeeper warning.

Moving another app's windows requires Accessibility access, which macOS grants only per app and
only with your explicit consent. Mullion asks for it on first launch; if you miss the prompt, open
**Settings… → General → Open System Settings** and enable **Mullion** under Privacy & Security →
Accessibility.

## Default shortcuts

| Action | Shortcut |
| --- | --- |
| Left Half | ⌃⌥← |
| Right Half | ⌃⌥→ |
| Center Half | ⌃⌥C |
| Top Half | ⌃⌥↑ |
| Bottom Half | ⌃⌥↓ |
| Maximize | ⌃⌥↩ |
| Maximize Height | ⌃⌥⇧↑ |
| Move to Left Screen | ⌃⌥⌘← |
| Move to Right Screen | ⌃⌥⌘→ |
| Restore | ⌃⌥⌫ |

Restore puts the window back to the frame it had before Mullion first moved it. Rebind anything in
**Settings… → Shortcuts**.

## Presets

A preset is a named rectangle on a 10 × 10 grid covering the screen — drag across the grid to draw
it — with an optional shortcut of its own. Mullion ships with one, **Center** (⌃⌥⌘C). Its
**Center on screen** option keeps the size you drew but ignores where you drew it, placing the
window in the middle of the display instead.

## Updates

Mullion checks for updates itself. **Check for Updates…** in the menu bar menu checks immediately;
automatic checking is on by default and can be turned off in **Settings… → General**.

## Launch at login

Mullion registers itself as a login item on first launch. Turn it off in
**Settings… → General → Startup**.

## Uninstall

```sh
brew uninstall --zap --cask mullion
```

Installed by hand: quit Mullion from its menu bar icon, drag it from Applications to the Trash and
remove it from **System Settings → General → Login Items**.

## Building from source

```sh
bin/build     # universal, codesigned build/Mullion.app
bin/install   # build, replace /Applications/Mullion.app, relaunch
```

Maintainers cut a release with `bin/release`: it builds and notarizes `dist/Mullion-<version>.dmg`,
regenerates `appcast.xml`, updates `Casks/mullion.rb` and prints the publishing commands to run by
hand. The version comes from `CFBundleShortVersionString` in `Resources/Info.plist`.

## License

MIT — see [LICENSE](LICENSE).

## About this repository

Mullion's source is private. This repository holds the downloadable releases, the update feed the
app checks, and the public issue tracker — [report bugs or request features here](https://github.com/vhpoet/mullion-releases/issues).
