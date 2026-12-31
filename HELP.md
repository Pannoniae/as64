# AS64 Launcher: help and privacy

AS64 is the 64-bit version of Men of War: Assault Squad 2. The launcher installs AS64 and updates it. It starts AS64 or the
original game. You need the game on Steam. The launcher and AS64 do not change the original game.

## Installing

1. Download [AS64Launcher.exe](https://github.com/Pannoniae/as64/releases/latest/download/AS64Launcher.exe). Download it only
   from github.com/Pannoniae/as64.
2. Start the file. Windows can show "Windows protected your PC", because the launcher has no paid certificate yet. If you
   downloaded the file from the address above, choose **More info**, then **Run anyway**. If you want to check the file
   first, compare its SHA-256 with the SHA-256 under "Checking your download" in the release notes.
3. Choose one of these buttons:
   - **Install**. You do not need administrator rights.
   - **Install to another folder...**, for example on another drive.
   - **Run from here**.
4. Choose what the launcher may share. Then press **Save**.
5. Select **AS64**. Then press **Play**. The first time, the launcher downloads AS64 and puts it into the game folder.

**Do you already have AS64?** Start it as usual. It updates itself one last time and then opens the launcher. Continue with
step 3. Your saves and settings stay. You can continue to play with as64.exe without the launcher, but as64.exe no longer
updates itself. In multiplayer, all players need the same version. If your AS64 is older than 1.0.0, it does not update
itself. Start with step 1.

**Updates**: the launcher updates itself. It updates AS64 when you press **Play**. It looks for updates about every 15 minutes
while its window is open, and about every 30 minutes in the background. You do not have to wait for this check. You can play
the version you have while the launcher checks.

**Closing the window**: the launcher continues to run next to the clock. To exit, right-click the icon. To change this
behavior, choose **Tools**. Then switch off **Minimize to tray when closed**.

**AS64 multiplayer games**: the list on the right shows the matches that are open now. It shows the host, the map, the
number of players and the mods. **Join** starts AS64 and
takes you to the match. You need the same AS64 version and the same mods as the host. If a match has a password, join it
from the list in the game. Steam must be running. While the launcher asks Steam for the list, your friends see you in
the game for about one second.

**Edit a map with a friend**, below that list, takes the session code your friend sees in the editor under **Work together**.
**Open editor and join** opens the AS64 editor and joins their map; close the game or the editor first if one is open. You both
need the same AS64 version. If your mods differ, the editor offers to load your friend's. Steam has to run.

**Mods...** opens the list of your mods, from the game's mods folder and from the Steam Workshop.

- A mark in the box turns a mod on. Mods load from the top; when two change the same file, the lower one wins. **Move up**
  and **Move down** change the order.
- Mods for the original game play in **Classic** mode, mods for AS64+ in **Enhanced** mode. A list is for one mode. Select a
  mod to see why it is for that mode; mostly its minimum game version decides.
- To use a Classic mod in Enhanced mode, select **Use in Enhanced** when the launcher asks about the mode, then read the
  warning and select **Accept and enable**. Such mods are not tested in Enhanced mode: the game can stop, content can be
  missing and saved games may not load. In multiplayer each player must accept the warning. If the mod's version changes,
  accept it again: turn the mod off and on.
- **State** says why a mod cannot load: a mod it requires is missing, it needs another version, a file is damaged, or Steam
  has not downloaded it yet.
- To keep a list, type a name beside **Mod set** and press **Save set**. **Load** turns that list on again.
- **Share list** copies the list as text. Send it to a friend in any chat; they copy it and press **Paste list**. Mods they do
  not have are named and stay in the list as "Not installed", with their Workshop page. A mod from your mods folder has none:
  send it yourself.
- Nothing changes until you press **Save**, **Play AS64** or **AS64 editor**. Close the game first. AS64, its editor and the
  original game use one list; the original game takes Enhanced mode and mods it does not know out of it.
- Mods are added and removed in Steam or in the mods folder: **Steam Workshop** and **Open folder** take you there.

**Steam library**: to start the launcher from Steam, tick **Also add to my Steam library** when you install it. You can also
choose **Tools**, **Add launcher to Steam library** later. Steam restarts once for this. If you start the launcher from
Steam, it ends when you close it. It does not stay next to the clock.

**Theme**: the **Theme** list at the top makes the launcher light or dark. At first, the launcher uses the Windows setting.

**Another folder**: to move an installed launcher later, choose **Tools**, **Move launcher to another folder...**. Its settings
and downloads move with it.

The buttons at the bottom open web pages. **A.R.S.E.N.A.L** is the modding kit. Its page has the downloads for Windows, Linux
and Mac.

## New in version 1.3

The new orders and controls are part of **Enhanced** mode. **Classic** mode plays as before. All players in a multiplayer
match need the same AS64 version.

### Return to a multiplayer match

1. Start AS64 again. Choose **Rejoin last match** in the main menu or in the Internet menu.
2. In an unranked match, wait for the host. The host can accept, refuse or ban you. If the host refuses, you can ask again.
3. The host's game saves the match, and all players load it together. You get the same seat and the units that survived.

In a ranked match, you can return up to three times after a crash or a lost connection. The opponent does not have to
agree. **Exit** in a multiplayer match asks if you want to give up your place. If you want to return later, do not give it
up.

### Conquest

You lead one battalion through several linked battles on one front line. This is called an operation. The units that you
lose affect the next battle.

- **What you need**: a mod with Conquest lists, such as RobZ Realism. For AI players, the host needs the Airborne DLC. The
  other players do not need it.
- **With other players**: start Conquest from the multiplayer menu. You can continue a saved operation later.
- **Alone**: start Conquest from the single player menu. The AI takes all other seats. You do not need Steam to be running.
  You can continue the same operation later with other players.
- **Between battles**: refill your units from your stocks of men, ammunition and fuel. After each battle, some men, vehicles
  and guns come back. The side that is behind gets more men.
- **In a battle**: you can send living units back and call them again later for half the price. Enemy vehicles and guns that
  you hold at the end join your battalion.
- **Campaign**: five sectors on one road. Each operation moves the front by one sector, forward or back, and is one year
  later. You start in the middle sector or select another one. Before each new operation, you keep your formation or take a
  new one. With a new one, you can bring 5 of your old units. If you do not choose, you keep your formation.
- **The host** sets the points to win (10 to 1000, the standard is 100), the length of the front line, the money and how much
  comes back after each battle.

### Orders and controls in Enhanced mode

| Order | How to use it |
|---|---|
| Spread | Select several units. Right-click and drag to draw a front. Turn the mouse wheel to change its depth. Your units go to the places that you see. The host can limit Spread or turn it off. |
| Ferry | Select a vehicle or boat. Press **L**. Draw the pickup zone, then the drop-off zone. Any other order ends the ferry. |
| Reverse | Press **Y**. Then click a point. |
| Larger selections | Choose **Options**, **Game**, **Units in one selection**. |
| Ammo Lock | Press the button below Path Mode to lock the gun to its loaded round. Right-click the button to change between one shell and a group of shells. |
| Burst mode | Use the button on the attack page. It switches machine guns and automatic cannons between full automatic fire and short bursts. |
| Item list | Select one soldier. Press the crate button. The list shows the items within 20 m. Right-click an item to pick it up. |

**The key map** is in the options, in both modes. It shows what each key does. Click the keyboard to change your keys. The
game keeps your changes when you press **OK**.

### Trenches

From version 1.3.5, in Enhanced mode only. A mod can change the trenches or leave them out.

1. Buy **Trench Engineers**: two men for 100 MP, in every army.
2. Select them and open the page **Use item** (the gears) of the order panel. Press **Dig trench**.
3. Hold the right mouse button and drag a line. Let go, then turn it with **Q** and **E**. Turn the mouse wheel down for a
   deep trench, up for a normal one. Left-click to dig.
4. To build on a trench, select only Trench Engineers and right-click the trench. You can add firing positions, pits for
   mortars and guns, gun ramps and walls. You can also repair or remove the trench.

- **The work**: up to four men share the work on one trench. They get faster with rank. The site shows its men and the time
  left, and the minimap marks it.
- **Supplies**: a trench shovel has six uses. 2 m of trench cost one use, 2 m of deep trench cost two. Walls and roofs need sandbag kits.
- **Things in the way**: the men clear fences, wire and wrecks. They wait while your own vehicles drive out of the way.
- **Huts**: the roof and walls keep grenades out. The windows do not.

### Replays

- The timeline shows the fights, flags and losses. Click it to jump to a time.
- **Watch with friends**: select a replay in the list, then choose **Watch with friends**. Up to 8 players can watch over
  Steam. AS64 sends the replay to a friend who does not have it, up to 200 MB.
- AS64 keeps the last 20 replays. To change this number, choose **Options**, **Game**, **Replays**. A replay that you protect
  stays.
- A replay from another AS64 version can play in that version. Start AS64 from the launcher for this.

### Map editor

- **Work together**: open it from the **F1** menu. Invite Steam friends, give them the session code, or host on your local
  network. Up to 16 people can edit one map. Everyone can save a copy. The save of the host is the save for everyone.
- **Recovery copies**: the editor keeps three copies of a changed map or mission. After a crash, choose **Recover**. To see
  the copies or to change the interval, press **Esc** and choose **Autosave & recovery**.

## Linux, Steam Deck and Mac

The game, AS64 and the launcher are Windows programs. On other systems they run through Proton or Wine. **We have not tried any
of this on a real Linux PC, Steam Deck or Mac yet.** Please tell us the result on Discord, even if everything works.

**Linux and Steam Deck**, through Steam (on a Steam Deck, use desktop mode):

1. Install the game in Steam. Start it once. If it does not start, choose a Proton version in its **Properties**,
   **Compatibility**.
2. In Steam, choose **Manage**, **Browse local files** to open the game folder. Put AS64Launcher.exe there, beside
   mowas_2.exe.
3. In the **Properties** of the game, open **General**, **Launch options**. Put this line there:

       bash -c 'exec "${@/mowas_2.exe/AS64Launcher.exe}"' -- %command%

4. Press Play in Steam. The launcher opens instead of the game. Select AS64 or the original game there.

To go back, delete the text in the launch options. Your saves stay where they are, for both games. The launcher ends when you
close it. It does not stay next to the clock.

**Mac**: the game has no Mac version. You need a program that runs Windows programs, such as CrossOver.

1. Install the Windows version of Steam in a bottle (a separate Windows environment in CrossOver).
2. Install the game in that Steam.
3. Start AS64Launcher.exe **in the same bottle**.

We do not know if AS64 itself runs there. AS64 needs Direct3D 11 and a processor with SSE4.2. An Apple chip must imitate such a
processor.

## When something does not work

| Problem | Try |
|---|---|
| The launcher does not find the game folder | Press **Change...**. Select the folder that contains mowas_2.exe. |
| A check or download stops | The launcher tries again up to three times after a temporary connection problem. **Cancel** stops after the current request. When the installation starts, let it finish. To try again, press **Check for updates**. |
| An update fails | Follow the message above **Play**. The log below it gives details. If you start the installed version, make sure that your friends use the same version before you join a match. |
| A button offers a newer launcher | Press the button to open the installed launcher. If necessary, the launcher first installs a copy for your Windows account. Use that shortcut from now on. |
| Windows asks for administrator rights | Your game folder is protected, for example under Program Files. Windows asks each time the launcher installs AS64. |
| The launcher warns about administrator rights or compatibility mode | Windows is set to run AS64 as administrator or in compatibility mode. The launcher warns you before the start. Follow the steps in the message to switch this off. |
| AS64 does not start or behaves incorrectly | Choose **Tools**, **Verify AS64 files**. The launcher repairs the files that differ. |
| AS64 crashes at startup three times in a row | The launcher offers the previous version, if there is one in the list. You can change the version again at any time. |
| A mod stops AS64 from loading | At the next start, AS64 turns your mods off, so that you can get into the game. It tells you which mods it turned off. **Tools**, **Disable mods automatically after a mod-load crash** controls this. It is on at first. |
| The original game is damaged too | Choose **Tools**, **Verify original game files via Steam...**. Steam compares the files and downloads the files that differ. AS64 stays. If you or a mod changed files of the original game, Steam restores the original files. |
| "AS64 requires a CPU with ... support" | The processor is too old for AS64. The original game still runs. Select it in the launcher. |
| The game crashed in a match and an update is available | Press **Play** to rejoin. For 30 minutes after the game ends, the launcher starts the same version again. This applies if the game ran for at least 3 minutes. If you want the new version now, press **Check for updates**, then **Play**. |
| "AS64 requires Windows 10 (version 1703) or newer." | Update Windows. The original game still runs. Select it in the launcher. |
| A new version is worse for you | Select an older version in the **Version** list. Then press **Play**. The launcher keeps that version until you select **Latest**. |
| A friend cannot join you | You and your friend need the same AS64 version and the same mods. |
| "This mode needs the mod RobZ Realism" or "This mod version has no Conquest lists" | Turn on the newest version of RobZ Realism, or another mod with Conquest lists. |
| "The AI cannot take a seat" in Conquest | The host needs the Airborne DLC for AI players. Without it, play against people only, or join a host who has the DLC. |
| You cannot change mods in the launcher | Close the game and the editor first. If you never started AS64, start it once and close it. |
| "Failed to create memory mapped file" | OneDrive holds the files of the game. Choose **Tools**, **Keep game Documents on this PC (OneDrive)**. The menu shows this item only if the Documents folder is in OneDrive. |
| Your antivirus removes the launcher | Download the launcher again from the address above. Tell us on Discord which antivirus you use. |

If the problem stays, choose **Report a problem...**, beside the feedback box. You get a code. Give this code on our
[Discord](https://discord.gg/g6vS9CbUUY).

- **Select the subject** in the list: the game, multiplayer, the launcher itself, or our GitHub page and its downloads.
- **Pictures, videos, files**: drop them on the window, or paste them with Ctrl+V. You can also use **Add files...** and
  **Folders**. **Folders** lists your newest captures and the folders of Steam and common recording programs.
- **At most 10 files and 10 MB together.** Most recordings are larger. Upload them (YouTube unlisted, Streamable, Google
  Drive). Then put the link in the form. Make sure that people with the link can open it.
- **After a game that had problems** without a crash, the launcher opens this form by itself. The top of the form shows what
  the launcher noticed:
  - The game froze, closed incorrectly or did not start.
  - A match went out of sync.
  - A save failed.
  - The game ran very slowly or did not have enough memory.
  - AS64 filled its log with one warning.

  If you have nothing to report, close the form. If you do not want to see it again, untick **Prompt to report after a
  troubled game session**. The launcher sends nothing from this form until you press **Send**.

**Local build** in the **Version** list is for people who build AS64 themselves. If you select it, the launcher never updates
AS64.

**Test build**: the developers can send you a test build.

- The launcher offers the test build, or you type a code under **Tools**, **Test build...**.
- The test build works until a set day.
- To leave the test build, select another version. Then press **Play**.
- After each game with the test build, the launcher asks if the problem is fixed. If you do not want to answer, close the
  window.
- While you have the test build, messages from the developers are at the top of "What's new".

## Uninstalling

Choose **Tools**, **Uninstall launcher...**. You can also use the list of installed apps in Windows. AS64 stays in the game
folder. The original game starts from Steam as before. If you chose the launcher folder yourself, the launcher deletes only
its own files there.

## Privacy

The launcher sends nothing in this table until you press **Save**. Each item has its own switch. To change the switches at any
time, choose **Privacy...**. A random number identifies your PC. It is not your name or your Steam account.

If you switch an item off, the launcher also discards the data of that item that still waits to be sent. Data that the launcher
already sent stays until we delete it or its time ends.

| Switch | What is sent |
|---|---|
| Launches & versions | Which game starts, the error code if a start fails, the versions, the channel and the language. While AS64 runs, the launcher sends a signal every 5 minutes for "playing now". |
| Sessions | **The run**: how long the game ran, whether the PC slept, how the game ended, and whether a Windows security setting affected it.<br>**After a bad end**: the module that failed and the error code. The names of DLLs of other programs in the game, for example overlays. Whether Task Manager was open.<br>**Startup**: the results of the Steam startup and its retries. Whether the Steam client changed since the previous run. Whether the game reached the main menu.<br>**Mods**: the names of the loaded mods, including your own local mods, and how many mods were disabled during recovery.<br>**Mods, from version 1.2.31**: the order of the loaded mods, which mods you selected, and how many of them did not load and why. These lists use Workshop item numbers. A local mod counts without its name.<br>**Other items from version 1.2.31**: whether the game used the Steam profile or the offline profile. Whether the game finished saving the settings. Why the launcher could not read the log of a run.<br>**Maps**: the names of single-player missions and multiplayer maps.<br>**Performance**: load times, frame rate, frame times and memory.<br>**Multiplayer simulation delays**: slow steps, queued work, host waits, gaps between updates, and time spent to catch up.<br>**If Hardware is also on**: the rendering resolution, graphics preset, VSync and game FPS limit used in battle.<br>**Link**: a random ID links the session to its launch and its crash report, if you share those too. |
| Hardware | The Windows version (on Linux or a Mac, the name and version of that system), processor, memory, graphics cards and driver, and screen. The video settings of the game, the free disk space, and the versions of the DLLs that the game loads. Windows settings that affect games (power, graphics, security, code page). The number of network and VPN connections, but not which connections. |
| Updates | Versions, check and install failures, cancellations, retry counts, recovery, duration, and whether the running launcher can update itself. |
| Crash reports | The launcher sends this report after a crash, a freeze or an unclean exit.<br>**Contents**: the error text, the log of the game, and the freeze report files. It also has what Windows recorded about the crash, and the names of DLLs of other programs in the game.<br>**Your PC**: the log names your processor, memory, graphics card and driver, free disk space and Windows build, even when Hardware is off. On Linux or a Mac, the report also names that system, even when Hardware is off.<br>**If you also share sessions**: AS64 records the active mods, with their titles and Workshop items. It also records the multiplayer map, the mode, the number of players including AI, and the last stage reached. |
| Desync reports (out-of-sync reports) | **Contents**: the sync files and the log of the game, the match mode, the AS64 version, the mods and the map. Your own sync file includes up to 16,384 recent code locations where the simulation requested a random number.<br>**Your PC**: the log names the same PC details as in a crash report, even when Hardware is off. On Linux or a Mac, the report also names that system. If Hardware is on, the report also has a separate list with the processor, the Windows build, the code page and the regional format.<br>**If another player goes out of sync and you do not**: your launcher also sends a report, so that we can compare both sides. |
| Game warnings | How often the game logged each warning, the keys of shaders that were not in the game's shader list, missing files, and the names of DLLs of other programs in the game. For files added to the game folder, the launcher sends the names and sizes, but never the contents. |
| Replays | The replay of the match, together with a multiplayer crash report or out-of-sync report. |

**Sent only when you press Send, even if all switches are off**:

- Feedback.
- "Report a problem": your text, the links and files that you added, and the items that you ticked. The report also has the AS64
  and launcher versions and the number of your PC. If the launcher opened the form itself, the report has what the launcher
  noticed. On Linux or a Mac, it also has the name of that system.
- The answer about a test build: what you selected and wrote, how long that game ran, how it ended, and which problems the
  launcher noticed.

**What the launcher removes**:

- The launcher removes Windows user names in folders, Steam IDs and network addresses from logs. It can miss a name in an unusual
  place.
- The names of the players in your matches stay in the logs.
- **The launcher does not clean replays.** They contain the names and Steam IDs of all players in the match, and the messages of
  the match. A saved game that you attach yourself can contain the same data.
- The launcher removes the lobby password from each replay or saved game that it adds to a report.
- The launcher redraws the pictures that you add, without their file name, place and time. The content of the picture stays
  visible.
- **The launcher does not clean videos and other files that are not text.** It replaces only their names. It cleans text
  files in the same way as logs.

**What always happens**:

- The launcher downloads the list of versions, AS64 and the release notes from GitHub.
- The launcher asks the AS64 server how many people are playing. It does not send your number for this.
- The list of multiplayer games comes from Steam. The launcher does not send it to any other place.
- The launcher sends your number and asks if a test build is available for you. It asks for up to 60 days after each of these
  events: you report something, you open "Test build...", or the launcher sends an automatic crash or out-of-sync report.
  While a test build is installed, it asks at each update check and after each game with the test build, without this limit.
  The switches do not stop this question.
- Like every website, GitHub and Cloudflare see your IP address when you connect. Cloudflare runs our server. Our server does
  not store your IP address. For its daily limits, the server keeps a scrambled form of the address for up to two days. This
  form changes every day.

**Who sees it**

The developers of AS64 use private Discord channels and a private GitHub issue tracker. Automatic issues can show counts by mod
and version, match details and recognized error messages. An out-of-sync issue can also show the processor, Windows build and
regional format, if these differ between the players. An issue made from a "Report a problem" can contain its full text, the
replies and the files. The developers use this information to diagnose problems. They never sell it or use it for advertising.

| Kept | How long |
|---|---|
| Launches, sessions, hardware, updates, warnings and crash details on our server | 400 days |
| The record that you sent feedback (not its text) | 400 days |
| Which PCs had a crash | 400 days after that crash was last seen |
| The text of a "Report a problem" | 180 days on our server |
| Which PC got a test build, your answers about it and the messages of the developers | 90 days after the build ends |
| Other records of reports | 30 days |
| The number of your PC for the "playing now" count and the daily limits | up to two days |
| Feedback, reports and their files in Discord, and the issues made from them on GitHub | until the developers delete them |

### Having your data deleted

1. Choose **Privacy...**, **Turn all off**, **Save**.
2. Open **Report a problem...**. Write "delete my data" in the text. Untick everything. Press **Send**. Then write down the code.
3. Keep the launcher installed until it has sent the report.

We then delete what your PC sent, on our server, in Discord and in our issue tracker. Totals that do not identify a PC stay, for
example how often a crash happened. Cloudflare keeps copies for repairs. It deletes these copies after at most 30 more days.

Reports that other players sent about the same match can still contain your name. If you want us to check those reports too,
tell us the match.

If you already uninstalled the launcher, its number is gone. We can then no longer find your data, unless you still have the
code of a report. The server then deletes the records after the times above.
