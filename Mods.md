# Mods

Keeping mods current is the worst part of running a modded server. The Mods screen reads the server's own BepInEx plugins folder, and from 1.0.6 the patchers folder beside it, checks each mod against Thunderstore, and tells you which ones have a newer version. You can update one, update all, or paste a Thunderstore link to install something new.

Nothing here loads while the server is running. BepInEx reads the plugins folder once, at launch, so every change on this page takes effect at the next server start.

![The Mods screen](images/screen-mods.png)

## The toolbar

`Add from Thunderstore` opens a box for a link. See [Installing from a link](#installing-from-a-link).

`Scan Thunderstore` reads the plugins folder and checks every mod against the community index.
While a scan is out the button reads `Scanning…` and cannot be pressed, and a press that
arrives another way while one is already running says `A scan is already running. Wait for it
to finish, then press Scan again.` rather than doing nothing at all. New in 1.2.6: the button
was greyed out for the length of a scan but went on reading `Scan Thunderstore`, which is
exactly what a broken button looks like.

`Mod folder`, in the Mods header, opens the realm's BepInEx plugins folder in Explorer, so you can look at what is installed or drop a file in by hand. It follows the realm you are looking at. It is greyed out until BepInEx is installed, because until then there is no plugins folder to open, and the tooltip says so. It only opens the folder; nothing is scanned or changed. New in 1.2.10.

`Refresh`, next to Scan, reads the plugins folder again from disk and reuses the Thunderstore listing BakaLoader already holds, so no site is asked unless that listing is more than fifteen minutes old. A Save Config that changes the Server Executable does the same by itself, so the table shows the new install's mods without a restart. New in 1.2.11.

`Update all (2)` updates every mod with a newer version. The number in the button is how many.

`Follow a Gale profile`, the box under the BepInEx row, keeps this server's mods in step with a Gale profile: paste the profile's code, review what it would add or update, and approve it. Nothing is installed without your say and nothing is removed. See [Gale profiles](Gale-profiles).

With `Also check Hexium` on, both buttons say what they actually do instead: `Scan mod sites` and `Add from link`, because with that switch on they reach both sites and not only Thunderstore. With it off they read as above, and the second site's name appears nowhere on this screen.

## The line under the heading

The line under the title says how many mods are loaded and when the version list was last read:

> `63 loaded · Thunderstore index checked 21:38`

With the second site on it names both: `63 loaded · Thunderstore and Hexium checked 21:38`. Before anything has been read it says `63 loaded · Thunderstore index not read yet`, or, with no scan at all yet, `Thunderstore index · not yet scanned`.

**The time is when the list was actually read, not when you pressed the button.** Those used to be the same thing and from 1.1.2 they are not, because a press inside the cooldown below reuses the list the previous press just fetched. Showing the press time would be the same lie that made the 1.1.2 bug so hard to see.

Hover the line and it says which of Thunderstore's two addresses answered: `via listing index` for the fresh one, `via full listing` for the fallback. See [Where the version list comes from](#where-the-version-list-comes-from).

## The BepInEx row

Above the table there is a row for BepInEx itself, the loader every mod on this screen runs under. It says whether it is installed, which version you have, and whether BakaLoader is keeping it current. New in 1.2.0.

It is the same row on every server, because it is the same BepInEx: servers set up from one install share one copy of it through links on disk. With it missing, the empty state below stops saying you have no mods and says you have no mod loader yet, which is the thing actually standing between you and a mod.

Nothing on that row writes to your loader on its own until you have answered one question with a yes. BakaLoader puts the question the first time you press Start, and it also stands on the condition bar on the Dashboard until it is answered, so a host who never presses Start still meets it. Escape is not an answer to it. Until you have answered, the switch in Upkeep reads off and an install BakaLoader put in reads `Yours to update` rather than `Looked after`.

The whole of it, including the Upkeep switch that governs it and what to do when the condition bar says BepInEx did not load, is on [BepInEx](BepInEx).

## Searching the table

New in 1.1.0, there is a box in the page header, straight after the `63 loaded · Thunderstore index checked 21:38` line. It narrows the rows on screen.

![Searching the mod table](images/mods-search.png)

Type and the table narrows as you go. Beside the box it says `showing 2 of 10`, and that count is only there while something is typed. `Escape` empties the box. Pressing `/` anywhere on the Mods screen puts the cursor in it and selects whatever is already there, so a second search is one key and then typing.

What you type is cut at the spaces, and a row is kept only when every piece is somewhere in that row's own text, capitals ignored. So `jere world` finds JereKuusela's WorldEditCommands whichever order you type the two words in, and a single word behaves the way anyone would expect.

A row is searched on everything it shows. The mod name, the author, the full `Author-ModName`, the folder it sits in under `plugins` or `patchers`, the installed version, the Thunderstore version, the Hexium version where there is one, and every tag and pill the row can carry: `patcher`, `Hexium`, `Bundled`, `held`, `Update`, `Current`, and the `Yes` in the Possibly outdated column. So typing `update` leaves you the mods with one waiting, and typing `patcher` leaves you the patchers.

When nothing matches, the table says so rather than going blank:

> **No mod matches that search**
>
> Nothing in this server's mod list carries every word that was typed. Clear the box to see all 10 again.

with a `Clear the search` button under it. The old "No mods installed" state is untouched and still shows when the folder really is empty.

### What the search does not reach

The filter is applied in exactly one place, the drawing of the table body. Everything else reads the whole list: the `63 loaded` count in the header, the number in `Update all`, the mods badge in the sidebar, the waiting updates pill, the [condition bar](The-condition-bar) row, and every unattended path. The BepInEx row is outside the table altogether, so it is never hidden by a search.

`Update all` is the one place a search could mislead you, so the app says so out loud. `Update all (2)` still updates every mod with an update, not only the rows you can see, and while a search is on the button carries a hover line saying exactly that: "updates every mod with an update, not only the ones shown". To update one mod and no others, use its row menu.

What you typed is held in the app rather than in the box, so a scan, an update or anything else that redraws the table leaves the search where it was. It is emptied when you switch to another server profile, since the last realm's search is not this one's.

## The table

Five columns. The first four sort by clicking the header, again to reverse, and a third time to go back to the table's own order.

They keep working for as long as the window is open. Before 1.2.1 all four stopped the first time you switched to another server, with the header still highlighting under the pointer and the rows not moving, and only closing and reopening BakaLoader brought them back. That was issue 14, and the eight headers on [Players](Players-(Vikings)) had it too.

**Name** is the mod name in bold with the author under it, both read from the folder name in `BepInEx\plugins`, or in `BepInEx\patchers` for a patcher mod. See [Patcher mods](#patcher-mods).

**Installed** is the version from that mod's `manifest.json`, or `unknown` if it has no manifest.

**Latest** is the newest version on Thunderstore, or `-` if the mod could not be matched to a package. From 1.1.0 it can also carry a small mark, which is the second mod site saying it holds something else. See [Mods from the second site](#mods-from-the-second-site).

**Status** is `Update` in amber when a newer version exists, `Current` in green, `held` in amber on a copy installed from the second mod site that something has since moved past (new in 1.1.0), `not listed` when a version list did come back and this package was not in it (new in 1.1.2), or `Not checked` in grey on every row at once when the scan never reached Thunderstore (new in 1.2.4). While an update is running this cell shows that mod's own progress instead: `Queued`, then `Updating`, then a green `✓ 1.9.5 → 1.9.7` when it lands or `Failed:` with the reason. The fresh scan that follows the run puts the plain pill back.

`not listed` is its own answer on purpose. A row whose newest version nobody knows is not up to date and must not claim to be, so it reads `not listed` rather than `Current`, hovering the Latest column says `not listed on Thunderstore right now`, and no update is offered. Nothing is removed and nothing is rolled back; the next scan that finds the package clears the note. A list that never came back at all, or one that has been sitting unread long enough to be out of date, is a different thing, and the row says nothing rather than something wrong.

`Not checked` is the whole-table version of the same rule, new in 1.2.4. When a scan reads your BepInEx folder and then cannot reach Thunderstore, the table is still your own install and it stays: every row keeps its name, its installed version and its menu, the Latest column has nothing in it, and Status reads `Not checked` rather than `Current`. The line under the title says `Thunderstore index not read yet`, a toast says the site was not read, and the [Saga log](Log-(Saga)) carries the whole reason: which kind of failure it was, and how long the site will be left alone before BakaLoader asks again. A `newer on Hexium` mark can still appear on a row while this is showing, because that answer comes from the other site and does not depend on Thunderstore at all. Up to 1.2.3 a scan like this emptied the table instead.

**Possibly outdated** reads `Yes` when this mod's newest Thunderstore version came out before Valheim was last updated, and is blank the rest of the time. It is a hint, not proof, and [Possibly outdated](#possibly-outdated) below explains exactly what it means and does not mean. The column folds away when the window is narrower than 1100 pixels, since it is the least important one.

Right click a row for the row menu. Four entries are always in it: `Update mod`, `Check this mod now`, `Open Thunderstore page` and `Remove mod…`. With the second mod site turned on, a row can carry up to three more. See [Mods from the second site](#mods-from-the-second-site).

![The mod row menu](images/mod-menu.png)

`Update mod` is new in 1.0.3. It updates just that one mod, the same way `Update all` does, with the one row moving through `Queued`, `Updating` and then done or failed in place. It is greyed with "This mod is already up to date." when the row has nothing newer to fetch, so it only offers the action when there is one to take. It is greyed on a mod installed from the second site as well, with "This copy came from Hexium, so Thunderstore updates are not applied to it."

![The row menu on a mod that is already current](images/mod-menu-current.png)

`Check this mod now` is new in 1.1.2. It asks Thunderstore about that one package directly, at the package's own address, which is the same answer the package page shows rather than anything out of a list. It updates that one row and downloads nothing. What it says back is one of:

- `1.9.7 is the newest on Thunderstore`
- `you have the newest`
- `Warfare is not listed on Thunderstore right now`
- `Thunderstore has 1.9.7 · this copy came from Hexium, so BakaLoader leaves it where it is`
- `Thunderstore did not answer. Try again in a little while.`

One question per click, and the same mod cannot be asked about twice inside ten seconds: press it again inside that and it says `that one was just checked; give it a moment`. The entry is greyed on a plugin that ships inside BakaLoader and on a folder whose name is not a Thunderstore package, both with the reason in the tooltip.

`Open Thunderstore page` is new in 1.0.1. It opens that mod's own page in your browser. The scan is what pairs a plugin folder with a page, so a hand dropped plugin or one that is not on Thunderstore has none, and the entry is greyed with the hint "Not on Thunderstore" rather than opening nothing.

![The row menu for a mod that is not on Thunderstore](images/mod-menu-unmatched.png)

## Patcher mods

Most mods are plugins. The DLL sits in `BepInEx\plugins` and BepInEx loads it once the game's own code is already in memory. A patcher mod is the other kind. Its DLL sits in `BepInEx\patchers` and loads earlier, before the game code does, which is the only way some mods can do what they do.

New in 1.0.6, the scan reads that folder as well, so patcher mods show up in the table instead of being invisible.

A mod that ships both halves, a plugin and a patcher, is still one row. The two folders are paired by name and the single row carries both, rather than the mod appearing twice.

A mod that is only a patcher gets its own row, with a small `patcher` tag after the author, so you can tell the two kinds apart at a glance.

![A patcher mod in the table, with its row menu open](images/mod-patcher-row.png)

Installed and Latest still fill in for a patcher row when the folder name matches a Thunderstore package, so you can see when a newer version exists. What the row menu does not offer is the update itself. `Update mod` is always greyed on a patcher-only row, with the tip "Patcher mods are not updated here.", because the update path replaces a folder in `plugins` and a patcher-only mod has nothing there. `Open Thunderstore page` and `Remove mod…` both work exactly as they do on any other row. The `Possibly outdated` column stays blank on these rows for the same reason.

Two folders in `patchers` are never listed and cannot be removed here: `denikson-BepInExPack_Valheim`, which is BepInEx itself, and `ValheimModding-HookGenPatcher`, which regenerates the MMHOOK assemblies at every launch. Removing either would break the framework, and it would break it for every server at once, because `patchers` is shared between your servers. See [Multiple servers](Multiple-servers).

New in 1.2.0, `denikson-BepInExPack_Valheim` is left out of the table in `plugins` as well. A BepInEx pack unpacked there is the loader in the wrong place and loads nothing, so the BepInEx row above the table names that folder and offers to remove it, rather than the table carrying a mod row that would offer to update a folder nothing reads. See [BepInEx](BepInEx).

## Possibly outdated

The `Possibly outdated` column is a nudge to look, never a verdict. It reads `Yes` for a mod when the newest version on its Thunderstore page was published before the last time Valheim itself updated. The reasoning is plain: a mod that has not had a release since the game changed may not account for the current game version yet.

It is a hint and only a hint, for two honest reasons. Right after a Valheim update almost every mod reads `Yes`, because no author has had time to publish since the patch, and most of those mods are completely fine. And a mod can keep working across a game update with no new release at all, so `Yes` does not mean broken, and blank does not mean safe.

The column stays blank, never `Yes`, whenever it cannot tell. A mod that is not on Thunderstore has no release date to read. And if BakaLoader cannot read when this server's Valheim was last updated, which happens with a hand copied install that has no Steam manifest, the whole column is blank and the header says so when you hover it.

So treat a `Yes` as a shortlist of mods worth a look after a game update, then go and check them on their pages. The column updates nothing on its own and never stands between you and starting the server.

## Mods from the second site

New in 1.1.0, BakaLoader can also check Hexium, a second mod site, if you turn on `Also check Hexium` in the Upkeep card on the [Dashboard](Dashboard-(Hearth)). It is off on a fresh install and off after an upgrade, and while it is off nothing on this screen changes and no request is made. [Hexium](Hexium) is the whole story: what the switch says, what installing from there involves, and what BakaLoader can and cannot tell you about who published a file. This section is only what the table looks like once it is on.

With the switch on, a scan checks Hexium after Thunderstore, never instead of it, and a row can pick up one mark beside the number in the Latest column. One at most, never two.

`newer on Hexium 1.67.0` in blue means Hexium holds a version higher than both what is installed and what Thunderstore has, so the mark only ever appears when the other site really is ahead. `newer on Thunderstore` in amber means Thunderstore has moved past a copy you took from Hexium.

Both marks are pressable, and pressing one opens the same offer the row menu carries. Both offers ask before a byte is fetched.

A mod BakaLoader installed from Hexium carries a small `Hexium` chip after the author. Its Status pill reads `held` in amber, rather than `Current`, once either site has moved past it. Held is the honest word: something newer exists out there and BakaLoader is deliberately not taking it. A Hexium copy nothing has moved past is genuinely current and reads that way.

The chip is on the row because that row sits out everything automatic. A copy installed from Hexium is not in `Update all`, not in the waiting updates count, and not touched by the scheduled restart or the empty server restart. Nothing replaces it on its own. Going back to the Thunderstore build is offered from the row menu as its own deliberate action, and it asks first.

## Where the version list comes from

New in 1.1.2, and it is here because of a real report: a host watched XPortalNetworks put out three releases in one afternoon, the mod's own page showed each one within minutes, and BakaLoader went on reporting the older version for hours. `Scan Thunderstore` changed nothing, and deleting the mod and adding it again from the same link installed the old version right back.

Two things were behind it and they stacked. Thunderstore's full package listing, the one BakaLoader read, is not the live site: it is a snapshot the site rebuilds on a timer and then serves from a cache, so it can sit hours behind what a package page shows. On top of that BakaLoader held its own copy of that snapshot for fifteen minutes, and a press of `Scan` inside those fifteen minutes read the copy rather than asking again. So you could press Scan, watch it finish, and be no closer to the truth.

**BakaLoader reads Thunderstore's listing index now.** That address hands back a short list of files, each one named after a hash of what is inside it, so a file that changed is a different name and a stale one is not something the site can serve. It is rebuilt far more often than the full listing and catches up with the package pages in minutes rather than hours. The old full listing is still there as the fallback for when the new path or any of its pieces does not answer, and the line under the heading says which one answered when you hover it.

Only Thunderstore's own domain is ever contacted. Every address in that list is checked before anything is fetched from it, and anything that comes back from anywhere else is dropped unread.

**`Scan` really scans.** The button asks the site again rather than reading whatever BakaLoader was holding. With `Also check Hexium` on, that site is asked again as well; with it off nothing is sent there, the same as before.

Pressing it twice in a row is still one trip out to each site. A second press inside a minute reuses what the first one just read, because there is nothing newer to find in the time it takes to click twice. Ordinary background checks read a held list for fifteen minutes; the button is what walks past that window.

From 1.2.5 the button, and `Try again` on the failed panel, are the only things that do. Walking into the Mods screen, switching realm, and the re-scan that follows an install, an update or a removal all read the list BakaLoader is holding, so a machine that cannot reach the site is not sent back out to it just because you opened a screen.

**Adding from a link asks Thunderstore too.** A link with no version on it asks the package's own address for the newest build before it falls back to any list. That is the part that made the original report so confusing: removing a mod and adding it again looked like the most thorough thing you could do, and it quietly put the old version back. A link that names a version is fetched exactly as named, with no lookup at all, which is why pasting a versioned link worked all along and still does.

## Before the first scan

The table shows "Mods have not been scanned", with the reason "A scan reads this server's BepInEx folder and checks Thunderstore for newer versions." and a `Scan Thunderstore` button. Scanning shows "Scanning Thunderstore". A scan that finds nothing shows "No mods installed" with "Nothing was found in this server's BepInEx plugins folder. Check the server path in Settings, or add a mod from Thunderstore."

With no BepInEx installed, none of those is the true answer, so from 1.2.0 the screen says the true one instead:

> **No mod loader yet**
>
> BepInEx is not installed on this server, so nothing here would load. Put it in first, then add mods.

with an `Install BepInEx` button under it. See [BepInEx](BepInEx).

![The Mods screen with nothing installed](images/empty-mods.png)

## When Thunderstore does not answer

From 1.2.3 a scan that could not reach the site says so, instead of leaving the screen on the panel that means nothing has been scanned yet. It offers `Try again` and `Test the connection`, which opens the Connection card's connection test on the [Dashboard](Dashboard-(Hearth)).

A scan gives up after a minute, and a failed read is remembered: the next check waits 30 seconds, then a minute, then two, five, ten and fifteen, rather than every installed mod paying for its own stalled trip to the site. Pressing `Scan Thunderstore`, or `Try again` on the failed panel, clears that wait and tries again straight away. On a machine that cannot reach thunderstore.io through .NET at all, this is the difference between a scan that costs seconds and one that ran for ninety minutes and found nothing. See [Troubleshooting](Troubleshooting).

Nothing else clears it. Until 1.2.5 opening the Mods screen or switching realm inside that wait asked the site again, which is exactly what the wait exists to prevent. Now those keep the rows you already have, mark the Status column `Not checked`, and say how long is left before the site is asked again.

## Updating

`Update all (2)` asks first. The dialog is titled `Update 2 mods` and lists each one as `Therzie-Warfare  1.9.5 → 1.9.7`. If the server is running it adds:

> The server is RUNNING. Updating does NOT stop or restart it. New versions only load after a restart, and locked files may fail to update. Stopping the server first is recommended.

That warning is honest. BakaLoader will not stop your server behind your back, and a DLL the running server has open cannot be replaced.

While the run goes, a bar appears above the table with the mod it is on and the count, like `Updating Therzie-Warfare (1 of 2)`, and each row moves through `Queued`, then `Updating`, then a green `✓ 1.9.5 → 1.9.7` when it lands. When the run ends the bar clears and a fresh scan redraws the resting table.

![Updating all mods, with the progress bar and the per mod status](images/mod-update-progress.png)

A mod that fails says so in its own row, with the reason, and the others carry on. Nothing about one mod failing stops the rest.

![One mod done, one failed](images/mod-update-failed.png)

To update a single mod, right click it and pick `Update mod`. It runs the same way, with that one row moving through the same states, and it is greyed when the mod is already current.

Per mod, an update downloads the package to a temp folder, counts the bytes that arrived against the size Thunderstore published for that version, copies the current mod folder to `BepInEx\.bakaloader-mod-backups\{Author-ModName}\{stamp}\`, empties the live folder and copies the new files in. If anything throws part way through it puts the backup back and logs "Restored previous version of {mod}." If even that fails, the error names the folder your old files are still sitting in.

The size check is new in 1.2.6. Neither the install path nor the update path was held to anything at all, while the Hexium path in the same file had always been held to the size that site lists and the BepInEx installer to the size and the digest. A package damaged in transit raised no exception when it was unpacked, so your working mod was backed up, cleared, and replaced by a file BepInEx would fail to load, with nothing anywhere saying why. Now the bytes are counted first and a download that does not match leaves the folder exactly as it was.

Where the size comes from is worth knowing, because it is the difference between a check that runs and a check that cannot. Thunderstore publishes a per version size on its community listing and not on the package page, and the package page is the address BakaLoader asks first, because it is never behind. So the page says which version, and the listing is then asked what that version weighs. The answer is only used when the listing's newest version is the very version the page named: a size belongs to one archive, and a size from a different build would turn every install into a failed check. When the listing is behind, or could not be read, or carries no size, the install goes ahead and the log says what came down was checked against nothing. A link that names its own version is fetched as named, and neither address publishes a size for anything but the newest build, so that one is unheld too.

The download itself carries three clocks, like every other download in the app: a wait for the headers, a wait for the whole body, and a window with nothing arriving in it. Before 1.2.6 a site that answered its headers and then stopped sending held this step for good, and on the mod step of a scheduled restart that meant the world stayed down. See [Troubleshooting](Troubleshooting).

Config files are not touched. They live in `BepInEx\config`, and nothing in the update path goes near that folder.

## Installing from a link

`Add from Thunderstore` opens a single field. The body says: "Paste any Thunderstore link. The mod's page, its versions page, a direct download link, or a ror2mm:// mod-manager link. If the link has no version, the latest release is installed."

All of these work:

```
https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/
https://thunderstore.io/c/valheim/p/denikson/BepInExPack_Valheim/v/5.4.2333/
https://old.thunderstore.io/package/bbepis/BepInExPack/
https://thunderstore.io/package/download/denikson/BepInExPack_Valheim/5.4.2333/
ror2mm://v1/install/thunderstore.io/denikson/BepInExPack_Valheim/5.4.2333/
```

A link without a version installs the latest. A link with one installs exactly that version.

New in 1.1.0, with `Also check Hexium` turned on, a `hexium.gg` mod page address works in this same box, and the dialog body says so. It never installs straight from the paste. BakaLoader looks the package up, shows you what the download would be, and asks. With the switch off the paste is turned down, and the toast tells you where the switch is. See [Hexium](Hexium).

A failed install now says which part of the work failed. The reason used to be whatever exception came out plus a hint pointing at the mod's Versions page, and that hint was added to every failure from the download onward: a package whose bytes did not all arrive handed you ".NET's End of Central Directory record could not be found" and then sent you to a page that had nothing to tell you. The hint is only added for a failure that happened while the version was being asked for, which is the only case it is true of. An archive that would not unpack says so and suggests trying again, and the raw exception goes to the log where it belongs.

Bad links get a specific message rather than a generic failure. "Paste a Thunderstore link first." for an empty box, "That doesn't look like a link (missing https:// or ror2mm://).", "Not a thunderstore.io link.", "Download links need owner, mod name, and version, for example /package/download/denikson/BepInExPack_Valheim/5.4.2333/." and a few more in the same shape.

New in 1.2.0, a paste with no BepInEx installed is no longer simply refused. Once you have answered yes to BakaLoader looking after BepInEx, it fetches the loader first, shows you how far along it is, and then carries on and installs the mod you pasted, so you do not paste the link a second time. Before you have answered, and after a no, it asks first, in a dialog that shows the address it would fetch from so you can change it, and only then continues. Paste the loader's own Thunderstore link while BepInEx is yours to keep and it is installed as the loader rather than added as a mod, and the toast says so; paste it while BakaLoader is looking after BepInEx and nothing is fetched, because there is nothing there for you to put in by hand, and a notice says where the switch is instead. See [BepInEx](BepInEx).

**Dependencies are not installed for you.** If a mod needs another mod, paste that one's link too. There is no dependency resolver.

## Removing a mod

Right click the row, `Remove mod…`.

**The server has to be stopped.** From 1.2.6 a removal is refused while a server on this
install is up, and the confirm opens with its button off and the reason on it, naming the
realm to stop: Windows will not let a plugin that is loaded be deleted, so the folder comes
half away and the install is left in a state nobody asked for. Before this it was a warning
you could walk straight past.

It is the install that matters, not the window. Realms get their own isolated install unless
you tell the wizard otherwise, so a realm running on a different install holds none of these
plugins open and does not block the removal: leave one world up all evening and you can still
take a mod off another realm. Two realms pointed at one install do block each other, because
it is one folder however many realms name it. The page asks the host side which realm, if any,
is holding the folder, so the button you see and the answer you get on pressing it are the
same answer.

One kind of mod is the exception, and it is worth knowing why. An isolated install copies its
`plugins` folder, which makes it that realm's own, but it links its `patchers` folder to the
install it was made from, which makes that one shared. So a mod that has a part under
`patchers` is refused while any realm on the linked install is up, even a realm you are not
looking at, because the folder the removal would delete from is the folder that realm has
loaded. A mod with no patcher part is never held up by another realm.

![Removing a mod](images/modal-remove-mod.png)

The dialog says "The plugin folder is backed up to BepInEx\.bakaloader-removed, then removed." If it found config files whose names look like this mod's, it offers a checkbox, ticked, listing them: "Also delete 2 config files:" with the names underneath. Untick it to keep them. If it found none it says so.

New in 1.0.6, a removal takes both halves of the mod. If `BepInEx\patchers` holds a folder with the same name as the one being removed, it is backed up next to the plugin folder and deleted with it. The dialog line only names the plugin folder, so this is worth knowing on its own: before 1.0.6, removing a mod that had a patcher part left that part behind, and it kept loading at every start. Only the named folder inside `patchers` is ever touched, never `patchers` itself. See [How mods are matched and updated](Mods-matching-and-updates) for the exact backup path.

Config matching is a heuristic. Both the file name and the mod name are reduced to lowercase letters and digits, and it matches if the file name contains the mod name. That catches `Therzie.Warfare.cfg`, `com.therzie.warfare.cfg` and plain `warfare.cfg`. It will not catch a config named after something else entirely.

New in 1.0.3: if other installed mods list this one as a dependency, the dialog names them under "These installed mods depend on {mod} and may stop working:" with a checkbox, "Also remove these N mods", off by default. Leave it unticked and only this mod goes. Tick it and BakaLoader removes the dependents first, in an order that never leaves one of them orphaned midway, then the mod itself, each with its own backup kept.

![Removing a mod that others depend on](images/modal-remove-dependents.png)

That list is read from the mods you already have installed, from the `dependencies` each one records in its own `manifest.json`, and it follows the chain, so a mod two steps down the line is caught too. It is never a Thunderstore lookup, so it only ever names mods that are actually on this server. A mod nothing depends on shows no such list.

BakaLoader will not remove its own bundled plugins, or the two protected patchers, here: "This plugin is managed by BakaLoader and cannot be removed here."

## Missing required mods

Some player actions need a mod on the server. If BakaLoader's own Commander plugin is installed, everything works and you never see this. If it is not, and the third party mods that do the same job are also missing, a banner appears on the [Players](Players-(Vikings)) screen:

> Some actions are unavailable because the server is missing required mods

with a line per mod and an `Install missing mods` button. That button downloads and installs them, and the note beside it says "fetched from Thunderstore · loads on the next server start". Installing a brand new plugin folder is safe while the server runs, because nothing has that folder open yet.

## The mod updates notice

When a scan finds updates, a notice sits above the page:

> Mod updates. 2 mods have newer versions on Thunderstore. New versions load the next time the server starts.

with a `Review in Mods` button. It stays until you deal with it or dismiss it.

New in 1.1.0, a dismissal sticks. It is remembered against the number of waiting updates, so the notice no longer comes back on the next redraw of the screen, which it used to do on every letter typed into the mod search. A mod that picks up an update afterwards changes the count and raises the notice again, and taking the updates forgets the dismissal altogether.

![The mod updates notice](images/bar-mod-updates.png)

## Updating on a schedule

Turn on `Update mods at scheduled restarts`, in the Upkeep card on the [Dashboard](Dashboard-(Hearth)), and BakaLoader will do it without you. Waiting updates are installed during a scheduled restart. Separately, it waits until the server has been running with nobody on it for 10 minutes, re-checks every 10 minutes after that, and if there are any it restarts the server with the reason "empty" and applies them.

That path is the safe one by construction. The mod files are replaced after the server process has exited and before it is started again, so nothing is ever swapped under a running server.

A mod installed from the second site is never in that path. It is not counted as having an update at all, so the scheduled restart and the empty server restart both walk straight past it. See [Mods from the second site](#mods-from-the-second-site).

The loader is not part of this switch. New in 1.2.0, the step that moves BepInEx runs inside every restart that has a window, scheduled, manual, empty server or crash recovery, whether or not this switch is on and whether or not any mod update is waiting. What decides it is your answer to the BepInEx question, and nothing is written there while another server on the same install is up. See [BepInEx](BepInEx).

## A worked example

Someone links you a mod on Discord: `https://thunderstore.io/c/valheim/p/Azumatt/AzuExtendedPlayerInventory/`.

Stop the server. Open Mods, press `Add from Thunderstore`, paste the link, press `Install`. The toast reads "Installed Azumatt-AzuExtendedPlayerInventory 1.4.6" and the log records it.

Press `Scan Thunderstore`. The new mod appears in the table with `Current` in the Status column.

Start the server. Open [Configs](Configs-(Runes)) and the mod's `.cfg` file is now in the list, because it wrote one on first load. Edit it, save, restart.

## Questions people ask

**Do I have to stop the server to update mods?** Not to press the button, but yes for it to work reliably. A DLL the running server has open cannot be replaced, and nothing loads until the next start anyway.

**Why do so many mods say "possibly outdated"?** Usually because Valheim updated recently and their authors have not published a new release yet. The column reads `Yes` for any mod whose newest Thunderstore version predates the last game update, so right after a patch it can flag most of your list even though most of those mods are fine. It is a hint to go and check, not a sign anything is broken. See [Possibly outdated](#possibly-outdated).

**Can I update one mod instead of all of them?** Yes. Right click the mod and pick `Update mod`. It is greyed when that mod is already current.

**A mod is installed but the list does not show it.** Almost always the folder shape. BakaLoader reads one level of folders inside `BepInEx\plugins`, so a loose `.dll` sitting directly in `plugins` is invisible to it. Put it in a folder.

**I removed a mod and it kept loading.** It had a patcher part. Before 1.0.6, removing a mod only took its folder in `BepInEx\plugins`, so a mod that also had a folder in `BepInEx\patchers`, like `Smoothbrain-StartupAccelerator`, left that half sitting there and it loaded at every start. From 1.0.6 both halves go together, and patcher mods are listed in the table so you can see they are there in the first place. See [Patcher mods](#patcher-mods).

**Why does a mod show `-` in the Latest column?** The scanner could not match it to a Thunderstore package. Usually a renamed folder, sometimes a mod that is not on Thunderstore at all. See [How mods are matched and updated](Mods-matching-and-updates).

**A mod just released and BakaLoader will not admit it.** Right click it and pick `Check this mod now`, which asks the package's own address rather than any list. If that still says you have the newest, the release really has not landed on Thunderstore's side yet. The wider fix for this is in [Where the version list comes from](#where-the-version-list-comes-from), and the old workaround, pasting the versioned link from the mod's Versions tab, still works and is still the fastest way to force one exact build.

**A row says `not listed` and I know the mod exists.** Thunderstore's version list came back without that package in it. Nothing was removed and nothing was rolled back. Press `Check this mod now` to ask about it directly, and the next scan that finds it clears the note.

**Will it update the mods my players run?** No. This is the server's plugins folder only. Your players update their own game.

**Where do the backups of replaced mods go?** `BepInEx\.bakaloader-mod-backups` for updates, `BepInEx\.bakaloader-removed` for removals. Both are siblings of `plugins`, so they are never scanned as plugins. Nothing prunes them, so clear them out yourself when the folder gets big.

## Next

[BepInEx](BepInEx) covers the loader row above the table: how it is installed and kept up to date, what is shared between servers on one install, and what to check when the condition bar says BepInEx did not load.

[How mods are matched and updated](Mods-matching-and-updates) covers the folder naming rules, the Thunderstore index and its cache, and what to do when a mod will not match.

[For mod authors](For-mod-authors) covers what a mod needs so BakaLoader can see it, update it and list its items.
