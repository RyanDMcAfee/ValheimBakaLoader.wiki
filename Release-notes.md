# Release notes

The full notes for every release are on the [releases page](https://github.com/RyanDMcAfee/ValheimBakaLoader/releases). These are the ones that matter for anything written in this wiki.

## 1.0.3

Four changes to the Mods screen.

### Progress when updating all mods

`Update all` now shows a bar above the table with the mod it is on and the count, and each row moves through `Queued`, `Updating` and then a green `✓ 1.9.5 → 1.9.7` or `Failed:` with the reason, instead of one spinner and a summary at the end. A mod that fails names the reason in its own row, and the rest carry on. The bar clears and a fresh scan redraws the table when the run ends.

### Update one mod

`Update mod` in a row's right click menu updates just that mod, with the same in row progress. It is greyed with "This mod is already up to date." when the row has nothing newer to fetch.

### The "Possibly outdated" column

A new column reads `Yes` when a mod's newest Thunderstore version came out before Valheim was last updated, so it may not account for the current game version. It is blank the rest of the time, and blank when a mod is not on Thunderstore or the game's update date cannot be read. It is a hint, not proof a mod is broken: right after a game patch it can read `Yes` for most of your mods, because their authors have not published yet, and a mod can keep working with no new release. Treat it as a shortlist to check, not a verdict. It folds away below 1100 pixels of width. Full detail: [How mods are matched and updated](Mods-matching-and-updates).

### Removing a mod warns about what depends on it

When you remove a mod, the dialog now lists the installed mods that depend on it and may stop working, and offers to remove them too, off by default. The list follows the dependency chain and comes from the mods you already have installed, not a network lookup. If you do choose to remove them, the dependents go first so none is orphaned partway through.

## 1.0.2

### Upkeep

Three new switches in the Upkeep card on the Dashboard.

`Check for BakaLoader updates` asks GitHub for a newer release, at launch and again before a scheduled restart, so a machine that never closes the app still finds out. It only checks. `Auto-update BakaLoader` is what installs one, and it is now dimmed while checking is off, with the reason on the row. The standing update notice reads both switches, so it no longer promises an install that cannot happen.

`Update mods at scheduled restarts` is the one switch behind both automatic mod update paths: during a scheduled restart, and once the server has sat empty for ten minutes.

`Start minimized` opens the window minimized to the taskbar. There is no tray icon, so it waits there rather than in the notification area.

### Settings

`Require a 5 character password` sits under the password box. Valheim wants a password of at least 5 characters that does not contain the server name or the world name, and a public server needs one at all. With the switch on BakaLoader stops the start and names the rule that was broken. With it off it starts anyway and leaves the last word to the game.

### Deleting a world

`Delete world` in the World Saves dialog and in the Barrow. It takes the world folder or the legacy pair, any world of the same name in the other worlds folder, and the biome cache the game keeps for it. `Also delete its backups` is off by default. You have to type the world's name exactly to confirm.

It is refused while a server is running that world, and while any realm still selects it, and the button is greyed with the reason rather than offered and then turned down.

### Statistics

`Reset statistics` clears every counter for every server, since they are all counted in one journal, and sets the old journal aside as `analytics.json.bak-<stamp>` rather than throwing it away. One copy is kept.

## 1.0.1

### Update the server from the app

When Steam has a Valheim Dedicated Server update queued, the start prompt now offers `Update and start`. BakaLoader copies your worlds aside, runs the update, then starts the server. The same action sits in the condition bar, on the Dashboard as an `Update available` pill, and in the command palette.

A server installed through your Steam library is updated by Steam itself: BakaLoader asks Steam to verify the install and watches the download until it is whole. A standalone install is updated with steamcmd, which BakaLoader downloads once, checks for Valve's signature, and runs with its output streamed into the log.

Progress shows in the condition bar with the phase and the download so far. A failed update keeps the server stopped and tells you why.

It never runs steamcmd against a Steam library, never starts the server while a download is pending, and always copies the worlds aside first.

Full detail: [Server updates and the launch guard](Server-updates-and-the-launch-guard).

### Launch guard

An unreadable Steam manifest no longer clears the guard. The binaries are fingerprinted instead.

A server nested under a Steam library no longer borrows a neighbouring install's build id.

A change in how the build is identified is no longer reported as a new build, and the fingerprint of the last launched build is remembered so the comparison always has something to compare against.

The same backup question is no longer asked twice after a real build change. A start you triggered yourself is no longer posted to Discord as an unattended hold.

Two launches can no longer race into one world. Adopted servers record their build.

A backup that copied nothing when worlds exist now stops the start and says so.

### Worlds and backups

Backup names are classified with the game's own rules, so a real backup is never listed as a live world and a world whose name ends in a stamp is never hidden.

Copying a world into a folder that already holds one is refused instead of merging two save histories. Deleting a converted world also removes the legacy pair beneath it.

A backup layer that lost its world file is shown as damaged: it cannot be restored, but it can be deleted.

The biome cache is keyed the way the game keys it.

Full detail: [Worlds, backups and restore](Worlds-backups-and-restore) and [World file formats](World-file-formats).

### Map

Ashlands terrain now uses the game's final height formula, with the game's own noise functions, instead of the pregeneration approximation. Coastlines match the world you play in.

Corrupt or oversized saves are rejected before they can exhaust memory. A save that rotated mid read is retried, a genuinely corrupt one is reported as such. Chunk files read faster.

The map explains why it cannot draw: no save yet, a save that exists but could not be read, or the reader's own diagnostic.

Full detail: [How the map is drawn](How-the-map-is-drawn).

### Players

Live positions in the roster while the server runs with RCON on, refreshed every few seconds, never stale.

Platform names read the same everywhere: Steam, Xbox, PlayStation, Nintendo Switch, Apple Game Center, Crossplay.

Admin, allow and ban lists refuse entries that would split a line or read as a comment, and an upgrade that could not complete is retried instead of being marked done.

Row menu actions that need the player online are greyed out for an offline player with the reason in the tooltip, rather than failing when you press them. Heal, Smite, Teleport and Spawn item want a character in the world and say "Only works while the player is online." Kick only needs them connected and says "Only works while the player is connected." Promote, allow, ban and copy id stay available either way.

Full detail: [Players (Vikings)](Players-(Vikings)).

### Mods

The mod row menu gained `Open Thunderstore page`, which opens that mod's own page in your browser. A mod the scanner could not match to a package shows it greyed with "Not on Thunderstore" rather than opening nothing.

Full detail: [Mods](Mods).

### Interface

Toasts moved to the bottom right in a fixed width column that never covers a dialog's buttons or the status bar.

The BakaLoader update notice now appears when a newer release exists, with a link to what changed.

A plugin that could not be installed is named in the server log and in a condition bar notice.

Resize handling and dialog observers were tightened. Long sessions no longer accumulate detached dialog nodes.

Copy fixes across the app. "Advanced" replaces the Norse only section title.

### Plugins

The Max Players count you saved while the old mod was still locked is kept.

The plugin build script builds all five plugins by default and the verify script checks the patched constants.

Spawned items carry the same cheat marking as the game's own spawn command. Kill all spares training dummies. Trinkets are classified as equipment.

### From the review round

Start and Restart are refused everywhere while an update is rewriting the install, with one sentence: "An update is running for this install. Wait for it to finish." That covers the automatic restarts too. Steam only flags the manifest well into a run, so the launch guard could not have caught this on its own.

Closing the app during an update is refused until it finishes, and steamcmd now runs outside the job object that ties the server to the app, so a crash of BakaLoader no longer leaves half of one build and half of another.

Stopping an update is honest about what it can stop. Only a wait on the Steam client can be called off; a steamcmd run, a worlds backup and the verify pass refuse. A stopped wait is quiet: the previous notice comes back untouched and one toast says "Update stopped. Steam keeps downloading on its own."

steamcmd's signature is verified with Windows rather than only read, and it runs from its own folder so its bootstrapper unpacks beside itself. The five minute stall clock only counts once bytes have moved, so a queued download is no longer failed while Steam works through its own queue.

The backup manager gained a **Backups without a world** section. Layers left behind by a world that is gone were on disk but nowhere on screen. Restore one to bring the world back, or delete it to take the space.

A file pair named `{world}_{stamp}` is a rolling save the game files under the trimmed name and never opens as a world. It is now listed as a layer of that world instead of being offered as an adoptable realm that would never load.

A legacy layer is damaged when either half of its pair is missing, not only when the `.fwl` is gone.

The condition bar is ordered worst first for real: a held start, then a failed save, a failed backup and a crash, then the update row and a plugin failure, then the two notices.

Max Players refuses cleanly. When it cannot patch this build of the game it keeps the vanilla 10 everywhere, including the advertised and crossplay lobby capacity, rather than advertising slots it would then refuse. It says so on the server's output, and BakaLoader raises that as a warning in the log, so the number in the settings can no longer look like the truth while the server quietly caps at 10. The migration off the old third party mod installs the replacement before removing it. The crossplay lobby was one slot short and is not any more.

Kill all spares the same set from the console as it does over RCON. Arrows and utility items are classified as equipment, so a utility item keeps its quality box.

The access list writer never authors a line starting with `#`, and can still see and remove one that is already in the file.

### Documentation

A full wiki, a reworked README and a complete screenshot set of every screen and dialog.

## 1.0.0

The app left its 0.x phase alongside Valheim 1.0. This one was about the interface.

Every screen leads with a plain name (Dashboard, Players, Mods, Settings, Map, Configs, Log, Discord, Statistics) with its Norse name as a caption, and a `Show Norse names` switch hides the captions.

A persistent header on every screen shows the active server, its state, uptime and players online, with one Start or Stop button.

Conditions that stay true moved out of toasts and into a bar above the page, with their action attached. Toasts are kept for confirmations.

Empty areas say what they are waiting for and what to do next.

The roster became a real sortable table with session time, total playtime, last seen, deaths and position, and the actions menu reachable from a button as well as a right click.

The window sizes itself by Windows display scaling, so 125 and 150 percent give the same working area as 100 percent, and the layout stays usable well below the old minimum.

The dashboard flame became a particle fire that changes with the server state.

## 0.10.0

Valheim 1.0 support. The release that taught BakaLoader the new save format, the new id matching and the new log lines.

1.0 stores each world as a folder rather than a `.fwl` and `.db` pair. The world picker, the seed display, the orphan world scan and the backup manager all list both formats side by side. Backups of folder worlds are folders too.

The launch guard arrived: BakaLoader remembers which build it last started, asks before starting on a different one, explains that worlds are upgraded one way, and offers to back up first. Automatic starts hold instead of running unattended.

1.0 only matches Steam ids written as `V_<steamid>`, and old files with bare ids look like everyone being banned. BakaLoader writes both forms and upgrades existing files.

PlayStation and Nintendo Switch players appear in the roster. The roster shows each player's platform.

The save complete message changed in 1.0, so save timing, the World saves card and everything that waits for a save were fixed against it, and a failed save is reported.

The map reads 1.0 world folders. The terrain generator followed the 1.0 Deep North changes.

The bundled server plugins were rebuilt against 1.0. The item indexer, which feeds the spawn picker with your installed mods' items, shipped for the first time.

Known limit at the time, now fixed in 1.0.1: the Ashlands coastline was drawn from the pregeneration formula, so its shape was approximate.
