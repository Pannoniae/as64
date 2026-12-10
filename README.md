<p align="center">
  <img src="docs/img/banner.jpg" alt="AS64: Men of War: Assault Squad 2, 64-bit" width="900">
</p>

<h1 align="center">AS64</h1>

<p align="center">
  <b>Men of War: Assault Squad 2, rebuilt as a native 64-bit game.</b><br>
  The same game, the same maps, the same mods. No 4 GB memory limit, two to three times the frame rate,<br>
  and a long list of the bugs you have learned to live with, gone.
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

AS64 does not replace your game. The original Assault Squad 2, your saves and your Workshop mods stay exactly as they
are, and you can start either game whenever you like.

**[Install](#install) · [What you get](#what-you-get) · [The launcher](#the-launcher-notes-for-players) ·
[Mods](#mods-and-modes) · [The files on the Releases page](#the-files-on-the-releases-page) ·
[Problems](#when-something-does-not-work) · [Full help and privacy](HELP.md)**

## Install

**AS64 installs and updates through the AS64 Launcher.** It is the only file you need to download.

1. Download **[AS64Launcher.exe](https://github.com/Pannoniae/as64/releases/latest/download/AS64Launcher.exe)**.
   Only take it from this page.
2. Start it. Windows may say *"Windows protected your PC"*, because the launcher has no paid certificate yet:
   choose **More info**, then **Run anyway**.
3. Choose **Install** (no administrator rights needed), **Install in another folder...** or **Just run it from here**.
4. Choose what the launcher may share with us, and press **Save**. ([What that is](#privacy-in-short).)
5. Select **AS64** and press **Play**. The first time, this downloads AS64 and puts it into the game's folder.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/launcher-dark.png">
    <img src="docs/img/launcher-light.png" alt="The AS64 Launcher: AS64 selected, the Play button, what is new, and the open multiplayer games on the right" width="900">
  </picture>
</p>
<p align="center">
  <img src="docs/img/first-start-install.png" alt="Step 3: Install, Install in another folder, or Just run it from here" height="330">
  &nbsp;
  <img src="docs/img/first-start-sharing.png" alt="Step 4: what the launcher shares, each item with its own switch" height="330">
</p>

> [!IMPORTANT]
> **Do not unpack `AS64.7z` into your game folder as older guides say.** A copy installed by hand does not update
> itself any more, and everybody in a multiplayer match needs the same version. Use the launcher.

**You already have AS64?** Start it as usual. It updates itself one last time and then opens the launcher: go on with
step 3. Your saves and settings stay. (AS64 older than 1.0.0 does not update itself: start with step 1.)

**To check your download**, compare its SHA-256 (`certutil -hashfile AS64Launcher.exe SHA256`) with the one under
"Checking your download" in the [release notes](https://github.com/Pannoniae/as64/releases/latest).

### What your PC needs

| | |
|---|---|
| The game | Men of War: Assault Squad 2 on Steam, installed |
| Windows | Windows 10 version 1703 or newer, 64-bit |
| Processor | one with SSE4.2 (nearly every PC processor since about 2011) |
| Graphics | Direct3D 11 |
| Linux, Steam Deck, Mac | through Proton or Wine, **not tried on real hardware yet**: [how](HELP.md#linux-steam-deck-and-mac) |

## What you get

<p align="center">
  <img src="docs/img/vanilla-vs-as64.jpg" alt="The same scene side by side: the original game at 96 FPS, AS64 at 715 FPS" width="900"><br>
  <sub>The same scene, the same PC. A quiet scene like this one shows the largest gap; in a normal battle expect two to three times.</sub>
</p>

### Why

- **No more out-of-memory crashes.** The original is a 32-bit program squeezed into 4 GB. AS64 is not: big 8v8 maps,
  heavy mods and long matches use the memory your PC has.
- **Much faster.** In normal play AS64 runs two to three times faster than the original, at maximum settings.
- **No stutter when the camera moves.** Drawing no longer waits for the simulation.
- **A sharp interface at any resolution.** Interface scaling and crisp fonts at 1440p and 4K, instead of a blurry
  stretched menu.
- **Faster loading**, and Workshop mods load straight from the Workshop folder: no "Mounting resources...", no second
  copy on your disk.

<p align="center">
  <img src="docs/img/interface-1440p.jpg" alt="AS64 at 2560x1440: the interface drawn sharp at its real size" width="900">
</p>

### Multiplayer

- **Rejoin after a crash or a disconnect**, at any point of the match.
- **Saved multiplayer matches.** The host's game autosaves every five minutes and keeps the last ten; a match can be
  loaded again for everyone.
- **Matchmaking**, the feature the original cut, restored.
- **The AS64 chat room** next to the Community tab, far more reliable than the old community chat.
- **Choose your start point.**
- The loading screen shows who everyone is waiting for, and the host can kick from it.
- The known causes of "out of sync" are fixed, and a match that still goes out of sync reports itself to us.
  Lobby settings no longer reset while you set up a game.

> [!NOTE]
> AS64 does not play with the original game online. Everyone in a match needs AS64, on the same version; the launcher
> takes care of the version.

### Gameplay

- Aiming bugs fixed: units no longer point their guns at the ground with the enemy right in front of them.
- Middle mouse throws a grenade, mouse 4 switches to one, and the number keys select weapons for infantry and vehicles.
- A great many crashes and memory errors fixed throughout the game.
- The editor is 64-bit too.

## The launcher: notes for players

- **It keeps everything up to date.** The launcher updates itself, and AS64 when you press **Play**. Every release is
  checked against our signature before it is installed.
- **Closing the window leaves it running next to the clock.** Right-click the icon to exit, or switch that off under
  **Tools**.
- **Open multiplayer games are listed on the right**: the host, the map, how full it is, its mods. **Join** starts AS64
  and takes you there. Steam has to be running.
- **Crashed in a match while an update came out?** Press **Play**: for 30 minutes the launcher starts the same version
  again so that you can rejoin.
- **A new version is worse for you?** Pick an older one in the **Version** list. It stays on that one until you pick
  **Latest** again. The testing channel is in the same list.
- **AS64 will not start or behaves oddly?** **Tools**, **Check AS64's files** repairs what differs.
- **It starts the original game and both editors too**, so it can be your one shortcut.
- **Report a problem...** sends us a description with pictures, videos, files or links (at most 10 files and 10 MB
  together) and gives you a code to quote on [Discord](https://discord.gg/g6vS9CbUUY). Nothing is sent until you press
  **Send**.
- **Light or dark:** the **Theme** list at the top. It is in English, Russian and Chinese.
- **Uninstalling** (**Tools**, **Uninstall the launcher...**) removes only the launcher. AS64 stays in the game's
  folder, and the original game starts from Steam as always.

### Privacy, in short

At its first start the launcher shows what it would share with us: crash and out-of-sync reports, the replays of those
matches, other problems the game logged, your PC's hardware, and usage statistics. **Each has its own switch, all are
on until you switch them off, and nothing is sent before you press Save.** To change them later: **Privacy...**; to stop
all of it: **Privacy...**, **Switch all off**, **Save**.

A random number stands for your PC, not your name or Steam account. Replays are the exception to know about: they hold
the names and Steam IDs of everyone in the match. The data is seen by AS64's developers only, and is not sold or used
for advertising. The whole list, how long each thing is kept and how to have yours deleted:
**[HELP.md, Privacy](HELP.md#privacy)**.

## Mods and modes

AS64 is compatible with the mods you already have. The main menu has a button for two modes:

| Mode | What runs | For |
|---|---|---|
| **Classic** | AS64 alone, with existing mods | every mod made for Assault Squad 2 (game version 3.262.1). Nothing to edit in the mod |
| **Enhanced** | AS64 with AS64+, our own optional extras | newer mods made for AS64+ |

The two kinds of mod do not mix, so switching the mode clears the list of enabled mods.

- A broken Lua script, a missing unit for example, now logs an error instead of closing the game.
- Test mode works on every map type.
- **For modders:** crash reports come with a readable call stack, and the previous run's log is kept next to the new
  one. A mod is marked as an Enhanced one by a `MinGameVersion` of `3.301` or higher in its `mod.info`.

## The files on the Releases page

You need one of them. The rest are what the launcher downloads, and they are listed so that anybody can check them.

| File | Who it is for | What it is |
|---|---|---|
| **`AS64Launcher.exe`** | **everyone** | The launcher. The only file to download |
| `AS64Launcher-0.1.0.exe` | the launcher | The same launcher with its version in the name, which it uses to update itself |
| `as64-game.7z` | the launcher | AS64 itself: the game, its DLLs and its own data |
| `as64-editor.7z` | the launcher | The 64-bit editor |
| `as64-manifest.txt` | the launcher | The list of this release's files with their sizes and SHA-256 |
| `as64-index.txt` | the launcher | The list of versions on offer |
| `*.sig` | the launcher | Our signature on the two lists. A release whose signature does not fit is not installed |
| `as64-symbols.7z` | developers, modders | Debug symbols, for reading a crash dump. The game does not need them |
| `AS64.7z` | manual installs | Game and editor in one archive, unpacked into the game's folder. Its first start opens the launcher, and it does not update itself |
| Source code (zip, tar.gz) | nobody | GitHub adds these to every release. They hold only this page |

This repository holds the releases only.

## When something does not work

| Problem | Try |
|---|---|
| Windows says "Windows protected your PC" | **More info**, then **Run anyway**, if you downloaded it from this page |
| Your antivirus removes the launcher | Download it again from this page and tell us on Discord which antivirus it was |
| The game's folder is not found | **Change...**, and pick the folder that holds `mowas_2.exe` |
| An update fails | The launcher offers to play the version you have. Pick **Latest** in the **Version** list again later |
| AS64 does not start or behaves oddly | **Tools**, **Check AS64's files** |
| A friend cannot join you | Both need the same AS64 version and the same mods |
| "Failed to create memory mapped file" | OneDrive is holding the game's files: **Tools**, **Keep the game's Documents folder on this PC (OneDrive)** |
| "AS64 does not run on this PC: its processor has no ..." | The processor is too old for AS64. The original game still runs: pick it in the launcher |

The rest of the list is in **[HELP.md](HELP.md#when-something-does-not-work)**.

## Help, bugs and news

- **Discord:** <https://discord.gg/g6vS9CbUUY>, the quickest way to reach us and other players.
- **A bug or a crash:** **Report a problem...** in the launcher, then quote its code on Discord. It sends the logs we
  would ask you for anyway.
- **What changed in each version:** the [Releases page](https://github.com/Pannoniae/as64/releases), and "What's new"
  in the launcher.
- **Steam Workshop page:** [Assault Squad 64](https://steamcommunity.com/sharedfiles/filedetails/?id=3843276832).

---

<sub>AS64 is an unofficial fan project. It is not made, endorsed or supported by the developers or the publisher of
Men of War: Assault Squad 2, and all trademarks belong to their owners. It contains none of the game's data and needs
the game, bought and installed through Steam, to run.</sub>
