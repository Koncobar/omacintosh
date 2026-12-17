# Omacintosh

Omarchy x Macintosh OS Fusion: the look and behaviour of macOS 27 on [Omarchy](https://omarchy.org), running on a 2017 iMac 5K.

<img src="docs/hero.jpg" width="880" alt="The Omacintosh desktop: a transparent menu bar with the Apple logo and Finder's menus, Clock, Calendar, Weather and Notes widgets down the left, a Finder window open on Pictures with a preview of Bay at Dusk.jpg, a Terminal showing fastfetch, file icons on the right and the Dock along the bottom">

Omacintosh rebuilds the macOS 27 desktop on Omarchy as 32 Quickshell plugins on a shared QML kit, plus Hyprland config for corners, shadows, glass and title bars. Nothing Omarchy ships is edited: built-in plugins are cloned and restyled, and a hook reports when an Omarchy update changes an original.

Sizes and colours come from a spec measured off Apple's macOS 27 UI Kit. A headless render farm draws every surface at 5120×2880 for pixel diffs against crops of the UI Kit, a blind judge compares the renders with real macOS, and frame-time gates stop changes that make the shell slower. It runs on a 27-inch iMac (iMac18,3) at the panel's native resolution, with the fixes in [omarchy-imac18-3](https://github.com/Koncobar/omarchy-imac18-3).

> [!NOTE]
> This is a personal build, and its source isn't public yet. It draws every label in Apple's San Francisco fonts, which can't be redistributed; it uses Apple's logo and product names; and there is no installer.

## Tour

The screenshots are farm renders at 2x scale with demo files, notifications and network names.

### Menu bar and Apple menu

<img src="docs/apple-menu.png" width="232" alt="The Apple menu open under the Apple logo: About This Mac, System Settings, App Store, Recent Items, Force Quit, Sleep, Restart, Shut Down, Lock Screen and Log Out koncobar">

The menu bar is 24 pt and transparent, with white or dark text picked from the wallpaper. The Apple menu opens on the press, as on macOS. The bold app name and its menus follow the focused window, and an item sends that app's own shortcut.

### Control Center and status menus

<table>
<tr>
<td valign="top"><img src="docs/control-center.png" width="349" alt="Control Center: Wi-Fi, Bluetooth and AirDrop capsules, Now Playing with Harbour Lights by The Evening Ferries, Stage Manager and Screen Mirroring buttons, Focus, and sliders for Display, Sound and Liquid Glass"></td>
<td valign="top"><img src="docs/calendar.png" width="338" alt="The calendar under the menu bar clock: December 2026 with week numbers, the 17th marked in red, a year progress bar at 96 % and Open Date &amp; Time Settings"></td>
</tr>
</table>

Control Center follows macOS 27's four-column grid, and its Liquid Glass slider sets how clear every glass surface in the shell is. Each tile opens its detail view, and the status menus (Wi-Fi, Sound, the calendar under the clock) open as the same cards. Music Recognition and Keyboard Brightness are left out: there is no backend for one and no backlight for the other.

### Notification Center and banners

<table>
<tr>
<td valign="top"><img src="docs/banner.png" width="383" alt="A Calendar notification banner below the menu bar: Design review, today at 10:00 in Studio B"></td>
<td valign="top"><img src="docs/notification-center.png" width="392" alt="Notification Center: Do Not Disturb, notifications grouped under Calendar, Software Update, Screenshot, Spotify and Reminders, each with Clear, and Clock and Calendar widgets below"></td>
</tr>
</table>

Banners are 344 pt glass cards with a 20 pt radius. A click on the clock opens Notification Center: notifications grouped by app, then widgets. The x on a collapsed stack clears the stack, as on macOS.

### Spotlight

<table>
<tr>
<td valign="top"><img src="docs/spotlight.png" width="380" alt="Spotlight searching for bay: Bay at Dusk.jpg as the top hit with a large preview, Bay Area Map.pdf under Documents, and a web search"></td>
<td valign="top"><img src="docs/spotlight-calculator.png" width="380" alt="Spotlight working out 1280*2 as 2,560, with a Copy button"></td>
</tr>
</table>

Spotlight searches apps, settings and files, and does arithmetic and unit conversion with its own parser. File search runs only while you type, and a key press reaches the screen in under 7 ms at the median. Apps launched from it rank higher next time.

### Dock

<img src="docs/dock-magnification.gif" width="760" alt="The Dock magnifying as the pointer passes along it, with the hovered app's name in a glass label above its icon">

56 pt icons on a 92 pt glass plate, magnifying to 1.75× across three slots. Finder always comes first, and Apps opens a grid of every app. Folders right of the separator open as stacks (fan, grid or list), and minimised windows get their own tiles. A launch bounces its tile until the window arrives.

### Desktop

<img src="docs/quick-look.png" width="700" alt="Quick Look showing Golden Hour.jpg, with Markup and Open with Media Viewer buttons">

<table>
<tr>
<td valign="top"><img src="docs/view-options.png" width="300" alt="Desktop View Options: icon size, text size, sort, grid spacing, label position, item info and disk switches, and a hot corner picker"></td>
<td valign="top"><img src="docs/trash.png" width="470" alt="The Trash window with three items, grid and list buttons, Put Back and Empty"></td>
</tr>
</table>

Icons stay where you drop them, saved against the nearest screen edges so a scale change keeps the layout, or snap to a grid. Rename in place, Get Info (name, comment and permissions are editable), Quick Look for pictures, PDFs, text, movies, archives and Office files, and View Options. File actions go into a 50-step undo journal, and the Trash window has Put Back and Empty.

### Windows and traffic lights

<img src="docs/window.png" width="700" alt="A Finder window with red, yellow and green traffic lights, a sidebar and the Pictures folder in columns">

Windows get a 17 pt corner radius, macOS shadows (deeper on the focused one) and a title strip with 14 pt traffic lights. Hover shows the glyphs, and the lights turn grey when the window isn't focused. Yellow minimises to the Dock, green goes full screen, and a double-click on the strip zooms.

### Mission Control

<img src="docs/mission-control.jpg" width="880" alt="Mission Control: the Finder and Terminal windows spread out with their names underneath, and the desktop strip at the top">

Mission Control lays out every window on the current Space with live thumbnails. It is also the slowest surface in the shell: at 5K its frame interval reaches 81 ms at p99, against a 25 ms budget. A faster Mission Control is part of Phase 2.

### Lock screen

<img src="docs/lock.jpg" width="880" alt="The lock screen: Thu Dec 17 and 9:31 at the top over the wallpaper, and the account picture, the name Koncobar and Enter Password at the bottom">

The date and a large clock sit at the top, and the account picture, name and password field at the bottom. Lock Screen in the Apple menu or a key brings it up.

### Volume and brightness

<table>
<tr>
<td valign="top"><img src="docs/osd-volume.png" width="306" alt="The volume display: a glass capsule under the menu bar with a speaker icon and a level bar"></td>
<td valign="top"><img src="docs/osd-brightness.png" width="306" alt="The brightness display: a glass capsule under the menu bar with a sun icon and a level bar"></td>
</tr>
</table>

The on-screen display is a 260 × 56 pt capsule. It fades in over 200 ms, holds for 1.5 s and fades out over 300 ms.

### System Settings

<table>
<tr>
<td valign="top"><img src="docs/settings-desktop-dock.png" width="380" alt="System Settings on Desktop &amp; Dock: Dock size, magnification, position, automatic hiding and background, then the desktop's hot corner, icon size and item info"></td>
<td valign="top"><img src="docs/settings-menu-bar.png" width="380" alt="System Settings on Menu Bar: Control Center and Wi-Fi shown always, Bluetooth, Sound, Display and Spotlight not shown, and the clock format"></td>
</tr>
</table>

System Settings is a 715 × 640 pt window with 24 panes and a search field that covers all of them. Panes run Omarchy's own commands underneath; anything that needs root asks through a macOS-style authentication dialog and shows its progress in the pane.

### About This Mac and Software Update

<table>
<tr>
<td valign="top"><img src="docs/about-this-mac.png" width="300" alt="About This Mac: iMac, Retina 5K, 27-inch, 2017, with a 3.8 GHz Quad-Core Intel Core i5, Radeon Pro 580 8 GB, 8 GB of memory, Macintosh HD as the startup disk and macOS Golden Gate 27.3"></td>
<td valign="top"><img src="docs/software-update.png" width="460" alt="Software Update in System Settings: macOS Golden Gate 27.3 with 10 updates available and an Update Now button, Beta updates off, and Firmware Update"></td>
</tr>
</table>

About This Mac has macOS 27's rows, and a click on the version shows the real Omarchy and Linux versions, as macOS shows its build. Software Update reports "Your Mac is up to date" or the number of updates waiting.

## Everything that's built

<details>
<summary><b>Menu bar and Apple menu</b></summary>

- 24 pt transparent bar with white or dark text to suit the wallpaper, and an optional glass background.
- The Apple menu has macOS's items and opens on the press, from either mouse button. Sleep is dimmed when the system can't sleep.
- Recent Items lists the apps you opened and the documents opened from the desktop.
- The focused app's name in bold, then its menus. Profiles cover Chrome, Firefox, terminals, Finder, text editors, Obsidian and Steam, with a generic set for the rest. An item sends the app's real shortcut.
- The app-name menu has About, Hide, Hide Others, Show All and Quit. Help searches every item in the current menus.
- Menus are glass panels with submenus, a safe triangle for moving into them, keyboard navigation and Finder's colour-tag row.
- Every app's status item sits in the bar; Allow in the Menu Bar hides any of them.
- A Force Quit window, a power alert with a 60 s countdown, and an optional Spotlight item.

</details>

<details>
<summary><b>Control Center and status menus</b></summary>

- macOS 27's four-column grid: Wi-Fi, Bluetooth and AirDrop capsules, Now Playing (2×2), Stage Manager, Screen Mirroring, Focus, and Display, Sound and Liquid Glass sliders. Each opens its detail view, and the grid works from the keyboard.
- Liquid Glass runs from Clear to Tinted and drives the glass of every surface in the shell.
- Status menus as Control Center cards: Wi-Fi, Bluetooth, Sound, Displays, Weather, the calendar under the clock, keyboard layout, camera, battery (hidden when there is none) and system updates.
- Share the connected Wi-Fi network as a QR code.
- Stage Manager: other windows wait in a strip on the left as snapshots, and a click swaps one with the front window.

</details>

<details>
<summary><b>Notifications</b></summary>

- 344 pt glass banners with a 20 pt radius.
- Notification Center from a click on the clock (a right click opens the calendar): history grouped by app, collapsible stacks, and widgets below.
- The x on a collapsed stack clears the whole stack.
- Notification Center reads and changes the notification service's own state, Do Not Disturb included.

</details>

<details>
<summary><b>Spotlight</b></summary>

- Apps, Omarchy's settings and files, with previews.
- Files come from `fd` under the home folder and a second data disk, and the search runs only while you type.
- A calculator and unit converter with its own parser.
- Apps you launch from it rank higher next time.

</details>

<details>
<summary><b>Dock</b></summary>

- 56 pt icons on a 92 pt glass plate, running-app dots, a separator, glass labels and menus.
- Magnification to 1.75× across three slots: size falls off as a cosine and neighbours spread along a sine curve.
- Finder always first. Apps is an ordinary tile that opens a grid of every app.
- The separator's menu: Turn Hiding On/Off, Turn Magnification On/Off, Position on Screen and Dock Settings. Dragging the separator moves the Dock to another edge.
- Drag an app in and the tiles part to show where it will land. Files and folders go right of the separator, Downloads among them.
- Folders open as stacks (fan, grid or list) with macOS's Sort by, Display as and View content as menus.
- An app tile takes a dropped document only if the app opens every file's type.
- The Trash tile takes drops, empties the Trash and shows full or empty.
- Minimised windows get their own tiles; Hide keeps windows out of sight without minimising.
- A launch bounces its tile (330 ms up, 330 ms down, 140 ms rest) until a window appears or 8 s pass.
- When the Dock auto-hides, a file dragged against its edge brings it out.
- Alt + Tab app switcher, with minimised and hidden apps last and badged.

</details>

<details>
<summary><b>Desktop</b></summary>

- Free icon placement saved against the nearest screen edges, so a scale change keeps the layout; Snap to Grid as a lasting mode.
- Sort by name, kind, dates, size or tags; Use Stacks; Clean Up and Clean Up By.
- Rubber-band selection, arrow keys and type-to-select.
- Rename in place, Rename N Items for batches, and colour tags.
- Get Info with editable name, comment and permissions.
- Quick Look for pictures, PDFs, text, JSON, folders, archives, movies and Office files, with Markup for pictures and PDFs.
- View Options: icon size, text size, grid spacing, label position, item info, disks.
- Context menus for items, disks, stacks, widgets and the desktop itself.
- Quick Actions: rotate, Markup, trim, Create PDF, convert and resize images, encode video, Set Desktop Picture. Share goes through LocalSend and Taildrop.
- Every file action is undoable from a 50-step journal; nothing is ever overwritten (a clash becomes "copy" or "2").
- Icons drag out to other apps as real files.
- A Trash window with Put Back, Delete Immediately and Empty.
- Widgets: Clock, Calendar, Weather, System, Now Playing, Reminders and Notes, reordered by dragging, from a gallery.
- Show Desktop from a hot corner or a key.
- Screenshot toolbar, floating thumbnail and screen recording, encoded on the GPU.

</details>

<details>
<summary><b>Windows</b></summary>

- 17 pt corners, a 1 pt edge on the focused window, macOS shadows (deeper when focused), macOS motion and a Liquid Glass blur recipe.
- A title strip on every window with 14 pt traffic lights. Hover shows the glyphs; grey when the window isn't focused.
- Yellow minimises to the Dock and focuses the next window; green goes full screen; a double-click on the strip zooms.
- Steam keeps its own buttons, which minimise to the Dock as well.

</details>

<details>
<summary><b>Mission Control and the lock screen</b></summary>

- Mission Control with live thumbnails, from a key or a four-finger swipe up.
- Lock screen with the time and date, avatar, name and password field, from the Apple menu or a key.

</details>

<details>
<summary><b>System Settings, About This Mac and the rest</b></summary>

- System Settings: a 715 × 640 pt window with a searchable sidebar, back and forward, and 24 panes: Wi-Fi, Bluetooth, Network, Energy, General, Accessibility, Appearance, Menu Bar, Spotlight, Desktop & Dock, Displays, Screen Saver, Wallpaper, Notifications, Sound, Focus, Lock Screen, Privacy & Security, Login Password, Users & Groups, Keyboard, Mouse, Printers & Scanners and Omarchy.
- Privileged actions go through a macOS-style authentication dialog and show their progress in the pane. Change Password works from Login Password.
- About This Mac, Settings ▸ General ▸ About and Software Update share one source of facts.
- Volume and brightness OSD: 260 × 56 pt, 200 ms in, 1.5 s hold, 300 ms out.
- Alert, Trash and bell sounds, with the alert volume in Sound settings.
- The look outside the shell: an Omarchy theme with Apple's dark system colours, MacTahoe for GTK, icons and cursors, Qt styled to match, and SF Pro for every app's text.
- A downloaded .deb installs as the matching Arch package; an AppImage gets its executable bit and runs.

</details>

## Before and after

Stock Omarchy 4.6.1 with its default Tokyo Night theme, against Omacintosh. Same machine, wallpaper and demo content.

<table>
<tr><th>Stock Omarchy</th><th>Omacintosh</th></tr>
<tr>
<td valign="top"><img src="docs/stock-desktop.jpg" width="380" alt="Stock Omarchy: the wallpaper with Omarchy's compact top bar of workspace numbers, clock and icons, and its dock of small icons"></td>
<td valign="top"><img src="docs/desktop.jpg" width="380" alt="Omacintosh: the same wallpaper with the menu bar, widgets, desktop icons and the Dock"></td>
</tr>
<tr>
<td valign="top"><img src="docs/stock-calendar.png" width="380" alt="Stock Omarchy's calendar: a large December 17 heading over a monospaced month grid in a square box with a blue border"></td>
<td valign="top"><img src="docs/calendar.png" width="240" alt="The Omacintosh calendar card under the menu bar clock"></td>
</tr>
<tr>
<td valign="top"><img src="docs/stock-banner.png" width="380" alt="Stock Omarchy's notification: Design review in a square box with a blue border"></td>
<td valign="top"><img src="docs/banner.png" width="370" alt="The same notification as an Omacintosh glass banner"></td>
</tr>
<tr>
<td valign="top"><img src="docs/stock-lock.jpg" width="380" alt="Stock Omarchy's lock screen: the blurred wallpaper with a square Enter Password box"></td>
<td valign="top"><img src="docs/lock.jpg" width="380" alt="The Omacintosh lock screen with the date, clock, account picture and password field"></td>
</tr>
</table>

## How it's built and checked

```mermaid
flowchart LR
  H["Hyprland 0.57<br/>Lua config"] -- "events, hyprctl" --> S["Omarchy shell<br/>(one Quickshell process)"]
  S --> P["32 plugins"]
  P --> K["macOS kit<br/>tokens, glass, SF Symbols"]
  P -- "short-lived calls" --> X["Python helpers<br/>files, Trash, Quick Look, search"]
```

Hyprland draws the windows: corners, shadows, blur and the title strips are its config. The rest is the Omarchy shell, one Quickshell process, whose 32 plugins share a QML kit holding every size, colour and glass tint, so a value measured once changes every surface that uses it. File work (copies, the Trash, Quick Look previews, Spotlight's file search) runs in Python helpers outside the shell.

The spec is measured off Apple's macOS 27 UI Kit at 2x, and a comparison table holds 171 elements with Apple's value, ours and where each was measured. A blind judge, an AI model that hasn't seen the work, gets each surface beside a crop of real macOS and has to pick the Mac. On 11 December a first judge picked ours on the Sound and calendar cards; stronger judges tell every pair apart, but on design alone give the menu bar and windows only 60 to 75 % confidence.

The render farm runs nested Hyprland instances, each with the real shell, a private home folder and a 5120×2880 headless output. A script drives each surface over the shell's IPC socket with a virtual pointer and keyboard, finds what opened by diffing frames, and crops it at 2x. Two workers render 36 surfaces in 43 seconds, against 204 seconds for 23 on the old loop, which also took over the live desktop. A kit edit reaches new pixels in about 6 seconds.

Performance is measured on the same farm: Qt's scene-graph timing for every frame, open latency from Hyprland's events, and the shell's CPU, memory and wakeups over a minute of idle. Budgets: frame cost under 16.7 ms and frame interval under 25 ms at p99, warm opens within 50 ms, no CPU at idle. The gate fails any regression from the baseline beyond a set tolerance.

All numbers are at 5120×2880 and 60 Hz, where one refresh is 16.7 ms. Before is the baseline taken ahead of the last round of work on the desktop, Dock and menus.

| Measure (budget) | Before | Now |
|---|---|---|
| Apple menu, cold open | 77 ms | 41 ms |
| Apple menu, warm open (50 ms) | 57 to 61 ms | 17 to 19 ms |
| Desktop menu, cold open | 183 ms | 26 ms |
| Desktop menu, warm open (50 ms) | 155 to 179 ms | 18 to 22 ms |
| Dock magnification, frame interval p99 (25 ms) | 18 ms | 18 ms |
| Dock drag-in, frame interval p99 (25 ms) | 19 ms | 18 ms |
| Dock drag-in, frame cost p99 (16.7 ms) | 6 ms | 1.7 ms |
| Rubber-band selection, frame interval p99 (25 ms) | 18 ms | 17 ms |
| Icon drop to next frame (50 ms) | 2.5 ms | 2 ms |
| Shell CPU, 60 s idle | 0.03 % | 0.03 % |
| Wakeups, 60 s idle | 3.7 a second | 1.6 a second |
| Shell memory (RSS) | 429 MB | 440 MB |

At the baseline the frame interval p50 was 17 ms, one frame per refresh, for the Dock and the rubber band. Two surfaces were over budget there and are scheduled: Mission Control (interval p50 32 ms, p99 81 ms, warm opens 59 to 74 ms) and Notification Center (warm opens 61 to 64 ms). A soak of 100 runs of six interactions keeps memory flat.

AI coding agents write the code, working from the measured spec and held to these gates. Between 12 and 17 December that came to more than 110 commits in the work repo (tools, measurements, notes) and more than 100 in the config repo (what runs).

## Roadmap

| Phase | What's next |
|---|---|
| 2. Keyboard and windows | The ⌘ key (Alt and Super swap places, Hyprland translates the chords, and menus print ⌘ glyphs), floating windows that remember their frames, ⌘Tab with app icons, drag tiling, the green button's menu, a faster Mission Control, App Exposé and Spaces |
| 3. Desktop depth | Widgets anywhere with the bottom gallery and dimming, Get Info windows, a name-clash dialog with progress, Show Desktop on a wallpaper click, all four hot corners, Quick Look as a window |
| 4. Finder | App icons on squircle plates, and toolkit controls that match |
| 5. System | Light mode and accent colours, the missing Desktop & Dock and Notifications settings, the login window and boot, the screen saver and wallpaper |
| 6. Spotlight and Control Center | macOS 27's Spotlight, Control Center editing, Live Activities |
| 7. The rest | The remaining smaller gaps, area by area |

Known differences today: Clean Up moves icons into place without macOS's glide; desktop icons live on the first display only; app menus print Linux shortcuts until the ⌘ key lands; GTK 4 and Electron apps can show a second title bar; the Apps grid takes up to 1.4 s to open; and Finder is folio under Finder's name.

## Credits and notices

| Project | Used for | Licence |
|---|---|---|
| [Omarchy](https://github.com/omacom/omarchy) | The desktop this builds on, and the shell plugins it clones | MIT |
| [Hyprland](https://github.com/hyprwm/Hyprland) | Compositor | BSD-3-Clause |
| [Quickshell](https://quickshell.org) | The shell toolkit | LGPL-3.0 |
| [MacTahoe icon theme](https://github.com/vinceliuice/MacTahoe-icon-theme) | App and folder icons, cursors | GPL-3.0 |
| [MacTahoe GTK theme](https://github.com/vinceliuice/MacTahoe-gtk-theme) | GTK 3 and 4 apps | MIT |
| [folio](https://github.com/omacom/folio) | The file manager behind Finder | MIT |

Omacintosh is not affiliated with or endorsed by Apple. Apple, the Apple logo, Macintosh, macOS, Finder and the other Apple names in this README are trademarks of Apple Inc. The screenshots show Apple's San Francisco fonts, installed locally on the machine; this repository doesn't contain them, or any other Apple font, sound or image. The wallpaper and every file shown on the desktop were generated for these screenshots.
