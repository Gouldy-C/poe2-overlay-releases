# PoE2 Overlay

**A campaign route and level-pacing overlay for Path of Exile 2.** It sits on top of the game and
tells you, step by step through Acts I–IV, where to go, what to do in each zone, what's worth
picking up, what to skip, and whether you're at the right level for the zone. It keeps up as you
play, so you don't have to tick anything off.

![The overlay in Ogham Manor at level 14: the level bar across the top, and the route panel on the right under the game's own area info](docs/overview.png)

<sub>The overlay over a real 2560×1440 screenshot from Ogham Manor at level 14. Everything that
isn't part of the PoE2 HUD is the overlay: the level bar across the top, and the route panel on
the right. In game it's plain outlined text with no boxes.</sub>

---

## What it does

### 1. The route panel: what to do, zone by zone

The campaign is split into **steps**: one for each zone or group of zones, one for each trip to
town, and one for each Ascendancy trial. The route panel shows the step you're on.

![Route panel on a zone step](docs/route-zone.png)

- **Header:** the act and step number, then the zone. Above, *Act I · Step 15 / 16* and
  *15 ◆ Ogham Manor*; here, *Act II · Step 8 / 20* and *8 ◆ The Bone Pits*.
- **Checklist:** everything to do in that zone, in order.
  - The **bright line** is what's next.
  - **Green lines** are optional pickups worth the detour.
  - **Struck-through lines** are done.
- **Grab** (green): something worth stopping for, with what you get on the right. Examples:
  "+2 passive pts", "+30 Spirit", "+10% cold res".
- **Skip** (red) / **Later** (orange): detours that aren't worth it on a fast run, with what you'd
  give up on the right. Later means you can come back for it when it's convenient.
- **Next:** the step after this one, and the level you should be by then.

**Town steps** tell you who to talk to and what you'll get:

![Route panel on a town step](docs/route-town.png)

The cyan **1.0** tags mark shortcuts that are new in PoE2 1.0, such as summoning Una straight in
the Grim Tangle without a trip to town.

**Ascendancy trials** (Sekhemas in Act II, Chaos in Act III) appear as their own steps, at the
point in the route where they're most efficient to run.

### 2. The panel moves on by itself

You don't tick anything. The overlay follows you through the game:

- **Entering a zone** moves the route to that zone's step.
- **Quest rewards tick themselves.** "You have received 2 Passive Skill Points" and "+30 to Spirit"
  tick the item that gave them.
- **Some boss deaths are recognised.** Lachlann, the Executioner and Count Geonor, for example, have
  final lines that mark their step as cleared.
- **Portalling to town to sell doesn't skip anything.** You stay on the zone's step, and the panel
  also lists that town's tasks under **In town** in case you're actually done:

![In town while still on Ogham Manor: the town's tasks are listed below the zone's](docs/route-in-town.png)

When you head on past the town, both steps complete. If you go back into the zone, it was a
selling trip and nothing changes.

You can always tick or untick items yourself (Ctrl+Alt+Space / Ctrl+Alt+Backspace), or step the
route back and forward (Ctrl+Alt+← / →).

### 3. The level bar: are you on pace?

![The level bar](docs/level-bar.png)

| Shows | What it means |
|---|---|
| **Character name** | Whose run this is. Every character is tracked separately. |
| **Lv 14** | Your level, straight from the game. |
| **Zone lvl 15** | Your target: the monster level of the zone this step takes you to. You can raise or lower it per step with Ctrl+Alt+↑ / ↓. |
| **−1** | Your level minus the target. **0 or minus is green** (at or a little under the zone, which is the plan for a fast run). **Plus is red** (you're over-levelled and could be moving faster). |
| **Zone 15** | The monster level of the zone you're standing in (— in town). |
| **⏱ 0:58:44** | Time since this character's run started. |
| **Pts 0** | Passive points collected from quests this run. |
| **☠ 0** | Deaths this run. |

Every number has a fixed-width slot, so nothing on the bar moves as numbers change.

### 4. The Select banner: which zone to pick

When you open the **world map** (or the caravan or ship map), a banner names the zone to choose
next. That helps most in the acts where you can visit places in any order. Here the Count is dead,
you're back in town, and the next stop is Act II's first zone:

![The Select banner while the world map is open](docs/select-banner.png)

It only shows while the map is open.

### 5. Edit mode: arrange it your way

Press **Ctrl+Alt+E**, or pick **Edit layout** in the tray menu. The overlay becomes clickable:

![Edit mode: Settings panel, Characters panel, size controls and grips](docs/edit-mode.png)

- **Move** any widget by dragging the bronze grip on its corner.
- **Resize** any widget with the **− 100% +** control above it (50%–250%).
- **Tick items** by clicking them. **◀ Previous step / Next step ▶** let you go back and tick
  things you did on earlier steps.
- **Settings panel:** switch any widget on or off, or any part of one. For example, hide the
  timer and deaths but keep your level.
- **Characters panel:** every character the overlay knows, with where they are in the campaign.
  **Switch** to view another character's run, or **Delete** to forget one (it asks first).

Press Ctrl+Alt+E again to finish. Positions, sizes and settings are saved.

### 6. Every character keeps their own progress

Progress is saved per character, so starting a new character never mixes up your checklist.

- **Switching characters:** the overlay works out who's playing from the game's own messages
  (level-ups, rewards) and switches to that character's run.
- **Recovering progress:** when it starts, it reads your recent game log and rebuilds where every
  character is. You can install it mid-campaign, or reinstall, without losing your place.
- **Deleted characters:** if you delete a character in game and reuse the name, the overlay sees
  it's a new character and starts fresh.

### 7. Stays out of the way

- It only shows while **Path of Exile 2 is the active window**, and only on the monitor the game is on.
- It **hides on the login and character-select screens**, and when you alt-tab away.
- In play it's completely **click-through**: your clicks always go to the game.
- It lives in the **tray** and can start with your computer (on by default; toggle it in the
  tray menu), so it's ready whenever you launch the game.

---

## Download & install

Get the latest version from **[Releases](../../releases/latest)**.

| Platform | Download | Install |
|---|---|---|
| **Windows 10 / 11** | `PoE2-Overlay-Setup-<version>.exe` | Run it. It installs for your account only (no admin prompt) and adds a Start Menu entry. |
| Windows (portable) | `PoE2-Overlay-<version>-windows-portable.zip` | Unzip anywhere and run `poe2-overlay.exe`. |
| **Debian, Ubuntu, Mint, Pop!_OS** | `poe2-overlay_<version>-1_amd64.deb` | `sudo apt install ./poe2-overlay_<version>-1_amd64.deb` |
| **Any Linux distro** | `poe2-overlay-<version>-linux-x86_64.tar.gz` | Extract, then `./install.sh` (installs into `~/.local`, no root). `./uninstall.sh` removes it. |

`SHA256SUMS.txt` lists a checksum for every file.

> **Windows says "Windows protected your PC"?** The installer isn't code-signed yet, which is
> normal for small independent tools. Click **More info → Run anyway**.

**Linux libraries:** the `.deb` pulls these in itself. For the `.tar.gz`, install them with:

```sh
sudo apt install libgtk-3-0 libayatana-appindicator3-1 libxdo3          # Debian / Ubuntu
sudo dnf install gtk3 libayatana-appindicator-gtk3 libxdo                # Fedora
sudo pacman -S gtk3 libayatana-appindicator xdotool                       # Arch
```

### Supported game clients

| | Steam | Standalone (GGG launcher) |
|---|---|---|
| **Windows** | ✓ | ✓ |
| **Linux** | ✓ Proton (including Flatpak Steam) | ✓ through Wine, Lutris or Bottles |

The overlay finds the running game by itself and reads the log file in its folder. Nothing to
configure.

## Setup tips

- **Use Windowed Fullscreen** (or Windowed) in the game's graphics options. Nothing can draw over
  exclusive Fullscreen.
- **Find a spot that doesn't cover the game's own HUD.** Under the area info in the top-right
  corner works well, as in the screenshots.
- **Linux:** the overlay needs X11 or XWayland. Global hotkeys need X11. On pure Wayland, use the
  tray menu instead.

## Hotkeys

| Keys | Action |
|---|---|
| **Ctrl+Alt+E** | Edit mode: move, resize, settings, characters |
| Ctrl+Alt+Space | Tick the next item |
| Ctrl+Alt+Backspace | Untick the last item |
| Ctrl+Alt+← / → | Previous / next step |
| Ctrl+Alt+↑ / ↓ | Raise / lower this step's target level |
| Ctrl+Alt+H | Hide / show |

The tray icon menu has the same actions, plus **Start with system**, **Start a new run**,
**Rescan log for progress** and **Open settings folder**. You can change the hotkeys in
`settings.json`.

## Is it safe? Is it allowed?

The overlay **only reads the text log the game writes**: `logs/Client.txt` in the game folder.
This is the same approach used by long-standing community tools for both Path of Exile games.

It **never** reads or changes game memory, injects anything into the game, sends input or clicks
to the game, or automates anything. Everything it shows comes from that log file, which the game
writes for anyone to read.

It doesn't connect to the internet or collect any data. Your settings and progress stay on your
computer:

- Windows: `%APPDATA%\poe2-overlay\`
- Linux: `~/.config/poe2-overlay/`

## Troubleshooting

| Problem | Fix |
|---|---|
| Nothing shows in game | Make sure the game is in **Windowed Fullscreen**, and check the overlay's tray icon is there. It only appears while the game window is active and you're in the world, not at character select. |
| "Can't find Path of Exile 2's Client.txt" | Start the game once. If it's installed somewhere unusual, set `logPath` in `settings.json` (tray → **Open settings folder**). |
| The route is on the wrong step | Use **◀ / ▶** in edit mode or Ctrl+Alt+← / →. If several steps are wrong, use tray → **Rescan log for progress**. |
| A hotkey doesn't work | Another app is using it. The overlay shows a warning in edit mode; change it in `settings.json`. |
| Overlay sits on the wrong screen | It follows the monitor the game is on. Move the game window and the overlay moves with it. |

## Feedback

Found a bug, a route step that's wrong, or a zone level that's off? Please
**[open an issue](../../issues)** and include which act and step it was.
