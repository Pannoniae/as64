# AS64 Launcher: help and privacy

The launcher installs and updates AS64, the 64-bit version of Men of War: Assault Squad 2, and starts it or the original
game. You need the game on Steam. The original game is not changed.

## Installing

1. Download [AS64Launcher.exe](https://github.com/Pannoniae/as64/releases/latest/download/AS64Launcher.exe). Only take it
   from github.com/Pannoniae/as64.
2. Start it. Windows may say "Windows protected your PC", because the launcher has no paid certificate yet. If you
   downloaded it from the address above, choose **More info**, then **Run anyway**. To check the file first, compare its
   SHA-256 with the one under "Checking your download" in the release notes.
3. Choose **Install** (no administrator rights needed), **Install in another folder...**, for example on another drive, or
   **Just run it from here**.
4. Choose what the launcher may share, and press **Save**.
5. Select **AS64** and press **Play**. The first time, this downloads AS64 and puts it into the game's folder.

**You already have AS64?** It updates itself one last time and then opens the launcher: go on with step 3. Your saves and settings
stay. Without the launcher you can go on playing with as64.exe, but it no longer updates itself, and multiplayer needs the same
version as the others. AS64 older than 1.0.0 does not update itself: start with step 1.

The launcher updates itself, and AS64 when you press Play. Closing the window leaves it running next to the clock;
right-click the icon to exit, or switch that off under **Tools**.

On the right are the **AS64 multiplayer games** that are open now: who hosts, the map, how full it is and which mods it uses.
**Join** starts AS64 and takes you there; you need the host's AS64 version and mods. A game with a password is joined from the
game's own list. Steam has to run. While the launcher asks Steam, your friends see you in the game for about a second.

The **Theme** list at the top makes the launcher light or dark; at first it is as Windows is. To put the launcher in another
folder later: **Tools**, **Move the launcher to another folder...**. Its settings and downloads go along.

The buttons at the bottom open web pages. **A.R.S.E.N.A.L** is the modding kit: its page has the downloads for Windows, Linux
and Mac.

## Linux, Steam Deck and Mac

The game and AS64 are Windows programs, and so is the launcher: they run through Proton or Wine. **We have not tried any of
this on a real Linux PC, Steam Deck or Mac yet.** Please tell us on Discord how it went, also when it just worked.

**Linux and Steam Deck**, through Steam (on a Deck, in desktop mode):

1. Install the game in Steam and start it once. If it does not start, choose a Proton version in its **Properties**,
   **Compatibility**.
2. Put AS64Launcher.exe into the game's folder: in Steam, **Manage**, **Browse local files**, beside mowas_2.exe.
3. In the game's **Properties**, **General**, **Launch options**, put this line:

       bash -c 'exec "${@/mowas_2.exe/AS64Launcher.exe}"' -- %command%

4. Press Play in Steam. The launcher opens instead of the game. Pick AS64 or the original game there.

To go back, empty the launch options. Your saves stay where they are, for both games. The launcher ends when you close it; it
does not stay next to the clock.

**Mac**: the game has no Mac version. It needs a program that runs Windows ones, such as CrossOver. Install Windows' Steam in a
bottle, the game in that Steam, then start AS64Launcher.exe **in the same bottle**. Whether AS64 itself runs there is not known:
it needs Direct3D 11 and a processor with SSE4.2, which an Apple chip has to imitate.

## When something does not work

| Problem | Try |
|---|---|
| The game's folder is not found | **Change...**, and pick the folder that holds mowas_2.exe |
| An update fails | The launcher offers to play the version you have. Or pick the one marked "on this PC" in the **Version** list; pick **Latest** again later |
| Windows asks for administrator rights | Your game folder is protected, for example under Program Files. Windows asks at each AS64 install |
| AS64 does not start or behaves oddly | **Tools**, **Check AS64's files**: it repairs what differs |
| The original game is damaged too | **Tools**, **Check the original game's files with Steam...**: Steam compares them and downloads what differs. AS64 stays. Files of the original game that you or a mod changed are put back |
| "AS64 does not run on this PC: its processor has no ..." | The processor is too old for AS64. The original game still runs: pick it in the launcher |
| The game crashed in a match and an update is out | Press Play: for 30 minutes the launcher starts the same version again, so that you can rejoin. **Check for updates** installs the new one at once |
| "AS64 needs Windows 10 version 1703 or newer" | Update Windows. The original game still runs: pick it in the launcher |
| A new version is worse for you | Pick an older one in the **Version** list and press Play. It stays on that one until you pick **Latest** |
| A friend cannot join you | Both need the same AS64 version and the same mods |
| "Failed to create memory mapped file" | OneDrive is holding the game's files: **Tools**, **Keep the game's Documents folder on this PC (OneDrive)** |
| Your antivirus removes the launcher | Download it again from the address above and tell us on Discord which antivirus it was |

Still stuck: **Report a problem...**, beside the feedback box. You get a code; quote it on our
[Discord](https://discord.gg/g6vS9CbUUY).

- **Pick what it is about** in the list: the game, multiplayer, the launcher itself, or our GitHub page and its downloads.
- **Pictures, videos, files**: drop them on the window, paste them with Ctrl+V, or use **Add files...** and **Folders**,
  which lists your newest captures and the folders of Steam and common recording programs.
- **At most 10 files and 10 MB together.** Most recordings are larger: upload them (YouTube unlisted, Streamable, Google
  Drive) and put the link in the form. Check that people with the link can open it.
- **After a game that had problems** without crashing, the launcher opens this form by itself and says at the top what it
  noticed: the game froze, closed wrongly or would not start, a match went out of sync, a save failed, it ran very slowly or
  ran short of memory, or AS64 filled its log with one warning. Close it if you have nothing to say, or untick **Offer this
  after a game that had problems** and it stays away. Nothing is sent until you press **Send**.

**Local build** in the **Version** list is for people who build AS64 themselves: the launcher then never updates it.

If the developers send you a **test build**, the launcher offers it or you type a code under **Tools**, **Test build...**. It
works until a set day. To leave it, pick another version and press Play. After each game with it, the launcher asks whether the
problem is fixed; close the window if you do not want to answer. What the developers write to you stands at the top of
"What's new" while you have the build.

## Uninstalling

**Tools**, **Uninstall the launcher...**, or Windows' list of installed apps. AS64 stays in the game's folder. The original
game starts from Steam as always. In a folder you chose yourself, only the launcher's own files are deleted.

## Privacy

Nothing in this list is sent until you press Save, and each item has its own switch. **Privacy...** changes them at any
time. A random number stands for your PC, not your name or Steam account.

| Switch | What is sent |
|---|---|
| Launches and versions | which game starts, the versions, channel and language; while AS64 runs, a signal every 5 minutes for "playing now" |
| Sessions | how long the game ran and whether the PC slept meanwhile, how it ended and whether a Windows security setting touched it; from AS64's log the mods, multiplayer maps, load times, frame rate, memory |
| Hardware | Windows version (on Linux or a Mac, that system's name and version), processor, memory, graphics cards and driver, screen, the game's video settings, free disk space, versions of the DLLs the game loads, Windows settings that affect games (power, graphics, security, code page), how many network and VPN connections there are (not which) |
| Updates | whether updates installed or failed |
| Crash reports | the error text and the game's log |
| Out-of-sync reports | the game's sync files and log, AS64's version, mods, map, processor and Windows version |
| Warnings | how often the game logged each warning, missing files, files added to the game folder |
| Replays | with a multiplayer crash or out-of-sync report, the match's replay |

**Sent only when you press Send, whatever the switches say**: feedback, "Report a problem" with the links and files you added
and what you ticked, and the answer about a test build: what you picked and wrote, how long that game ran, how it ended and
which problems the launcher noticed.

**What is taken out**: Windows user names in folders, Steam IDs and network addresses are removed from logs. Player names of your
matches stay in them. A name in an unusual place can be missed. **Replays are not cleaned**: they hold the names and
Steam IDs of everyone in the match, and its messages. So can a saved game you attach yourself. Pictures you add are redrawn
without their file name, place and time, but show what they show. **Videos and other files go as they are**, only their
names are replaced; text files are cleaned like logs.

**What always happens**: the launcher downloads the list of versions, AS64 and the release notes from GitHub, and asks
AS64's server how many are playing, without your number. The list of multiplayer games comes from Steam and goes nowhere
else. After you reported something or opened "Test build...", it also
asks for up to 60 days whether a test build is waiting, with your number. Like every website, GitHub and Cloudflare, which
runs our server, see your IP address when you connect. Our server does not store it; for its daily limits it keeps a
scrambled form that changes every day, for about a day.

**Who sees it**: AS64's developers, in private Discord channels. It is not sold or used for advertising.

| Kept | How long |
|---|---|
| Launches, sessions, hardware, updates, warnings | 400 days |
| Which PCs had a crash | 400 days after that crash was last seen |
| The text of a "Report a problem" | 180 days on our server |
| Which PC got a test build, your answers about it and the developers' messages | 90 days after the build ends |
| Other records of reports | 30 days |
| Feedback, reports and their files in Discord | until the developers delete them |

### Having your data deleted

1. **Privacy...**, **Switch all off**, **Save**.
2. **Report a problem...**: write "delete my data", untick everything, press **Send**, and note the code.
3. Keep the launcher installed until it has been sent.

We then delete what your PC sent, on our server and in Discord. Copies that Cloudflare keeps for repairs go after at most 30
more days. Reports other players sent of the same match can still hold your name; tell us the match if you want those
looked at too. If you have already uninstalled the launcher, its number is gone and we can no longer tell which data was
yours, unless you still have the code of a report. The server's records then go after the times above.
