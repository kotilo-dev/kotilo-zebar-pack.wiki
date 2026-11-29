# Installation

## What you need

- Windows 11
- Zebar 3.1.1 or newer
- GlazeWM 3.x (tested with 3.9.1)

## Install from the marketplace

1. In Zebar, open the marketplace.
2. Install **Kotilo Zebar Pack**.

## Install manually

Clone the repository into `%USERPROFILE%\.glzr\zebar\kotilo-zebar-pack` and build it:

```powershell
npm install && npm run build
```

Run that inside the cloned folder. The build type-checks the code and writes the widgets into `dist/`.

The pack's helper scripts must live under a user profile path without spaces (`C:\Users\<name>\...`). See [[Troubleshooting]].

## Start the widgets

The pack has two widgets, `bar` and `island`. Start both with the `default` preset:

1. Click the Zebar tray icon.
2. Open **Widget packs** and choose **kotilo-zebar-pack**.
3. Start the `bar` widget and the `island` widget with the `default` preset.
4. Turn on *Run on startup* for both.

The default preset puts a bar on every monitor and the island on the primary monitor only.

## GlazeWM settings

Add these to `%USERPROFILE%\.glzr\glazewm\config.yaml`. They make room for the bar, keep Zebar windows out of tiling, and add the island's keyboard shortcuts.

```yaml
general:
  startup_commands: ['shell-exec zebar']
  shutdown_commands: ['shell-exec taskkill /IM zebar.exe /F']

gaps:
  outer_gap:
    top: '48px'   # the bar is 32px high; the rest is a gap below it

window_rules:
  - commands: ['ignore']
    match:
      - window_process: { equals: 'zebar' }

# Each shortcut turns on a binding mode; the island sees it, opens that panel
# and turns the mode off again. Escape is a fallback if the island is not running.
binding_modes:
  - name: 'island-control'
    keybindings:
      - commands: ['wm-disable-binding-mode --name island-control']
        bindings: ['escape']
  - name: 'island-launcher'
    keybindings:
      - commands: ['wm-disable-binding-mode --name island-launcher']
        bindings: ['escape']
  - name: 'island-power'
    keybindings:
      - commands: ['wm-disable-binding-mode --name island-power']
        bindings: ['escape']
  - name: 'island-timer'
    keybindings:
      - commands: ['wm-disable-binding-mode --name island-timer']
        bindings: ['escape']
  - name: 'island-clipboard'
    keybindings:
      - commands: ['wm-disable-binding-mode --name island-clipboard']
        bindings: ['escape']

keybindings:
  - commands: ['wm-enable-binding-mode --name island-control']
    bindings: ['alt+c']
  - commands: ['wm-enable-binding-mode --name island-launcher']
    bindings: ['alt+e']
  - commands: ['wm-enable-binding-mode --name island-power']
    bindings: ['alt+x']
  - commands: ['wm-enable-binding-mode --name island-timer']
    bindings: ['alt+shift+t']
  - commands: ['wm-enable-binding-mode --name island-clipboard']
    bindings: ['alt+shift+v']
```

Merge these into your existing sections rather than adding the section names twice. Then reload GlazeWM with `Alt+Shift+R`.

### How the shortcuts work

Zebar has no global hotkeys, so GlazeWM provides them. A shortcut turns on a GlazeWM binding mode named `island-<panel>`. The island sees the mode, opens that panel and turns the mode off again. The `escape` binding in each mode is a fallback in case the island is not running.

The island accepts a mode for any of its panels, not only the five above. The names it recognises are: `control`, `power`, `timer`, `launcher`, `clipboard`, `tray`, `audio`, `wifi`, `sysmon`, `calendar`, `bluetooth`, `appearance`, `about`, `todo`, `notes`, `settings`, `notifications`, `windows`, `weather`, `bar-settings`, `notify-settings`, `keybindings`, `wm-settings`, `rss` and `files`. To add one, copy a block above and change the name. For example, `island-windows` opens the window list.

Modes whose name starts with `island-` are not shown as chips on the bar.

You can also change the shortcuts from the island: see Keybindings on the [[Settings]] page.

## Updating

Zebar does not update a pack by itself. To update, install the new version from Zebar's marketplace screen. Restart Zebar after a change to `zpack.json`.

The [changelog](https://github.com/kotilo-dev/kotilo-zebar-pack/blob/main/CHANGELOG.md) lists what changed in each version.
