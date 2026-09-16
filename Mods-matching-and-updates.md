# How mods are matched and updated

This is the detail behind the [Mods](Mods) screen. Read it when a mod shows `-` in the Latest column, when a scan misses something you know is installed, or when you want to know exactly what gets replaced during an update.

## What gets scanned

Two folders, both under `<server folder>\BepInEx`: `plugins`, and from 1.0.6 `patchers` beside it. Each profile has its own server folder, so each profile has its own plugin list. Its `patchers` folder may be shared with your other servers, which [Multiple servers](Multiple-servers) explains.

BakaLoader enumerates the directories one level inside `plugins`. It does not go deeper, and it does not look at files in `plugins` itself. A loose `.dll` dropped straight into `plugins` is invisible to the scan. It will still load, because BepInEx finds it, but the Mods table will never show it.

Inside each folder it reads one file, `manifest.json`, sitting directly in that folder. It never opens a `.dll`.

Its own bundled plugins are skipped before any of this runs: `BakaLoaderKillAll`, `BakaLoaderSpawnHelper`, `BakaLoaderItemIndexer`, `BakaLoaderCommander` and `BakaLoaderMaxPlayers`, plus BepInEx's own generated `MMHOOK` folder.

New in 1.0.6 there is a second pass, over `BepInEx\patchers`, run straight after the plugins one and working the same way: one level of folders, folder name plus `manifest.json`, no DLL opened. A patchers folder whose name matches one already found in `plugins` is attached to that mod's entry instead of adding a row, so a mod with both halves stays a single line in the table. A patchers folder with no counterpart in `plugins` becomes its own row, marked as a patcher. Two names are skipped there and never listed: `denikson-BepInExPack_Valheim`, the BepInEx framework itself, and `ValheimModding-HookGenPatcher`, which generates the MMHOOK assemblies each launch.

## How a folder becomes a Thunderstore package

There is no GUID reading and no assembly inspection. The match is made from the folder name.

The folder name is split on the **first hyphen only**. `denikson-BepInExPack_Valheim` gives author `denikson` and name `BepInExPack_Valheim`. First hyphen only, because a mod name can contain hyphens and an author name conventionally does not.

If the split produced no author, and `manifest.json` has a `name`, that value is used as the mod name. The author is still whatever the split gave, possibly nothing, because `manifest.json` does not reliably carry the author.

The lookup key is then `{author}-{name}`, matched case insensitively against the community index.

## What breaks the match

**A renamed folder.** Rename `Azumatt-AzuExtendedPlayerInventory` to `AzuInventory` and the split gives no author, the key is wrong, and the lookup returns nothing. The mod still loads. It just shows `-` in Latest and never offers an update. Rename it back to `Author-ModName` and rescan.

**A mod that is not on Thunderstore.** Nothing to match against. Same result, and this one is expected.

**An author name containing a hyphen.** The split would put half the author in the name. Rare, but it would break.

**A missing manifest.** The mod is still listed, with `unknown` in the Installed column. Because `unknown` parses as version 0, any real latest version reads as newer, so it shows an update available. Updating it works and gives it a manifest.

**A malformed manifest.** The mod is dropped from the list entirely and a warning goes in the log.

## The Thunderstore index

BakaLoader fetches one thing: the whole Valheim community package list, from `https://valheim.thunderstore.io/api/v1/package/`. It is a large JSON payload, streamed and parsed as it arrives, keeping only the newest version of each package.

One bulk fetch, not one call per mod. Sixty-odd per mod calls would be rate limited, and the per package endpoint has a history of returning server errors.

The result is cached in memory for 15 minutes, shared between concurrent scans so two scans do not race two downloads. It is not written to disk, so it does not survive an app restart.

If the fetch fails, whatever was cached before is kept, even if it is stale, so a blip does not wipe your results. If nothing was ever cached, every mod comes back with no latest version and the table shows `-` for all of them. No update is offered in that state, which is the right answer: it does not know.

There is one fallback endpoint, `https://thunderstore.io/api/experimental/package/{owner}/{name}/`, used only for a package that is not in the Valheim community index, which happens with a link pasted from another community's page.

## The possibly outdated hint

New in 1.0.3, the Mods table has a `Possibly outdated` column. It is worked out from two dates, both of which BakaLoader already has.

The mod's date is the publish date of its newest Thunderstore version, which comes back with the index the scan already fetches. The game's date is the last update time of this server's Valheim install, read once from the Steam app manifest and shared by every row, since it is the same game for all of them.

A row reads `Yes` only when both dates are known and the mod's newest release is strictly older than the game's last update. If either date is missing, and it is missing whenever a mod is not on Thunderstore or the install has no Steam manifest to read, the row is blank rather than guessed. When the game's date cannot be read at all, the whole column is blank and its header says so.

The comparison is deliberately simple, so read it as what it is. A mod flagged `Yes` has not published since the game moved, which is worth a look after a patch, but plenty of mods keep working with no new release, and right after an update almost everything reads `Yes` for a while because no author has caught up yet. Nothing here checks whether a mod actually loads, and nothing here changes what an update or a start does.

## What an update actually does

Per mod, in order:

Resolve the latest version. Skip if it is not newer than what is installed.

Download the package zip to `%TEMP%\bakaloader-{guid}.zip` and extract it to `%TEMP%\bakaloader-{guid}\`.

Check the extracted folder is not empty. An empty one fails with "Downloaded package was empty."

Copy the current mod folder to `BepInEx\.bakaloader-mod-backups\{Author-ModName}\{yyyyMMdd-HHmmss}\`.

Empty the live mod folder and copy the extracted files in.

Delete the temp zip and the temp folder, whether it worked or not.

If anything throws between the backup and the end, the backup goes back and the log says "Restored previous version of {mod}." If the restore itself fails too, the error names the backup folder so you can put it back by hand.

The direct download URL for a pinned version is built without an API call: `https://thunderstore.io/package/download/{owner}/{name}/{version}/`.

## Why configs survive

Mod configs live in `BepInEx\config`. The update path only ever touches `BepInEx\plugins\{Author-ModName}`. It is not that configs are carefully preserved, it is that they are nowhere near the folder being emptied.

## Stopping the server

Nothing in the code refuses a mod update while the server runs. The app warns you instead, and the reason is practical: a DLL the server has open cannot be replaced, so the update will fail on locked files, and even a successful one will not load until the next start.

The one path that is safe by construction is the automatic update: it runs inside the gap between the server process exiting and being started again.

## Removing a mod

The plugin folder is copied to `BepInEx\.bakaloader-removed\{Author-ModName}\{stamp}\plugin\` and then deleted.

New in 1.0.6, the patcher half goes with it. A mod can ship a folder in `BepInEx\patchers` as well as one in `plugins`, and the removal looks for a patchers folder carrying the same name as the mod's folder. If one is there it is copied to `BepInEx\.bakaloader-removed\{Author-ModName}\{stamp}\patcher\{folder}\` and then deleted, so the removal leaves nothing behind that still loads. For a mod that is only a patcher, with no folder in `plugins` at all, that patcher folder is the one the backup path is named after and the only thing removed.

Only the named folder inside `patchers` is ever deleted. `patchers` itself is never deleted or moved, and that matters more than it sounds: on a server with a separate install it is a junction pointing at the base install rather than a folder of its own, so deleting it would reach through to the shared files. See [Multiple servers](Multiple-servers).

Config matching for the optional delete is a name heuristic. Both the config file name and the mod name are reduced to lowercase letters and digits, and a config matches if its reduced name contains the reduced mod name. That covers `Therzie.Warfare.cfg`, `com.therzie.warfare.cfg` and `warfare.cfg` for a mod named Warfare. A config named after something unrelated will not be found, and you can always delete it yourself in [Configs](Configs-(Runes)).

If deleting one config file fails, it is logged and skipped. The rest still go.

New in 1.0.3, the remove dialog also lists the installed mods that depend on the one you are removing, read from the `dependencies` field in each installed mod's `manifest.json`. It walks the chain, so a mod that depends on a mod that depends on the target is listed too, and a visited set keeps a dependency cycle or a shared core mod from looping. The list comes back ordered so that, if you choose to remove them, the dependents go before the mod they need and none is left orphaned partway through. It is off by default and it is entirely local: no Thunderstore call, only the manifests already on disk.

## The required mods check

Three third party mods used to be needed for the player actions: `AviiNL-RCON`, `JereKuusela-Server_devcommands` and `JereKuusela-Rcon_Commands`.

BakaLoader now ships its own plugin, the Commander, which does all of that natively. So the check short circuits: if `BakaLoaderCommander` is installed, nothing is reported missing and the banner never appears.

If it is not, each of the three is checked for a folder that exists and holds at least one top level `.dll`. Anything missing gets listed on the Players screen with what it is needed for, and `Install missing mods` fetches them.

## A note on backup folders

`.bakaloader-mod-backups` and `.bakaloader-removed` both sit beside `plugins`, not inside it, so BepInEx never tries to load them and the scanner never lists them. Nothing prunes them. If you have updated a lot of large mods, that folder is worth looking at.

## Questions people ask

**Can I make it scan a different folder?** No. It is always `BepInEx\plugins`, plus the `patchers` folder beside it, under the profile's server executable. Point the profile at a different server to scan a different set.

**Does it install dependencies?** No. `manifest.json` has a `dependencies` list and BakaLoader reads the file. As of 1.0.3 it uses that list in exactly one place, to warn you which installed mods depend on a mod you are about to remove, but it still does not install dependencies for you. Paste each mod's link yourself.

**Why is the first scan slow?** It is fetching the whole community index. The next one inside 15 minutes is instant.

**Can I pin a mod to an old version?** Paste a versioned link, like `.../p/Author/ModName/v/1.4.6/`. It installs exactly that. It will still show as having an update available afterwards, because a newer one exists.

**Does it touch BepInEx itself?** Only if you update the BepInEx pack like any other mod. It is a Thunderstore package in the plugins folder like the rest.
