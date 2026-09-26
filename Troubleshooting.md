# Troubleshooting

Symptoms, likely causes and what to check. If none of this covers it, the log usually does, and the last section says how to read it.

## The server will not start

**The condition bar says a start is held.** Steam has an update waiting, or the build on disk changed. Answer the question in the bar. See [Server updates and the launch guard](Server-updates-and-the-launch-guard).

**The condition bar says the backup failed.** The worlds could not be copied aside, so the start was refused on purpose. Check free disk space and whether anything has the world files open. Then try again.

**Nothing happens at all.** Check the [Settings](Settings-(World)) screen for a path problem. The Server Executable field has to point at a real `valheim_server.exe`. The [Log](Log-(Saga)) has the exact reason.

**It says a server is already running.** BakaLoader found a `valheim_server.exe` from the same path. Adopt it or kill it. See [Running the server](Running-the-server).

**"An update is running for this install. Wait for it to finish."** A Valheim server update is rewriting the install. Start and Restart are refused everywhere until it finishes, including the automatic restarts, because starting out of a folder steamcmd is halfway through replacing produces a broken server. Watch the progress in the condition bar. See [Updating the server](Updating-the-server).

**BakaLoader will not close.** Same cause: "An update is running. BakaLoader will close when it finishes." It closes by itself when the update is done. A second close click within ten seconds insists, unless steamcmd is writing files right then.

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

**A scan says Thunderstore could not be read, or the app sat there for a long time and found nothing.** Open the Upkeep card on the [Dashboard](Dashboard-(Hearth)) and press `Test connection`. It asks thunderstore.io the same questions BakaLoader asks it, one at a time: what the Windows proxy settings make of the address, whether the name resolves, whether port 443 opens, whether the secure handshake completes, and then it reads the package index three ways, the ordinary way and once with each of the two switches. The last line says which combination worked and which switch to turn on.

**`Do not use the Windows proxy for Thunderstore`.** BakaLoader follows the proxy settings Windows holds, including automatic detection, and `curl` does not. A proxy entry nothing is listening on, or an automatic lookup that never answers, makes every request sit and wait while `curl` on the same machine goes straight out. With this on, BakaLoader goes straight out too.

**`Connect over IPv4 only`.** Some networks hand out an IPv6 address that routes nowhere, and a connection to one hangs instead of failing. With this on, BakaLoader asks for IPv4 addresses and nothing else.

Both switches are off unless you turn one on, and both apply to everything BakaLoader fetches: Thunderstore, GitHub, the language packs and BepInEx. Leave them off unless the test tells you otherwise.

**The test itself goes into the log.** Every time you press `Test connection` the whole result is written to the application log as one line: each step with whether it worked and how many milliseconds it took, then the verdict both as its short name and as the sentence the card shows. So you can paste the log instead of describing the card.

**`Detailed log`.** The third switch on that card, and the only one that changes nothing about how BakaLoader reaches the internet. With it on, every web request BakaLoader makes writes a line when it goes out and a line when it comes back, the connection test's own four reads included: the address and the proxy in front of it on the way out, then the status, the size of the answer and how long the answer took to start arriving, or the exception when it failed. With `Connect over IPv4 only` on there is a third line for the address that was actually dialled. No header, no body, no query string and no webhook key goes in with any of them. It is off by default and worth turning on only while you are chasing a problem, because the lines arrive fast on a busy install. There is more on it under [Reading the app log](#reading-the-app-log) further down this page, and a short answer in the [FAQ](FAQ).

**A scan says the site could not be read and names a reason.** Since 1.2.4 the failure panel says what kind of failure it was, in words: the site did not answer in time, the connection could not be opened, the secure handshake did not complete, the answer could not be read, the site answered with something that was not its package list, or another scan was already holding its turn. Under that it says how long BakaLoader will leave the site alone before it asks again. That wait is worded from the moment the site can next be asked, each time the panel is drawn, and once that moment has passed the line says the site can be asked again. It does not tick down on its own while you sit and watch it, and coming back to the Mods hall does not refresh the panel: opening the hall starts a scan straight away, which asks the site again without waiting it out. Pressing `Try again` does the same.

## Mods

**A mod is installed but is not in the list.** BakaLoader reads folders one level inside `BepInEx\plugins`. A loose `.dll` in `plugins` itself is invisible to it. Put it in a folder.

**A mod shows `-` in the Latest column.** Look at the Status column beside it first. `Not checked` on every row means the scan never reached Thunderstore, so nothing is known about a newer version of anything. Your own rows are kept, so nothing is drawn over them: a toast says the site was not read, and the [Saga log](Log-(Saga)) carries the whole reason. Press `Scan Thunderstore` again once the connection is sorted. On a single row with the rest checked, the scanner could not match the folder name to a Thunderstore package. Usually a renamed folder. It has to be `Author-ModName`. See [How mods are matched and updated](Mods-matching-and-updates).

**An update failed on a locked file.** The server was running and had the DLL open. Stop it and try again.

**The mod updated but nothing changed in game.** BepInEx loads plugins once, at server start. Restart the server.

**A mod keeps loading after I removed it.** It is probably a patcher type mod. Some mods ship a second folder under `BepInEx\patchers` that loads before the plugins do, and a removal before 1.0.6 only took the `plugins` half, so the patcher stayed behind and went on working. Smoothbrain's StartupAccelerator is the one most people meet. On 1.0.6 a removal takes both folders, and patcher mods appear on the [Mods](Mods) screen with a `patcher` tag so you can remove them there. For a folder left behind by an older removal, stop the server, open `BepInEx\patchers` beside this profile's server executable and delete the mod's folder yourself. Leave `denikson-BepInExPack_Valheim` and `ValheimModding-HookGenPatcher` where they are: they are the framework itself. On a machine running more than one server, `patchers` is shared between the isolated installs, so anything taken out of it goes for every server at once.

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

**The log stopped updating.** Scroll to the bottom, or click the `↓ N new` pill. It stops following on purpose when you scroll up.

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

## Updating BakaLoader itself

**The app closed for an update and came back on the old version.** The part that swaps the files waits up to two minutes for BakaLoader to close, allows it one more second, and then checks whether the process has really gone. If it is still there it stops and writes nothing at all, which is why you are back on the version you had rather than on half of each. Nothing is damaged and there is nothing to clean up. Check that no BakaLoader window is still open, including one behind another window and one opened by a profile set to start with the app, then open the update dialog again from the pill or the sidebar version and take it again. With `Auto-update BakaLoader` on, it stages the same update again by itself the next time it looks.

**It says a server is still running and I only have one.** It counts every server in every window, not the one in front of you, and it counts more than Running: a server that is stopping, one sitting between a restart's stop and its relaunch, a start the launch guard has not answered yet, and a held automatic start with its retry armed. A Valheim server update rewriting any install counts too. Stop what is up, answer whatever the condition bar is asking, then try again.

**It says BakaLoader just checked.** An update you ask for goes out without waiting for the six hours the automatic checks keep, and there is a sixty second floor under that so it cannot be asked over and over. Wait a minute and press it again. The minute is shared by every window.

**It says it could not reach GitHub.** The request went out and did not come back. Check the connection and whether anything on the machine blocks the app from reaching GitHub. A failed check stages nothing and changes nothing. [Privacy and network](Privacy-and-network) lists every address the app uses.

## Reading the app log

`Logs folder` on the [Log](Log-(Saga)) screen opens `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\logs\`.

`ApplicationLogs_<date>.txt` is BakaLoader's own log, one per day, kept 30 days. This is the one for a problem with the app.

`ServerLogs-<profile>-<stamp>.txt` is one server session, named for when it started. This is the one for a problem with the server, and the one to attach to an issue about a crash.

Every line is timestamped and tagged with its severity. BakaLoader's own lines are prefixed with the part that wrote them, like `[BakaLoader]`, `[Thunderstore]` or `[Herald]`.

The first line of every session says how much detail the log is going to carry and why. It reads `Log level Debug` on an ordinary launch, `Log level Verbose (Detailed log is on)` when the switch is on, and `Log level Verbose (--verbose)` when the command line set it.

### Turning on the detailed log

Two ways, and either one is enough.

**The switch.** `Detailed log` sits on the Upkeep card on the [Dashboard](Dashboard-(Hearth)), under the two connection switches. It takes effect the moment you move it, with no restart, and the log says which way it went: `Log level Verbose (Detailed log turned on)` or `Log level Debug (Detailed log turned off)`.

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

## Reporting something

Open an issue on the repository with the log lines around the problem, or post in Discussions. What helps most: what you pressed, what you expected, what happened, the BakaLoader version from the status bar, and the relevant part of the log.
