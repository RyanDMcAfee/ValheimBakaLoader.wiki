# Players (Vikings)

The Players screen (Vikings) is the roster: who has ever joined, who is on right now, from what platform, for how long, and where they are standing. Right click anyone for the things you actually want to do to them.

![The Players screen](images/screen-players.png)

## The table

Every column sorts by clicking its header. Click again to reverse.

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

`Kick` disconnects them. Asks for a second click.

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

Type part of a name. The list shows the display name, the category and the prefab name. Pick one, set `Amount` (1 to 9999), set `Level` or `Quality` if that item has either, then press `Spawn`.

The box beside Amount changes its label with whatever you picked. A creature gets `Level`, which is the star count, counting from 0 for a plain one, and the box allows up to 2. A piece of equipment that can be upgraded gets `Quality`, which counts from 1 for a base item, and the box allows up to 5. Everything else leaves the box disabled, because most things in the game, a mead, a pile of wood, a trophy, have one quality and there is nothing to ask for.

![A piece of equipment picked, with a quality asked for beside the amount](images/spawn-dialog-quality.png)

The list is not a fixed vanilla list. A small plugin BakaLoader installs reads the game's own object database at runtime and writes out everything it finds, mods included. So a modded sword your players lost to a bug is in the picker under its real name. If that plugin could not be installed, the picker falls back to a bundled vanilla list and modded items are missing.

Spawned items carry the same cheat marking the game's own spawn command applies.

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

## The missing mods banner

If the server cannot take remote commands, a banner sits above the table:

> Some actions are unavailable because the server is missing required mods

with a line per mod saying what it is needed for, and an `Install missing mods` button. The note beside it: "fetched from Thunderstore · loads on the next server start"

Normally you never see this, because BakaLoader installs its own plugin that does the job. See [How mods are matched and updated](Mods-matching-and-updates) and [For mod authors](For-mod-authors).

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

Both ends speak UTF-8 from 1.1.0. Names come through as they were written, the row actions reach the player they name, and a broadcast or a restart warning written in any of those alphabets reaches the world readable. The server half of it is the bundled Commander plugin, which goes to 1.3.1 for this and is replaced at your next server start like the other bundled plugins. Plain English text is byte for byte what it always was, so nothing that already worked changes. See [The bundled plugins](Bundled-plugins) for what happens on the wire.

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
