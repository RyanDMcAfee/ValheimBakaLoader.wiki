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

## Mods

**Where does it look for mods?** `BepInEx\plugins` under this profile's server executable, one level of folders deep.

**Why does a mod show `-` in the Latest column?** The folder name did not match a Thunderstore package. It has to be `Author-ModName`. See [How mods are matched and updated](Mods-matching-and-updates).

**Does it install dependencies?** No. Paste each mod's Thunderstore link separately.

**Does updating a mod delete my config?** No. Configs live in `BepInEx\config` and the update only touches the mod's own folder in `plugins`.

**Why do all my mods say "possibly outdated"?** Almost always because Valheim updated recently. The `Possibly outdated` column reads `Yes` for any mod whose newest version on Thunderstore came out before the last game update, so in the days after a patch it flags most of your list, before the authors have had a chance to publish. It is a hint to go and check those mods, not a sign any of them is broken, and plenty of mods keep working with no new release at all. If the column is blank for everything instead, either your mods are up to date against the current game version or BakaLoader could not read when this install last updated. See [Possibly outdated](Mods#possibly-outdated).

**Can I update just one mod?** Yes. Right click it and pick `Update mod`. It is greyed when that mod is already current.

**What happens to the mods that depend on the one I remove?** The remove dialog lists them and can take them out with it, off by default, so nothing extra goes unless you tick the box. The list comes from the mods you already have installed, so it never names anything that is not on this server.

**Can it update mods on a schedule?** Yes. Turn on `Update mods at scheduled restarts` in the Upkeep card. They are installed during a scheduled restart, and also once the server has sat empty for ten minutes, in the gap while the server is down.

**Will it update the mods my players have?** No. It only manages the server.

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

**What does it send, and to whom?** Thunderstore for mods, GitHub for its own updates, ipify for your public address, Steam or Valve for a server update, your own Discord webhook if you set one up, DNS for the domain check, and a three field anonymous heartbeat you can turn off. Full detail on [Privacy and network](Privacy-and-network).

**Are my passwords stored safely?** They are in plain text in `userprefs.json`. There is no encryption. That is worth knowing before you decide where to install it.

**Is RCON exposed?** It binds to `127.0.0.1`, so it is only reachable from that machine. Nothing needs forwarding for it.

**Why does SmartScreen warn me?** The release is not code signed. A certificate costs money every year and this is free.

## The app

**Can I turn off the Norse names?** Yes, `Show Norse names` in the Upkeep card on the [Dashboard](Dashboard-(Hearth)).

**Can I change the theme?** The main screen is dark and has no light mode.

**Is there a keyboard shortcut for anything?** `Ctrl+K` opens the command palette, which reaches almost everything. See [Command palette and shortcuts](Command-palette-and-shortcuts).

**Where do I report a bug?** An issue on the repository with the relevant log lines, or the Discussions board.

**Can I contribute code?** No, it is a solo project and does not take code contributions. Issues with a Thunderstore link, and bug reports with logs, are genuinely useful. See [For mod authors](For-mod-authors).
