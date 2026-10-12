# Players (Vikings)

The Players screen (Vikings) is the roster: who has ever joined, who is on right now, from what platform, for how long, and where they are standing. Right click anyone for the things you actually want to do to them.

![The Players screen](images/screen-players.png)

## The table

Every column sorts by clicking its header. Click again to reverse, and a third time to put the table back in its own order.

All eight keep working for as long as the window is open. Before 1.2.1 they stopped the moment you switched to another server: the header still highlighted under the pointer and the rows did not move, and nothing but closing and reopening BakaLoader brought the sorting back. That was issue 14, and it hit the four headers on [Mods](Mods) in exactly the same way.

**Player** is the name they use in game. If BakaLoader has seen the character name it appends it in brackets. Somebody it has an id for but no name yet shows as the last four characters of their id.

**Status** is `Online`, `Joining`, `Leaving` or `Offline`. Online rows sort to the top.

**Platform** is where the account comes from: Steam, Xbox, PlayStation, Nintendo Switch, Apple Game Center or Crossplay. This is read out of the connection handshake, not guessed from the shape of the id, because ids stopped having a fixed shape in Valheim 1.0.

**Session** is how long they have been on this time. A dash when they are not on.

**Playtime** is total time on this server, from the local statistics journal. See [Statistics](Statistics-(Skald)).

**Last seen** reads `online now` for someone connected, otherwise how long ago.

**Deaths** is from the same journal.

**Position** is where they are standing right now, as `3959, -1361, 35`. It needs the server running with RCON on. A dash means no position, and the tooltip says why: "No position reported. Live positions need the server running with RCON enabled."

The same table with Norse names turned off:

![The Players screen with plain names only](images/screen-players-plain.png)

Narrow the window and the Deaths and Position columns drop out. A note appears under the title saying which ones went and reminding you the row menu still has everything.

## The row menu

Right click a row, or press the `⋯` button at the end of it. Same menu either way, so a trackpad and the keyboard both reach it.

![The player row menu](images/player-menu.png)

`Heal` sets them back to full health.

`Smite` kills them. Asks for a second click first.

`Teleport…` opens a box: "destination: player name, or x,z,y coords (spaces fine)". Both work.

`Spawn item at…` opens the item picker. See below.

`Promote to admin` or `Demote from admin` writes their id to or from `adminlist.txt`.

`Permit (whitelist)` or `Remove from whitelist` does the same with `permittedlist.txt`.

`Kick` disconnects them. Asks for a second click. What you are told afterwards is what the server said: who it disconnected, or that nobody of that name is on the server.

`Ban` or `Unban` writes `bannedlist.txt`. Banning someone who is online also kicks them, so the ban takes effect now rather than at their next login.

`Copy ID` puts their player id on the clipboard.

`Remove offline player` only appears for someone who is offline. It forgets their record in BakaLoader. It does not touch the game.

### Greyed entries

New in 1.0.1: actions that need the player to be there are greyed out for an offline player, with the reason in the tooltip.

Heal, Smite, Teleport and Spawn item all want a character standing in the world, so they need the player Online. Their hint is "Only works while the player is online."

Kick only needs them connected, not standing in the world, so it stays available for someone still Joining. Its hint is "Only works while the player is connected."

The list actions write files on disk and work either way, so Promote, Permit, Ban, Copy ID and Remove offline player stay available for a player who is not on.

![The row menu for an offline player](images/player-menu-offline.png)

Actions that need a mod on the server are greyed with "requires the RCON mod" or "requires the devcommands mods" instead. Nothing is ever hidden. A greyed entry with a reason is more use than an entry that is not there.

## Spawning items

`Spawn item at…` opens a search box over the server's own item list.

![The item picker](images/modal-spawn.png)

Type part of a name. The list shows the display name, the category and the prefab name. The exact name comes first, then the names that start with what you typed, then the ones that only contain it, so typing `Iron` puts plain Iron at the top. Pick one, set `Amount` (1 to 9999), set `Level` or `Quality` if that item has either, then press `Spawn`.

The box beside Amount changes its label with whatever you picked. A creature gets `Level`, which is the star count, counting from 0 for a plain one, and the box allows up to 2. A piece of equipment that can be upgraded gets `Quality`, which counts from 1 for a base item, and the box allows up to 5. Everything else leaves the box disabled, because most things in the game, a mead, a pile of wood, a trophy, have one quality and there is nothing to ask for.

![A piece of equipment picked, with a quality asked for beside the amount](images/spawn-dialog-quality.png)

The list is not a fixed vanilla list. A small plugin BakaLoader installs reads the game's own object database at runtime and writes out everything it finds, mods included. So a modded sword your players lost to a bug is in the picker under its real name. If that plugin could not be installed, the picker falls back to a bundled vanilla list and modded items are missing.

That list is written into the realm the plugin ran in, so a realm that has never been started does not have one yet. From 1.2.6 the picker says so, at the top of the list: only the items the game itself ships are there, and starting the server once fills it with whatever its mods add. Before that it said nothing, and worse: a new realm was provisioned holding a COPY of the other realm's list, so the picker offered mods this realm does not have and the spawn was accepted for a prefab the running server has never heard of. A realm switch used to keep the previous realm's list in memory for the same reason, and a spawn is checked against the realm it is on now. See [Multiple servers](Multiple-servers).

Spawned items are not marked as cheated. See [The cheat mark](#the-cheat-mark).

### What actually arrives

Quality has been in this window for a long time, and until 1.0.9 the number you typed into it was thrown away on the way to the server. Every item landed at quality 1 whatever you asked for. It goes through now, and this is what you get.

The item arrives at the full durability for the quality it was given rather than the base durability, so a quality 4 axe is a fresh quality 4 axe and not one that looks half used.

The ceiling is the item's own. Vanilla equipment stops at 4, and a modded item that goes higher keeps its own limit instead of being cut down to 4. Ask for more than the item allows and you get the most it allows, and the confirmation says so in as many words, `at quality 4 (the most this item allows)`, so a 5 that came back as a 4 reads as met as far as the item goes rather than as a request nobody understood.

An item that has only one quality gets no quality written at all, and its confirmation says nothing about quality, because there is none to say.

Stackable items arrive as stacks. Six meads is one pile of six. 150 wood is three stacks of fifty rather than 150 separate pieces on the ground for the server to keep track of and the player to walk over. Anything that does not stack, and every creature, is spawned one object at a time exactly as before.

Star levels on creatures were never part of any of this and behave as they always did.

### The confirmation, and a refusal

The toast carries the server's own line rather than a sentence BakaLoader wrote in advance:

> Spawned 6x MeadPoisonResist as 1 stack, placed at (…)
>
> Spawned 1x PickaxeBronze at quality 3, placed at (…)
>
> Spawned 3x Lox at level 2, placed at (…)

Until 1.0.9 any reply at all counted as a success, refusals included, which is how a spawn that was failing every time went on looking cheerful for a whole session. BakaLoader now reads the first line the server spoke and calls it a success only when that line opens with `Spawned` or `Queued spawn`. Both bundled plugins open their success lines with one of those two words and nothing else the console says does, so an unknown prefab, a command that threw and the usage line all come back as failures. A failure shows `spawn failed` with the server's own words beside it, and writes an error line to the log.

`no reply from the server` means nothing answered at all, which is the server being down, RCON being off, or nothing listening on the port.

Two refusals happen before the command goes out and carry their own words: `nothing was chosen to spawn`, and `could not find that viking's position, so nothing was spawned`.

### The cheat mark

Valheim stamps anything its own spawn command conjures as summoned through cheating. An item carrying that stamp says so in its tooltip, and while it sits in somebody's inventory their achievement progress is paused.

Both of BakaLoader's spawn plugins copied that behaviour until 1.2.0, so handing a player a replacement axe quietly cost them their achievements. **Nothing BakaLoader spawns is stamped now.**

Anything spawned before 1.2.0 keeps its stamp. The flag is written into the item and onto the creature rather than into a setting, so turning the setting off cannot reach back and clear what is already out in the world. Take the old item off the player and spawn a new one if it matters.

If you want the stamp, it is one setting. Under `[Spawning]` in a plugin's own config file:

```
MarkSpawnedAsCheated = true
```

There are two such files, and which one you want depends on where the spawn is issued from. Both live in `BepInEx\config` beside the server:

| File | Governs |
| --- | --- |
| `com.baka.commander.cfg` | spawns issued through BakaLoader's own spawn window, which travel over RCON to the Commander plugin |
| `com.baka.spawnhelper.cfg` | spawns issued from the Spawn Helper's own console command, which is what is in force when a third party RCON plugin has the port instead |

**A change takes effect at the next server start.** BepInEx 5.4 parses a `.cfg` once, while the plugin is loading, and keeps no watcher on the file, so editing it while the world is up does nothing until the server comes back.

BakaLoader rewrites `com.baka.commander.cfg` from your server settings every time a server starts, and from 1.2.0 it carries the whole `[Spawning]` section across that rewrite, every line in it as you wrote it, comments and all, the same way it has always carried the bind address. Before 1.2.0 the rewrite kept only the bind address, so a hand written `[Spawning]` section was destroyed before BepInEx ever read the file, and there was no way to put the mark back on a spawn issued through the app at all. `com.baka.spawnhelper.cfg` is not rewritten by BakaLoader at all and has always held its value.

Letting BakaLoader look after BepInEx does not put either file at risk. That work replaces the BepInEx core and the loader files beside the server and leaves `BepInEx\config` exactly as it is, so a `[Spawning]` section you wrote by hand is still there afterwards. See [BepInEx](BepInEx).

### Clearing the marks that are already out there

From 1.2.3 there is a way back. `Clear cheat marks`, in the World upkeep group at the top right of the [Dashboard](Dashboard-(Hearth)#world-upkeep) and in the [command palette](Command-palette-and-shortcuts), goes over every object in the world and takes the mark off: creatures, buildings, crafting stations, the queues in smelters and cooking stations, everything in chests, and items lying on the ground or on a stand. The server has to be empty, because a chest somebody has open will not reload its contents while they are in it.

Until 1.2.10 the button and its switch stood at the top right of this screen. They moved to the Dashboard because they act on the world rather than on a player, and they work exactly as they did.

**What a player is carrying cannot be reached from the server.** That inventory lives in their
character file on their own machine, not in the world. Two ways round it. Ask everyone to put
what they are carrying into a chest before it runs and take it back out afterwards, which has
always worked. Or, from 1.2.6, hand them the [client companion](Client-companion): a small
plugin they drop into their own BepInEx folder that clears the marks off their character once,
by itself, the next time they load it. A character the game itself has flagged for console use
stays flagged; nothing here or anywhere else can clear that.

The toast afterwards counts what it did: world objects, containers rewritten, items cleared. Run it again and it answers that nothing in the world carries a mark any more. Over RCON or at the server console the command is `baka_cleanse`. It needs the plugins this release ships, so restart the server once before you use it.

**On a big world it now runs in slices.** In 1.2.3 the whole sweep was one uninterrupted pass, and on a world that has been lived in for months that pass can take longer than the RCON connection is willing to wait: the host was told nothing had come back while the work went on and finished, and the server did not tick for as long as it took. From 1.2.4 the sweep takes about eight milliseconds of each frame and then hands the server back, so the world keeps running while it works.

You press the same button and read the same toast. What changed is underneath: `baka_cleanse` answers as soon as it knows how much there is to walk, with `Cleanse started: N objects to check.`, and a second command, `baka_cleanse_status`, answers with `Cleanse running: X of N objects checked.` while it works and with the final counts once it has landed. The window does that waiting for you, asking twice a second, and writes each count it is told into the [Saga log](Log-(Saga)) as it arrives, so you can watch the sweep move; it shows the final counts when they land. A world small enough to finish inside the first slice still answers with its counts in one reply, exactly as it did before.

The button greys out while the window is waiting, and so does the `Clear cheat marks` row in the command palette, because on a big world nothing else on screen moves for a while and the obvious thing to do is press it again. If you do reach it anyway, it says a cleanse is already running instead of answering with nothing. A second sweep over the same snapshot would count every mark twice, so the plugin refuses one as well: send `baka_cleanse` a second time from the console or from another tool while one is walking and it answers `Cleanse is already running: N objects still to check.`, and the window says the same thing back to you rather than treating it as a result. That holds whichever plugin started the sweep, so a cleanse typed at the server console and one started from the app cannot run over each other.

Two endings are worth knowing about. If somebody connects while it is running, the sweep stops where it is rather than carrying on around them, reports what it cleared so far, and asks you to run it again on an empty server. And if it is still going after ten minutes the window stops waiting and says so: nothing has gone wrong, the sweep is on the server and will finish, and its counts go to the server log and to `baka_cleanse_status`. If the server stops answering while the window is waiting, the window stops waiting there and then and says the server went rather than pretending the sweep is still walking; if it comes back up and answers that nothing is running, the sweep went down with it and wants running again on an empty server.

### Arming it for the next quiet moment

The button needs you at the window at a moment when nobody is playing, and on a server people
actually use that moment is four in the morning. From 1.2.6 there is a switch beside it:
`Clear cheat marks when the realm is next empty`. Both sit in the Dashboard's World upkeep
group.

Turn it on and leave it. BakaLoader watches the player count, and when the realm has been empty
for a minute it runs the same sweep the button runs, poll and counts and all, writes what it
cleared into the [Saga log](Log-(Saga)), shows you the counts if the window is open, posts them
to Discord if the [Herald](Discord-(Herald)) is on, and then turns itself off. One shot: it does
not arm itself again, because a sweep that ran every night would be work over a world that is
already clean.

A minute, not ten, and for one reason: the only thing the wait is there for is to let a player
who is mid-disconnect finish leaving, because the server drops a peer a few seconds after their
client does and a sweep fired on the same tick would be refused for somebody who has already
gone.

It is a setting on the realm you are standing on, so it survives closing BakaLoader and each
realm has its own. Switching realm redraws it from that realm's own answer. If the sweep is
turned away because somebody walked back on in the meantime, the switch **stays on** and waits
for the next empty moment, which is exactly what you asked it for; anything else puts it down,
including a sweep that is still walking when the window stops waiting, because that one is work
in progress and will finish on the server.

## Clearing the hostiles

`Kill all monsters` in the [command palette](Command-palette-and-shortcuts) used to send its command the moment you pressed it. That command really does strike every hostile in every zone the server has loaded, for every player online at that moment, which is a great deal more than most people mean when they want a raid cleared off their own base.

From 1.2.0 it asks first, and the question says exactly that:

> **Clear the hostiles**
>
> This strikes every hostile creature in every zone the server has loaded, for every player who is online right now. Players, tamed animals and allies are always spared.

Under it, **How much of the world**, with three choices:

**Everywhere.** `Every hostile the server is holding in memory, wherever it stands.` This is the old behaviour, now something you choose rather than something you get.

**Around one player.** `Only what is standing inside the radius. Nobody else's base is touched.` Pick the player from a list of who is online and set a radius in metres, 100 by default. With nobody online this choice says `Nobody is online, so there is nothing to measure a radius from.`

**One kind of creature.** `Every one of that creature the server is holding, and nothing else.` Type the creature's name the way the game spells it, as one word: `Eikthyr`, not a phrase.

The button is **Kill them**. The dialog checks what you typed before anything goes out, so a radius that is not a number above zero and a creature name with a space in it are both said beside the box rather than coming back as a server error.

What is spared is the same whichever you pick, and is the same as it always was: players, anything tamed, passive wildlife, dvergr, player summoned allies, training dummies, and any creature faction this plugin has not met, which means a faction a future game update adds is spared rather than swept.

### What the message afterwards means

It used to say `KillAll unleashed` the instant the command reached the server over RCON, which it said just as cheerfully when the sweep was refused, when one was already running, when it fell over part way, and when you named a creature the game has never heard of.

Now you get the server's own answer:

> `14 hostiles slain, 3 out of reach, 162 spared`

**Slain** is what died. **Spared** is what the rule above protected. **Out of reach** is its own number rather than folded into either, and it is the one worth understanding: a creature nobody has loaded cannot be damaged by anybody, so it is neither killed nor deliberately protected. A large world with two players in one corner of it will report a lot of these, and that is correct.

The other answers:

- Nothing slain at all says so, gives the two remaining counts, explains out of reach in the same sentence, and points at the log.
- A sweep too big to finish inside one reply says it is still walking and that the result lands in the log.
- A sweep already running says to wait for its result before starting another.
- A sweep that fell over part way tells you what it reached before it did. Those creatures really are dead, and the message used to say only that it had stopped.

The server's own words go into the [log](Log-(Saga)) either way.

The question is asked wherever the sweep is started from. `baka_killall` also sits in the list inside `Send console command…`, where a command with no arguments is sent on the click, and that row was one tap and the whole world; it opens the same question now. A line you type into that box yourself is still your own line and goes straight out.

`Save world now` reads its reply the same way, for the same reason.

## The missing mods banner

If the server cannot take remote commands, a banner sits above the table:

> Some actions are unavailable because the server is missing required mods

with a line per mod saying what it is needed for, and an `Install missing mods` button. The note beside it: "fetched from Thunderstore · loads on the next server start"

Normally you never see this, because BakaLoader installs its own plugin that does the job. See [How mods are matched and updated](Mods-matching-and-updates) and [For mod authors](For-mod-authors).

If BepInEx itself is missing or did not load, none of those plugins loads either, and none of this screen's actions can reach the server. That is the first thing to rule out when the banner is up on a server you know has the plugin files in place, and BakaLoader says so in its own words on the Mods screen and on the condition bar. See [BepInEx](BepInEx).

## When nobody has joined

The table shows "Nobody has joined yet", the reason "Players appear here as soon as they connect. Share the join address and they will show up", and a `Copy join info` button.

![The empty roster](images/empty-players.png)

## Where the roster comes from

Names, platforms and join and leave events all come from the server's own console output. BakaLoader watches it for specific lines:

A Steam client connecting logs `Got connection SteamID 76561198…`. A crossplay client logs a PlayFab socket line carrying the platform and the id, split on the first underscore only, because neither half is guaranteed numeric in 1.0.

A character actually spawning logs `Got character ZDOID from Bjorn : 12345:6`. The same line with `0:0` at the end is a death, not a spawn, so BakaLoader reads it as one.

Departures come from three different lines depending on how the client left: `Closing socket`, `Destroying abandoned non persistent zdo`, or a `Disconnect: The client (…)` line that some mods produce on a version mismatch.

None of that needs RCON. It is all read from the log.

Positions are the exception. While the server is running with RCON on, BakaLoader sends one `playerlist` command every 5 seconds, which returns every online player's coordinates in one round trip. A position older than 30 seconds is dropped rather than shown, because a stale coordinate printed as current is worse than a dash. The screen itself refreshes twice a second, but that only reads the cache, it does not open a socket.

## Names in other alphabets

Until 1.1.0 the channel between BakaLoader and the server carried the basic Latin letters and nothing else, so every other letter became a question mark on the way. A player named in Cyrillic, Japanese or Chinese arrived in the roster as `???`, and accented Latin letters lost their accents.

That was bad to read, and it quietly broke the row menu as well. The name BakaLoader sent back for a heal, a teleport, a kick or a spawn was the question marks, and question marks match nobody, so the action failed with the player standing right there.

Both ends speak UTF-8 from 1.1.0. Names come through as they were written, the row actions reach the player they name, and a broadcast or a restart warning written in any of those alphabets reaches the world readable. The server half of it is the bundled Commander plugin, which went to 1.3.1 for this and is replaced at your next server start like the other bundled plugins. Plain English text is byte for byte what it always was, so nothing that already worked changes. See [The bundled plugins](Bundled-plugins) for what happens on the wire.

In 1.2.0 the other half of the same problem was fixed: the wire was UTF-8 but BakaLoader's own reading of the server's console output was not. It used whatever code page Windows was set to, which on most machines is the Western one, so every name the app learns from the log arrived as one accented Latin character per byte. A player named with two Greek letters was stored, shown and kicked as four characters nobody answers to, and the kick reached no one while they stood there. The output is read as UTF-8 now, and the names already written into `players-cache.json` and the statistics journal are repaired the next time BakaLoader starts, so an upgrade brings your old rows back rather than leaving them broken. A name that was never broken, an accented French or Norse one for instance, is left exactly as it is. The repair is only made where it can be proved rather than guessed: the stored text is written back out in your machine's own code page and put back only when those bytes are strictly valid UTF-8 and reading them again in that page gives exactly what was stored. Which code page did the damage is your machine's, not ours, so a Russian or a Japanese install broke its names differently, and on a Japanese or Chinese one the page reads some of its bytes in pairs, so a byte of the name is swallowed into a replacement character on the way in and there is nothing left to work backwards from, which means those names cannot honestly be put back at all. They are left as they are rather than turned into somebody else's name, and they come right the moment that player joins again: BakaLoader has their real name then, so it recognises the stored row for the same character and renames it instead of adding a second one beside it.

A kick also no longer goes out as a name alone. BakaLoader sends the platform id the roster learned from the connection line, written the way the server knows it (Steam_76561198..., or the same shape for a console player), so there is no name to spell wrong, and falls back to the name only if the server says no such player is on. And the message you get is what the server actually said: it names the player it disconnected, or it tells you nobody of that name is on the server. It used to say kicked for every answer, including that one.

The server half of that is the bundled Commander plugin, which goes to 1.7.0 for this and is replaced at your next server start like the other bundled plugins. It now finds the connected player itself, by the id first and then by the name, and answers an error naming nobody when neither finds anyone. The game's own kick simply returns when it matches nothing, so before 1.7.0 the plugin reported a kick it had not made and the window had nothing to read but that.

## Access lists after Valheim 1.0

1.0 changed how Steam ids are matched in `adminlist.txt`, `bannedlist.txt` and `permittedlist.txt`. It only matches Steam ids written as `V_<steamid>`. A file full of bare numeric ids stops working, which looks exactly like everyone being banned.

BakaLoader writes both forms and upgrades your existing lists the first time it touches them. In 1.0.1 the writer refuses to author an entry that would split a line or start with `#`, since the game reads a leading `#` as a comment. It can still see and remove a `#` line that is already in the file, so an entry someone added by hand is addressable rather than invisible. An upgrade that could not finish is retried at the next opportunity rather than being marked done.

The files live in your save data folder, beside the worlds.

## A worked example

Someone messages you that they died in the Mistlands and lost a full set of black metal gear.

Open Players. They are Online, position `3959, -1361, 35`. Right click their row.

`Spawn item at…`, type `black metal`, pick `Black Metal Sword`, set Amount to 1, set Quality to 4, press `Spawn`. The toast carries the server's own line back, naming the item, the count and the quality it settled on, and the log records the command. If that sword's ceiling were lower than 4, the line would say so.

Repeat for the armour pieces. Nobody has to log in as an admin or type a console command.

## Questions people ask

**Why is the Position column empty?** RCON is off, or the server is stopped, or the player is offline. Turn RCON on in [Settings](Settings-(World)).

**Kick and Heal are greyed out.** Either the player is offline, or the server has no way to take a command. Check the banner at the top of the screen.

**Everyone is refused as banned since 1.0.** Your allow list has old style ids. Open this screen once and BakaLoader adds the new form, or edit the file and prefix every Steam id with `V_`.

**Can I see what a player is carrying?** No. Nothing reads player inventories.

**Does banning remove them from my world?** It stops them connecting and kicks them if they are on. Their character, their base and their stuff all stay where they are.

**Playtime says a dash.** The statistics journal has nothing for them yet. It starts counting from the first session BakaLoader watched.

**I asked for quality 5 and got 4.** 4 is as high as that item goes, and the confirmation says so. Vanilla equipment stops at 4. A modded item with a higher ceiling of its own is spawned at whatever that ceiling is.

**Spawning stopped working after a Valheim update.** Update BakaLoader and start the server once. This is what happened on Valheim 1.0.12: the game moved something the spawn plugins read, the spawn stopped after its first object, and the app said it had worked. 1.0.9 fixes both halves. See [Troubleshooting](Troubleshooting).

**A player's name is a row of question marks.** That is the old ASCII channel, fixed in 1.1.0. Update BakaLoader and start the server once so the new Commander plugin goes in.

**Does spawning an item cost a player their achievements?** Not from 1.2.0. Nothing BakaLoader spawns is marked as cheated any more, and the mark is what paused achievement progress. An item spawned before 1.2.0 keeps its mark; replace it if it matters. See [The cheat mark](#the-cheat-mark).

**I set MarkSpawnedAsCheated and nothing changed.** The plugin reads that file once while the server is starting. Restart the server. If you edited `com.baka.spawnhelper.cfg` and the spawn came from BakaLoader's own window, you edited the wrong one of the two files.

**Kill all monsters killed things nowhere near me.** It used to be the whole world with no question. From 1.2.0 it asks first and offers a radius around one player, which is what most people mean. See [Clearing the hostiles](#clearing-the-hostiles).

**What does "out of reach" mean in the kill message?** Nobody is standing near enough for the server to have that creature loaded, so nothing could touch it. It is counted separately from slain and spared because calling it either would be untrue.
