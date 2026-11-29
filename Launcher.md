# Launcher

![The launcher with nothing typed, listing apps](images/launcher.png)

The launcher is one search box for Start menu apps, open windows, system commands, GlazeWM commands, Windows Settings pages, keyboard shortcuts and recent files. It also calculates, converts units, finds emoji, searches the web and searches your clipboard history.

## Open and close it

- Press `Alt+E`.
- Click the Kotilo logo on the left of the bar.

The panel is titled "Apps". The search box is focused and empty each time you open it. Press `Esc` or click somewhere else to close it. The back arrow in the header goes to the control centre.

The search box placeholder reminds you of the prefixes: `Apps, windows, commands · : emoji · ? web · , clipboard · = calculate`.

## Use it

![Typing a few letters in the launcher shows matching apps, windows and commands](images/launcher-search.png)

| Key | What it does |
|---|---|
| `↓` / `↑` | Move the selection |
| `Enter` | Run the selected result |
| `Ctrl+Shift+Enter` | Run the selected app as administrator |
| `Esc` | Close the launcher |

You can also click a result. The selected row shows what `Enter` will do on its right (`Open ↵`, `Go ↵`, `Run ↵`, `Copy ↵`, `Edit ↵` or `Search ↵`).

With nothing typed, the launcher lists apps: the ones you choose most come first, then the rest in name order. The number on the right of the search box is how many apps it found. It shows at most 8 results at a time.

The launcher reads the Start menu app list at most every 10 minutes and the recent files list at most every 2 minutes. A freshly installed app can take a while to show up.

## What it finds

Results are mixed in one list, best match first.

| Kind | Matches | Enter does |
|---|---|---|
| Apps | Start menu apps | Starts the app |
| Windows | Open windows on any workspace, by program name or by window title. The second line shows the title and the workspace. | Goes to that window |
| System commands | `Lock`, `Sleep`, `Sign out`, `Restart`, `Shut down` | Runs it (see below) |
| GlazeWM commands | See below | Runs the command |
| Settings pages | Windows Settings pages, and Kotilo's own `Keybindings` and `Window manager` pages | Opens the page |
| Keyboard shortcuts | Kotilo's and GlazeWM's shortcuts, by what they do or by their keys | Opens Settings, Keybindings, filtered to that shortcut |
| Recent files | Files and folders from Windows' Recent list | Opens it |

Keyboard shortcuts and recent files are searched only once you have typed at least two characters. At two characters or more, the last row is always `Search the web for “…”`.

### Fuzzy matching and frecency

You do not have to type a name in full. A match is better the nearer it is to the start of the title:

1. The title starts with what you typed.
2. A word in the title starts with it.
3. What you typed are the initials of the words. `vsc` finds Visual Studio Code.
4. What you typed appears anywhere in the title.
5. The letters appear in order with gaps. This needs at least two letters, and the letters must be close together, so a short query does not match a long name that happens to contain them.

Letters are matched without regard to case. The Turkish dotless and dotted i count as a plain i, so typing on a Turkish keyboard still finds the right app.

Results you pick often rise to the top. The launcher counts how often and how recently you chose each app, system command, GlazeWM command and Settings page, and gives the result a ranking bonus of up to 25 points. A choice from the last day counts most, and choices older than 30 days count least. A window you can switch to ranks above starting the same app again when its program name matches. The launcher remembers up to 200 choices, in the island's local storage.

### System commands

| Command | Confirmation |
|---|---|
| Lock | None |
| Sleep | None |
| Sign out | Needs a second `Enter` or click |
| Restart | Needs a second `Enter` or click |
| Shut down | Needs a second `Enter` or click |

![System commands in the launcher](images/launcher-commands.png)

Sign out, Restart and Shut down show `Closes your apps`. The first `Enter` marks the row with `Press again`. Press `Enter` again within 3 seconds to run it. If you wait longer, the row goes back to normal.

You can also type other words for them: for example `reboot` finds Restart, `log out` finds Sign out and `suspend` finds Sleep.

### GlazeWM commands

These appear only while GlazeWM is running. Commands that act on a window apply to the focused window, and they are listed only while a window is focused. The second line shows the focused window's name.

| Command | Acts on |
|---|---|
| Toggle floating | Focused window |
| Toggle fullscreen | Focused window |
| Tile window | Focused window |
| Minimize window | Focused window |
| Close window | Focused window |
| Flip tiling direction | GlazeWM |
| Pause or resume GlazeWM | GlazeWM |
| Reload GlazeWM config | GlazeWM |
| Redraw windows | GlazeWM |
| Go to workspace *N* | One entry for each workspace |
| Move window to workspace *N* | One entry for each workspace, acts on the focused window |

You can also type `ws 2`, `workspace 2` or `desktop 2` to find "Go to workspace 2", and `move 2` or `send 2` to find "Move window to workspace 2".

### Windows Settings pages

These pages open in the Windows Settings app. Type a word from the name (`wifi`, `wallpaper`, `dark mode`, `printer`) or `<name> settings`.

Display, Sound, Bluetooth & devices, Wi-Fi, Network & internet, VPN, Notifications, Do not disturb, Night light, Power & battery, Battery saver, Storage, Installed apps, Default apps, Startup apps, Personalization, Background, Colors, Themes, Taskbar, Lock screen, Mouse, Typing, Date & time, Language & region, Windows Update, Privacy & security, Accounts, Sign-in options, About this PC, Multitasking, Printers & scanners, Accessibility and Clipboard.

Only these pages can be opened, because Zebar only lets the pack open pages that are listed in its configuration.

### Keyboard shortcuts

Type `shortcut` or `keybinding` plus a word, an action such as `clipboard`, or keys such as `alt+shift+v`. Pressing `Enter` opens Settings, Keybindings with that shortcut as the filter, so you can change it there. See [[Settings]].

### Recent files

The launcher lists up to 40 of your most recently opened files and folders, newest first. They come from the shortcuts in your Windows `Recent` folder, so they appear only while Windows' "Show recently opened items" setting is on. Shortcuts whose file no longer exists, and those that point to a network location, are left out.

## Prefixes

Start the search with one of these characters to switch mode.

| Prefix | Mode |
|---|---|
| `=` | Calculator and unit conversion |
| `:` | Emoji |
| `?` | Web search |
| `,` | Clipboard history |

### Calculator

![The launcher calculating a sum](images/launcher-calc.png)

Type `=12*7`. The result shows as `= 84`. Press `Enter` to copy the result. A banner confirms it and says `Paste with Ctrl+V`.

The calculator understands `+`, `-`, `*`, `/`, `%` (remainder), `^` (power), parentheses and a leading minus. `x` and `×` also work for multiply, and `÷` for divide. You can write decimals with `.` or `,`. Powers go right to left, so `2^3^2` is 512, and `-2^2` is -4. An expression can be up to 200 characters.

A comma followed by exactly three digits, like `1,000`, looks like a thousands separator, so the launcher gives no answer instead of a wrong one.

A sum also works without the `=` when the text contains only digits, operators and parentheses, with at least one operator. Typing `(23+5)*5` shows `(23+5)*5 = 140`. A plain number or an app name never turns into a sum.

### Unit conversion

Type an amount, a unit, the word `to` and another unit: `=10 km to mi`. This also works without the `=`: type `10 km to mi` in the normal search. `in`, `->` and `=` work in place of `to`. The result shows as `10 km = 6.21371 mi` and `Enter` copies the number. Results show up to 6 significant digits.

The amount can be any calculator expression, such as `(2+3) gb to mib`. Leave it out and the amount is 1. Both units must be in the same group.

The launcher converts offline. It does not convert currencies, because that needs live exchange rates.

| Group | Units (short names; long names and plurals also work) |
|---|---|
| Length | `mm`, `cm`, `m`, `km`, `in`, `ft`, `yd`, `mi`, `nmi` (nautical mile) |
| Mass | `mg`, `g`, `kg`, `t` (tonne), `oz`, `lb` (also `lbs`), `st` (stone) |
| Temperature | `c` (Celsius), `f` (Fahrenheit), `k` (Kelvin) |
| Volume | `ml`, `l`, `gal`, `qt`, `pt`, `cup`, `fl oz` (US customary for gallons, quarts, pints, cups and fluid ounces) |
| Data | `bit`, `b` (byte), `kb`, `mb`, `gb`, `tb` (decimal), `kib`, `mib`, `gib`, `tib` (binary) |
| Time | `ms`, `s`, `min`, `h`, `d`, `wk`, `yr` |
| Speed | `m/s`, `km/h` (also `kmh`, `kph`), `mph`, `kn` (knot) |

Unit names are not case-sensitive. Long names such as `kilometers`, `inches`, `pounds` and `celsius` work too. `"` and `'` stand for inches and feet.

### Emoji

![Searching emoji with the colon prefix](images/launcher-emoji.png)

Type `:` and then a name or a word, for example `:heart` or `:smile`. `Enter` copies the emoji, and you paste it with `Ctrl+V`. With nothing after the colon, you see the first emoji of the list.

The list is a curated set of common emoji, not all of Unicode. Windows' own picker, `Win+.`, has the full set.

### Web search

Type `?` and then your search text. The one result reads `Search the web for “…”`, with `Google, in your default browser` under it. `Enter` opens the Google results page in your default browser.

You do not need the prefix: the last row of any search of two characters or more does the same.

### Clipboard history

![Searching the clipboard history with the comma prefix](images/launcher-clipboard.png)

Type `,` and then some text to search Windows' clipboard history. Only text items are listed. `Enter` puts the item back on the clipboard, and you paste it with `Ctrl+V`.

If you see `Nothing found` with nothing typed, clipboard history may be off in Windows. See [[Troubleshooting]]. For the full list with images, use the Clipboard panel (`Alt+Shift+V`, see [[Panels]]).

## Run an app as administrator

Select an app and press `Ctrl+Shift+Enter`, or `Ctrl+Shift`+click the app, as you would in the Start menu.

The selected app shows `Admin Ctrl+Shift+↵` next to `Open ↵`. While you hold both `Ctrl` and `Shift`, the hint changes to `Run as admin ↵`.

- Windows asks for consent (UAC) every time. If your company uses its own elevation tool, such as Admin By Request, that tool asks instead.
- Store apps, such as Calculator, cannot run as administrator. The launcher shows a banner that says the app can't run as administrator, because Store apps run without admin rights.
- Only apps listed in the Start menu can be started this way.
