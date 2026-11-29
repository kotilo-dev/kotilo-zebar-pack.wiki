# Island and control centre

## The idle pill

When nothing is open, the island is a small pill in the middle of the top edge. It shows the date and time, for example `Fri 27 Nov   14:05`.

Click the pill to open the control centre. Press `Esc`, or click anywhere else, to close whatever the island has opened.

What the island shows, from highest priority to lowest:

1. An open panel.
2. A banner.
3. A short indicator (volume, keyboard layout, playing track).
4. A meeting about to start.
5. The date and time.

### Notification and timer banners

A banner makes the island grow a little for a few seconds.

| Banner | Shown when | Click |
|---|---|---|
| Notification | A new Windows notification arrives from an app you have not muted. It shows the app icon, the title, and the app name with the first line of the text. If several arrive at once it adds `+N more`. It stays for 5 seconds. | Opens the Notifications panel |
| Timer finished | A countdown timer reaches zero. A soft two-note chime plays. It stays for 6 seconds. | Opens the control centre |
| Pomodoro phase | A Pomodoro phase ends: `Back to focus` (with the round and 25 min) or `Short break time` / `Long break time` (with the length). A chime plays and the next phase starts at once. | Opens the control centre |

The first time the island reads notifications after it starts, it only learns what is already there, so old notifications do not raise banners.

### Short indicators

When one of these changes, the island briefly shows an indicator. They are not shown while a panel is open, and the island ignores changes in its first two seconds.

| Indicator | Shows | For |
|---|---|---|
| Volume | A speaker icon, a dotted level meter and the number, or `Muted` | 1.6 seconds |
| Keyboard layout | `Keyboard layout` and the layout name | 1.6 seconds |
| Media | The track title and the artist, when a new track starts playing | 2.6 seconds |

### Meeting clock

If your calendar has a timed event, the pill widens and shows the meeting next to the time. It shows the meeting's name and when it starts (`in 6 min`, `now` or `2 min ago`).

It appears from 10 minutes before the event until 5 minutes after it starts. It ignores all-day events and events marked as free. Click it to open the Calendar panel. Events come from classic Outlook: see [[Troubleshooting]].

## The control centre

![The control centre with tiles, toggles, sliders, rings and the date and weather cards](images/control-centre.png)

Open it with `Alt+C` or by clicking the idle pill. The title in its header reads "Control center".

### Header buttons

The left group holds the pack's own tools. The right group holds system and Windows things. Hover a button to see its tooltip.

| Button (tooltip) | Group | Opens |
|---|---|---|
| Files | Left | The Files panel |
| To-do | Left | The To-do panel |
| Notes | Left | The Notes panel |
| Timer (Alt+Shift+T) | Left | The Timer panel |
| Weather | Left | The Weather panel |
| News | Left | The News panel |
| Clipboard (Alt+Shift+V) | Right | The Clipboard panel |
| Notifications | Right | The Notifications panel |
| Tray | Right | The Tray panel |
| Task Manager | Right | Windows Task Manager (the island closes first) |
| Settings | Right | The Settings home page |
| Power (Alt+X) | Right | The Power panel |

Each panel is described on the [[Panels]] page. Settings has its own page: [[Settings]].

### Tiles

Three tiles sit under the header.

| Tile | Shows | Click the tile | Click the round icon |
|---|---|---|---|
| Wi-Fi (or Ethernet, or Network) | The network name, or `Connected`, or `Not connected` | Opens the Wi-Fi panel | Opens the Wi-Fi panel |
| Sound | The default output device, or `Muted`, or `No device` | Opens the Sound panel | Mutes or unmutes the output |
| Bluetooth | `Off`, `On · nothing connected`, a device name, or `N devices` | Opens the Bluetooth panel | Turns Bluetooth on if it is off. If it is on, opens the Bluetooth panel. |

Turning Bluetooth off is done in the panel, so that it cannot drop a Bluetooth keyboard or mouse by accident.

### Quick toggles

Four round switches sit under the tiles.

| Toggle | What it does |
|---|---|
| `Mic on` / `Mic off` / `No mic` | Mutes or unmutes the default microphone. Hover to see its name. |
| `Awake` | Keeps the computer from sleeping. The screen still turns off and locks as usual. The bar shows a cup while it is on. |
| `Dark` / `Light` | Switches the Windows app mode between dark and light. The label shows the current mode. |
| `Snip` | Closes the island and starts Windows' screenshot tool. |

### Volume and brightness

The volume slider is a row of dots. Click or drag it to set the volume. Scroll the mouse wheel over it to change the volume in steps of 2. The number on the right is the current level.

The brightness slider below it works the same way. It appears only where the display supports brightness control, which is usually a laptop screen and rarely an external monitor. It never goes below 5.

### Rings

Four rings show CPU, RAM, Disk and the battery. The disk ring is the `C:` drive (or the first drive if there is no `C:`). A ring turns to a warning colour at 85%, or at 90% for the disk. The battery ring is labelled `Charging` while charging. Click the rings to open the System monitor panel.

### Date, weather and month

- The date card shows the weekday, the day, the month and the ISO week number. If you have an upcoming timed event today, it shows its start time and name. Click it to open the Calendar panel.
- The weather card shows the current temperature, a short description and the wind speed. Click it to open the Weather panel. It appears once weather data is available.
- The month grid starts on Monday. Click a day to open the Calendar panel for that day. Click the month title to jump back to the current month. Use the arrow buttons to move to the previous or next month. A `Today` button appears when you are away from the current month.

### Media card

While something plays, a media card appears at the bottom. It shows the album cover, the track title and the artist, with Previous, Play or pause, and Next buttons.
