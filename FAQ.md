# FAQ

## Getting started

**Do I need a dedicated server to play with friends?** No, you can host from the game. A dedicated server means the world runs whether or not you are in it, so friends can drop in when you are not around, and nobody triggers a raid on your base by standing in it while idle.

**Do I need Valheim installed on the server machine?** No. You need the free Valheim Dedicated Server tool, in the Tools section of your Steam library. You do not need to be logged into Steam while it runs.

**What does BakaLoader actually save me?** Batch files, hand editing config files, checking Thunderstore for mod updates one at a time, and hoping the world saved before you shut things down.

**Does it cost anything?** No. It is free and the source is in the repository.

## Platforms

**Linux?** No. It is a Windows desktop app built around the Windows server binary, and it uses a Windows job object to tie the server process to itself. A Linux version would be a rewrite.

**Docker?** No, for the same reason.

**Can I run it on a headless box?** It has a window and it wants one. It runs fine on a machine you remote into, and it minimises to the tray, but it is not a service.

## Players and joining

**Do console players need anything?** No. Turn on crossplay and give them the join code. Mods that need a client side part will not work for them.

**Do my friends need to install mods?** Only the ones that have a client side part. Server only mods need nothing from them.

**Can I play on the same machine that runs the server?** Yes. Valheim is light on CPU on the server side. RAM is the thing to watch.

**Why did spawning items stop working after the Valheim update?** Because Valheim 1.0.12 moved a line that BakaLoader's two spawn plugins were built to read, and they had been built before it moved. What you saw was a spawn that half happened: you asked for six meads and one mead appeared, you asked for a two star boar and a plain boar appeared, every item arrived at base quality, and the app said it had worked. The reason was in the server log, a "Field not found" error, once per spawn. 1.0.9 fixes it, and there is nothing to install by hand: the plugins are rebuilt and go into your server the next time it starts. The same release stopped the app counting any reply at all as a success, so a spawn the server turns down now tells you in the server's own words. See [Players (Vikings)](Players-(Vikings)) and [Troubleshooting](Troubleshooting).

**A player's name shows as `???`, and kicking or teleporting them does nothing.** Before 1.1.0 both ends of the RCON channel spoke a form with no room for anything but the basic Latin letters, so a name written in Cyrillic, Japanese or Chinese came into the roster as question marks, and the name BakaLoader then sent back for a kick, a teleport or a spawn was those question marks, which match nobody. Accented Latin letters lost their accents the same way, and a broadcast or restart warning written in one of those alphabets reached the world unreadable. Both ends speak UTF-8 from 1.1.0. Update, then start the server once so the rebuilt Commander plugin goes in, and names arrive as they were written.

**A player's name is spelled wrong rather than as `???`, and the kick says it worked when it did not.** That is the other half of the same problem and it is fixed in 1.2.0. The roster learns every player from the server's console output, and BakaLoader read that output with whatever code page Windows is set to instead of as UTF-8, so a name written with two Greek letters was stored as four accented Latin ones. That spelling was what the roster showed, what the statistics counted and what the kick was sent as, so the kick matched nobody while the window said the player had been thrown off. The output is read as UTF-8 now. Names already stored in `players-cache.json` and in the statistics journal are put right the first time this version starts, wherever the repair can be proved rather than guessed, and a player seen under both spellings becomes one row again. A kick now goes out as the platform id the roster learned from the connection line, written the way the server knows it (`Steam_76561198...`, or the same shape for a console player), and falls back to the name only when the server says nobody has that id. The toast is what the server actually answered rather than what the button hoped: it names the player who was disconnected, or it tells you nobody of that name is on the server. See [Players (Vikings)](Players-(Vikings)).

## Mods

**I updated to 1.2.0 and I already have BepInEx. What happened to it?** Nothing. 1.2.0 is the release where BakaLoader learned to look after the loader, and it asks you about that first: nothing is written, nothing is replaced and no pack is downloaded until you have answered that question with a yes. The question comes up as a dialog the first time you press Start, and it stands as a row on the Dashboard until it is answered, so a host whose server starts on its own still meets it. Escape, a click outside the dialog and dismissing the row are not answers: nothing is written and the question comes back. Moving `BepInEx kept up to date by BakaLoader` in the Upkeep card by hand is an answer. See [BepInEx](BepInEx).

**What does a yes actually do to the BepInEx I already have?** At the next restart window, with every server on that install stopped, BakaLoader replaces the BepInEx core and the loader files beside the server with the current Thunderstore pack, and keeps a copy of everything it replaced in `BepInEx\.bakaloader-bepinex-backups`. Your `BepInEx.cfg`, every mod, every mod config, the patchers folder and your own `doorstop_config.ini` are left exactly as they are, the last of those unless the new pack needs a different one. If what you have already matches the current pack file for file, which is the common case, it writes a note beside the install and nothing else. See [BepInEx](BepInEx).

**I installed BepInEx with Gale or r2modman. Will BakaLoader take it over?** No. It reads your `doorstop_config.ini` now, sees that it points into that tool's profile folder, and leaves that install alone at every restart whichever way you answered, because writing there would swap the whole mod set that tool looks after and it would not know. The row on the Mods screen says **Another tool**. There is still a button, and it asks first and says what it would cost. See [BepInEx](BepInEx).

**Where does it look for mods?** `BepInEx\plugins` under this profile's server executable, one level of folders deep.

**Why does a mod show `-` in the Thunderstore latest column?** The folder name did not match a Thunderstore package. It has to be `Author-ModName`. See [How mods are matched and updated](Mods-matching-and-updates).

**Does it install dependencies?** No. Paste each mod's Thunderstore link separately.

**Does updating a mod delete my config?** No. Configs live in `BepInEx\config` and the update only touches the mod's own folder in `plugins`.

**Why do all my mods say "possibly outdated"?** Almost always because Valheim updated recently. The `Possibly outdated` column reads `Yes` for any mod whose newest version on Thunderstore came out before the last game update, so in the days after a patch it flags most of your list, before the authors have had a chance to publish. It is a hint to go and check those mods, not a sign any of them is broken, and plenty of mods keep working with no new release at all. If the column is blank for everything instead, either your mods are up to date against the current game version or BakaLoader could not read when this install last updated. See [Possibly outdated](Mods#possibly-outdated).

**Can I update just one mod?** Yes. Right click it and pick `Update mod`. It is greyed when that mod is already current.

**What happens to the mods that depend on the one I remove?** The remove dialog lists them and can take them out with it, off by default, so nothing extra goes unless you tick the box. The list comes from the mods you already have installed, so it never names anything that is not on this server.

**Can it update mods on a schedule?** Yes. Turn on `Update mods at scheduled restarts` in the Upkeep card. They are installed during a scheduled restart, and also once the server has sat empty for ten minutes, in the gap while the server is down.

**Will it update the mods my players have?** No. It only manages the server.

**What is Hexium, and should I turn it on?** Hexium is a second mod site. Some Valheim mods turn up there before they turn up on Thunderstore and a few only ever turn up there, which is the whole reason the switch exists. What BakaLoader can honestly tell you about it is short: whoever runs the site is not named on it, and its accounts are Discord sign-ins, so an author's name there is not proof of the same person on Thunderstore. With the switch on, your machine contacts hexium.gg about four times an hour while BakaLoader is open, and the site says it keeps request logs for up to ninety days. It is off when you install BakaLoader and off after an upgrade, and while it is off nothing in the app reaches that site at all. If none of the mods you run are on it, leave it off. If you want the ones that are, turn on `Also check Hexium` in the Upkeep card and read the dialog before you install anything. [Hexium](Hexium) has the rest.

**Will BakaLoader replace my mods with Hexium versions on its own?** No, never. There is no automatic Hexium update of any kind. The blue mark that says Hexium holds a newer version is an offer and it waits for you. A mod you did install from there wears a `Hexium` chip, sits out `Update all`, is not counted in the waiting updates, and is never touched by the scheduled restart or the empty server restart. Going back the other way is just as deliberate: if Thunderstore later moves past that copy the row says so, and the menu offers `Install the Thunderstore build`, which asks before it replaces anything. Mods you installed by hand are outside all of this, because BakaLoader only treats a folder as a Hexium install when it put the files there itself and left its own note inside saying so. See [Hexium](Hexium).

**Can I search the mod list?** Yes, from 1.1.0. The box is in the Mods header, and `/` puts the cursor in it from anywhere on that hall. It reads everything the row shows, the name, the author, the folder, the version numbers and the tags, every word you type has to match somewhere, capitals do not matter, and `showing 2 of 10` beside the box says how much is out of sight. Escape empties it. It narrows what is on screen and nothing else, so `Update all` still updates every mod that has an update, not only the ones shown. The config file list has the same box, and the open config file has a find bar of its own that never puts the cursor into the text.

## Updates

**Does it update Valheim itself?** New in 1.0.1, yes, in two of three cases. A standalone install is updated with steamcmd. A Steam library install is handed to Steam, which BakaLoader then watches. An install it cannot identify is not updated, and it says so and offers to open Steam.

**Does it update itself?** Yes, if `Auto-update BakaLoader` is on: it installs the next time you close the app. You can also install one yourself from the update dialog, which needs `Check for BakaLoader updates` on and every server in every window stopped. A running server is never taken down for it. With a world up the dialog's only offer is to set the update for the next restart. See [Updating BakaLoader](Updating-BakaLoader).

**How do I know a new BakaLoader is out?** Three places tell you, all of them reading the same check. A pill in the Server card on the [Dashboard](Dashboard-(Hearth)) names the new version and glows beside the Valheim `Update available` pill, the version at the foot of the sidebar glows and names it too, and a `BakaLoader update` row stands on the condition bar. The pill and the version line open the update dialog, and so does `Update BakaLoader` on the row. The check runs at launch and then every six hours while the app is open, so a release published while you are hosting turns up the same day. `Check for BakaLoader updates` in the Upkeep card switches all of it off. See [Updating BakaLoader](Updating-BakaLoader).

**Why does it ask before starting after an update?** Because starting on a new build upgrades your worlds, and an older server cannot read an upgraded world. It offers to copy them aside first.

**Can I start the server while an update is running?** No. Every start is refused with "An update is running for this install. Wait for it to finish.", including the scheduled and crash restarts. Starting out of a folder that is being rewritten gives you a broken server.

**Can I stop an update part way?** Only while it is waiting on the Steam client. Once steamcmd is writing files, or a backup or verify is running, the stop is refused, because a half written install is worse than a slow one. Stopping the wait is quiet: Steam keeps downloading on its own.

## Settings and restarts

**I changed a setting while the server was running and it did not apply.** Nothing on the Settings screen reaches a server that is already up. From 1.0.8, every restart comes back on what is saved on disk, so saving and then restarting is enough, and that covers the scheduled restart, the empty server restart, crash recovery, the one that applies mod updates, and the `Restart` button. Before 1.0.8 only a Stop and then a Start read the file again, so a saved change could sit there through a whole day of restarts doing nothing.

If you are not sure whether the running server is behind what you saved, look for the `Restart pending` row on the condition bar. It appears when the two differ, and its button runs a restart with the usual warning in game. A few settings never reach the server's command line, which is what the row compares: RCON, the restart rules, writing server logs to file and the server executable path raise no row, though a restart does pick them up. See [Running the server](Running-the-server) and [The condition bar](The-condition-bar).

## World difficulty

**I died on Hard and lost my food and arrows but kept my armor, is that a bug?** No, that is exactly what Death penalty `Hard` does. What you were wearing goes into a tombstone you can recover, and everything else in your inventory is deleted on the spot and never reaches the tombstone. Skill loss is one and a half times normal on top of that. `Normal` is the option that puts your whole inventory in the tombstone. Hover the `?` beside the dial before you pick an option and it tells you this in advance. See [World modifiers](World-modifiers).

**I switched Death penalty back to Normal but people still lose their inventory.** Valheim keeps the difficulty in the world rather than in the launch command, so before 1.0.6 turning a setting down did not remove what the old setting had written. Hard had put `deathdeleteunequipped` into the world and it stayed there, still deleting inventories, whatever the dial said afterwards. On 1.0.6 every start clears those keys and reapplies your dials, so one start puts it right. On an older version nothing removes the key, so the fix is to update and start the server once.

**What does each difficulty option actually do?** Hover the `?` next to any World Modifier dial. The panel lists every option that dial has, what it does in plain words, and the game settings it applies underneath each one. The same panel is in the "Found a new realm" dialog when you make a server. Every option is written out on [World modifiers](World-modifiers) as well.

**Do difficulty changes made in the game console stick?** No. BakaLoader clears the difficulty keys and writes your dials back on every start, so a console change lasts until the next restart and then it is gone. Change it on the [Settings](Settings-(World)) screen instead and it holds.

## Worlds and backups

**Where are my worlds?** `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\worlds_local` unless you pointed the profile elsewhere.

**Does it delete anything?** Only what you tell it to. Deleting a backup layer and deleting a profile with its files are both explicit and both confirmed.

**Can I go back to an old save?** Yes, from the backup manager. It copies the live world aside first, so a restore is itself undoable.

**How do I reset the statistics?** `Reset statistics` in the page head on the [Statistics](Statistics-(Skald)) screen. It asks first, clears every counter for every server, and renames the old journal to `analytics.json.bak-<stamp>` beside itself. One backup is kept, so a second reset replaces the first.

**How do I delete a world?** `Delete world`, beside `Backups` in the World Saves dialog and in the Barrow's panel for that world. You have to type the world's name exactly to confirm, and `Also delete its backups` is off by default so the layers stay behind unless you say otherwise. It is refused while a server is running that world, and while any realm still selects it: point that realm at another world first. See [Deleting a world](Deleting-a-world).

**I deleted a world. Can I get it back?** If its backup layers are still on disk, yes. They show under **Backups without a world** at the bottom of the backup manager, and restoring one brings the world back under its own name.

**What is the pre-1.0 original in my backup list?** Valheim 1.0 changed the save format. When it converts an old world, it renames the old files aside. Those are the ones. See [World file formats](World-file-formats).

**Can I still run a converted world on an old server?** Not the converted one. You can restore the pre-1.0 layer and run that, but everything played since the conversion is in the new format.

## Performance

**How much RAM does a server use?** A fresh world is around 2 GB. An old world with a lot built on it and ten players can reach 10 to 12 GB.

**How much CPU?** Not much. Valheim makes whichever client is in a zone the host for that zone, so the dedicated server does less than you might expect.

**Can I run several servers on one machine?** Yes. Count in RAM. See [Multiple servers](Multiple-servers).

**My save times are getting slower.** The world is growing. The bar chart on the World saves card is there to show you exactly that.

## Safety and privacy

**What does it send, and to whom?** Thunderstore for mods and for BepInEx, GitHub for its own updates and for a language pack you pick, ipify for your public address, Steam or Valve for a server update, your own Discord webhook if you set one up, DNS for the domain check, and a three field anonymous heartbeat you can turn off. From 1.1.0, hexium.gg joins that list while `Also check Hexium` is on, and only while it is on: the switch is off until you move it. Full detail on [Privacy and network](Privacy-and-network).

**Are my passwords stored safely?** They are in plain text in `userprefs.json`. There is no encryption. That is worth knowing before you decide where to install it.

**Is RCON exposed?** It binds to `127.0.0.1`, so it is only reachable from that machine. Nothing needs forwarding for it.

**Why does SmartScreen warn me?** The release is not code signed. A certificate costs money every year and this is free.

## The app

**Can I read BakaLoader in another language?** Yes, from 1.2.0. The globe in the title bar, just left of the Command chip, lists every language it knows about, each written in its own name. English is built into the app; the other four, Russian, Japanese, Simplified Chinese and Traditional Chinese, arrive as packs fetched once from the release they belong to and checked against the byte count and the checksum published with them before a word of one is used. Picking a row puts the window in that language without reloading anything. See [Languages](Languages).

**Can my players read the restart countdown in their own language?** That is a separate choice, `Messages to players`, on the Settings screen's [App tab](Settings-(World)#the-app-tab) right under `Show Norse names` since 1.2.6 and in the Upkeep card before that. It offers `Same as the interface`, English, and every language you have a pack for, and it covers the in game restart countdown and the Discord posts. Your own window and your players' messages are two independent settings. Your players install nothing. See [Languages](Languages).

**Can I turn off the Norse names?** Yes, `Show Norse names` on the Settings screen's [App tab](Settings-(World)#the-app-tab), and in the Dashboard's Upkeep card before 1.2.6.

**Can I change the theme?** The main screen is dark and has no light mode.

**Is there a keyboard shortcut for anything?** `Ctrl+K` opens the command palette, which reaches almost everything. See [Command palette and shortcuts](Command-palette-and-shortcuts).

**Why did Configs move in the sidebar?** Because it belongs beside Mods. Fitting a mod out means installing it, starting the server once so it writes its config, then editing that config, and the two halls that go with those steps had Settings and Map sitting between them. Somebody asked for this on the [Discussions board](https://github.com/RyanDMcAfee/ValheimBakaLoader/discussions/6). From 1.1.0 Configs sits directly under Mods, and Settings and Map each moved down one. Nothing was renamed and no link changed. The entry simply moved.

**My players' achievements are paused and I think BakaLoader did it.** Between 1.0.9 and 1.1.2 it did: anything it spawned was marked the way the game marks a console spawn, and the game spreads that mark into stacks, into what you craft from a marked ingredient, and onto what a marked weapon kills. Nothing spawned since 1.2.0 is marked, and from 1.2.3 `Clear cheat marks` takes the old marks back off the world. It sits in the World upkeep group on the [Dashboard](Dashboard-(Hearth)#world-upkeep), and the [Players](Players-(Vikings)#clearing-the-marks-that-are-already-out-there) page explains what it reaches. It needs an empty server, and what a player is carrying lives on their own machine. From 1.2.6 you have two ways round that last part: the switch beside the button arms the sweep for the next time the realm is empty, so you do not have to be awake for it, and the [client companion](Client-companion) is a small plugin your players drop into their own BepInEx folder that clears the marks off their character by itself.

**Do my players have to install anything?** Only if they are carrying items BakaLoader spawned between 1.0.9 and 1.1.2, in which case the [client companion](Client-companion) is the one thing that can clear those. Nothing else in BakaLoader asks anything of a player: the restart countdown, the kick reasons and the broadcasts are all drawn by Valheim itself.

**Where is `Start with Windows`? It used to be on the Dashboard.** On the Settings screen's [App tab](Settings-(World)#the-app-tab) since 1.2.6, with `Start minimized`, `Share anonymous usage stats`, `Show Norse names`, `Messages to players`, the interface language and `Text size`. The Upkeep card it used to sit in had grown to twelve switches, only five of which were about keeping anything up to date. Nothing was renamed and every one of them still does exactly what it did.

**The text is too small to read.** `Text size` on the Settings screen's [App tab](Settings-(World)#the-app-tab), new in 1.2.6: `Normal`, `Large` or `Extra large`. It zooms the whole window, the map's own labels included, and takes effect at once. `Extra large` needs a wider window, so BakaLoader raises the smallest size the window can be dragged to along with it. 1.2.6 also lifted five of the window's colours and the smallest word sizes so every word in it meets the accessibility floor for contrast, whichever card it is on.

**A mod scan says Thunderstore could not be read, but my browser reaches the site.** BakaLoader follows the proxy settings Windows holds and a browser may not, and some networks hand out an IPv6 address that routes nowhere. Press `Test connection` in the Connection card on the [Dashboard](Dashboard-(Hearth)), which was a block at the foot of Upkeep before 1.2.6: it says which of the two switches beside it would have made the difference. See [Troubleshooting](Troubleshooting).

**How do I get a more detailed log?** Turn on `Detailed log` in the Connection card on the [Dashboard](Dashboard-(Hearth)), under the two connection switches, which was a block at the foot of Upkeep before 1.2.6. It takes effect at once, with no restart, and from then on every web request BakaLoader makes writes a line when it goes out and a line when it comes back, the connection test's own reads included: the address and the proxy in front of it on the way out, then the status, the size and how long the answer took to start arriving, or the exception when it failed. No header value, no body, no query string and no webhook key ever goes in with it. If the window itself is what will not work, start `ValheimBakaLoader.exe --verbose` instead: that does the same thing for one session and leaves your saved setting alone. Turn it back off afterwards, because the lines arrive fast. [Troubleshooting](Troubleshooting) has an example of what a request line looks like and what is deliberately kept out of it.

**Where do I report a bug?** An issue on the repository with the relevant log lines, or the Discussions board.

**Can I contribute code?** No, it is a solo project and does not take code contributions. Issues with a Thunderstore link, and bug reports with logs, are genuinely useful. See [For mod authors](For-mod-authors).
