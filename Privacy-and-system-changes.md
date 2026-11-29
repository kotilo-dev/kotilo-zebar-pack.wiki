# Privacy and system changes

This page lists what the pack changes on your computer, what it reads, and what it sends over the network.

## How the pack runs commands

The island runs small PowerShell helpers from its own `scripts` folder. Zebar only lets it run those exact files, with no extra arguments (see `privileges` in `zpack.json`). Commands are sent to the helpers over their standard input and are checked there.

Besides the helpers, the pack may start only a short list of Windows programs, each with a fixed form of arguments: `explorer.exe` (Start menu apps, listed Settings pages, the screenshot tool, kotilo.dev and its GitHub page, your recent-file shortcuts), `rundll32.exe` (lock the screen, open a Google search), `taskmgr.exe`, and `shutdown.exe` (sign out, restart, shut down).

## What the pack changes

| Where | What changes | When |
|---|---|---|
| GlazeWM `config.yaml`, window borders | Two colour lines (the focused and the other windows' border colour) | You choose a theme in Appearance |
| GlazeWM `config.yaml`, keybindings | The `bindings:` line of the shortcut you change | You change a shortcut in Settings, Keybindings |
| GlazeWM `config.yaml`, Window manager | The line of the one value you change | You change a setting in Settings, Window manager |
| Windows wallpaper | The desktop wallpaper, from `Pictures\Wallpapers` | You click a wallpaper in Appearance |
| Windows app theme | Light or dark mode for apps | You use the `Dark` / `Light` toggle in the control centre |
| Sleep | Blocks sleep while it is on (the screen still turns off and locks as usual) | You use the `Awake` toggle |
| Brightness | The display brightness, where the display supports it | You move the brightness slider |
| Clipboard | Puts an item, a file or a path on the clipboard | You pick a clipboard item, copy a file or path in Files, or copy a result in the launcher |
| Caches | App icons and wallpaper thumbnails in `%LOCALAPPDATA%\kotilo-zebar-pack` | As you use the launcher and Appearance |
| Local storage | Your to-do list, notes, feeds, settings and launcher choices, in the widgets' local storage | As you use them |

### Window borders

Choosing a theme writes two colour lines in your GlazeWM `config.yaml`: the focused window's border colour (the theme's accent) and the other windows' border colour. The pack leaves everything else alone. A backup is made before the first change, as `config.yaml.bak-appearance`. If you want your original colours back, restore them from that backup.

### Keybindings and Window manager settings

- Settings, Keybindings rewrites the `bindings:` line of the shortcut you change and then reloads GlazeWM's config. GlazeWM is paused while you record the new keys.
- Settings, Window manager rewrites only the line of the value you change and reloads GlazeWM. A setting that is missing from your config is shown but not added.
- Both use the same backup, `config.yaml.bak-appearance`, as the border colours.

### Clipboard

The pack reads Windows' own clipboard history (the `Win+V` list). It stores nothing itself. Windows keeps the history and already leaves out content that password managers mark as private. Text previews are cut to 300 characters, and picking an item hands Windows the original, so the full content never passes through the pack.

The Files panel's copy buttons put a file on the clipboard (so you can paste it in File Explorer) or put its path on the clipboard as text. Nothing on disk is changed by the Files panel: it only reads folders, and writes to the clipboard.

### What the launcher can open

- Only the listed Windows Settings pages.
- Google searches, and only with plain characters in the search text (the text is encoded).
- Recent files, through their shortcuts in your `Recent` folder. They appear only while Windows' "Show recently opened items" setting is on.
- **Run as administrator** starts only apps listed in the Start menu, and Windows asks for consent (UAC) every time. Store apps such as Calculator cannot run elevated, and the launcher says so instead.

### Calendar and notifications

- The calendar helper attaches to a running classic Outlook. It never starts Outlook. It reads each event's title, start and end time, location, all-day flag and busy status, and nothing else.
- The notification helper reads the Windows notification list (it needs notification access in Windows). It writes nothing to disk. Titles and texts are only passed to the island to show.

## Network use

The pack uses the network for these things only:

- Zebar's own weather and IP-location lookups.
- The Weather panel's forecast request to Open-Meteo, with approximate coordinates. It is made at most every 15 minutes while the panel is open.
- A web search when you choose one in the launcher. It opens Google in your browser.
- The RSS and Atom feeds you add to the News panel. They are read when the panel opens, at most every 15 minutes, and when you press Refresh.
- Links you click open in your browser: stories in News, and kotilo.dev and GitHub from the About page.

Nothing else.

## Where your data is kept

Your to-do list, notes, news feeds, bar settings, theme choice and launcher choices are stored on your computer, in the local storage of the island and bar widgets. They are not sent anywhere.
