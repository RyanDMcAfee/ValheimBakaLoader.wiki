# Command palette and shortcuts

Press `Ctrl+K` anywhere in the app and type. It is the fastest way to do almost anything, and the only way to reach a couple of things.

![The command palette](images/command-palette.png)

## Opening it

`Ctrl+K`, or `Cmd+K`, or click the `Command` chip in the title bar. Press it again to close. `Escape` closes it too.

Type to filter. `↑` and `↓` move between what is left. `Enter` runs the highlighted one.

## What is in it

**Restart server**, **Start server**, **Stop server** are the lifecycle. Restart is here because the header strip only carries one button.

**Save world now** asks the server to write the world immediately.

**Kill all monsters** opens a question before it does anything, because the plain sweep really does strike every hostile in every zone the server has loaded, for every player who is online at that moment. One host clearing a raid off their own base emptied four other bases with it. Players, tamed animals, dvergr and training dummies are always spared, whichever scope you pick.

The question offers three:

* **Everywhere.** Every hostile the server is holding in memory, wherever it stands. This is the old one tap behaviour.
* **Around one player.** Pick somebody who is online and a radius in metres, 100 by default. Only what is standing inside that circle is touched, so nobody else's base is. The list only holds players who are online, because there is nothing to measure a radius from otherwise; with nobody online the choice is greyed, says so, and the question stands on Everywhere rather than on a scope it cannot serve.
* **One kind of creature.** Type the creature's name the way the game spells it, `Eikthyr` or `Greydwarf`. A creature name is one word, and the dialog says so rather than sending a line the server would refuse.

Whatever you pick, the toast afterwards is what the server actually said and not what the button hoped: the three counts when the sweep finished, a line saying the sweep is still walking and its result will land in the log when it is too big to finish inside the answer, the counts it did reach when it threw part way through, and a refusal when it was refused. Every reply also goes into the [log](Log-(Saga)) in the server's own words.

**Clear ground items** opens the same dialog as the button in the Dashboard's World upkeep group: two switches, `Keep gear` and `Keep items near players`, and a radius in metres that starts at 32. It clears dropped items across the whole world and never touches buildings, chests, item stands, carts, ships, creatures, fish or eggs. The toast afterwards is what the server answered, with the counts. See [Clear ground items](Dashboard-(Hearth)#clear-ground-items).

**Broadcast message…** opens a box and shows what you type to everyone in game.

![A text prompt](images/modal-prompt.png)

**Send console command…** opens the console dialog. See below.

**Kick player…** takes you to the [Players](Players-(Vikings)) screen and says to right click the one you want. The kick itself lives on the row menu, because it is the row that knows the id the server matches on.

**Update server** runs the Valheim server update. See [Server updates and the launch guard](Server-updates-and-the-launch-guard).

**Update all mods** updates every mod with a newer version on Thunderstore. BepInEx is not one of them: it is never listed in the mod table and this never moves it. Its own row above that table has the button for that, and [BepInEx](BepInEx) says what else moves it.

**Copy join address** puts the address on the clipboard.

**Discord sharing** goes to the [Discord](Discord-(Herald)) screen.

**Custom domain** opens the domain wizard.

**World backups** opens the backup manager. See [Worlds, backups and restore](Worlds-backups-and-restore).

**Server analytics** goes to [Statistics](Statistics-(Skald)).

**Open world folder**, **Open config folder**, **Open plugins folder**, **Open server logs** open those folders in Explorer.

**Log settings…** opens the log settings dialog.

## Typing something that is not there

If nothing matches what you typed, one extra entry appears at the bottom:

> Send "give me my sword back" to server console

Press Enter and it goes straight to the server over RCON. So the palette doubles as a console line without switching screens.

## Greyed entries

An entry that cannot work right now is greyed with a reason in its tooltip.

Save world now, Kill all monsters, Clear ground items, Broadcast message and Send console command all need the server running, so they say "Server not running, so there is nothing to send the command to".

Update server needs an update actually waiting, an install BakaLoader can update, and the server stopped.

Start, Stop and Restart follow whether the server can currently be started or stopped.

## The console dialog

`Send console command…` opens a bigger version with a list of the commands worth knowing.

![The console dialog](images/modal-console.png)

`save` writes the world to disk.

`playerlist` lists online players and their positions.

`baka_killall` kills hostile mobs only, sparing players, pets and allies. Clicking that row does not send it: it opens the same question the palette's **Kill all monsters** opens, with the same three scopes and the same reading of what the server answers. There is one way to start a sweep and it asks first. Typing a line into the box yourself is still your own line, so `baka_killall near <player> <radius>` and `baka_killall <PrefabName>` typed there go straight out.

`baka_cleardrops [keepgear=0|1] [radius=<m>]` clears dropped items across the whole world. Clicking that row opens the Clear ground items dialog instead of sending, so one tap on a list row does not sweep the world.

`broadcast center <message>` shows a banner to everyone online.

`dmg <player> <amount>` damages a player. A negative amount heals.

`tp <player> <x,z,y | player>` teleports a player to coordinates or to another player.

`kick <player | hostId>` removes someone.

`baka_spawn <prefab> <x,z,y> [amount] [level or quality]` spawns an object into the world. From 1.0.9 the dialog spells the fourth number out, because it carries two meanings: it is a star level on a creature and a quality on an item. See [The bundled plugins](Bundled-plugins).

`skiptime <seconds>` advances world time.

`sleep` skips to morning.

Clicking a command with no arguments, like `save` or `playerlist`, sends it straight away. Clicking one that takes arguments puts it in the box for you to finish. `baka_killall` is the one exception: it opens the question above instead of sending, because one tap on a row in a list is not enough in front of a sweep that size.

Anything the plugin does not recognise is passed to the game's own console, so the rest of Valheim's commands work too.

## Other keys

`Escape` closes any dialog, the palette or the context menu. New in 1.1.0, in a search box it empties the box instead, and in the find bar on [Configs](Configs-(Runes)) it empties that and clears the mark it had painted.

`/` is new in 1.1.0. On the two screens that carry a search box, [Mods](Mods) and [Configs](Configs-(Runes)), pressing `/` anywhere on the screen puts the cursor in that box and selects whatever is already in it, so a second search is one key and then typing. On Configs it reaches the file list box, not the find bar.

It stands down while a dialog or the palette is open, and while you are already typing into anything at all, so a slash typed into a field stays a slash.

`Enter` in a text prompt confirms it.

Right click a player row, a mod row or a server chip for its own menu. The `⋯` button at the end of a player row opens the same menu, so a trackpad and the keyboard both reach it.

## Switches, from the keyboard

Every switch in the window is a tab stop. `Tab` walks to it, `Enter` and `Space` move it, the one that has the keyboard shows a ring, and each one tells a screen reader what it is and which way it is set. That has been true of the window's own switches since 1.2.6; from 1.2.7 it is true of the ones inside dialogs as well, which is where founding a realm happens: `List in the community browser`, `Separate install (own mods)`, the one that copies this server's mods to start, and `Separate save folder (own worlds/backups)` all answered a mouse and nothing else until then, so a host working from the keyboard could not list a new realm publicly or stop it inheriting the mods of the realm they were standing on.

What a screen reader says also changed in 1.2.7. Thirty-one of the thirty-five switches told it they were switches and which way they were set, and never what they were about: they announced "switch, on" and nothing more, because the words beside a switch were only words beside it. The other four are the ones in the new-realm dialog described above, which did not say they were switches at all. Each one is tied to its own label now, so it is announced by the same sentence you can read next to it, in whatever language the window is in.

A switch a dialog has turned off because the server side refused it, such as copying a world that cannot be copied, leaves the tab order and answers neither `Enter` nor `Space`. It stays on screen with the note that says why rather than disappearing.

When the command palette lands on a named setting, `Text size`, `Interface language` or `Start with Windows`, it scrolls that row into the middle of the screen, marks it for a moment and puts the keyboard on the control, so there is nothing to hunt for afterwards.

## A worked example

Someone is about to log off and you want to restart, but you are on the Map screen.

`Ctrl+K`, type `res`, `Restart server` is highlighted, press Enter. The countdown starts and warns them in game at 1 minute, 30 seconds and 10 seconds.

Or you want to check something quickly: `Ctrl+K`, type `playerlist`, no match, so the bottom entry offers to send it to the console. Enter, and the reply comes back in the log.

## Questions people ask

**Ctrl+K does nothing.** A text field has focus and is swallowing it. Click elsewhere first.

**`/` does nothing.** Either you are on a screen with no search box, which is every screen but [Mods](Mods) and [Configs](Configs-(Runes)), or something already has the keyboard. A slash typed into a box stays a slash on purpose.

**Everything is greyed out.** The server is not running. Most of the palette talks to a live server.

**Can I add my own commands?** No. Type them into the palette instead, and anything with no match goes to the console.

**Does the console need a mod?** RCON has to be on and something has to be answering it. BakaLoader installs its own plugin for that at every server start. See [For mod authors](For-mod-authors).
