# The bundled plugins

BakaLoader ships five small BepInEx plugins and installs them into your server at every start. They are what make the player actions, the item picker and the raised player cap work without you hunting for third party mods.

You do not install them and you do not manage them on the [Mods](Mods) screen. They are filtered out of the scan, and the removal dialog refuses them: "This plugin is managed by BakaLoader and cannot be removed here."

## The five

| Plugin | Folder in `BepInEx\plugins` | What it does |
|---|---|---|
| Commander | `BakaLoaderCommander` | Hosts BakaLoader's own RCON listener and answers the commands directly. |
| Item indexer | `BakaLoaderItemIndexer` | Reads the game's object database at runtime and writes `BepInEx\items.json` so the spawn picker knows your modded items. |
| Spawn helper | `BakaLoaderSpawnHelper` | Registers `baka_spawn` as a console command. |
| Kill all | `BakaLoaderKillAll` | Registers `baka_killall` as a console command. |
| Max Players | `BakaLoaderMaxPlayers` | Raises the player cap above the game's built in 10. Only installed once you set Max Players above 10. |

They are installed while the server is down, because BepInEx only picks up plugin files at launch. A copy that fails does not block the start. The server comes up and the feature that plugin powers is off until the next try.

Two of them report a failed install to you directly, in the [condition bar](The-condition-bar) and on the Mods screen: the item indexer and Max Players. A failure in the other three is in the app log only.

## What stops working without each one

**Without the Commander**, and without the three third party mods it replaces, nothing that talks to the running server works: broadcasts, the restart countdown, heal, smite, teleport, kick, spawning, and live positions in the roster. This is what the missing mods banner on the [Players](Players-(Vikings)) screen is about.

**Without the item indexer**, the spawn picker falls back to a bundled vanilla item list. Modded items and creatures are missing, and so are mod supplied display names.

**Without the spawn helper**, spawning is broken unless the Commander is present, which it normally is. The alternatives both fail on a dedicated server: one crashes because there is no graphics device, and the vanilla command needs a local player, which a headless server does not have.

**Without kill all**, `baka_killall` is not available from the game's own console. The Commander still answers it over RCON. The two carry the same sparing rule now, players, tamed creatures and the Players, AnimalsVeg, Dverger, PlayerSpawned and TrainingDummy factions, so it does not matter which one answers. They used to disagree, and the console route killed pets the RCON route spared.

**Without Max Players**, the server runs at the game's own cap of 10.

Max Players can also be present and still decline to do anything. If the game's code is not the shape its patch expects, it refuses rather than guessing, and prints one fixed sentence on the server's own output:

> BakaLoader Max Players: this server keeps the vanilla limit of 10 players for this start. The number saved in the settings is not in force.

BakaLoader watches for that sentence and raises it as a warning on the [Log](Log-(Saga)) screen, through the same channel a plugin that failed to install uses, so it is not lost among BepInEx chatter:

> Max Players could not be raised on this build of the game, so this server keeps the vanilla limit of 10 players. The number saved in the World hall is not in force for this session.

The World hall is the [Settings](Settings-(World)) screen. Both lines are worth knowing, because the number in that box is what you asked for, not proof it took effect. Filter the log to `Warn` after a start, or search it for "vanilla limit", if the cap looks wrong.

## How BakaLoader talks to the server

BakaLoader talks to the server over Source RCON on `127.0.0.1` at the port in your settings, 25575 by default.

The server side of that is a plugin BakaLoader installs, the Commander, which hosts its own listener and answers the commands directly. Its config is rewritten from your settings at every server start. If a third party RCON mod has the port first, the Commander logs that and stays dormant, and the other one serves the requests, because both speak the same protocol.

A fresh connection is opened per command, because the listener closes the socket after every response. Connect and read both time out after 5 seconds. Commands are serialised, one at a time, since two overlapping callers would cut each other's socket.

Features that need RCON: every player action, in game broadcasts, the restart countdown announcements, live positions, and the console line on the [Log](Log-(Saga)) screen. Player names, platforms and join and leave events do not, since those come from the log.

## What the Commander plugin exposes

BakaLoader ships `BakaLoaderCommander`, which hosts its own Source RCON listener and answers a fixed set of commands directly against the game API. It replaces the third party trio of `AviiNL-RCON`, `JereKuusela-Server_devcommands` and `JereKuusela-Rcon_Commands`, which BakaLoader used to require.

The commands it answers natively:

`broadcast center <message>` shows a banner to everyone online. Also accepts `side`, `topleft` and `top_left`.

`playerlist` returns one line per connected player as `{name}/{hostId}/{charId} (x, z, y)`. That exact format is what BakaLoader parses for positions, so it matters.

`dmg <player> <amount>` damages a player, or heals them if the amount is negative.

`tp <player> <x,z,y | player>` teleports a player to coordinates or to another player.

`kick <player | hostId>` disconnects someone.

`baka_spawn <prefab> <x,z,y> [amount] [level]` spawns a prefab. Amount clamps to 1 to 9999, level to 0 to 10. Spawned objects get the game's own cheat marking.

`baka_killall` kills every hostile character, sparing players, tamed creatures and the Players, AnimalsVeg, Dverger, PlayerSpawned and TrainingDummy factions.

Anything it does not recognise is forwarded to `Console.instance.TryRunCommand` with silent fail and the allowed check skipped, so a devcommands mod is not needed for the rest.

### How your mod could collide with it

**On the port.** Commander binds the configured RCON port, `127.0.0.1:25575` by default. If another RCON listener has it first, Commander's `Start()` throws, it logs "another RCON server likely owns it. Commander staying dormant.", and it stops. No crash, no retry. Whichever plugin won the bind serves every request. That is survivable because both speak the same wire protocol and the same command set.

**On a console command name.** Commander itself registers nothing with the game's `Terminal`. It intercepts its verbs inside its own RCON dispatch before anything reaches the Terminal. But two of the other bundled plugins do register real console commands, `baka_killall` from `BakaKillAll` and `baka_spawn` from `BakaLoaderSpawnHelper`. If you register a `Terminal.ConsoleCommand` under either of those exact names, you are in a double registration with them. Do not use the `baka_` prefix.

### Harmony targets to avoid colliding with

Commander, KillAll and SpawnHelper use no Harmony patches at all. Two plugins do.

`BakaLoaderItemIndexer` postfixes `ObjectDB.Awake` and `ZNetScene.Awake`. Both postfixes, both read only, so a collision is unlikely to hurt, but they are the targets.

`BakaLoaderMaxPlayers` is more invasive. It transpiles `ZNet.RPC_PeerInfo` to rewrite the admission cap constant, prefixes `SteamGameServer.SetMaxPlayerCount`, and transpiles `ZPlayFabMatchmaking.CreateLobby` and `ZPlayFabMatchmaking.CreateAndJoinNetwork` to rewrite the crossplay lobby caps. It only rewrites a constant whose value is exactly the vanilla one, 10 for the admission cap and 11 for the lobby caps, and logs a warning and leaves the method alone otherwise.

It also declares itself incompatible with `org.bepinex.plugins.valheim_plus` and `Azumatt.MaxPlayerCount`, because both patch the same constants. BepInEx will refuse to load it alongside either.

## Max Players

It patches three places, all at plugin load, so a change to the count only takes effect at the next server start.

The admission cap in `ZNet.RPC_PeerInfo` is rewritten, but only if the constant it finds is still the vanilla 10. Otherwise it refuses, prints the sentence above and leaves the method alone, because something else has already changed it.

The Steam advertised capacity, through `SteamGameServer.SetMaxPlayerCount`, once the backend is known to be Steam.

The crossplay lobby caps in `ZPlayFabMatchmaking.CreateLobby` and `CreateAndJoinNetwork`, which are the vanilla 10 plus the server's own slot. Both now get the same number. `CreateLobby` was one short, so a full crossplay server had one fewer slot than a Steam one.

The three are not independent. The advertised and lobby caps are only raised once the admission rewrite has actually taken. Advertising slots the server then refuses at the door is the worst of both worlds: people see an open server and get bounced.

It declares itself incompatible with ValheimPlus and with Azumatt's MaxPlayerCount, because both patch the same constants, so BepInEx refuses to load it alongside either.

Lowering the cap below 10 works too.

### Migrating off the old mod

If you used the third party MaxPlayerCount mod, BakaLoader adopts your count and takes over from it. The order matters and was wrong in 1.0.0: the bundled plugin is installed first, and only then is the old mod's folder removed. A copy that throws now leaves you with the working old mod rather than neither. Both being present for one start is safe, because the bundled plugin declares the old one as an incompatibility and BepInEx will not load them together.

The count itself is copied across before any of that, so nothing is lost if a later step fails. The old mod's DLL is locked while the server runs, so the removal finishes at the next start.

If you save a new count during that window, it can only be written into the old mod's config, since BakaLoader's own plugin is not installed yet. Whichever file was written last wins, and a tie keeps BakaLoader's. That is the fix behind the 1.0.1 note about a count saved while the old mod was still locked.

## Where the plugin files live

The source and the built DLLs are in the repository under `ValheimBakaLoader/Resources/`, one folder per plugin, and they ship inside the release beside the app. One build script builds all five, and a verify script checks them against the live game assembly before a release: that every reference still resolves, that the console command constructor still takes the number of arguments the plugins were built against, and that the exact constants Max Players rewrites are still where it expects them.

## Questions people ask

**Can I stop it installing these?** Not from the app. Deleting a folder makes it come back at the next start, except Max Players, which is only installed once you raise the cap.

**Do they slow the server down?** The item indexer writes one file at startup. The Commander holds a socket on `127.0.0.1`. Max Players changes constants once at load. None of them run per frame.

**Do my players need any of this?** No. All five are server side.

**I already run a third party RCON mod.** Whichever binds the port first serves the requests. The Commander logs that it stayed dormant and steps aside. Both speak the same protocol.
