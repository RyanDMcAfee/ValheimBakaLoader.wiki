# BakaLoader wiki

BakaLoader is a Windows app that runs your Valheim dedicated server. Start it, keep the mods current, restart on a schedule, see who is online, and look at a map of your actual world. Free, self hosted on your own PC, no command line. Works with Valheim 1.0.

[Download the latest release](https://github.com/RyanDMcAfee/ValheimBakaLoader/releases/latest), unzip it anywhere, run `ValheimBakaLoader.exe`. A short setup wizard runs the first time. [Install and first run](Install-and-first-run) has the detail.

![The Dashboard](images/screen-dashboard.png)

## The nine screens

Each screen has a plain name with its Norse name as a caption. A `Show Norse names` switch on the Settings screen's App tab hides the captions.

| Screen | What it is for |
|---|---|
| [Dashboard](Dashboard-(Hearth)) (Hearth) | Server status, who is online, next save, network addresses, CPU and RAM, a tail of the log, and the app's own settings. |
| [Players](Players-(Vikings)) (Vikings) | A sortable roster with platform, session time, playtime, last seen, deaths and position. Right click for promote, allow, kick, ban, heal, teleport or spawn items. |
| [Mods](Mods) | Scans your BepInEx folder against Thunderstore, and against [Hexium](Hexium) when you turn that on. Update one, update all, search the table, or paste a mod link to install. A row above the table installs [BepInEx](BepInEx) itself, and keeps it current once you have said it should. |
| [Configs](Configs-(Runes)) (Runes) | Edit your mods' config files in the app. The list has a search box and the open file has a find bar. |
| [Settings](Settings-(World)) (World) | Name, password, port, world and seed, crossplay, backups, world modifiers, restart rules, RCON and folders. |
| [Map](Map-(Atlas)) (Atlas) | Your world drawn from its seed with no map mods, fog of war from cartography tables, portals and builds as layers, and a weather forecast. |
| [Log](Log-(Saga)) (Saga) | The live server log with levels, search, pause on scroll, and a console line. |
| [Discord](Discord-(Herald)) (Herald) | One status post in a Discord channel that edits itself as the server changes. |
| [Statistics](Statistics-(Skald)) (Skald) | Uptime, sessions, deaths and mod history, counted on your machine only. |

## New in 1.2.0

**BakaLoader can show itself in a language other than English.** A globe in the title bar lists every language it knows about, each written in its own name. Pick one and the window is in that language without reloading anything. English is built into the app; the four packs published with 1.2.0, Russian, Japanese, Simplified Chinese and Traditional Chinese, are downloaded once from the release they belong to, checked against the byte count and the checksum published with them, and kept beside your settings. Your players are a separate choice: **Messages to players**, on the Settings screen's App tab, decides what language the in game restart countdown and the Discord posts are written in. See [Languages](Languages).

**BepInEx can be looked after for you, once you say so.** A row above the mod table says whether the loader is installed, which version you have and whether BakaLoader is keeping it current. Nothing is written to your loader and nothing is downloaded for it until you have answered the question BakaLoader asks about it with a yes: it comes up as a dialog on your first Start press and stands as a row on the Dashboard until it is answered, and closing it is not an answer. After a yes it puts BepInEx in when it is missing, moves it to a newer pack inside any restart window, and fetches it first when you paste a mod link with no loader installed. A BepInEx you already have is brought into its care the same way, with a copy of everything replaced kept beside the install, while one another mod manager drives is left alone either way. One BepInEx is shared by every server on an install, so the row is the same on all of them and a write waits until they are all stopped. See [BepInEx](BepInEx).

**Worlds you can name and copy.** The **World** box on [Settings](Settings-(World)) ends with `New world…`, so a world no longer has to be founded in the Forge to be named. Beside it, and on every world's row in the Barrow, there is a `COPY AS` chip that duplicates a world under a name of your own, seed and all. The name inside the world's own header is rewritten so the copy answers to its new name, and from 1.2.4 the copy is written with its own world id, which is what makes it a separate world to the game rather than the same one under two names. The price of that is every player's map of the copy starting blank.

**Settings says when something is unsaved**, with a mark on the field you changed, a notice in the corner and a dot on the rail, and the two **Directories** boxes now say which folder each one is really using and what is at a path you type.

**Spawning something for a player no longer costs them their achievements**, and `Kill all monsters` asks first, with a choice of everywhere, a radius around one player, or one named creature, and tells you what the server actually did. **A player whose name is not written in English is spelled properly in the roster and can be kicked again**: the server's console output is read as UTF-8 now, names already stored broken are repaired on the way in where the repair can be proved, and a kick goes out as the platform id rather than as the name. See [Players (Vikings)](Players-(Vikings)).

**The title bar behaves like a title bar**: double click to maximize and again to restore, drag a maximized window and it comes down under your pointer. 1.1.1 and 1.1.2 were never published on their own and are folded into this release. See [Release notes](Release-notes).

## New in 1.1.0

BakaLoader can look at a second mod site, Hexium, once you tell it to. The `Also check Hexium` switch in the Upkeep card is off until you move it, and while it is off the app does not contact hexium.gg at all. With it on, a scan marks any mod the site holds a newer version of, and installing one is something you do on purpose, in a dialog that says what the site is and what BakaLoader cannot tell you about it. Nothing is ever installed or updated from Hexium on its own, and a mod that came from there is left alone by `Update all`, by the waiting updates count and by every unattended restart. [Hexium](Hexium) is the whole of it.

The Mods hall and the Configs file list both have a search box now, and the open config file has a find bar that never touches the text it is searching. `Configs` moved up the sidebar to sit beside `Mods`, so the two halls you move between while fitting a mod out are next to each other, and `Settings` and `Map` each moved down one. Names and messages in alphabets other than the basic Latin one now survive the trip to the server and back, where they used to arrive as question marks. Version numbers with a suffix, such as `2.0.13-beta.1`, are compared properly at last. See [Release notes](Release-notes).

## New in 1.0.9

Spawning works again after Valheim 1.0.12 broke it. The two spawn plugins read a line inside the game that had moved, so a spawn half happened while the app said it had worked: six meads arrived as one mead, a two star boar arrived plain, and every item arrived at base quality. Item quality now reaches the world, at the full durability for that quality, stackable items arrive as stacks rather than as a heap of separate objects, and a spawn the server turned down now says so in the server's own words instead of confirming cheerfully. See [Players (Vikings)](Players-(Vikings)) and [Release notes](Release-notes).

## New in 1.0.8

Settings you save while the server is up now go in at the next restart. Every automatic restart and the `Restart` button read the profile off disk again immediately before they launch, where before a saved change waited for a stop and then a start. The [Settings](Settings-(World)) screen says as much above `Save Config` while the server runs, the save confirmation now tells you the running server keeps its current settings until it restarts, and a `Restart pending` row on [the condition bar](The-condition-bar) appears when what is saved differs from what the live server started with, with a warned restart attached to it. Saving a world difficulty while the dials on screen belong to another world now says so instead of passing in silence. See [Release notes](Release-notes).

## New in 1.0.7

BakaLoader tells you when a newer BakaLoader is ready and can install it for you. A glowing pill in the Server card and the version at the foot of the sidebar both open an update dialog that says what installing would do before it does anything: with every server stopped it downloads the release, closes, swaps itself and opens again; with a world up the only offer is the next restart, and nothing in the dialog stops a server. It looks for a release every six hours while it is open rather than once a day. The update now waits for every server in every window instead of the one in front of you, and closes every window before the files are swapped. See [Updating BakaLoader](Updating-BakaLoader) and [Release notes](Release-notes).

## New in 1.0.6

Every World Modifier dial explains itself now. The option you have picked is described in a line under the dial, and the `?` beside its label opens the full list of options with what each one does and the game settings it applies, on the Settings screen and in the new server dialog. Death penalty `Hard` says that unequipped items are deleted, because that is what it does. BakaLoader also clears the world's difficulty keys and reapplies your dials on every start, so lowering a setting really lowers it instead of leaving the old one behind in the world. On the Mods side, removing a mod takes its `BepInEx\patchers` folder too, so a patcher type mod stops loading instead of surviving its own removal, and patcher mods are listed with a `patcher` tag. See [World modifiers](World-modifiers), [Mods](Mods) and [Release notes](Release-notes).

## New in 1.0.3

The Mods screen got four changes. Updating all mods shows a progress bar and a per mod status now, instead of one spinner, and you can right click a single mod to update just it. A new `Possibly outdated` column flags a mod whose newest Thunderstore version came out before Valheim last updated, as a hint to check it, not proof it is broken. Removing a mod lists the installed mods that depend on it and offers to take them too, off by default. See [Mods](Mods) and [Release notes](Release-notes).

## New in 1.0.2

Three switches in the Upkeep card: update checking separated from installing, one switch for both automatic mod update paths, and start minimized. A password rule switch under the password box. `Delete world`, with a typed confirmation, in the World Saves dialog and the Barrow. `Reset statistics` on the Statistics screen. See [Release notes](Release-notes).

## New in 1.0.1

BakaLoader can now update the Valheim server for you. When Steam has an update queued, the start prompt offers `Update and start`: it copies your worlds aside, runs the update through Steam or steamcmd depending on how the server was installed, then starts it. See [Server updates and the launch guard](Server-updates-and-the-launch-guard).

Live player positions in the roster, the Ashlands drawn with the game's real terrain formula, damaged backup layers shown rather than hidden, and a pile of fixes to the launch guard. Full list on [Release notes](Release-notes).

## Guides

**[Install and first run](Install-and-first-run)** covers requirements, the setup wizard step by step, and where every file lives.

**[Running the server](Running-the-server)** covers what start, stop and restart actually do, the countdowns, and adopting a server that is already running. **[Automatic restarts](Automatic-restarts)** covers the three that happen without you.

**[Server updates and the launch guard](Server-updates-and-the-launch-guard)** covers the three prompts the guard can raise, and **[Updating the server](Updating-the-server)** covers what Update and start actually does and what happens when it fails.

**[Updating BakaLoader](Updating-BakaLoader)** covers the app's own updates: where the notice turns up, what the dialog offers with a world up and with nothing running, and why it sometimes refuses.

**[Worlds, backups and restore](Worlds-backups-and-restore)** covers every backup layer, the restore flow and what is safe to delete. **[Deleting a world](Deleting-a-world)** covers taking one off the disk for good. **[World file formats](World-file-formats)** has the 1.0 folder format and the one way conversion.

**[Multiple servers](Multiple-servers)** covers profiles, isolated installs, ports and bringing an old world back.

**[Custom domain](Custom-domain)** covers giving the server a name instead of an IP.

**[Languages](Languages)** covers the globe, how packs are downloaded and checked, what a half finished pack does, and the separate choice of what language your players are written to in.

**[The condition bar](The-condition-bar)** explains every notice that can stand above the page.

**[Command palette and shortcuts](Command-palette-and-shortcuts)** is `Ctrl+K` and everything it reaches.

**[Privacy and network](Privacy-and-network)** lists every connection the app makes, every file it writes, and the ports you need.

## Reference

[Settings reference](Settings-reference) has every field, its key in `userprefs.json`, and when it takes effect.

[How mods are matched and updated](Mods-matching-and-updates) has the folder naming rules and what an update actually replaces.

[BepInEx](BepInEx) is the loader every mod runs under: the row above the mod table, the question BakaLoader asks before it writes anything, the Upkeep switch that keeps it current, what happens to an install that is already there, what is shared between servers on one install, and what to check when a server comes up with no mods loaded.

[Hexium](Hexium) is the second mod site: what the switch turns on, what BakaLoader will never do with it on its own, and what a mod installed from there means for your updates.

[How the map is drawn](How-the-map-is-drawn) has the terrain generator, the caches and the save reader's limits.

[The bundled plugins](Bundled-plugins) has the five plugins BakaLoader installs, what each does and what stops working without them.

[For mod authors](For-mod-authors) has what a mod needs so BakaLoader lists it, updates it and shows its items.

## Help

[Troubleshooting](Troubleshooting) is symptoms and causes. [FAQ](FAQ) is the short answers.

For anything else, open an issue on the repository with the log lines around the problem, or post in [Discussions](https://github.com/RyanDMcAfee/ValheimBakaLoader/discussions).

BakaLoader is fan made and not affiliated with Iron Gate or Coffee Stain. Use at your own risk, and keep backups of worlds you care about.
