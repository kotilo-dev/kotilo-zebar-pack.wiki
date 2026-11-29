# Bar

![The Kotilo bar with workspaces on the left, the island in the middle and status items on the right](images/bar.png)

The bar runs along the top of the screen. Its middle stays empty because the island sits there (see [[Island and control centre|Island-and-control-centre]]). Items on the right appear only while they apply, except network speed, Wi-Fi and battery.

A click on most items opens a panel in the island.

## Left side

| Item | What it does |
|---|---|
| Kotilo logo | Opens the app launcher (tooltip: "Apps (Alt+E)"). See [[Launcher]]. |
| Workspaces | One button per GlazeWM workspace. Click one to go to it. Scroll the mouse wheel over the workspaces to move to the previous or next active workspace. |
| `Paused` chip | Shown while GlazeWM is paused. Click it to resume. |
| Binding-mode chips | Shown while a GlazeWM binding mode of your own is on. Click a chip to turn that mode off. Modes whose name starts with `island-` are not shown. |
| Tiling direction | A button with a side-by-side or stacked icon. A click flips GlazeWM between side by side and stacked. |
| All windows | Opens the Windows panel, which lists the windows of every workspace. See [[Panels]]. |
| Focused window | The program name of the focused window (its title if the program name is not known). It is plain text, not a button. |

The workspace style (numbers, dots, Roman numerals or kanji) is set in [[Settings]], Bar & workspaces. With the dots style, hovering a dot shows its workspace name.

## Right side

From left to right:

| Item | Shown when | A click opens |
|---|---|---|
| Now playing (music icon and track title) | Music or video is playing | The control centre, which holds the player |
| Timer | A timer, a Pomodoro phase or the stopwatch is running | The Timer panel, on the clock that is running |
| Open tasks (list icon and a number) | There is at least one open to-do item | The To-do panel |
| Notifications (bell and a number) | There is at least one notification, not counting apps you muted | The Notifications panel |
| Muted microphone (red microphone) | The default microphone is muted | The control centre, where you unmute it |
| Keep awake (cup) | Keep awake is on | The control centre |
| Network speed (download and upload) | Always, while you are connected | The Wi-Fi panel |
| Wi-Fi | Always | The Wi-Fi panel |
| Bluetooth | Always, unless the computer has no Bluetooth adapter | The Bluetooth panel |
| Battery (charge level) | The computer reports a battery | Nothing: it is not a button |

Details:

- The timer item shows a countdown for a timer, the phase countdown for a Pomodoro, or the elapsed time for the stopwatch. If more than one runs, the countdown comes first, then the Pomodoro, then the stopwatch.
- The Wi-Fi item shows the signal strength in percent when Windows reports it. On a wired connection it shows a network icon. When you are not connected it shows a dimmed crossed-out Wi-Fi icon.
- The Bluetooth item shows the number of connected devices while Bluetooth is on, and a dimmed icon while it is off.
- The battery turns red at 20% or lower when it is not charging, and shows a charging icon while charging.

## Items you can hide

In [[Settings]], Bar & workspaces, the **Bar items** list has a switch for each of these. Turn a switch off to hide the item from the bar.

| Switch | What it hides |
|---|---|
| Tiling direction | The tiling direction button |
| All windows | The window list button |
| Now playing | The playing track |
| Timers | The running timer, Pomodoro or stopwatch |
| Open tasks | The number of to-do items left |
| Notifications | The bell with the number of notifications |
| Muted microphone | The red microphone |
| Keep awake | The cup |
| Network speed | Download and upload speed |
| Wi-Fi | Connection and signal strength |
| Bluetooth | Radio and connected devices |
| Battery | Charge level |

The logo, the workspaces and the focused window name cannot be hidden. Hiding an item only removes it from the bar. The panel behind it is still available from the control centre.

## Bar style and opacity

Settings, Bar & workspaces has three bar styles and four opacity levels:

- **Full** is edge to edge, and the island hangs from the bar's bottom line.
- **Floating** is one rounded bar inset from the screen edges. The island hangs from the top of the screen like a notch.
- **Segments** shows the left and right sides as separate pills.
- Opacity is 100%, 85%, 70% or 50%. It applies to the bar and to the island.

In the floating and segments styles, the bar lines up with GlazeWM's outer gap at the sides.
