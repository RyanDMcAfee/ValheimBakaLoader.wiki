# Troubleshooting

Symptoms, likely causes and what to check. If none of this covers it, the log usually does, and the last section says how to read it.

## The server will not start

**The condition bar says a start is held.** Steam has an update waiting, or the build on disk changed. Answer the question in the bar. See [Server updates and the launch guard](Server-updates-and-the-launch-guard).

**The condition bar says the backup failed.** The worlds could not be copied aside, so the start was refused on purpose. Check free disk space and whether anything has the world files open. Then try again.

**Nothing happens at all.** Check the [Settings](Settings-(World)) screen for a path problem. The Server Executable field has to point at a real `valheim_server.exe`. The [Log](Log-(Saga)) has the exact reason.

**It says a server is already running.** BakaLoader found a `valheim_server.exe` from the same path. Adopt it or kill it. See [Running the server](Running-the-server).

**"An update is running for this install. Wait for it to finish."** A Valheim server update is rewriting the install. Start and Restart are refused everywhere until it finishes, including the automatic restarts, because starting out of a folder steamcmd is halfway through replacing produces a broken server. Watch the progress in the condition bar. See [Updating the server](Updating-the-server).

**BakaLoader will not close.** Same cause: "An update is running. BakaLoader will close when it finishes." It closes by itself when the update is done. A second close click within ten seconds insists, unless steamcmd is writing files right then.

**"Failed to initialize player" or "Invalid serialized file version" right after a Valheim update.** A server with its own copy of the install was still running the server program from before the update against the new game data. From 1.3.4 the copy is brought up to date at every start, so pressing Start again is the fix. If the start is refused with "This server's own copy of the game folder could not be brought up to date", an old server window or crash box still holds the file it names: close it and start again. See [Multiple servers](Multiple-servers#what-separate-install-actually-does).

**A validation error when you press Save Config.** The server name cannot equal the world name, the RCON port cannot equal the game port, the save interval cannot be larger than either backup interval, and the password has rules. The message names the one that failed.

## Players cannot join

**"Incompatible version".** Client and server are on different builds. Check the Server card for the version the server is on. Update whichever side is behind, and let Steam finish if it has a download queued.

**Everyone is refused as banned, since Valheim 1.0.** Your allow list has old style ids. 1.0 only matches Steam ids written as `V_<steamid>`, so a file of bare numbers stops working. Open the [Players](Players-(Vikings)) screen once and BakaLoader adds the new form, or edit `permittedlist.txt` and prefix every Steam id with `V_`.

**Friends outside your network cannot connect.** Forward UDP 2456 and 2457 to the machine running the server, and allow the server through Windows Firewall. Or turn on crossplay and give them the join code, which needs no forwarding.

**Nobody can find it in the browser.** Public has to be on in Settings, and it takes a few minutes to list.

**Console players cannot join.** They need a crossplay server and the join code. Turn on Crossplay and restart. The code appears on the Network card once the server publishes it.

## The server keeps stopping

**The condition bar says it crashed.** Open the log and look at the lines before the exit. A mod is the usual cause. Try starting with the plugins folder emptied to confirm.

**It restarts on its own on a schedule.** That is Scheduled Restart in Advanced. Turn it off or change the interval.

**It restarts when everyone leaves.** That is Empty-Server Restart in Advanced.

**It restarts and updates mods on its own.** That is automatic mod updating on an empty server. It only ever happens with nobody online.

## Thunderstore cannot be reached

**A scan says Thunderstore could not be read, or the app sat there for a long time and found nothing.** Open the Connection card on the [Dashboard](Dashboard-(Hearth)) and press `Test connection`. It is its own card from 1.2.6, below Upkeep; before that the same three switches and this button were the bottom half of Upkeep. It asks thunderstore.io the same questions BakaLoader asks it, one at a time: what the Windows proxy settings make of the address, whether the name resolves, whether port 443 opens, whether the secure handshake completes, and then it reads the package index three ways, the ordinary way and once with each of the two switches. The last line says which combination worked and which switch to turn on.

**`Do not use the Windows proxy for Thunderstore`.** BakaLoader follows the proxy settings Windows holds, including automatic detection, and `curl` does not. A proxy entry nothing is listening on, or an automatic lookup that never answers, makes every request sit and wait while `curl` on the same machine goes straight out. With this on, BakaLoader goes straight out too.

**`Connect over IPv4 only`.** Some networks hand out an IPv6 address that routes nowhere, and a connection to one hangs instead of failing. With this on, BakaLoader asks for IPv4 addresses and nothing else.

Both switches are off unless you turn one on, and both apply to everything BakaLoader fetches: Thunderstore, GitHub, the language packs and BepInEx. Leave them off unless the test tells you otherwise.

**The test itself goes into the log.** Every time you press `Test connection` the whole result is written to the application log as one line: each step with whether it worked and how many milliseconds it took, then the verdict both as its short name and as the sentence the card shows. So you can paste the log instead of describing the card.

**`Detailed log`.** The third switch on that card, and the only one that changes nothing about how BakaLoader reaches the internet. With it on, every web request BakaLoader makes writes a line when it goes out and a line when it comes back, the connection test's own four reads included: the address and the proxy in front of it on the way out, then the status, the size of the answer and how long the answer took to start arriving, or the exception when it failed. With `Connect over IPv4 only` on there is a third line for the address that was actually dialled. No header, no body, no query string and no webhook key goes in with any of them. It is off by default and worth turning on only while you are chasing a problem, because the lines arrive fast on a busy install. There is more on it under [Reading the app log](#reading-the-app-log) further down this page, and a short answer in the [FAQ](FAQ).

**A scan says the site could not be read and names a reason.** Since 1.2.4 the failure panel says what kind of failure it was, in words: the site did not answer in time, the connection could not be opened, the secure handshake did not complete, the answer could not be read, the site answered with something that was not its package list, or another scan was already holding its turn. Under that it says how long BakaLoader will leave the site alone before it asks again. That wait is worded from the moment the site can next be asked, each time the panel is drawn, and once that moment has passed the line says the site can be asked again. It does not tick down on its own while you sit and watch it. From 1.2.5 coming back to the Mods hall leaves the wait alone: opening the hall, switching realm, and the re-scan that follows an install, an update or a removal all read the list BakaLoader is already holding, so the rows stay where they are with `Not checked` beside them. `Scan Thunderstore` and `Try again` on the failed panel are the only two things that clear the wait and ask the site straight away.

## Mods

**A mod is installed but is not in the list.** BakaLoader reads folders one level inside `BepInEx\plugins`. A loose `.dll` in `plugins` itself is invisible to it. Put it in a folder.

**A mod shows `-` in the Thunderstore latest column.** Look at the Status column beside it first. `Not checked` on every row means the scan never reached Thunderstore, so nothing is known about a newer version of anything. Your own rows are kept, so nothing is drawn over them: a toast says the site was not read, and the [Saga log](Log-(Saga)) carries the whole reason. Press `Scan Thunderstore` again once the connection is sorted. On a single row with the rest checked, the scanner could not match the folder name to a Thunderstore package. Usually a renamed folder. It has to be `Author-ModName`. See [How mods are matched and updated](Mods-matching-and-updates).

**An update failed on a locked file.** The server was running and had the DLL open. Stop it and try again.

**The mod updated but nothing changed in game.** BepInEx loads plugins once, at server start. Restart the server.

**A mod keeps loading after I removed it.** It is probably a patcher type mod. Some mods ship a second folder under `BepInEx\patchers` that loads before the plugins do, and a removal before 1.0.6 only took the `plugins` half, so the patcher stayed behind and went on working. Smoothbrain's StartupAccelerator is the one most people meet. On 1.0.6 a removal takes both folders, and patcher mods appear on the [Mods](Mods) screen with a `patcher` tag so you can remove them there. For a folder left behind by an older removal, stop the server, open `BepInEx\patchers` beside this profile's server executable and delete the mod's folder yourself. Leave `denikson-BepInExPack_Valheim` and `ValheimModding-HookGenPatcher` where they are: they are the framework itself. On a machine running more than one server, a realm made before 1.2.15 may still share `patchers` with the base install (until BakaLoader first writes there), and on such a realm anything taken out of it by hand goes for every server at once.

**A mod needs another mod.** Dependencies are not installed for you. Paste each one's Thunderstore link.

**Some player actions are greyed out.** Either the player is not online, in which case the tooltip says so, or the banner on the Players screen names a missing mod. Press `Install missing mods`, then restart. Kick stays available for a player who is still joining, since it only needs them connected.

**Max Players is set above 10 but the server still caps at 10.** The plugin refused to patch this build of the game, and BakaLoader raises that as a warning. Filter the [Log](Log-(Saga)) screen to `Warn` after a start, or search it for "vanilla limit". The warning reads "Max Players could not be raised on this build of the game, so this server keeps the vanilla limit of 10 players. The number saved in the World hall is not in force for this session." The number on the Settings screen is what you asked for, not what is in force.

## BepInEx

**The server is up and none of my mods are doing anything.** The condition bar says so in one of two ways. **This world is running without its mods** means the loader files are not there or are not whole, so nothing on that server could load and the people on it are playing plain Valheim: stop the server, put BepInEx back, and start it again. **BepInEx did not load** means the files are there and the loader never ran, which is a different thing: that row's `Read the wiki page` button opens the list of what to check. [BepInEx](BepInEx) has both lists.

**The row says a file is gone and names `winhttp.dll`.** That file sits beside `valheim_server.exe` and is the whole loading mechanism on Windows, and antivirus software quarantines it more often than anything else here, because a DLL appearing beside a game executable is exactly the shape of thing it looks for. Check your antivirus quarantine first and add an exclusion for the server folder, or it will take the file again. `Put the missing files back` on the row puts it back from the pack that install already runs, checked against the checksums BakaLoader wrote down when it installed that version, and on an install BakaLoader looks after the next start or restart window does it without being asked.

**A newer pack is waiting and never goes in.** Every server on one install loads the same BepInEx, so nothing is written while any of them is up, and a server BakaLoader did not start counts as well. Stop every server on that install once and the next restart window writes it, or press `Update to the current pack` on the row while they are all stopped. If the row says the pack came out too recently instead, that is the three day wait a restart keeps and the button is not held back by it.

**The row says Outside and BakaLoader will not keep it current any more.** Either BakaLoader never put that install there, or something other than BakaLoader has written to one it did put there, in which case it gives the install up rather than fighting for it. Nothing is written at a restart while the row reads that way. Pressing `Update to the current pack` asks first, names what is on disk and what would go in, and puts the install back in BakaLoader's care. Editing `BepInEx.cfg` or `doorstop_config.ini` is not what causes this: neither file is one BakaLoader watches.

**Nothing was written and the message names a file.** Something on the machine has that file open. Every file a write is about to touch is opened and closed before the first byte moves, so a write that cannot go through cleanly does not go through at all. The usual causes are a server still running on that install, a second copy of BakaLoader, a file browser sitting in the folder with its preview pane open, or antivirus scanning it for a second. Stop what is holding it and try again.

## Spawning and player actions

**Spawning gives one item, or the wrong quality, after a game update.** Valheim 1.0.12 moved something the spawn plugins read, and every BakaLoader before 1.0.9 shipped plugins built against where it used to be. The spawn stopped after its first object, so six meads arrived as one mead and a two star boar arrived plain, and everything landed at base quality. The app said it had worked, because it used to take any reply as a success. The real reason is in the server log, a `Field not found` line, once per spawn. Update BakaLoader and start the server once: the rebuilt plugins are copied in at that start and spawning works again. There is nothing to install by hand. From 1.0.9 the plugins ask the running game rather than assuming, so this shape of game change cannot break them the same way again. See [The bundled plugins](Bundled-plugins).

**The quality I asked for is not the quality that arrived.** Until 1.0.9 the number was thrown away on the way to the server and every item landed at quality 1. Update and it goes through. If it arrives lower than you asked for and the confirmation reads `at quality 4 (the most this item allows)`, that is the item's own ceiling and not a failure. Vanilla equipment stops at 4.

**A spawn toast says `spawn failed` and names a reason.** That reason is the server's own first line, printed as it stands. Before 1.0.9 every reply counted as a success, so refusals were silent, which is how a spawn that never worked went on looking cheerful. A prefab the server does not know, a command that threw and the usage line all come back this way. `no reply from the server` means nothing answered at all: the server is down, RCON is off, or nothing is listening on the port. `nothing was chosen to spawn` and `could not find that viking's position, so nothing was spawned` are BakaLoader's own words from before the command went out.

**Names with accents show as question marks, and kicking or teleporting those players fails.** Both ends of the RCON channel spoke ASCII until 1.1.0, so every letter past the first 128 became a question mark. A player named in Cyrillic, Japanese or Chinese came into the roster as `???`, accented Latin names lost their accents, and broadcasts written in those alphabets reached the world unreadable. The actions failed for the same reason: the name BakaLoader sent back was the question marks, and they match nobody. It is fixed in 1.1.0. Update BakaLoader and start the server once, so the rebuilt Commander plugin goes in with it, since both ends have to change for it to work. Plain English text was never affected. See [Players](Players-(Vikings)).

**A name is spelled wrong rather than as `???`, and a kick says it worked while the player stays on.** That is the other half of the same problem, and it is fixed in 1.2.0. The roster is learned from the server's console output, and BakaLoader read that output with whatever code page Windows is set to rather than as UTF-8, so a name written with two Greek letters was stored as four accented Latin ones. The roster showed that spelling, the statistics counted it, and the kick was sent as it, so the kick matched nobody. The output is read as UTF-8 now, and names already stored in `players-cache.json` and in the statistics journal are repaired the first time this version starts, wherever the repair can be proved rather than guessed. A name broken on a Japanese or Chinese Windows loses a byte on the way in and cannot honestly be put back, so it is left alone and comes right the moment that player joins again. A kick goes out as the platform id the roster learned from the connection line (`Steam_76561198...`, or the same shape for a console player) and falls back to the name only when the server says nobody has that id, and the toast is the server's own answer. Update BakaLoader and start the server once so the rebuilt Commander plugin goes in. See [Players](Players-(Vikings)).

## The second mod site

**I turned on `Also check Hexium` and nothing changed.** Turning the switch on does not go and look by itself. Scan the mods again, which is what the toast says when you turn it on, and the marks appear on that scan.

Then there is a second reason for an empty looking table, and it is the intended one: a mark only appears where there is something to say. The blue `newer on Hexium` mark wants Hexium to hold a version higher than both what you have installed and what Thunderstore has, so a site carrying the same version, or an older one, puts nothing on the row. The `Hexium` chip only appears on a mod BakaLoader itself installed from Hexium. If your mods are current on Thunderstore and you have never installed anything from the second site, a table with no marks on it is the right answer.

**Installing from Hexium refuses.** The message says which of these it was.

`Turn on Also check Hexium in Upkeep to install from Hexium.` and `Turn on Also check Hexium in Upkeep to open Hexium pages.` are the switch being off. Nothing reaches that site while it is off, including opening one of its pages in your browser.

`BepInEx plugins folder not found. Set a valid server .exe path first.` is the Server Executable path on the [Settings](Settings-(World)) screen not pointing at a real server yet. This is checked before your acceptance is spent, so fix the path and the offer is still there to take.

`That install was not accepted, or the question has gone stale. Open it again.` means the acceptance behind it is gone. One acceptance is good for the exact owner, name and version you were shown, for ten minutes, and for one install. Asking a second question drops the first. Open the offer again and answer it again.

`Hexium did not answer. Try again in a little while.` is the site being unreachable or slow. Nothing is changed and nothing is lost: a scan that cannot reach Hexium still finishes, and the rows simply keep the marks they already had.

`The download did not match the size Hexium listed` means the bytes that arrived were not the number the site listed for that file, so the install was abandoned. Nothing was replaced and the copy you already had is exactly as it was.

`That download redirected off hexium.gg, so it was stopped.` and `That download ended up off hexium.gg, so it was stopped.` mean the download tried to leave the site partway through. BakaLoader checks the address before the first request, at every redirect and again at the end, and it will not follow one off hexium.gg.

**A mod I installed from Hexium is not being updated.** That is deliberate and there is nothing to fix. A Hexium install sits out `Update all`, the waiting updates count, the scheduled restart and the empty server restart. If Thunderstore later moves past it, the row says `newer on Thunderstore` and the row menu offers `Install the Thunderstore build`, which asks before it replaces anything and hands the mod back to the ordinary update path.

## A %USERPROFILE% folder appeared inside the BakaLoader folder

On 1.2.8 and earlier, duplicating a server or adding one with its own save folder could make a real folder literally called `%USERPROFILE%` inside the folder BakaLoader runs from, with `AppData\LocalLow\IronGate\Valheim\servers\<server name>` under it and the new server's worlds in that. Nothing was lost and nothing was corrupted: the worlds are in there and they are readable.

**Why it happened.** The app wide save folder is stored as `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim`, which Windows only reads as `C:\Users\<you>\...` once something fills the variable in. Until then it is a **relative** path, so a folder created from it is created wherever the program happens to be running from. The place that made a new server's folder was handed the path with the variable still in it.

**What 1.2.9 does about it.** Every reader fills the variable in now, which means the app looks in the real folder from here on and your server's old worlds are out of its sight rather than lost. On the first frame after the update, and after every server switch, BakaLoader checks for exactly this shape and raises a row in the condition bar: it names the folder the worlds are in, names the folder it reads now, and offers one button that moves the folder. Nothing is moved until you press it. The button also takes away the empty `%USERPROFILE%` directory chain it moved the folder out of, so nothing is left behind for the next check to find.

The row sits below everything that is happening right now, and above the two rows that are only lists. A failed world save, a failed backup, a crash, an update and a held start all come first, because those are about this minute and most of what this row can say is about what a build from last month did. It is still an error, and it is still there under them.

The row has four things it can say, and only the first of them has the move button. Every one of them also carries `Check again`, which asks the disk now:

- **The worlds are in the old folder and the folder BakaLoader reads is not there at all.** One button, which moves it. This is the shape the tester had.
- **There are worlds in both folders.** The row says so, names both paths and offers no move. That is deliberate: which set of worlds to keep is not a decision the app should make for you. Move or delete the worlds in one of them in Explorer, with the server stopped, then press `Check again`.
- **The worlds are in the old folder, and the folder BakaLoader reads is there holding no worlds at all.** No move, because moving into a folder that already exists would be a merge. This is the one worth acting on today: a start would come up on a brand new world while the real one sits in the old folder on the same disk. Move the contents across in Explorer with the server stopped, then press `Check again`.
- **The worlds are in more than one old folder.** Possible when BakaLoader has been started from more than one working directory, which a shortcut carrying its own `Start in` and a service-style launch do: the old build made its folder wherever it happened to be running from each time. Every folder is named and nothing is moved, because moving one of them and leaving the other would look like a finished repair. Sort them out in Explorer with the server stopped, then press `Check again`.

A folder with no worlds in it never raises the row, whichever of the two it is. An empty directory is what a move or a by-hand repair leaves behind, so counting it would mean a row that stands for ever over nothing.

If you already moved the folder by hand, there is nothing to tell you and nothing to press: the worlds are where the app reads, so no row is raised.

**When the row goes away.** Not on its own, and the row does not pretend otherwise. It goes when the folders agree: after the move, or after you have tidied them up in Explorer. Press `Check again` and it asks the disk there and then, and the press says what it found either way, so a disk that has not changed is not a button that looks broken. It is also asked again on the next launch and on the next server switch. Dismissing the row is remembered for that exact state of the folders, so the same sentence is not stood back up after every launch; the moment the folders change, it is news again and the row returns saying the new thing.

**Doing it by hand instead.** Stop the server. Move `<BakaLoader folder>\%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\servers\<server name>` to `C:\Users\<you>\AppData\LocalLow\IronGate\Valheim\servers\<server name>`. Delete the now empty `%USERPROFILE%` folder, which nothing needs but which is untidy. Start the server. You do not need to change anything in Settings: the stored path was always meant to mean the real folder, and now it does.

**The log names every server, not just the one on screen.** The condition bar is one row about the server you are looking at, and a server set to start with BakaLoader is launched before the window has asked anything. So the log writes one line per server at startup naming any whose worlds are in the old place, and a start that refused over a missing save folder is followed by a line saying where its worlds actually are and which of the four shapes the bar will have a sentence for. See [Log (Saga)](Log-(Saga)).

## Backups and worlds

**A world vanished from the list.** Its name may match the backup naming test, so it is being shown as a layer under another world. Or a legacy `.fwl` and `.db` pair is being shadowed by a 1.0 folder of the same name. Open the save folder and look. See [World file formats](World-file-formats).

**RESTORE is greyed out.** The tooltip says why. Either the server is running, or the snapshot is unfinished, or the layer lost its world file.

**A backup shows "no world file".** Its `.db` survived and its `.fwl` did not. It cannot be restored. It can be deleted, and it may be worth deleting since it can be as big as the world.

**The save folder is enormous.** Six or seven backup layers of a 48 MB world is 300 MB or more per world. Open the backup manager and look at the size column, including the **Backups without a world** section at the bottom, which is layers left behind by worlds that are gone.

**A world I deleted still has backups taking space.** They are in **Backups without a world** at the bottom of the backup manager. Restore one to bring the world back, or delete it to take the space.

**A world in the picker vanished after updating to 1.0.1.** If its name was `Something_20260909180000`, it was never a world. The game calls that shape a rolling save and files it under `Something`. It is now listed as a backup layer of `Something` instead of being offered as a world you could adopt. See [World file formats](World-file-formats).

**A world is in the old format and I want to keep it that way.** Take a copy of the `.fwl` and `.db` before the 1.0 server saves. The conversion happens on the first save and goes one way.

## The map

**"The map could not be drawn. Set a seed or start the server once first."** There is no `.fwl` yet, so there is no seed to render. Start the server once.

**Most of the map is grey.** Fog of war. Nobody has recorded discoveries on a cartography table. Turn off the `fog of war` chip.

**"The save could not be read: ..."** The message names the reason. A version outside the supported range, an oversized file, an unsupported chunk version or a truncated file are the real ones.

**The map looks nothing like the world.** A world size or biome mod will do that. The toolbar shows a pill when one is detected.

**It takes a long time.** Bigger renders and Ashlands pixels are slow. Progress shows as a percentage.

## Logs and the console

**The console line is greyed out.** The server is not running, or RCON is off, or nothing is answering RCON.

**Broadcasts do not reach anyone in game.** Same causes. Check the Network card for whether RCON is bound.

**The log stopped updating.** It is paused, on purpose: you scrolled down to read, or pressed `Pause`. Since 1.3.0 the newest line is at the top, so click the `↑ N new lines, back to the top` chip or `Live`, or scroll back to the top. See [Log](Log-(Saga)).

**An adopted server logs nothing.** BakaLoader can only read the output of a process it started. Stop the server and start it from the app.

## Discord

**The post stopped updating.** The webhook was deleted, or the master switch is off. Press `Publish now` and read the status line.

**"Discord says that webhook does not exist."** Make a new webhook and paste the fresh URL.

**Nothing has ever posted.** The master switch, `Share this server on Discord`, has to be on and there has to be a webhook URL.

## The app

**SmartScreen warns on first run.** The release is not code signed. Check the download against the release page and decide.

**It will not update itself.** `Auto-update BakaLoader` in the Upkeep card has to be on, and so does `Check for BakaLoader updates` above it, since checking is the switch that decides whether the app may reach GitHub at all. With installing off, the notice tells you a new version exists and waits for you. You can still install one yourself from the update dialog, as long as checking is on and nothing is running. See [Updating BakaLoader](Updating-BakaLoader).

**A language pack will not download.** The row itself carries the reason in a sentence, with a `Try again` beside it rather than a pop up to catch. The ones you are likely to meet: BakaLoader could not reach the release page, the pack did not match its published checksum and so was not installed, there is no pack for that language on this version yet, or update checking is off and the pack was one BakaLoader was going to fetch on its own. A download that failed or was cancelled leaves nothing behind, and a pack you already had is exactly where it was. See [Languages](Languages).

**Parts of the window are still in English after an update.** A pack carries the sentences that existed when it was cut, so anything added to the interface after that reads in English until a matching pack is published. The foot of the globe menu says how many lines that is, and so does the tooltip on the amber dot beside the version in the corner. If you are reading a language other than English, BakaLoader fetches the pack for the new version quietly on the next start, and `Check for BakaLoader updates` in the Upkeep card is the switch that governs that one request. See [Languages](Languages).

**Where are the settings kept?** `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\userprefs.json`. Downloaded language packs are in a `languages` folder beside it.

**It says another BakaLoader is already running.** Only one instance can own the server, because closing one would kill it. The dialog offers to close the new window.

**BakaLoader still starts with Windows after I turned the switch off.** The entry that starts it was written while BakaLoader was running as administrator, so it sits in the machine wide part of the registry, and an ordinary run cannot take that one away. From 1.2.5 a note under the switch says so, on the Settings screen's [App tab](Settings-(World)#the-app-tab) since 1.2.6 and in the Dashboard's Upkeep card before that. Either run BakaLoader as administrator once with the switch off, or open Task Manager, go to the Startup tab, and turn the BakaLoader entry off there. Task Manager lists startup apps by what is written on the file rather than by the name of the registry value, so look for `ValheimBakaLoader`, published by `RyanDMcAfee`. The Startup apps page in Windows Settings shows the same list if you prefer it. BakaLoader now only ever writes the entry for your own account, so this cannot happen to an entry it made itself. If that machine wide entry names a different copy of BakaLoader, turning the switch off leaves it exactly where it is, because it belongs to a copy whose switch you did not touch: the note gives its path, and the Task Manager route is the way to clear it.

**BakaLoader stopped starting with Windows after I moved or renamed its folder.** The entry still names the folder it was written for, which is now empty, so Windows starts nothing and the switch goes on reading on. From 1.2.5 the first launch from the new folder puts the entry right on its own, so opening BakaLoader once from where it now lives is the whole fix. It repairs an entry under your own account only, and only when the switch is on: with the switch off nothing is looked at, and a machine wide entry is left alone because an ordinary run cannot write that one. From 1.2.5 it also writes the entry again when there is none at all and the switch is on, which is what a cleanup tool, a preferences file carried to another machine or a second Windows account leaves behind.

**The log is full of `Could not read the startup entry under HKEY_LOCAL_MACHINE`.** Harmless, and gone in 1.2.5. Every read of the startup setting used to ask Windows for write access to the machine wide key, which a normal account is always refused, and the refusal was written down as though something had failed. It happened on every save of the card the switch was on, because that card posts all of its switches together. Reads are read only now, so nothing is logged for them, and a save that did not move that switch writes nothing to the registry. Both keys are still READ every time the App tab is opened and every time you save it, which is how it knows whether to put a note under the switch, and a read of either key is something an ordinary account is allowed to do.

**The note says Windows starts a different copy of BakaLoader.** You have more than one copy installed, and the startup entry names one that is not the one you are reading this in. BakaLoader does not move it for you, because which copy Windows should start is a choice only you can make. If the entry is your own account's, the note names the path and turning this switch off and then on again points Windows at the copy you are in. If it is the machine wide one, an ordinary run cannot rewrite it either: turn the BakaLoader entry off in the Startup tab in Task Manager, or on the Startup apps page in Windows Settings, or run that other copy as administrator once with its own switch off. Your own account's entry is still written and kept right while that one stands, so BakaLoader starts the copy you are in as well as the one the machine wide entry names, and both notes are shown at once rather than the machine one hiding the other.

**The note says Windows starts a different copy as well as the copy this PC starts for every account.** This is the same two copies, with one difference: the machine wide entry already starts the copy you are in for everybody, so your own account needs no entry at all and BakaLoader asks Windows to remove the stale one on every save and at every launch. An entry still standing over that is one Windows would not let go of, which is why this note does not tell you to turn the switch off and on again: that walks straight back into the same refusal. Turn the BakaLoader entry off in the Startup tab in Task Manager, or on the Startup apps page in Windows Settings, which shows the same list. Neither needs administrator rights, and the copy you are in goes on starting with Windows either way.

**The note says Windows refused to write the start entry.** Something on this machine would not let BakaLoader write to `HKEY_CURRENT_USER`, usually a policy set by whoever manages the PC or a security tool watching the Run key. The switch stays on in BakaLoader because that is what you asked for, but nothing will start with Windows until the write goes through, so the note is there rather than a switch that reads on and does nothing. The application log carries the reason Windows gave, which is the thing to show whoever manages the machine. The note is worked out again every time the card opens, so it is still under the switch after a restart, not only in the moment you moved it.

**The note says the switch is off but Windows is still set to start BakaLoader for this account.** Usually the same wall, on the way out: BakaLoader asked Windows to take your account's entry away when you turned the switch off and Windows said no, and the application log carries one line about that per run. A preferences file that was reset, or carried over from another machine, leaves the same entry behind without any refusal in it, which is why the note names the state rather than guessing at the cause. Open Task Manager, go to the Startup tab and turn the BakaLoader entry off there, which needs neither administrator rights nor a restart, or turn the switch on and then off again to let BakaLoader try once more. Task Manager names startup apps by what is written on the file, not by the name of the registry value, so look for `ValheimBakaLoader`, published by `RyanDMcAfee`; the Startup apps page in Windows Settings shows the same list. Until 1.2.5 this said nothing at all: the switch simply read off and BakaLoader kept starting itself.

## Updating BakaLoader itself

**The app closed for an update and came back on the old version.** Look at the first lines the Saga wrote after the restart (at the bottom since 1.3.0, where the oldest lines are): the updater writes down what happened and the next start says it, see [What RESULT.txt says](#what-resulttxt-says) below. The updater waits up to four minutes for BakaLoader to close (long enough for the slowest world save a close can wait for), allows it one more second, and then checks whether the process has really gone. If it is still there it stops and writes nothing at all, which is why you are back on the version you had rather than on half of each. Nothing is damaged and there is nothing to clean up. Check that no BakaLoader window is still open, including one behind another window and one opened by a profile set to start with the app, then open the update dialog again from the pill or the sidebar version and take it again. With `Auto-update BakaLoader` on, it stages the same update again by itself the next time it looks.

**It says a server is still running and I only have one.** It counts every server in every window, not the one in front of you, and it counts more than Running: a server that is stopping, one sitting between a restart's stop and its relaunch, a start the launch guard has not answered yet, and a held automatic start with its retry armed. A Valheim server update rewriting any install counts too. Stop what is up, answer whatever the condition bar is asking, then try again.

**It says BakaLoader just checked.** An update you ask for goes out without waiting for the six hours the automatic checks keep, and there is a sixty second floor under that so it cannot be asked over and over. Wait a minute and press it again. The minute is shared by every window.

**It says it could not reach GitHub.** The request went out and did not come back. Check the connection and whether anything on the machine blocks the app from reaching GitHub. A failed check stages nothing and changes nothing. [Privacy and network](Privacy-and-network) lists every address the app uses.

### What RESULT.txt says

From 1.2.13 the part of an update that copies the new files in is BakaLoader itself, started a second time as the updater in a small window titled `Updating BakaLoader`. Before it starts the app again it writes `RESULT.txt` in `%LOCALAPPDATA%\BakaLoaderUpdate`. The next time BakaLoader starts, it turns that file into the first lines of the Saga (the oldest, so at the bottom since 1.3.0) and deletes it, so you normally never see the file itself. If BakaLoader did not come back after an update, open it in Notepad: it is a handful of `name: value` lines.

- `result` is how the update ended. `updated` means it went in. `rolled_back` means a file could not be written, and every file the update had already replaced was put back, so you are on the version you had. `still_running` means BakaLoader had not closed four minutes after it was asked to, so nothing was written. `nothing_staged` means the updater found nothing waiting in `update-pending`, so nothing was written either.
- `file` and `detail` name the file a `rolled_back` update stopped on and the reason Windows gave, often that another program is using it. A scanner checking the file, an editor holding it open, or a second BakaLoader still running are the usual causes. `unrestored` counts files that could not be put back; anything but `0` there means unzipping the release over the folder by hand, with the app closed.
- `launcher_download` is what became of the launcher in the download. `kept` or `none` is the normal case, since every release ships the same launcher. `held` means the one in the download could not be read and `unwritable` that it could not be written into the folder, which is what a security tool doing it looks like; either way the launcher you already had was kept and the rest of the update went in. `launcher_detail` carries the reason.
- `launcher` is the launcher in the folder once the update was done: `frozen` is the one every release ships, `missing` means it is not there, and `other` means a file with that name that is not the one BakaLoader knows, so the updater did not start it.
- `start` is how BakaLoader was started afterwards: `launcher`, `dotnet`, `none`, or `skipped`. `start_problem` is empty when that went fine. `ended` means it stopped straight away, usually because the .NET 6 Desktop Runtime is missing, with the exit code in `start_detail`; `no_dotnet` means `dotnet` was not found at all; `failed` means Windows would not start it, with the reason; `nothing_to_start` means neither the launcher nor the library was in the folder. For any of those, install the [.NET 6 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/6.0) if it is missing and start `BakaLoader.cmd` in the BakaLoader folder.
- `finished` is when the updater wrote the file, in UTC.

The Saga says the same things in sentences, one ordinary line for an update that went in and a warning for each of the others. `update-pending` or `update-rollback` folders inside the BakaLoader folder are the updater's working space: the first is cleared at the next update, the second at the next start, and both are safe to delete with BakaLoader closed.

**For maintainers.** The test suite runs the updater for real, always with `--no-window` and `BAKALOADER_UPDATER_NO_WINDOW=1`, so a test run never puts an `Updating BakaLoader` window on the desktop. BakaLoader itself never passes either, so a host always sees their update.

## Windows Defender quarantined BakaLoader after an update

**What this looks like.** BakaLoader vanishes. It had just updated itself, and the window and any
world it was running are gone with it, because the app was ended under them rather than asked to
close. Defender shows a notification naming a threat, often `Trojan:Win32/Bearfoos.A!ml`, in the
file `ValheimBakaLoader.exe`. The Start with Windows entry and the taskbar pin have gone too, both
because they pointed at a file that is no longer where they expected it.

It is not a real detection. The `!ml` on the end of that name means it came from the local scoring
model on your own PC rather than from a signature: no analyst saw this file, and nothing was
reported to Microsoft about it. What the model scored was the shape of what had just happened. A
file nothing had ever seen before, written to disk seconds earlier by a script, carrying no code
signature, starting a child process, and named in a startup registry entry. The file itself was a
launcher the build tools generate, whose only job is to load the library beside it, and the 1.2.6
and 1.2.7 copies of it differ in fourteen bytes.

### Getting your copy back

1. Open Start, type `Windows Security` and open it.
2. Go to `Virus & threat protection`.
3. Under `Current threats`, click `Protection history`.
4. Find the entry for `ValheimBakaLoader.exe`. It usually reads `Threat quarantined` and carries
   the date and the threat name.
5. Click the entry to open it, then open `Actions`.
6. Choose `Restore` to put the file back where it was. On entries that offer it, `Allow on device`
   is the one to pick: it both restores the file and tells Defender to leave it alone, so the same
   scan does not take it again an hour later. When only `Restore` is offered, restore it, and read
   the next paragraph.
7. If Defender takes it a second time, exclude the folder: `Virus & threat protection` then
   `Manage settings` under `Virus & threat protection settings`, scroll to `Exclusions`, then
   `Add or remove exclusions`, `Add an exclusion`, `Folder`, and pick the folder BakaLoader is
   unzipped into. Worth knowing what that costs: an exclusion covers everything in that folder
   from then on, including mods you download later, so put it on the BakaLoader folder and not on
   a whole drive.

A restore is only possible for about thirty days, after which Defender deletes what it is holding.
If the entry has gone, nothing is lost: download the release zip from the
[releases page](https://github.com/RyanDMcAfee/ValheimBakaLoader/releases) and unzip it over your
BakaLoader folder with the app closed. Your profiles, worlds, mods and language packs are not in
that folder and are not affected by any of this.

### Putting back what went with it

**Start with Windows.** The registry entry pointed at the quarantined file, so it was removed.
Starting BakaLoader once puts it back. Every launch reads the switch, and with the switch on and
either no entry under your account or one naming a copy that is no longer on disk, the launch
writes the entry again, naming whatever folder the exe is in now. The log says so:
`The startup entry for this account was missing, so BakaLoader wrote it again`.

The only thing worth checking by hand is the switch itself, on the Settings screen's App tab. The
quarantine took the registry entry and left your settings alone, so it should still read on; if it
reads off, turn it on. There is a note under the switch if Windows refuses the write.

**The taskbar pin.** A pin is a shortcut to a file that was taken away, so Windows dropped it.
Right click `ValheimBakaLoader.exe` in your BakaLoader folder and choose `Pin to taskbar`, or open
the app and right click its taskbar button and pin it from there.

**The server.** Nothing happened to your worlds. Start BakaLoader and start the server as usual.
A profile with Autostart on brings it up by itself.

### Why 1.2.8 makes this much less likely

From 1.2.8 the launcher is frozen: every release ships the same `ValheimBakaLoader.exe`, the
1.2.6 bytes that have been running on hosts' machines since the end of September with nothing
said about them anywhere. So there is no new file for a local model to score, which is what the
whole thing turned on.

Updating INTO 1.2.8 still writes the launcher once, because the part of an update that swaps the
files is written by the version you are leaving rather than by the one arriving. Coming from 1.2.6
it writes the same bytes over the same bytes, so the file gets a new timestamp and nothing else.
Coming from 1.2.7 it replaces the 1.2.7 launcher with the frozen one, which is the last time that
file changes at all. From then on every update compares the two hashes, finds them identical, and
does not write the file.

That also means the exe's own file properties read `1.2.6` whatever release you are on. BakaLoader
reads its version from the library beside the launcher, which is what the window, the sidebar, the
status bar and the log all show. See
[Updating BakaLoader](Updating-BakaLoader#the-launcher-never-changes-from-128).

BakaLoader is not code signed yet. A signature is the proper answer to this and it is being worked
on separately; freezing the launcher is what could be done straight away, for everyone.

### The launcher keeps disappearing

**What this looks like.** `ValheimBakaLoader.exe` is gone from your BakaLoader folder, often
right after an update, and comes back only to vanish again. On 2026-10-11 it was Defender's
cloud check, naming it `Trojan:Win32/Bearfoos.B!ml`, and it took the file again each time it was
restored. The exe is only the launcher. BakaLoader itself is `ValheimBakaLoader.dll` beside it,
and nothing about your worlds, profiles or mods lives in either file.

**Start BakaLoader.cmd instead.** It sits in the same folder as the exe and starts the same app
through `dotnet`, the host Microsoft signs, with no launcher involved. A console window shows for
a moment as it starts and closes on its own; BakaLoader closes it rather than hiding it, because
starting a hidden console is one of the things antivirus heuristics count against a program. If
it says the .NET 6 Desktop Runtime is missing, install it from
[Microsoft's download page](https://dotnet.microsoft.com/download/dotnet/6.0) and start it again.
From 1.2.12 BakaLoader leans on the same route by itself:

- An update whose downloaded launcher is gone, or held by a scanner so it cannot be read, keeps
  the launcher you already have and installs the rest rather than rolling back. From 1.2.13 the
  update leaves the launcher out entirely when it is the one every release ships, which it always
  is, so an update does not write that file at all. An update into a
  folder whose launcher is already gone installs the rest even when the new launcher cannot be
  written there, and starts the app through `dotnet`. Either way the next launch says so in the
  Saga.
- Every launch without the launcher writes one line in the Saga saying it is running through
  `dotnet` and naming `BakaLoader.cmd`.
- With **Start with Windows** on, a launch through `dotnet` points the startup entry at `dotnet`
  and the library, so the next sign in still starts BakaLoader with the launcher gone. The entry is
  plain `"dotnet.exe" "ValheimBakaLoader.dll"`, so the same console flashes once when you sign in.

**Getting the launcher back.** Open `Windows Security`, then `Virus & threat protection`, then
`Protection history`. Open the entry for `ValheimBakaLoader.exe`, choose `Actions`, then
`Restore`, or `Allow on device` when the entry offers it. The steps above under
[Getting your copy back](#getting-your-copy-back) go through it screen by screen.

**Tell Microsoft it is a false positive.** That is what clears the detection for everybody, not
just for your PC. Go to the [Microsoft file submission page](https://www.microsoft.com/en-us/wdsi/filesubmission),
sign in, choose `Home customer`, pick `Microsoft Defender Antivirus`, upload
`ValheimBakaLoader.exe` (or the release zip it came in), and answer that you believe it is
incorrectly detected. Put the detection name from Protection history in the box and say it is the
launcher from the BakaLoader release on GitHub. The answer comes back by email, usually within a
few days.

**For maintainers.** Before a release goes up, `bash scripts/release/defender_scan.sh <staging folder> <zip>`
asks Defender's own scanner about every file without letting it act, and also prints any earlier
detection of the same file names on that PC, since a verdict scored from behaviour can pass a
static scan. It changes no Defender setting.

## Reading the app log

`Logs folder` on the [Log](Log-(Saga)) screen opens `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\logs\`.

`ApplicationLogs_<date>.txt` is BakaLoader's own log, one per day, kept 30 days. This is the one for a problem with the app.

`ServerLogs-<profile>-<stamp>.txt` is one server session, named for when it started. This is the one for a problem with the server, and the one to attach to an issue about a crash.

Every line is timestamped and tagged with its severity. BakaLoader's own lines are prefixed with the part that wrote them, like `[BakaLoader]`, `[Thunderstore]` or `[Herald]`.

The first line of every session says how much detail the log is going to carry and why. It reads `Log level Debug` on an ordinary launch, `Log level Verbose (Detailed log is on)` when the switch is on, and `Log level Verbose (--verbose)` when the command line set it.

### Turning on the detailed log

Two ways, and either one is enough.

**The switch.** `Detailed log` sits on the Connection card on the [Dashboard](Dashboard-(Hearth)), under the other two connection switches and above `Test connection`. That card was the bottom half of Upkeep until 1.2.6. It takes effect the moment you move it, with no restart, and the log says which way it went: `Log level Verbose (Detailed log turned on)` or `Log level Debug (Detailed log turned off)`.

**The command line.** Start `ValheimBakaLoader.exe --verbose` and the detailed log is on for the whole session whatever the switch says. Use this when the thing that will not work is the window itself, or when you want one detailed session without changing a saved setting. While it is in force the switch on the card is drawn on, cannot be moved, and says underneath that the command line set it; your saved preference is left exactly as it was.

With it on, a request looks like this:

```
[21:04:17.882] [VER] HTTP GET https://thunderstore.io/c/valheim/api/v1/package-listing-index/ via direct
[21:04:18.113] [VER] HTTP 200 https://thunderstore.io/c/valheim/api/v1/package-listing-index/ 1,204 bytes 231 ms to headers
```

Two lines, one for the request going out and one for the answer coming back. The milliseconds on the second one are the time to the ANSWER's headers, not to the end of its body: the body is read after that, and for the big reads the body is most of the wait. The full package listing writes its own start and finish lines with the whole body's size and time on them, which is the pair to read when a big download is what is slow.

and one that did not work looks like this:

```
[21:09:02.401] [VER] HTTP GET https://thunderstore.io/c/valheim/api/v1/package-listing-index/ via http://proxy.example:8080
[21:09:22.405] [VER] HTTP FAILED https://thunderstore.io/c/valheim/api/v1/package-listing-index/ after 20,004 ms: TaskCanceledException: The operation was canceled.
```

The address is written as the scheme, the host and the path, and nothing else: no header values, no request or response bodies, and no query string, because a query string can carry a search term or a token you did not choose to publish. One path is read for a secret before it is written: a Discord webhook keeps the key to your channel inside its address rather than in the query, so the line names the channel's number and writes `(the webhook key)` where the key would have been. That is what makes this file safe to attach to an issue. With `Connect over IPv4 only` on, the send line ends `, IPv4 only` and the address that was actually dialled is written beside the connect time. The full package listing, which is the one read that can take minutes and be a hundred and fifty megabytes, adds three lines of its own: when the read started, when nothing had arrived for a while, and what the whole body came to in bytes and milliseconds.

Turn it back off when you are done. It is a lot of lines.

For a quick copy without opening a file: filter the Log screen, search for what you need, and press `copy`. It copies exactly what is visible.

## What changed in the log in 1.2.6

Four lines a host reads were saying the wrong thing, and all four are fixed.

**`RCON connected to 127.0.0.1:25575` is written once.** The roster poller opens a fresh RCON
connection every few seconds for as long as a server runs, and every one of those used to
write that line at Information. On a machine that leaves a world up all evening it was ninety
two percent of the whole application log, and the Recent log card showed nothing else. Now it
is one line when the connection comes up, one `RCON lost` line when it goes away, and the
routine re-connects in between are not written at all unless `Detailed log` is on. (1.2.6 had
moved them to the Debug level, which is the level every install writes at, so they still filled
half the log; 1.2.7 put them behind the switch.) The same goes for a world that is down: one
`RCON lost` line, and the retry every five seconds is silent until the switch is on.

**Names and paths are written once, not wrapped in their own quotes.** Lines read
`Provisioning isolated install for '"Walk 1.2.5"'` and
`Installed "Smoothbrain-Sailing" v"1.1.8" to "D:\...\Smoothbrain-Sailing"""`. Every sentence
in the app already puts its own quotes or its own context around a value, and the logger was
adding a second set on top. It writes the value as itself now.

**The connection test prints its verdict.** The result line read
`Connection test for "thunderstore.io": "ok" (hearth.upkeep.connection.verdict.ok)`, with the
raw name of the sentence where the sentence should be. It carries the sentence now.

**The routine language pack check does not report a failure it expects.** BakaLoader asks
GitHub for the release page of the version it is running, and for a version whose page is not
up yet the answer is 404 every time. That was written as a red failure line, followed by a
silent fallback to the newest release that does carry packs. It now writes
`No release page yet for this version; using the newest pack available.` at the detailed
level, and the ordinary failure line is untouched for every other answer.

**A realm switch says what it really did.** The Saga wrote
`[Thunderstore] reading the community listing index` on every switch, while the application
log recorded no request at all: the listing already held was reused, which is what a switch is
meant to do. The line now says that is what happened, and the network wording is kept for a
press of Scan, which really does ask the site.

## A download that stops half way

**BakaLoader opened and then nothing happened: no window, no server, and the only way out was
Task Manager.** That was a stalled download on the splash screen, and it is fixed in 1.2.6. The
self-update check is one of the steps the window waits for, and the download it makes had no
clock that covered the case where a site answers its headers and then stops sending. The five
minute ceiling BakaLoader set is released the moment the first line comes back, so the read
simply never ended and the window never opened.

Every download in the app is held to three clocks now.

| The clock | What it bounds | Why it is separate |
|---|---|---|
| The header wait | How long the first line back may take | A site that will not speak at all is a different failure from a slow one, and it should cost seconds. |
| The whole-body wait | How long the download may take from the first byte to the last | A ceiling over everything, so a download that keeps trickling for an hour still ends. |
| The idle window | How long the body may go with nothing arriving | This is the one that catches the real failure. It starts again on every byte, so a large pack on a slow line is never cut off for being slow, and a connection that has stopped delivering is over in seconds. |

Each of the splash screen's launch steps also has a deadline of its own. A step that runs over
writes one line into the application log and the window opens without it, so a slow site delays
your window by seconds rather than for good.

**A scheduled restart left the world down.** The restart window stops the server, moves the
loader on, applies the mod updates, and starts it again. Both of those middle steps promised in
their own documentation that a failure was logged and the restart carried on, and both kept
that promise only for a step that FAILED. A step that HUNG was different: the relaunch sits
behind it, so one stalled download held the world down with nothing in the log after
`Applying pending mod updates before restart`. Both steps now have a ceiling, and when one runs
over the log says so and the world comes back up with what is on disk.

The ceiling STOPS the step rather than walking away from it, which matters more than it sounds.
Both of those steps write into the install: the mod one takes the mods one at a time and for
each one it copies the folder aside, empties it and copies the new files in, and the loader one
replaces the loader core beside the server. Starting the server while that was still going was the worse of the two
outcomes, because Windows locks a library the moment the server loads it, so an emptying folder
half succeeds and the mod is left broken. The step is told to stop when the ceiling is reached,
it stops between mods and before any folder is touched, and the relaunch waits for it to let go.
Everything already replaced stays replaced and the log names the mod it stopped at.

**A mod scan never came back, and `Scan` said a scan was already in progress for the rest of the
session.** That was the second mod site's index read, which had the same shape of problem plus
one more: the one turn to read the index was taken with no deadline, so every caller queued
behind a stalled read waited the whole of it out. The read is bounded now, so is the wait for a
turn, and a failed read writes the memo the other callers are answered from.

**`Install the mods BakaLoader needs` went out through a proxy I had switched off.** That
button built its own web client rather than asking the app for one, so the Connection card's two
switches, the fifteen second connect timeout and the `Detailed log` all missed it, and it held
the entire download in memory with no size limit. It goes out on the app's own client now and
writes to a file under a limit.

## Running a second copy for testing (maintainers)

A test copy of BakaLoader normally shares everything with the copy you play on: the same
preferences, logs, player cache and language packs, the same default Valheim save folder and
the same update folder. Three environment variables move those, so a test copy started from a
shell that sets them never reads or writes your real data:

- `BAKALOADER_DATA_DIR` moves the BakaLoader data folder (normally
  `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader`): `userprefs.json`, `logs`,
  `players-cache.json`, `analytics.json`, `languages` and the interface cache marker. It also
  moves everything BakaLoader keeps under `%LOCALAPPDATA%` into a `local` folder inside it: the
  browser profile, the map cache, SteamCMD, the last update report, the shared install copies
  and, unless `BAKALOADER_UPDATE_DIR` says otherwise, the self-update work folder.
- `BAKALOADER_VALHEIM_SAVE_DIR` moves the default Valheim save folder a fresh profile points at
  (normally `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim`).
- `BAKALOADER_UPDATE_DIR` moves the self-update work folder (normally
  `%LOCALAPPDATA%\BakaLoaderUpdate`). The updater is BakaLoader started again, so it inherits
  the same value.

Each one has to be a full path, such as `D:\vbl-test\data`, to a folder that exists or can be
made and that BakaLoader can write to. A relative path, a blank value or a folder it cannot
write is ignored and the normal folder is used, so leaving them unset changes nothing. While
`BAKALOADER_DATA_DIR` is in effect, Start with Windows is treated as off and the Windows startup
entry is never written or removed, so a test copy cannot register itself or take your real
copy's entry away; the app log says so once. With `BAKALOADER_DATA_DIR` set, nothing under
`%LOCALAPPDATA%\ValheimBakaLoader`, `%LOCALAPPDATA%\BakaLoader` or
`%LOCALAPPDATA%\BakaLoaderUpdate` is read or written either, so the test copy has its own
browser profile, map cache and SteamCMD and never sees your real copy's install copies.

## Reporting something

Open an issue on the repository with the log lines around the problem, or post in Discussions. What helps most: what you pressed, what you expected, what happened, the BakaLoader version from the status bar, and the relevant part of the log.
