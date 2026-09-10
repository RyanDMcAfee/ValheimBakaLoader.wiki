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

Type part of a name. The list shows the display name, the category and the prefab name. Pick one, set `Amount` (1 to 9999) and `Level` or `Quality` if that item has either, then press `Spawn`.

The list is not a fixed vanilla list. A small plugin BakaLoader installs reads the game's own object database at runtime and writes out everything it finds, mods included. So a modded sword your players lost to a bug is in the picker under its real name. If that plugin could not be installed, the picker falls back to a bundled vanilla list and modded items are missing.

Spawned items carry the same cheat marking the game's own spawn command applies.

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

## Access lists after Valheim 1.0

1.0 changed how Steam ids are matched in `adminlist.txt`, `bannedlist.txt` and `permittedlist.txt`. It only matches Steam ids written as `V_<steamid>`. A file full of bare numeric ids stops working, which looks exactly like everyone being banned.

BakaLoader writes both forms and upgrades your existing lists the first time it touches them. In 1.0.1 the writer refuses to author an entry that would split a line or start with `#`, since the game reads a leading `#` as a comment. It can still see and remove a `#` line that is already in the file, so an entry someone added by hand is addressable rather than invisible. An upgrade that could not finish is retried at the next opportunity rather than being marked done.

The files live in your save data folder, beside the worlds.

## A worked example

Someone messages you that they died in the Mistlands and lost a full set of black metal gear.

Open Players. They are Online, position `3959, -1361, 35`. Right click their row.

`Spawn item at…`, type `black metal`, pick `Black Metal Sword`, set Amount to 1, set Quality to 4, press `Spawn`. The toast reads "Spawned 1x Black Metal Sword at Bjorn" and the log records the command.

Repeat for the armour pieces. Nobody has to log in as an admin or type a console command.

## Questions people ask

**Why is the Position column empty?** RCON is off, or the server is stopped, or the player is offline. Turn RCON on in [Settings](Settings-(World)).

**Kick and Heal are greyed out.** Either the player is offline, or the server has no way to take a command. Check the banner at the top of the screen.

**Everyone is refused as banned since 1.0.** Your allow list has old style ids. Open this screen once and BakaLoader adds the new form, or edit the file and prefix every Steam id with `V_`.

**Can I see what a player is carrying?** No. Nothing reads player inventories.

**Does banning remove them from my world?** It stops them connecting and kicks them if they are on. Their character, their base and their stuff all stay where they are.

**Playtime says a dash.** The statistics journal has nothing for them yet. It starts counting from the first session BakaLoader watched.
