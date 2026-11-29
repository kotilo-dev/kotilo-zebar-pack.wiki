# Troubleshooting

## Known limits

### The panels that use helpers do not work. Why?

The helper scripts must live under a user profile path without spaces, such as `C:\Users\<name>\...`. This is a security choice: a space would let another script be slipped into the command line. If your Windows user name has a space, the island's panels that use helpers will not work.

### The calendar shows the month but no events.

Calendar events need classic Outlook to be running. The island never starts Outlook itself. Open Outlook, then open the Calendar panel again. The panel says `Open Outlook to see events` when it cannot reach Outlook.

The new Outlook for Windows has no local interface to read events from, so with it the calendar shows the month only.

To see another day's events, click a day in the month grid. **Back to today** returns.

### I clicked a notification and the app started instead of coming to the front.

Some apps set a different window ID than their notifications use (Firefox, for example). Clicking their notifications starts the app instead of focusing its window. Windows does not let anyone else press a notification's own buttons, so the pack can only bring the app's window forward or start it.

## Practical checks

### The Clipboard panel says clipboard history is off.

The panel shows Windows' own clipboard history, the `Win+V` list. Turn it on in Windows: Settings › System › Clipboard. The launcher's `,` mode uses the same history, so it shows `Nothing found` while the history is off or empty.

### The Notifications panel is empty, or says Windows does not let Kotilo read notifications.

The pack needs notification access. Turn it on in Windows: Settings › Privacy & security › Notifications. Without it, the panel shows that message and the bar shows no notification count.

Also check Settings › Notifications in the pack: an app you muted there is left out of the banner, the panel and the bar's count.

### The launcher shows no recent files.

Recent files appear only while Windows' "Show recently opened items" setting is on. The launcher lists them only once you have typed at least two characters. It reads the list at most every 2 minutes.

### An app I just installed does not show in the launcher.

The launcher reads the Start menu app list at most every 10 minutes. Wait a little and open the launcher again.

### Run as administrator says the app can't run as administrator.

Store apps, such as Calculator, cannot run elevated, so the launcher shows a note instead. Only apps listed in the Start menu can be started as administrator. Windows asks for consent (UAC) every time, or your company's elevation tool does.

### The Wi-Fi panel says scanning needs location access.

Windows needs location access to scan for networks. Turn it on in Settings › Privacy › Location.

### I cannot join a Wi-Fi network from the panel.

- Passwords have 8 to 63 characters (or a 64-digit hex key).
- Company networks are joined in Windows Settings: the panel shows a **Settings** button for them.
- If the panel says the network is already saved, use **Connect** instead of **Join**.
- If it says Windows did not allow saving the network, join it in Windows Settings.

### The brightness slider is missing.

It appears only where the display supports brightness control. That is usually a laptop screen and rarely an external monitor.

### The keyboard shortcuts do nothing.

- Check that you added the GlazeWM settings from [[Installation]] and reloaded GlazeWM with `Alt+Shift+R`.
- Check that the `island` widget is running. The shortcuts work through GlazeWM binding modes, and the island turns the mode off again after it opens the panel. The `escape` binding in each mode is a fallback if the island is not running.
- Merge the settings into your existing sections rather than adding the section names twice.

### A shortcut I recorded in Settings, Keybindings is refused.

- `Esc` on its own cancels the recording.
- A combination needs a modifier (`Ctrl`, `Alt`, `Shift` or `Win`), unless it is a function key.
- A combination already used by another shortcut is refused. The message names it.
- A shortcut that is not a one-line list in the config cannot be edited in the island. Edit it in the config file.
- If the island says GlazeWM is not running, start GlazeWM first.

### Window manager shows `Not set in the config`.

The setting is missing from your `config.yaml`. The pack shows it but does not add it. Add the line in the file (use **Edit config file** on that page), and it becomes editable.

### The panels are out of date after an update.

Zebar does not update a pack by itself. Install the new version from Zebar's marketplace screen, and restart Zebar after a change to `zpack.json`. See [[Installation]].

### The window list still shows a window I closed.

Zebar's GlazeWM data does not always update when a window closes. The Windows panel hides windows you close from it. For windows closed elsewhere, the list updates when focus changes.

### Still stuck?

Open an issue on the [issues page](https://github.com/kotilo-dev/kotilo-zebar-pack/issues). Say which version you use (Settings › About Kotilo shows it), your Zebar and GlazeWM versions, and what you did.
