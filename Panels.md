# Panels

Panels are what the island grows into. Only one is open at a time. Press `Esc` or click anywhere else to close it. Most panels have a back arrow in the header that returns to the control centre (or, for settings pages, to Settings).

Most panels open from the [[control centre|Island-and-control-centre]]. Some also open from the bar or from a shortcut. Each section below says how.

Contents: [Windows](#windows) · [News](#news) · [Weather](#weather) · [Files](#files) · [Wi-Fi](#wi-fi) · [Bluetooth](#bluetooth) · [Sound](#sound) · [System monitor](#system-monitor) · [Calendar](#calendar) · [Clipboard](#clipboard) · [Tray](#tray) · [To-do](#to-do) · [Notes](#notes) · [Timer, Stopwatch and Pomodoro](#timer-stopwatch-and-pomodoro) · [Power](#power) · [Notifications](#notifications)

## Windows

![The Windows panel listing every window grouped by workspace](images/windows.png)

Lists every window GlazeWM manages, on every workspace and monitor, with its program icon.

**Open it:** click the All windows button on the left of the bar. It has no button in the control centre and no default shortcut. You can add one: see [[Installation]] (`island-windows`).

- The list is grouped by workspace. The heading reads `Workspace N`, with `· current` for the workspace you are on.
- The search box (`Search windows`) filters by program name or window title. The number on its right is how many windows are listed.
- `↑` and `↓` move the selection. `Enter`, or a click, closes the panel and switches to that window's workspace and focuses it. A minimised window is restored.
- The X on a row, or `Delete` on the selected row, closes that window. The list stays open so you can close several in a row. Closing asks the app to close, as its own X button would, so an app can still ask you to save.
- **Close all** closes every listed window, after a second click (`Click again`) within 3 seconds to confirm. While you are searching, the button reads **Close these** and closes only the matches.

## News

![The News panel showing stories from several feeds](images/news.png)

Shows stories from your RSS and Atom feeds, newest first.

**Open it:** the **News** button (RSS icon) at the top left of the control centre.

The panel has two tabs, **Stories** and **Feeds**. It opens on Feeds when you have none yet.

- **Stories:** a click on a story closes the panel and opens it in your default browser. Each story shows its feed and its age. With more than one feed, a row of buttons (**All** and one per feed) narrows the list. At most 80 stories are listed.
- **Feeds:** paste a feed address into the box (`Paste a feed address (RSS or Atom) and press Enter`) and press `Enter`. If you leave out `https://`, it is added. The pack reads the feed first, so a wrong address is reported instead of added, and a feed that is already in the list is refused. Each feed shows its story count, or the reason it could not be read. The X removes a feed.
- **Refresh** reads the feeds again.

Feeds are read by a helper, because most feeds cannot be read from the page. They are read when the panel opens, at most every 15 minutes, and when you press Refresh. Only `http` and `https` story links open.

## Weather

![The Weather panel with the current conditions, the next 24 hours and seven days](images/weather.png)

Shows the weather now, the next 24 hours and the next 7 days.

**Open it:** the **Weather** button (cloud icon) at the top left of the control centre, or click the weather card in the control centre.

- **Now:** temperature, a short description, your approximate town, the day's high and low, `Feels`, `Humidity` and `Wind`, plus sunrise, sunset and the UV index when it is at least 1.
- **Next 24 hours:** a strip from the current hour. Scroll the mouse wheel over it to move it sideways. The chance of rain shows only when it is 20% or more.
- **7 days:** each day with its rain chance and a bar for the low to high range. A dot on today's row marks the current temperature.

The forecast comes from Open-Meteo, for the approximate location of your public IP address. It is refreshed while the panel is open when the last one is more than 15 minutes old. The foot of the panel shows `Open-Meteo · updated` and the time.

## Files

![The Files panel at the top, listing main folders and drives](images/files.png)

Browses the folders on your computer. Each row can open the item, copy the file itself, or copy its path.

**Open it:** the **Files** button (folder icon) at the top left of the control centre.

The panel starts at the top, headed `This PC`, with **Home**, **Desktop**, **Documents** and **Downloads**, then your drives with their free space. It starts at the top every time you open it.

![Inside a folder in the Files panel](images/files-folder.png)

A folder lists its subfolders first, then its files, each by name, with the size and date. Hidden and system files are not listed. A folder shows at most 500 entries, and the panel says `Showing the first 500 of N items` when it cuts the list.

The search box (`Search this PC` or `Search this folder`) filters the current folder by name.

| Key | What it does |
|---|---|
| `↑` / `↓` | Move the selection |
| `Enter` | On a folder, go into it. On a file, open it in its default app. |
| `Ctrl+Enter` | Open the selected item outside the island: a folder in File Explorer, a file in its default app |
| `Backspace` | With an empty search box, go up one folder |
| `Ctrl+C` | Copy the selected file or folder, so you can paste it in File Explorer |
| `Ctrl+Shift+C` | Copy the selected item's path as text |

If text in the search box is selected, `Ctrl+C` copies that text as usual. The **Up** button also goes up one folder. From the root of a drive, it returns to the top.

Each row has three buttons on its right:

| Button | What it does |
|---|---|
| Open | Opens a folder in File Explorer, or a file in its default app |
| Copy | Puts the file or folder on the clipboard. Paste it in File Explorer with `Ctrl+V`. |
| Copy path | Puts the full path on the clipboard as text |

A click on a folder row goes into it. Copying closes the panel and shows a banner. Nothing on disk changes: the panel only reads folders and writes to the clipboard.

## Wi-Fi

![The Wi-Fi panel with the current network and the networks in range](images/wifi.png)

Shows your connection and the Wi-Fi networks in range, and lets you connect.

**Open it:** the Wi-Fi tile in the control centre, or the network speed or Wi-Fi item on the bar.

- The top card shows the current network with its signal strength, IP address and download and upload speed. **Disconnect** leaves the network. With no connection it says `Pick a network below`, and with no Wi-Fi adapter `No Wi-Fi adapter`.
- **Networks** lists the others in range, with signal bars and a lock for secured networks. The refresh button (`Scan again`) scans again. The gear button (`Wi-Fi settings`) opens Windows' Wi-Fi settings.
- **Connect** joins a network Windows already has saved.
- **Join** is for a new network. An open network joins at once. For a password-protected one, a password row opens: type the password, use the eye button to show or hide it, then press `Enter` or **Connect**. `Esc` closes that row only, not the panel. Passwords have 8 to 63 characters (or a 64-digit hex key).
- Company networks show a **Settings** button, because they are joined in Windows Settings.

Scanning needs location access in Windows: Settings › Privacy › Location. The panel says so if it is missing.

## Bluetooth

![The Bluetooth panel with connected and paired devices](images/bluetooth.png)

Shows the Bluetooth radio and your paired devices.

**Open it:** the Bluetooth tile in the control centre, or the Bluetooth item on the bar.

- The top card has **Turn off** / **Turn on** for the radio. If a Bluetooth keyboard or mouse is connected, turning off asks first: the button changes to **Turn off anyway** and the card warns that your keyboard and mouse will disconnect. Click again within 4 seconds.
- **Connected** and **Paired** list your devices with the connection state and the battery level when known.
- Audio devices have a **Connect** or **Disconnect** button. A disconnected audio device stays silent until you connect it here again.
- New devices are paired in Windows. The **Bluetooth settings** button at the bottom opens that page.

## Sound

![The Sound panel with output devices, per-app volumes and inputs](images/sound.png)

Controls the volume, the output and input devices and the volume of each app.

**Open it:** the Sound tile in the control centre.

- The top row has a mute button and the volume slider (click, drag or scroll the dots).
- **Output** lists the playback devices. Click one to make it the default.
- **Apps** lists the apps using sound. Each has its own mute button and volume slider. It says `No app is using sound` when none does.
- **Input** lists the microphones. Click one to make it the default.

## System monitor

![The System panel with CPU, memory and network charts and a process list](images/sysmon.png)

The panel is titled **System**.

**Open it:** click the rings (CPU, RAM, Disk, battery) in the control centre.

- Three charts show the last 60 readings of CPU use, memory use and network traffic (download and upload).
- A list shows the busiest processes. The **CPU** and **Memory** tabs switch between the top processes by CPU use and by memory. Each row shows the CPU share and the memory. Processes with the same name are grouped, with a count such as `×3`. The list refreshes every 3 seconds.
- **Task Manager** closes the island and opens Windows Task Manager.

## Calendar

![The Calendar panel with today's and tomorrow's events](images/calendar.png)

Shows your Outlook events for today and tomorrow, or for any day you pick.

**Open it:** click the date card or a day in the month grid in the control centre, or click the meeting pill in the idle island.

- With no day picked, it shows **Today** and **Tomorrow**. All-day events show as chips. Timed events show the start and end time, the title and the location.- Click a day in the month grid to see only that day. **Back to today** returns.
- `Nothing planned` means the day has no events. `Open Outlook to see events` means Outlook is not running.

Events come from classic Outlook, which must be running: the pack never starts Outlook. It reads only each event's title, start and end time, location, all-day flag and busy status. It does not read the event text, the organiser or the attendees. The pack reads the calendar every five minutes. The new Outlook for Windows has no local interface to read from. See [[Troubleshooting]].

## Clipboard

![The Clipboard panel listing Windows clipboard history](images/clipboard.png)

Windows' own clipboard history, the same list as `Win+V`.

**Open it:** `Alt+Shift+V`, or the **Clipboard** button on the right of the control centre header.

- The search box (`Search clipboard`) filters the text items.
- `↑` and `↓` move the selection. `Enter`, or a click, puts the item back on the clipboard and closes the panel. A banner says `Paste with Ctrl+V`.
- `Delete` removes the selected item from the history. The X on a row does the same.
- **Clear all** empties the history after a second click (`Click again`) within 3 seconds.
- Items are text, images, files or other content. Text previews are cut to 300 characters, but picking an item hands Windows the original, so you paste all of it. Each item shows its age (`now`, `5m`, `2h`, `3d`).

If the panel says `Clipboard history is off. Turn it on in Settings › System › Clipboard.`, turn it on in Windows.

## Tray

![The Tray panel with the system tray icons](images/tray.png)

Shows the icons from your Windows system tray in a grid.

**Open it:** the **Tray** button (three dots) on the right of the control centre header.

Left-click an icon as you would in the tray. Right-click and middle-click send a right or middle click to that app's icon. Hover an icon to see its tooltip. `No tray icons` means there are none.

## To-do

![The To-do panel with open and ticked tasks](images/todo.png)

A short task list.

**Open it:** the **To-do** button at the top left of the control centre.

- Type in the box (`Add a task`, up to 200 characters) and press `Enter` to add a task.
- Click a task to tick it off, and again to untick it. The X deletes it.
- Open tasks come first, newest on top. Ticked ones follow until you press **Clear done**.
- The foot shows `N left`, or `All done`.

The bar shows the number of open tasks. The list is saved on your computer and survives restarts.

## Notes

![The Notes panel with a free text area](images/notes.png)

A scratchpad with one free text.

**Open it:** the **Notes** button at the top left of the control centre.

Type in the area. Your text is saved automatically half a second after your last key press, and at once when the panel closes. The limit is 20,000 characters, and the foot shows the count.

## Timer, Stopwatch and Pomodoro

![The Timer panel with presets and controls](images/timer.png)

**Open it:** `Alt+Shift+T`, the **Timer** button at the top left of the control centre, or the timer item on the bar. The panel opens on the clock that is running.

The header has three tabs.

**Timer**

- Presets: 1, 5, 10, 15, 25 and 45 min. The default is 5 min.
- Buttons: **Reset**, **Start or pause**, and **+1**, which adds a minute and is disabled while the timer runs. A timer can be from 1 minute to 24 hours.
- At zero, a chime plays, the island shows a `Timer finished` banner, and the timer resets.

**Stopwatch**

- Buttons: **Reset**, **Start or pause**, and **Lap**, which works while it runs.
- The three latest laps show (`Lap 2 · …`). The stopwatch keeps up to 20.

**Pomodoro**

- A focus phase is 25 minutes, a short break 5 minutes, and a long break 15 minutes after every fourth focus round. Dots show the round.
- Buttons: **Reset**, **Start or pause**, and **Skip to the next phase**.
- When a phase ends, a chime plays and a banner names the next phase, which starts at once.

All three keep running while the panel is closed, and the bar shows the running one. They are not kept when you restart the island.

## Power

![The Power panel with Lock, Sleep, Sign out, Restart and Shut down](images/power.png)

**Open it:** `Alt+X`, or the **Power** button on the right of the control centre header.

Five buttons: **Lock**, **Sleep**, **Sign out**, **Restart** and **Shut down**. Lock and Sleep act on the first click. The other three close your apps, so the first click changes the button to `Click again`. Click again within 3 seconds to run it.

## Notifications

![The Notifications panel grouped by app](images/notifications.png)

The Windows notification list, grouped by app.

**Open it:** the **Notifications** button on the right of the control centre header, the bell on the bar, or a click on a notification banner.

- A click on a notification closes the panel and brings that app's existing window to the front. If the app has no window, it starts the app. Windows does not let anyone else press a notification's own buttons.
- The X on a notification removes it, from Windows too. The X on an app's heading clears that app.
- **Clear all** removes everything listed, after a second click (`Click again`) within 3 seconds.
- **Windows** opens Windows' notification settings.
- Apps you muted in [[Settings]], Notifications are left out of the list, the banner and the bar's count.

The panel lists the newest 100 notifications Windows holds. It reads them every 4 seconds, or every 2 seconds while the panel is open. If Windows does not let the pack read notifications, the panel tells you to turn on notification access in Settings › Privacy & security › Notifications. See [[Troubleshooting]].
