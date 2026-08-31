# Mullion

A small macOS menu-bar app that moves and resizes the focused window with global keyboard
shortcuts: halves, quarters, thirds, maximize, moving a window between screens, and your own presets
placed on a 10 × 10 grid. Every action is idempotent — pressing the same shortcut twice leaves the
window where it is, with no cycling through sizes. Placements respect the Dock and the menu bar, and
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

## The menu

Mullion's menu-bar icon runs every action itself — the groups below are its submenus, presets are
listed under them, and `Restore to 1432 × 918` shows the frame Restore would go back to. The top of
the menu reports what the last command did, including a size an app refused to take
(`Last: Left Half — the app kept it 1500 wide`), and warns when a shortcut isn't registered or
Accessibility access is off.

## Default shortcuts

Defaults follow Rectangle's, so nothing needs relearning. Rebind anything in
**Settings… → Shortcuts**.

| Group | Action | Shortcut |
| --- | --- | --- |
| Halves | Left Half | ⌃⌥← |
| | Right Half | ⌃⌥→ |
| | Center Half | ⌃⌥C |
| | Top Half | ⌃⌥↑ |
| | Bottom Half | ⌃⌥↓ |
| Quarters | Top Left | ⌃⌥U |
| | Top Right | ⌃⌥I |
| | Bottom Left | ⌃⌥J |
| | Bottom Right | ⌃⌥K |
| Thirds | Left Third | ⌃⌥D |
| | Center Third | ⌃⌥F |
| | Right Third | ⌃⌥G |
| | Left Two Thirds | ⌃⌥E |
| | Right Two Thirds | ⌃⌥T |
| Maximize | Maximize | ⌃⌥↩ |
| | Almost Maximize | — |
| | Maximize Height | ⌃⌥⇧↑ |
| Move to Screen | Left | ⌃⌥⌘← |
| | Right | ⌃⌥⌘→ |
| | Above | ⌃⌥⌘↑ |
| | Below | ⌃⌥⌘↓ |
| Restore | Restore | ⌃⌥⌫ |

Restore puts the window back to the frame it had before Mullion first moved it, and keeps that
baseline until you move the window yourself.

## Presets

A preset is a named rectangle on a 10 × 10 grid covering the screen — drag across the grid to draw
it — with an optional shortcut of its own. Mullion ships with one, **Center** (⌃⌥⌘C). Its
**Center on screen** option keeps the size you drew but ignores where you drew it, placing the
window in the middle of the display instead.

## Window gap

**Settings… → General → Window gap** puts a margin, 0 to 64 pt, between snapped windows and the
screen edges. It applies to halves, quarters, thirds, maximize and presets; screen moves and Restore
keep the frame they are given.

## Pause and excluded apps

**Pause Mullion** in the menu releases every shortcut until you resume — the icon dims while paused,
and a relaunch always starts active. Menu items and `mullion://` URLs stay off while paused.

**Settings… → General → Excluded apps** releases the shortcuts only while a listed app is in front,
so that app receives them instead. Mullion's menu still moves an excluded app's window, since that
was asked for explicitly.

## URL scheme

Every action is scriptable, and runs exactly what the shortcut runs:

```sh
open "mullion://action/left"      # any action id: right, topLeft, leftThird, maximize, restore, …
open "mullion://preset/Center"    # a preset by name, case-insensitive
```

Action ids are the raw names above (`left`, `right`, `center`, `top`, `bottom`, `topLeft`,
`topRight`, `bottomLeft`, `bottomRight`, `leftThird`, `centerThird`, `rightThird`, `leftTwoThirds`,
`rightTwoThirds`, `maximize`, `almostMaximize`, `maximizeHeight`, `moveToLeftScreen`,
`moveToRightScreen`, `moveToScreenAbove`, `moveToScreenBelow`, `restore`) and are stable across
versions. A URL moves the window of whichever app is in front — Mullion never activates itself.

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

## License

MIT.

## About this repository

Mullion's source is private. This repository holds the downloadable releases, the update feed the
app checks, and the public issue tracker — [report bugs or request features here](https://github.com/vhpoet/mullion-releases/issues).
