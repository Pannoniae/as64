<p align="center">
  <img src="docs/img/banner.jpg" alt="AS64: Men of War: Assault Squad 2, 64-bit" width="900">
</p>

<h1 align="center">AS64</h1>

<p align="center">
  <b>Men of War: Assault Squad 2, rebuilt as a native 64-bit game.</b><br>
  The same game, the same maps, the same mods. There is no 4 GB memory limit. The frame rate is two to three times higher.<br>
  Many old bugs are fixed.
</p>

<p align="center">
  <a href="https://github.com/Pannoniae/as64/releases/latest/download/AS64Launcher.exe"><b>⬇&nbsp; Download the AS64 Launcher</b></a><br>
  <sub>Windows 10 or 11 · about 2 MB · you need Men of War: Assault Squad 2 on Steam</sub>
</p>

<p align="center">
  <a href="https://github.com/Pannoniae/as64/releases/latest"><img src="https://img.shields.io/github/v/release/Pannoniae/as64?label=latest&color=2ea043" alt="Latest version"></a>
  <a href="https://github.com/Pannoniae/as64/releases"><img src="https://img.shields.io/github/downloads/Pannoniae/as64/total?label=downloads" alt="Downloads"></a>
  <a href="https://discord.gg/g6vS9CbUUY"><img src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://steamcommunity.com/sharedfiles/filedetails/?id=3843276832"><img src="https://img.shields.io/badge/Steam-Workshop-1b2838?logo=steam&logoColor=white" alt="Steam Workshop"></a>
</p>

---

AS64 does not replace your game. The original game, your saves and your Workshop mods do not change. You can start
either game at any time.

**[Install](#install) · [What you get](#what-you-get) · [Conquest](#conquest) · [The launcher](#the-launcher-notes-for-players) ·
[Mods](#mods-and-modes) · [The files on the Releases page](#the-files-on-the-releases-page) ·
[Problems](#when-something-does-not-work) · [Full help and privacy](HELP.md)**

## Install

**The AS64 Launcher installs and updates AS64.** It is the only file that you must download.

1. Download **[AS64Launcher.exe](https://github.com/Pannoniae/as64/releases/latest/download/AS64Launcher.exe)**.
   Download it only from this page.
2. Start the launcher. Windows can show *"Windows protected your PC"*, because the launcher has no paid certificate yet.
   If you see this message, choose **More info**, then **Run anyway**.
3. Choose **Install**, **Install to another folder...** or **Run from here**. **Install** does not need administrator
   rights.
4. Choose what the launcher may share with us. Then press **Save**. ([What the launcher shares](#privacy-in-short).)
5. Select **AS64**. Then press **Play**. The first time, the launcher downloads AS64 and puts it into the game folder.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/launcher-dark.png">
    <img src="docs/img/launcher-light.png" alt="The AS64 Launcher: AS64 selected, the Play button, what is new, and the open multiplayer games on the right" width="900">
  </picture>
</p>
<p align="center">
  <img src="docs/img/first-start-install.png" alt="Step 3: Install, Install to another folder, or Run from here" height="330">
  &nbsp;
  <img src="docs/img/first-start-sharing.png" alt="Step 4: what the launcher shares, each item with its own switch" height="330">
</p>

> [!IMPORTANT]
> **Do not unpack `AS64.7z` into your game folder, even if an older guide tells you to.** A copy that you install
> manually does not update itself. All players in a multiplayer match need the same version. Use the launcher.

**Do you already have AS64?** Start it as usual. It updates itself one last time and then opens the launcher. Continue
with step 3. Your saves and settings stay. (If your AS64 is older than 1.0.0, it does not update itself. Start with
step 1.)

**To check your download**, calculate its SHA-256 with `certutil -hashfile AS64Launcher.exe SHA256`. Compare the result
with the SHA-256 under "Checking your download" in the
[release notes](https://github.com/Pannoniae/as64/releases/latest).

### What your PC needs

| | |
|---|---|
| The game | Men of War: Assault Squad 2 on Steam, installed |
| Windows | Windows 10 version 1703 or newer, 64-bit |
| Processor | A processor with SSE4.2 (almost all PC processors since about 2011) |
| Graphics | Direct3D 11 |
| Linux, Steam Deck, Mac | Through Proton or Wine. **We have not tried this on real hardware yet**: [how to do it](HELP.md#linux-steam-deck-and-mac) |

## What you get

<p align="center">
  <img src="docs/img/vanilla-vs-as64.jpg" alt="The same scene side by side: the original game at 96 FPS, AS64 at 715 FPS" width="900"><br>
  <sub>The same scene on the same PC. A quiet scene such as this one shows the largest difference. In a normal battle, expect two to three times the frame rate.</sub>
</p>

### Why

- **No more out-of-memory crashes.** The original game is a 32-bit program with a limit of 4 GB. AS64 does not have this
  limit. Large 8v8 maps, heavy mods and long matches use the memory that your PC has.
- **Much faster.** In normal play, AS64 runs two to three times faster than the original game at maximum settings.
- **No stutter when the camera moves.** The game does not wait for the simulation before it draws the picture.
- **A sharp interface at any resolution.** The interface scales and the fonts are sharp at 1440p and 4K. The menu is not
  stretched or blurred.
- **Faster loading.** Workshop mods load directly from the Workshop folder. There is no long "Mounting resources..." step
  and no second copy on your disk.

<p align="center">
  <img src="docs/img/interface-1440p.jpg" alt="AS64 at 2560x1440: the interface drawn sharp at its real size" width="900">
</p>

### Multiplayer

- **Rejoin after a crash or a disconnect**, at any point of the match. Choose **Rejoin last match** in the main menu. The
  host's game saves the match, and all players load it together. You get the same seat and the units that survived.
  - In an unranked match, the host can accept or refuse a player who wants to return.
  - In a ranked match, a player can return up to three times. The opponent does not have to agree.
- **Saved multiplayer matches.** The host's game saves the match automatically every five minutes and keeps the last ten
  saves. The host can change this interval in the lobby. You can load a saved match again for all players.
- **Matchmaking.** The original game removed this feature. AS64 restores it.
- **The AS64 chat room.** It is next to the Community tab, and is much more reliable than the old community chat.
- **Choose your start point.**
- **Find a map quickly.** When you host a match, you can search the map list. If the map names contain the necessary
  tags, you can also filter the list.
- **The loading screen shows which players are not ready.** The host can kick a player from this screen.
- **The known causes of "out of sync" are fixed.** If a match still goes out of sync, the launcher sends us a report,
  but only if you share those reports.
- **Lobby settings stay.** They do not reset while you set up a match.

> [!NOTE]
> You cannot play AS64 online with players of the original game. All players in a match need AS64 in the same version.
> The launcher keeps your version up to date.

### Conquest

**Conquest** is a new mode in version 1.3. You lead one battalion through several linked battles on one front line. The
units that you lose affect the next battle. Conquest needs a mod with Conquest lists, such as RobZ Realism.

- **Play with friends or alone.** Start Conquest from the multiplayer menu or the single player menu. The AI can take the
  free seats. For this, the host needs the Airborne DLC.
- **Units keep their condition** from battle to battle: men, ammunition, weapons, fuel and experience. Between battles,
  you refill them from your stocks.
- **Captured equipment.** Enemy vehicles and guns that you hold at the end of a battle join your battalion.
- **Campaigns.** A campaign has five sectors on one road. Each operation moves the front by one sector and is one year
  later. Before each new operation, you keep your formation or take a new one.
- **The host sets the rules**, for example the points to win, the length of the front line and how much comes back after
  each battle.

How to start: [HELP.md, Conquest](HELP.md#conquest).

### Gameplay

- **Aiming bugs are fixed.** Units do not point their guns at the ground when the enemy is directly in front of them.
- **More keys in direct control.** Mouse 4 takes a grenade in hand. Mouse 5 changes to the next weapon. The number keys 1
  to 8 select weapons for infantry and vehicles.
- **A key map.** A picture of your keyboard and mouse shows what each key does. You can search for an action, change its key
  and find keys that do two things.
- **Many crashes and memory errors are fixed** in all parts of the game.
- **Fuller battle sound, from version 1.2.31.** Busy battles lose fewer sounds. New profiles can play more sounds at the
  same time.

### Trenches, in Enhanced mode only

From version 1.3.5, you can dig your own trenches in a match. How to do it: [HELP.md, Trenches](HELP.md#trenches).

- **Trench Engineers** dig them. This is a team of two men for 100 MP, and every army has it.
- **Any length and shape.** Draw normal or deep trenches as lines on the ground.
- **Build on them.** Add open or roofed firing positions, pits for mortars and guns, gun ramps, and walls of timber or
  sandbags.
- **Fight from them.** Soldiers shoot from the firing positions and windows. You can move guns and machine guns into their
  pits.
- **They wear down.** Under fire, trenches collapse, roofs fall in and timber burns. Trench Engineers can repair them. Tanks
  can cross trenches.

A mod can change the trenches or leave them out.

### New orders and controls, in Enhanced mode only

- **Spread.** Select several units. Then right-click and drag to draw a front. Your units take the best places along it:
  cover, windows, floors of buildings, and places where only the turret of a tank shows. You see the places before you
  release the button. With **Dig In**, soldiers on open ground build their own cover.
- **Ferry.** Press **L**, then draw a pickup zone and a drop-off zone. A vehicle or boat carries soldiers and guns between
  the two zones until you give it another order.
- **Reverse.** Press **Y**, then click a point. Tanks, guns and soldiers move back to that point and keep their front
  toward the place they came from.
- **More than 10 units in one selection.** Set your limit in **Options**, **Game**.
- **Ammo Lock.** Lock a gun to one type of shell or to a group of shells. A badge shows the loaded round.
- **Target rules.** Choose which enemies your units fire at by themselves.
- **Burst mode.** Switch machine guns and automatic cannons between full automatic fire and short bursts. Bursts are more
  accurate.
- **Path Mode and convoys.** Choose how vehicles find their way. Vehicles in a convoy drive in a column behind a leader.
- **Easier item pickup.** The crate button opens a list of the items within 20 m.
- **Realistic vehicle driving.** Engine power, weight, grip and slope control how vehicles drive. This needs a mod with the
  data, such as RobZ Realism. The host can turn it off.

### Replays

- **A timeline shows the fights, flags and losses.** You can jump to any time, follow units, and read a match report.
- **Watch together.** Up to 8 players can watch a replay at the same time over Steam.
- **Record videos.** Make camera paths with slow motion and record them.
- **AS64 keeps your last 20 replays** and gives them clear names. You can protect a replay so that it stays.

### Map editor

- **The editor is also 64-bit.** You can test co-op missions alone with **Solo** in F3. To change mods in the editor, press
  **F1**, then **Esc**.
- **Work together.** Up to 16 people can edit one map at the same time, over Steam or a local network. They can also test
  the map together.
- **Recovery copies.** The editor keeps copies of your work. After a crash, choose **Recover**.

## The launcher: notes for players

- **It keeps everything up to date.** The launcher updates itself. It updates AS64 when you press **Play**. Before it
  installs a release, it checks the release against our signature.
- **You do not have to wait for the update check.** You can play your installed version while the launcher checks for
  updates. In a multiplayer match, all players still need the same version.
- **If you close the window, the launcher continues to run next to the clock.** To exit, right-click the icon. To change
  this, open **Tools** and switch off **Minimize to tray when closed**.
- **Open multiplayer matches are in the list on the right.** The list shows the host, the map, the number of players and
  the mods. **Join** starts AS64 and takes you to the match. Steam must be running.
- **Set up your mods before the game starts.** Choose **Mods...**. Turn mods on or off and change their order. The window
  tells you why a mod cannot load. **Share list** copies your list as text. Your friend copies the text and presses
  **Paste list** to turn on the same mods.
- **Edit a map with a friend.** Type the session code from your friend's editor below the list of matches. Then press
  **Open editor and join**.
- **Did your game crash in a match, and is an update available?** Press **Play**. For 30 minutes, the launcher starts the
  same version again so that you can rejoin.
- **Is a new version worse for you?** Select an older version in the **Version** list. The launcher keeps that version
  until you select **Latest** again.
- **Do you want to try testing versions?** Select **Testing (pre-release)** in the **Channel** list. The testing versions
  then show in the **Version** list.
- **Does AS64 not start, or does it behave incorrectly?** Choose **Tools**, **Verify AS64 files**. The launcher repairs
  the files that are different.
- **Does AS64 crash at startup three times in a row?** The launcher offers the previous version.
- **It also starts the original game and both editors.** You can use it as your only shortcut.
- **You can start the launcher from Steam.** Choose **Tools**, **Add launcher to Steam library**. Steam restarts once.
- **Report a problem...** sends us a description with pictures, videos, files or links. The limit is 10 files and 10 MB
  together. The launcher gives you a code to quote on [Discord](https://discord.gg/g6vS9CbUUY). It does not send the
  report until you press **Send**.
- **Light or dark:** use the **Theme** list at the top. The launcher is in English, Russian and Chinese.
- **Uninstalling** (**Tools**, **Uninstall launcher...**) removes only the launcher, with its settings, logs and downloaded
  packages. AS64 stays in the game folder. The original game starts from Steam as always.

### Privacy, in short

At its first start, the launcher shows what it would share with us:

- crash reports and out-of-sync reports
- the replays of those matches
- other problems that the game logged
- the hardware of your PC
- usage statistics

**Each item has its own switch. All switches are on until you switch them off. The launcher sends none of these items
before you press Save.** To change the switches later, choose **Privacy...**. To stop all of them, choose **Privacy...**,
**Turn all off**, **Save**.

The launcher always downloads the list of versions from GitHub. It also asks our server how many people are playing. It
does this before you press **Save** too.

A random number identifies your PC. It is not your name or your Steam account. But these reports can contain names:

- **Logs** in crash reports and out-of-sync reports can contain the player names of the match. They also name your processor,
  memory, graphics card and Windows build, even if you switch the hardware item off.
- **Replays** contain the names and Steam IDs of all players in the match, and the messages of the match.

Only the developers of AS64 see the data. We do not sell it or use it for advertising. We store it on our server at
Cloudflare, in private Discord channels and in a private issue tracker on GitHub.

For the full list, the time that we keep each item, and how to have your data deleted, read
**[HELP.md, Privacy](HELP.md#privacy)**.

## Mods and modes

AS64 is compatible with the mods you already have. The main menu has a button for two modes:

| Mode | What runs | For |
|---|---|---|
| **Classic** | AS64 alone, with existing mods | Mods made for the original game (game version 3.262.1). You do not have to edit the mod |
| **Enhanced** | AS64 with AS64+, our own optional extras | Newer mods made for AS64+, and mods that have an Enhanced version, such as RobZ Realism |

The new orders and controls of version 1.3 are part of Enhanced. Classic plays as before.

**You can use a Classic mod in Enhanced mode.** Select **Use in Enhanced** on the Mods tab or in the launcher. Then read
and accept the warning. We do not test these mods in Enhanced mode, and some of them do not work fully. You cannot use an
Enhanced mod in Classic mode.

- **If you enable a mod on the Mods tab**, AS64 changes to the mode that the mod needs. It asks you first, and disables
  the mods that do not fit.
- **If you use the mode button in the main menu**, AS64 disables all your mods. The mods stay installed.

The Mods tab and mod errors:

- If a mod in your list is missing, AS64 names it. You can remove it from the list in the same message.
- The Mods tab shows the mode of each mod. It enables the required mods together with a mod. You can change the load order
  with the arrows.
- If a broken mod stops AS64 while it loads, AS64 restores your previous mods or starts without mods. It tells you which
  mods it disabled.
- From version 1.2.31, you can repair a damaged Workshop mod on the Mods tab. Choose **Repair**. AS64 closes, and
  downloads the mod again when it restarts.
- From version 1.2.31, AS64 waits at startup while Steam updates your enabled Workshop mods. To continue without the
  updates, press **Esc**.
- If a Lua script is broken, for example because a unit is missing, the game logs an error. It does not close.
- Test mode works on every map type.
- **For modders:** crash reports include a readable call stack. AS64 keeps the log of the previous run next to the new log,
  and also keeps the newest 20 older logs.
- **For modders:** to mark a mod as an Enhanced mod, set `MinGameVersion` to `3.301` in its `mod.info`. To
  support both modes, keep the normal `mod.info` and add an `as64/` folder. Put a second `mod.info` with that
  `MinGameVersion` in the `as64/` folder. Always write `3.301`: every AS64 release has this number. A higher number turns
  the mod off.

### Guides for mod makers

| Guide | What it is for |
|---|---|
| **[Bring a mod to Enhanced (PDF)](docs/enhanced-mod-guide.pdf)** | Step by step, with pictures: the `as64/` folder, the order panel, the feature switches, the lobby defaults, and conflicts with their solutions |
| [The same guide as a web page](Guides/enhanced-mod-guide.html) | One file with search and links. GitHub shows only its code: press **Download raw file**, then open the file in your browser |
| **[MODDING.md](Guides/MODDING.md)** | The reference: all new files and keys for mods |

The guides describe version 1.3.5. The parts about the unit card (`unitInfo`, `unit_info.set`) are for the release after it.
Do not write `unitInfo` in a mod for 1.3.5: the mod then does not load.

## The files on the Releases page

You need only one of these files. The launcher downloads the files that it needs. We list all of them so that you can
check them.

| File | Who it is for | What it is |
|---|---|---|
| **`AS64Launcher.exe`** | **everyone** | The launcher. The only file that you must download |
| `AS64Launcher-<version>.exe` | the launcher | The same launcher with its version in the name. The launcher uses it to update itself |
| `as64-game.7z` | the launcher | AS64 itself: the game, its DLLs and its own data |
| `as64-editor.7z` | the launcher | The 64-bit editor |
| `as64-manifest.txt` | the launcher | The list of the files in this release, with their sizes and SHA-256 |
| `as64-index.txt` | the launcher | The list of available versions |
| `*.sig` | the launcher | Our signature on the two lists. If the signature of a release is not correct, the launcher does not install the release |
| `as64-symbols.7z` | developers, modders | Debug symbols, to read a crash dump. The game does not need them |
| `AS64.7z` | manual installs | The game and the editor in one archive, to unpack into the game folder. Its first start opens the launcher. It does not update itself |
| Source code (zip, tar.gz) | nobody | GitHub adds these files to every release. They hold only this page |

This repository holds only the releases.

## When something does not work

| Problem | What to do |
|---|---|
| Windows shows "Windows protected your PC" | If you downloaded the launcher from this page, choose **More info**, then **Run anyway** |
| Your antivirus removes the launcher | Download it again from this page. Tell us on Discord which antivirus you use |
| The launcher does not find the game folder | Press **Change...**. Select the folder that contains `mowas_2.exe` |
| An update fails | The launcher offers to play the version that you have. Later, press **Check for updates** or **Play** again |
| AS64 does not start, or behaves incorrectly | Choose **Tools**, **Verify AS64 files** |
| The launcher warns about "Run as administrator" or compatibility mode | AS64 does not need these settings. Follow the steps in the message to switch them off |
| A friend cannot join you | You both need the same AS64 version and the same mods |
| "This mode needs the mod RobZ Realism" or "This mod version has no Conquest lists" | Turn on the newest version of RobZ Realism, or another mod with Conquest lists |
| "Failed to create memory mapped file" | OneDrive holds the files of the game. Choose **Tools**, **Keep game Documents on this PC (OneDrive)**. This item shows only if your Documents folder is in OneDrive |
| "AS64 requires a CPU with ... support" | The processor is too old for AS64. You can still play the original game: select it in the launcher |

For more problems, read **[HELP.md](HELP.md#when-something-does-not-work)**.

## Help, bugs and news

- **Discord:** <https://discord.gg/g6vS9CbUUY>. This is the quickest way to reach us and other players.
- **A bug or a crash:** choose **Report a problem...** in the launcher. Then quote its code on Discord. The report includes
  the logs that we need.
- **What changed in each version:** read the [Releases page](https://github.com/Pannoniae/as64/releases), or "What's new"
  in the launcher.
- **Steam Workshop page:** [Assault Squad 64](https://steamcommunity.com/sharedfiles/filedetails/?id=3843276832).

---

<sub>AS64 is an unofficial fan project. The developers and the publisher of Men of War: Assault Squad 2 did not make it, and
do not endorse or support it. All trademarks belong to their owners. AS64 contains none of the data of the original game.
To run AS64, you need the original game, bought and installed through Steam.</sub>
