# How mods are matched and updated

This is the detail behind the [Mods](Mods) screen. Read it when a mod shows `-` in the Thunderstore latest column, when a scan misses something you know is installed, or when you want to know exactly what gets replaced during an update.

## What gets scanned

Two folders, both under `<server folder>\BepInEx`: `plugins`, and from 1.0.6 `patchers` beside it. Each profile has its own server folder, so each profile has its own plugin list. A realm made before 1.2.15 may still share its `patchers` folder with your other servers until BakaLoader first writes there, which [Multiple servers](Multiple-servers#patchers-belong-to-their-realm) explains.

BakaLoader enumerates the directories one level inside `plugins`. It does not go deeper, and it does not look at files in `plugins` itself. A loose `.dll` dropped straight into `plugins` is invisible to the scan. It will still load, because BepInEx finds it, but the Mods table will never show it.

Inside each folder it reads one file, `manifest.json`, sitting directly in that folder. It never opens a `.dll`.

Its own bundled plugins are skipped before any of this runs: `BakaLoaderKillAll`, `BakaLoaderSpawnHelper`, `BakaLoaderItemIndexer`, `BakaLoaderCommander` and `BakaLoaderMaxPlayers`, plus BepInEx's own generated `MMHOOK` folder.

New in 1.2.0, one more folder in `plugins` is skipped: `denikson-BepInExPack_Valheim`. That is the BepInEx pack unpacked where mods go, which loads nothing at all from there. The BepInEx row above the mod table names that folder and offers to remove it, so a mod row beside that offer would be a second answer to the same question, and it would be a row offering to update a folder the game never reads. See [BepInEx](BepInEx).

New in 1.0.6 there is a second pass, over `BepInEx\patchers`, run straight after the plugins one and working the same way: one level of folders, folder name plus `manifest.json`, no DLL opened. A patchers folder whose name matches one already found in `plugins` is attached to that mod's entry instead of adding a row, so a mod with both halves stays a single line in the table. A patchers folder with no counterpart in `plugins` becomes its own row, marked as a patcher. Two names are skipped there and never listed: `denikson-BepInExPack_Valheim`, the BepInEx framework itself, and `ValheimModding-HookGenPatcher`, which generates the MMHOOK assemblies each launch.

## How a folder becomes a Thunderstore package

There is no GUID reading and no assembly inspection. The match is made from the folder name.

The folder name is split on the **first hyphen only**. `denikson-BepInExPack_Valheim` gives author `denikson` and name `BepInExPack_Valheim`. First hyphen only, because a mod name can contain hyphens and an author name conventionally does not.

If the split produced no author, and `manifest.json` has a `name`, that value is used as the mod name. The author is still whatever the split gave, possibly nothing, because `manifest.json` does not reliably carry the author.

The lookup key is then `{author}-{name}`, matched case insensitively against the community index.

## What breaks the match

**A renamed folder.** Rename `Azumatt-AzuExtendedPlayerInventory` to `AzuInventory` and the split gives no author, the key is wrong, and the lookup returns nothing. The mod still loads. It just shows `-` in the Thunderstore latest column and never offers an update. Rename it back to `Author-ModName` and rescan.

**A mod that is not on Thunderstore.** Nothing to match against. Same result, and this one is expected.

**An author name containing a hyphen.** The split would put half the author in the name. Rare, but it would break.

**A missing manifest.** The mod is still listed, with `unknown` in the Installed column. A version nobody can read sorts lowest, so any readable Thunderstore release ranks above it and the row offers the update. Updating it works and gives it a manifest. See [How versions are compared](#how-versions-are-compared).

**A malformed manifest.** The mod is dropped from the list entirely and a warning goes in the log.

## The Thunderstore index

From Thunderstore, BakaLoader fetches one thing for a scan: the whole Valheim community package list. From 1.1.2 it reads the listing index at `https://thunderstore.io/c/valheim/api/v1/package-listing-index/`, a short document naming the chunk files the list is made of, and then every chunk it names. Each chunk is named after a hash of what is inside it, so a chunk cannot be stale.

The full listing at `https://valheim.thunderstore.io/api/v1/package/` is the fallback, for when that path or any one of its chunks does not answer. It is one enormous JSON array, read as it arrives so the whole of it is never held in memory. Either way, only the newest version of each package is kept, and hovering the line under the Mods heading says which of the two answered.

Only Thunderstore's own domain is ever contacted. Every chunk address the index names is checked before anything is fetched from it, and one that pointed somewhere else fails the whole path rather than being followed.

One bulk fetch, not one call per mod. Sixty-odd per mod calls would be rate limited.

The result is cached in memory for 15 minutes, shared between concurrent scans so two scans do not race two downloads. It is not written to disk, so it does not survive an app restart.

If the fetch fails, whatever was cached before is kept, even if it is stale, so a blip does not wipe your results. If nothing was ever cached, every mod comes back with no latest version and the table shows `-` for all of them. No update is offered in that state, which is the right answer: it does not know.

There is a second address, the per package one, `https://thunderstore.io/api/experimental/package/{owner}/{name}/`. It is never part of a scan, and it is asked about one package at a time: it is what `Check this mod now` asks, what an add from a link with no version in it asks before it falls back to any list, and what the BepInEx row asks about the loader pack. A package a version list came back without is not quietly looked up behind your back; the row reads `not listed` and offers no update until you ask about it yourself.

From 1.1.0 there can be a second index, fetched the same way and held the same way, but only if you have turned the second mod site on. It has its own cache window, its own back off after a failure and its own size limits. [Hexium](Hexium) covers it.

## The possibly outdated hint

New in 1.0.3, the Mods table has a `Possibly outdated` column. It is worked out from two dates, both of which BakaLoader already has.

The mod's date is the publish date of its newest Thunderstore version, which comes back with the index the scan already fetches. The game's date is the last update time of this server's Valheim install, read once from the Steam app manifest and shared by every row, since it is the same game for all of them.

A row reads `Yes` only when both dates are known and the mod's newest release is strictly older than the game's last update. If either date is missing, and it is missing whenever a mod is not on Thunderstore or the install has no Steam manifest to read, the row is blank rather than guessed. When the game's date cannot be read at all, the whole column is blank and its header says so.

The comparison is deliberately simple, so read it as what it is. A mod flagged `Yes` has not published since the game moved, which is worth a look after a patch, but plenty of mods keep working with no new release, and right after an update almost everything reads `Yes` for a while because no author has caught up yet. Nothing here checks whether a mod actually loads, and nothing here changes what an update or a start does.

## How versions are compared

Whether a row offers an update comes down to one question: is the latest version strictly higher than the installed one. In 1.1.0 the comparison behind that question was rewritten to follow semantic versioning properly.

The part that matters to a host is one rule: a pre-release now ranks below its own release. `2.0.13-beta.1` is older than `2.0.13`. Before 1.1.0 the comparer cut a version string at the first hyphen and threw away the rest, so those two looked identical and the release was never offered as an update to the beta.

That is the whole of what changed for anyone running mods from Thunderstore. If none of your installed versions carries a suffix, and almost nobody's does, nothing about your table is different today from what it was in 1.0.8. The one case that changes is a mod folder sitting on something like `2.0.13-beta.1`, where the plain `2.0.13` release is now correctly offered.

The rest of the rules, for when a number looks odd:

A leading `v` is tolerated. Missing pieces read as zero, so `1.2` is `1.2.0`. A fourth number is kept and used as a tie break, so `1.0.0.1` sorts above `1.0.0`. Each piece is read as a whole number rather than as digits, so `1.0.666` is correctly higher than `1.0.7`. Anything after a `+` is build metadata, carries no weight, and is dropped.

Pre-release suffixes are compared piece by piece, left to right. A piece that is all digits compares as a number, so `beta.2` comes before `beta.10`, and pieces like that rank below pieces that are not all digits, which compare as plain text. When everything else ties, the version with more pieces is the higher one.

A version that cannot be read at all sorts lowest and is never newer than anything, so no folder is ever offered a download on the strength of a version nobody could parse. Nothing in here throws, whatever it is handed.

## What an update actually does

Per mod, in order:

Resolve the latest version. Skip if it is not newer than what is installed.

Download the package zip to `%TEMP%\bakaloader-{guid}.zip` and extract it to `%TEMP%\bakaloader-{guid}\`.

Check the extracted folder is not empty. An empty one fails with "Downloaded package was empty."

New in 1.1.0, delete any `.bakaloader-source.json` found anywhere under the extracted folder, before the files go near the live one. That file is BakaLoader's own note about where a mod came from, and a package must never be able to ship one and claim a history it does not have. If a strip removed anything, a warning goes in the log.

Copy the mod's current folders under `plugins`, `patchers`, `monomod` and `core` to `BepInEx\.bakaloader-mod-backups\{Author-ModName}\{yyyyMMdd-HHmmss}\`.

Empty those folders and put each extracted file where a mod manager would, by the first `plugins`, `patchers`, `monomod`, `core` or `config` folder in its path. A config file already in `BepInEx\config` is never written over. New in 1.2.15; up to 1.2.14 this step copied the whole package as it came into the plugins folder. The full rule is on [Where a package's files go](Mods#where-a-packages-files-go).

A mod that was switched off is switched off again once its new files are in, so they arrive as `.dll.old`.

Delete the temp zip and the temp folder, whether it worked or not.

If anything throws between the backup and the end, the backup goes back, every config file this update wrote new is taken away, and the log says "Restored previous version of {mod}." If the restore itself fails too, the error names the backup folder so you can put it back by hand.

The direct download URL for a pinned version is built without an API call: `https://thunderstore.io/package/download/{owner}/{name}/{version}/`.

## Mods installed from the second site

New in 1.1.0, BakaLoader can install a mod from Hexium, if you have turned that on and accepted what it is. [Hexium](Hexium) covers the switch, the site and the install itself. What belongs on this page is the effect on everything above: a mod BakaLoader installed from Hexium is never in the automatic set.

One flag decides it. A mod counts as having an update available only when it was not installed from Hexium and the latest version is higher than the installed one. That flag is what `Update all` reads, what the waiting updates count reads, what the condition bar row reads, and what the scheduled restart and the empty server restart read. So a copy taken from the second site sits out every one of them, whatever Thunderstore holds. The update service checks the same thing again on its own account and answers `Skipped`, with a line in the log, as a second guard behind the flag.

None of this is guessed. BakaLoader treats a folder as a Hexium install only when it put the files there itself and left a note saying so.

### The note

The note is a file called `.bakaloader-source.json`, written inside the mod's own folder. It records which site the files came from, the owner and name as that site spells them, the version, the address it fetched, the size and the time. Its writer line names the version of BakaLoader that wrote it.

It is believed only when all four of these hold: BakaLoader wrote it, its shape is one this build knows, it names a source, and the version it names is the version the folder's own `manifest.json` names. Anything else is read as though there were no note at all.

That last condition is the one doing the work. A file dropped in by hand cannot talk BakaLoader into leaving a mod out of its updates. And a folder that has been replaced since, whether by installing the Thunderstore build or by unpacking a zip over it yourself, stops matching its own manifest, so it goes back to being an ordinary Thunderstore install. The row loses its chip and its `held` pill on the next scan and rejoins `Update all`.

A mod you installed by hand is untouched by all of this. No note, no special treatment, exactly as before.

## Why configs survive

Mod configs live in `BepInEx\config`, and that folder is never emptied. From 1.2.15 an install or an update does write there, but only a file the package ships that is not there yet. A file that is already there is the host's, edited or not, and it is left exactly as it is.

## Stopping the server

Nothing in the code refuses a mod update while the server runs. The app warns you instead, and the reason is practical: a DLL the server has open cannot be replaced, so the update will fail on locked files, and even a successful one will not load until the next start.

The one path that is safe by construction is the automatic update: it runs inside the gap between the server process exiting and being started again.

## Removing a mod

The plugin folder is copied to `BepInEx\.bakaloader-removed\{Author-ModName}\{stamp}\plugin\` and then deleted.

New in 1.0.6, the patcher half goes with it. A mod can ship a folder in `BepInEx\patchers` as well as one in `plugins`, and the removal looks for a patchers folder carrying the same name as the mod's folder. If one is there it is copied to `BepInEx\.bakaloader-removed\{Author-ModName}\{stamp}\patcher\{folder}\` and then deleted, so the removal leaves nothing behind that still loads. For a mod that is only a patcher, with no folder in `plugins` at all, that patcher folder is the one the backup path is named after and the only thing removed.

From 1.2.15 the mod's folders under `BepInEx\monomod` and `BepInEx\core` go the same way, when it has them.

Only the named folder inside `patchers` is ever deleted. `patchers` itself is never deleted or moved, and that matters more than it sounds: on a realm made before 1.2.15 it can still be a junction pointing at the base install rather than a folder of its own, so deleting it would reach through to the shared files. Before a removal writes there, such a realm's patchers become its own copy. See [Multiple servers](Multiple-servers#patchers-belong-to-their-realm).

Config matching for the optional delete is a name heuristic. Both the config file name and the mod name are reduced to lowercase letters and digits, and a config matches if its reduced name contains the reduced mod name. That covers `Therzie.Warfare.cfg`, `com.therzie.warfare.cfg` and `warfare.cfg` for a mod named Warfare. A config named after something unrelated will not be found, and you can always delete it yourself in [Configs](Configs-(Runes)).

If deleting one config file fails, it is logged and skipped. The rest still go.

New in 1.0.3, the remove dialog also lists the installed mods that depend on the one you are removing, read from the `dependencies` field in each installed mod's `manifest.json`. It walks the chain, so a mod that depends on a mod that depends on the target is listed too, and a visited set keeps a dependency cycle or a shared core mod from looping. The list comes back ordered so that, if you choose to remove them, the dependents go before the mod they need and none is left orphaned partway through. It is off by default and it is entirely local: no Thunderstore call, only the manifests already on disk.

## The required mods check

Three third party mods used to be needed for the player actions: `AviiNL-RCON`, `JereKuusela-Server_devcommands` and `JereKuusela-Rcon_Commands`.

BakaLoader now ships its own plugin, the Commander, which does all of that natively. So the check short circuits: if `BakaLoaderCommander` is installed, nothing is reported missing and the banner never appears.

If it is not, each of the three is checked for a folder that exists and holds at least one top level `.dll`. Anything missing gets listed on the Players screen with what it is needed for, and `Install missing mods` fetches them.

## A note on backup folders

`.bakaloader-mod-backups` and `.bakaloader-removed` both sit beside `plugins`, not inside it, so BepInEx never tries to load them and the scanner never lists them. Nothing prunes them. If you have updated a lot of large mods, that folder is worth looking at.

New in 1.2.0 there is a third folder in the same place, `.bakaloader-bepinex-backups`, and nothing on this page writes to it. It holds what a write to BepInEx itself replaced, one folder per write named for the date and time. That one is pruned: the three most recent are kept, and beside them the copy of the BepInEx you had before BakaLoader ever wrote there, which is kept for good. See [BepInEx](BepInEx).

## Questions people ask

**Can I make it scan a different folder?** No. It is always `BepInEx\plugins`, plus the `patchers` folder beside it, under the profile's server executable. Point the profile at a different server to scan a different set.

**Does it install dependencies?** No. `manifest.json` has a `dependencies` list and BakaLoader reads the file. As of 1.0.3 it uses that list in exactly one place, to warn you which installed mods depend on a mod you are about to remove, but it still does not install dependencies for you. Paste each mod's link yourself.

**Why is the first scan slow?** It is fetching the whole community index. The next one inside 15 minutes is instant.

**Can I pin a mod to an old version?** Paste a versioned link, like `.../p/Author/ModName/v/1.4.6/`. It installs exactly that. It will still show as having an update available afterwards, because a newer one exists.

**Does it touch BepInEx itself?** Not through anything on this page. BepInEx is not a mod and it is not in the mod table: it has its own row above the table, its own question to answer before BakaLoader writes anything to it, and its own rules about what is replaced and what is kept. Nothing a mod update or a mod removal does goes near `BepInEx\core` or the loader files beside `valheim_server.exe`. See [BepInEx](BepInEx).
