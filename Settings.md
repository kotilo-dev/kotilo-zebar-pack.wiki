# Settings

![The Settings home page](images/settings.png)

Open Settings with the **Settings** button on the right of the control centre header. The home page has an **About Kotilo** row at the top, then one row for each group of settings, then a way out to Windows Settings.

| Row | Subtitle | Opens |
|---|---|---|
| About Kotilo | `Version … · kotilo.dev` | [About](#about) |
| Appearance | Theme, wallpaper and window borders | [Appearance](#appearance) |
| Bar & workspaces | Bar style, opacity, workspace numbers, bar items | [Bar & workspaces](#bar--workspaces) |
| Notifications | Which apps the island shows | [Notifications](#notifications) |
| Keybindings | Kotilo's and GlazeWM's shortcuts | [Keybindings](#keybindings) |
| Window manager | GlazeWM gaps, window effects and behavior | [Window manager](#window-manager) |
| Windows Settings | Open the system settings app | The Windows Settings app (the island closes first) |

Each page has a back arrow that returns to this home page.

## Appearance

![The Appearance page with themes and wallpapers](images/settings-appearance.png)

### Theme

There are 17 themes: 13 dark and 4 light. They are shown in groups.

| Group | Themes |
|---|---|
| Default | Kotilo |
| Classic | Catppuccin Mocha, Tokyo Night, Gruvbox Dark, Everforest Dark |
| Popular | Nord, Dracula, Rosé Pine, Kanagawa |
| More | One Dark, Solarized Dark, Monokai, Ayu Mirage |
| Light | Catppuccin Latte, Gruvbox Light, Everforest Light, Tokyo Night Day |

Hover a theme to preview it on the island. Move the mouse away and the preview goes back. A click makes it the theme of the bar, the island and GlazeWM's window borders.

The theme sets GlazeWM's border colours: the accent colour for the focused window and a raised surface colour for the others. The pack writes those two colour lines in your GlazeWM `config.yaml` and reloads GlazeWM if they changed. See [[Privacy and system changes|Privacy-and-system-changes]].

### Wallpaper

The wallpaper list shows the images in your `Pictures\Wallpapers` folder, with a preview and a name. `.jpg`, `.jpeg`, `.png` and `.bmp` files are listed. A click sets the image as your Windows desktop wallpaper and shows `Wallpaper set`. A check mark shows the current one. If the folder has no images, the page says `No images in` followed by the folder.

## Bar & workspaces

![The Bar and workspaces page with bar style, opacity, workspace style and bar items](images/settings-bar.png)

Changes apply to the bar at once.

- **Bar:** pick **Full**, **Floating** or **Segments**. Then pick the **Opacity** of the bar's and the island's background: 100%, 85%, 70% or 50%. See [[Bar]].
- **Workspaces:** pick how the bar draws workspace buttons: **Numbers** (`1 2 3`), **Dots**, **Roman** (`I II III`) or **Kanji** (`一 二 三`).
- **Bar items:** a switch for each item on the bar. Turn one off to hide it. The items are Tiling direction, All windows, Now playing, Timers, Open tasks, Notifications, Muted microphone, Keep awake, Network speed, Wi-Fi, Bluetooth and Battery. See [[Bar]] for what each one shows.

## Notifications

![The Notifications settings page with a switch for each app](images/settings-notifications.png)

Lists the apps that have sent a notification, plus any you muted earlier, in name order. Each has a switch.

- On: `Shown in the island and counted on the bar`.
- Off: `Ignored by the island`. Its notifications are left out of the banner, the Notifications panel and the bar's count.

An app shows up here only once it has sent a notification. This filter affects the island only. Windows still shows its own notifications as usual.

## Keybindings

![The Keybindings page listing Kotilo's and GlazeWM's shortcuts](images/settings-keybindings.png)

Lists the shortcuts in your GlazeWM `config.yaml`, in three groups: **Kotilo** (the shortcuts that open an island panel), **GlazeWM** (all the others) and **Inside the island** (fixed keys, for reference). The filter box (`Filter by action or keys`) narrows the list. You can also find a shortcut from the [[Launcher]].

To change a shortcut:

1. Click the key combination. It changes to `Press keys…`.
2. Press the new keys. GlazeWM is paused while you do this, so it does not act on the keys first.
3. The pack writes the change to that one line of the config and reloads GlazeWM.

Rules:

- `Esc` on its own cancels.
- A combination needs a modifier (`Ctrl`, `Alt`, `Shift` or `Win`) plus a key. A function key can stand alone. Otherwise the page says the keys alone would take over typing.
- A combination already used by another shortcut is refused, and the page names the shortcut that has it.
- The `+` button next to a shortcut adds another key combination. A shortcut can have up to four. The small X on a combination removes it when the shortcut has more than one.
- A shortcut whose `bindings` is not a one-line list in the config cannot be edited here. Its keys are greyed out, so edit it in the config file.

A backup of the config is kept as `config.yaml.bak-appearance`.

## Window manager

![The Window manager page with GlazeWM's settings](images/settings-window-manager.png)

Shows GlazeWM's other settings from its config. Switches, choices and sizes can be changed here. A change is written to the config and GlazeWM reloads at once. Only the changed value's line is rewritten. A setting that is missing from your config is shown as `Not set in the config` and is not added.

| Section | Settings |
|---|---|
| General | Focus follows cursor; Toggle workspace on refocus; Cursor jump (and Jump when focus changes: Monitor or Window); Hide windows by (Cloak or Hide); Show all windows in the taskbar (only with Cloak) |
| Gaps | Scale with DPI; Between windows; Around the screen (Top, Right, Bottom, Left) |
| Focused window and Other windows | Border; Hide title bar; Corner style (and Corners: Square, Rounded or Small); Transparency (and Opacity) |
| Window behavior | New windows open (Tiling or Floating); Center floating windows; Floating windows always on top; Fullscreen maximizes; Fullscreen windows always on top |
| Workspaces, Window rules, Commands | Listed as they are in the config |

Notes:

- Size boxes take whole numbers: 0 to 200 px, or 0 to 100% for opacity. Press `Enter` or click away to save. A value out of range goes back to the saved one.
- Some rows are greyed out until the switch they depend on is on, such as Corners until Corner style is on.
- Opacity of 0% is fully transparent and cannot be focused.
- Border colours follow the theme. A colour swatch shows the current one, and **Change in Appearance** opens the Appearance page.
- **Edit config file** opens the config file in your `.yaml` editor (or Notepad). Workspaces, window rules and startup commands are changed in the file.
- Changing a gap updates the floating bar's alignment as well.
- The top outer gap is where you leave room for the bar. See [[Installation]].

## About

![The About page with the Kotilo projects](images/about.png)

Shows the Kotilo logo over an animated digital-rain background, a one-line description (`Open-source desktop tools that stay on your machine.`) and the other Kotilo projects: Kotilo Desktop, Kotilo Kit, Kotilo Deck and Kotilo New Tab. The foot shows the pack version (`Kotilo Zebar Pack v…`) and two buttons: **kotilo.dev** and **GitHub**, which open in your browser.

## Windows Settings

The **Windows Settings** row at the bottom of the Settings home page closes the island and opens the Windows Settings app. The [[Launcher]] can open many individual Windows Settings pages directly.
