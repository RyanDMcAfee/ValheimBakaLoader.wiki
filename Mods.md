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

New in 1.2.16: when any row carries a `Needs` pill, an amber sentence beside the line counts them, for example `2 mods need something they do not have`. It is gone when nothing is missing. See [What a mod needs](#what-a-mod-needs).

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

Nine columns: a tick box, then Name, Author, Installed, Thunderstore latest, Installed on, Updated, Status and Possibly outdated. Every one from Name to Status sorts when you click its header. The tick box is new in 1.3.2, see [Switching many mods at once](#switching-many-mods-at-once).

**The table rests on Name, A to Z.** Click a header to sort by it, click again to reverse, and a third click puts the table back on Name, A to Z. Switching to another server puts it back there too. The version and date columns start with the newest at the top, because that is the end anyone looks at first. New in 1.2.15: the table used to rest in the order the folder scan happened to find the mods, which is no order at all to a person reading it (issue 20).

How each column orders on its first click: Name and Author A to Z; Installed and Thunderstore latest with the highest version first, read as numbers, so 1.2.10 comes after 1.2.9; Installed on and Updated with the newest first. An empty cell counts as the lowest value in all four of the version and date columns, so a missing version or a date nobody knows goes to the bottom on the first click and to the top on the second. Rows that tie stay in name order, A to Z. New in 1.3.3: an empty date used to sit at the bottom whichever way you sorted, so a mod with no Updated date, such as a copy from Hexium that Thunderstore does not list or a zip from this PC, could never be brought to the top (issue 34).

**Status** sorts by a fixed order, the same in every language: `Update`, `held`, `not listed`, `Not checked`, `local`, `Off`, `Current`, then `Bundled`. The rows that want something from you come first and the ones that are simply as they are come last, and the second click turns the list round. New in 1.3.3: the column used to look only at whether an update was waiting, so a table of `Current`, `not listed` and `local` rows did not move at all when you clicked it (issue 34).

The header you sorted by shows it: its name turns orange and carries a small arrow, ▲ for low to high and ▼ for high to low. A screen reader hears the same thing in words, for example `sorted by Author, descending`, and hears nothing once the table is back at rest. New in 1.3.3: that sentence used to be printed in the head as well, and appearing there pushed the search box and the buttons along and could wrap the head onto another line, so the table dropped as you clicked (issue 34). Nothing in the head moves now.

The headers keep working for as long as the window is open. Before 1.2.1 they stopped the first time you switched to another server, with the header still highlighting under the pointer and the rows not moving, and only closing and reopening BakaLoader brought them back. That was issue 14, and the eight headers on [Players](Players-(Vikings)) had it too.

**Name** is the mod name in bold, read from the folder name in `BepInEx\plugins`, or in `BepInEx\patchers` for a patcher mod. See [Patcher mods](#patcher-mods).

**Author** is the part of the folder name before the dash. New in 1.2.15 it is a column of its own, so you can sort by it; it used to sit in small print beside the name. The search still reads it.

**Installed** is the version from that mod's `manifest.json`, or `unknown` if it has no manifest. From 1.2.15 the number sits in a pill when BakaLoader knows which site the files came from: a grey outline for a Thunderstore install, and the blue of the Hexium chip for a copy from [Hexium](Hexium). Hover the pill and it says which. A folder you copied in by hand has no pill, because nothing recorded where it came from.

**Thunderstore latest** is the newest version on Thunderstore, or `-` if the mod could not be matched to a package. The header used to read `Latest`, which left a host with a Hexium copy wondering why the two numbers differed; it names its site now, and hovering it says that Installed can be a Hexium copy while this column is always Thunderstore's. From 1.1.0 it can also carry a small mark, which is the second mod site saying it holds something else. See [Mods from the second site](#mods-from-the-second-site).

**Installed on** is the day this mod's files were put on this server, from the note BakaLoader leaves in the folder when it installs a mod, or from the folder's own creation date when there is no note. **Updated** is the day the newest version on Thunderstore came out. Both read `YYYY-MM-DD` in your own time zone, hovering one shows the whole time, and a date nobody knows is a blank cell, which counts as the lowest date when you sort. New in 1.2.15.

**Status** is `Update` in amber when a newer version exists, `Current` in green, `Off` on a mod you have switched off (new in 1.2.15, see [Switching a mod off](#switching-a-mod-off)), `held` in amber on a copy installed from the second mod site that something has since moved past (new in 1.1.0), `not listed` when a version list did come back and this package was not in it (new in 1.1.2), or `Not checked` in grey on every row at once when the scan never reached Thunderstore (new in 1.2.4). While an update is running this cell shows that mod's own progress instead: `Queued`, then `Updating`, then a green `✓ 1.9.5 → 1.9.7` when it lands or `Failed:` with the reason. The fresh scan that follows the run puts the plain pill back.

New in 1.2.16, a second amber pill can sit beside the Status pill: `Needs Someone_CoreLib` when the mod's manifest asks for one mod this server does not give it, or `Needs 2 mods` when it is more than one. Hover it for the list, one line each, saying whether that mod is not installed, older than the version asked for, or installed but switched off. A folder you copied in by hand with no `manifest.json` never gets one, because nothing says what it needs. See [What a mod needs](#what-a-mod-needs).

`not listed` is its own answer on purpose. A row whose newest version nobody knows is not up to date and must not claim to be, so it reads `not listed` rather than `Current`, hovering the Thunderstore latest column says `not listed on Thunderstore right now`, and no update is offered. Nothing is removed and nothing is rolled back; the next scan that finds the package clears the note. A list that never came back at all, or one that has been sitting unread long enough to be out of date, is a different thing, and the row says nothing rather than something wrong.

`Not checked` is the whole-table version of the same rule, new in 1.2.4. When a scan reads your BepInEx folder and then cannot reach Thunderstore, the table is still your own install and it stays: every row keeps its name, its installed version and its menu, the Thunderstore latest column has nothing in it, and Status reads `Not checked` rather than `Current`. The line under the title says `Thunderstore index not read yet`, a toast says the site was not read, and the [Saga log](Log-(Saga)) carries the whole reason: which kind of failure it was, and how long the site will be left alone before BakaLoader asks again. A `newer on Hexium` mark can still appear on a row while this is showing, because that answer comes from the other site and does not depend on Thunderstore at all. Up to 1.2.3 a scan like this emptied the table instead.

**Possibly outdated** reads `Yes` when this mod's newest Thunderstore version came out before Valheim was last updated, and is blank the rest of the time. It is a hint, not proof, and [Possibly outdated](#possibly-outdated) below explains exactly what it means and does not mean. The column folds away when the window is narrower than 1100 pixels, since it is the least important one.

Right click a row for the row menu. These are always in it: `Update mod`, `Check this mod now`, `Open Thunderstore page`, `Switch off` (or `Switch on`), a `Configs` section, and `Remove mod…`. `Reinstall this version` is there too on any Thunderstore mod with a version, and from 1.2.16 `Install what it needs` on a row with a `Needs` pill. With the second mod site turned on, a row can carry up to three more. See [Mods from the second site](#mods-from-the-second-site).

The three that are new in 1.2.15 each have a section below: [Switching a mod off](#switching-a-mod-off), [Reinstall this version](#reinstall-this-version), and [The Configs section of the menu](#the-configs-section-of-the-menu).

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

A mod that is only a patcher gets its own row, with a small `patcher` tag after the name, so you can tell the two kinds apart at a glance.

![A patcher mod in the table, with its row menu open](images/mod-patcher-row.png)

Installed and Thunderstore latest still fill in for a patcher row when the folder name matches a Thunderstore package, so you can see when a newer version exists. What the row menu does not offer is the update itself. `Update mod` is always greyed on a patcher-only row, with the tip "Patcher mods are not updated here.", because the update path replaces a folder in `plugins` and a patcher-only mod has nothing there. `Open Thunderstore page` and `Remove mod…` both work exactly as they do on any other row. The `Possibly outdated` column stays blank on these rows for the same reason.

Two folders in `patchers` are never listed and cannot be removed here: `denikson-BepInExPack_Valheim`, which is BepInEx itself, and `ValheimModding-HookGenPatcher`, which regenerates the MMHOOK assemblies at every launch. Removing either would break the framework. On a realm made before 1.2.15 it would break it for every server at once, because that realm's `patchers` is still a link to the base install until BakaLoader first writes there. See [Multiple servers](Multiple-servers).

Since 1.2.15 a patcher package really does reach `patchers`. Before that, a package that shipped a `patchers` folder was unpacked whole into `plugins`, so its patcher sat a level too deep, in the wrong folder, and did nothing. See [Where a package's files go](#where-a-packages-files-go).

New in 1.2.0, `denikson-BepInExPack_Valheim` is left out of the table in `plugins` as well. A BepInEx pack unpacked there is the loader in the wrong place and loads nothing, so the BepInEx row above the table names that folder and offers to remove it, rather than the table carrying a mod row that would offer to update a folder nothing reads. See [BepInEx](BepInEx).

## Possibly outdated

The `Possibly outdated` column is a nudge to look, never a verdict. It reads `Yes` for a mod when the newest version on its Thunderstore page was published before the last time Valheim itself updated. The reasoning is plain: a mod that has not had a release since the game changed may not account for the current game version yet.

It is a hint and only a hint, for two honest reasons. Right after a Valheim update almost every mod reads `Yes`, because no author has had time to publish since the patch, and most of those mods are completely fine. And a mod can keep working across a game update with no new release at all, so `Yes` does not mean broken, and blank does not mean safe.

The column stays blank, never `Yes`, whenever it cannot tell. A mod that is not on Thunderstore has no release date to read. And if BakaLoader cannot read when this server's Valheim was last updated, which happens with a hand copied install that has no Steam manifest, the whole column is blank and the header says so when you hover it.

So treat a `Yes` as a shortlist of mods worth a look after a game update, then go and check them on their pages. The column updates nothing on its own and never stands between you and starting the server.

## Mods from the second site

New in 1.1.0, BakaLoader can also check Hexium, a second mod site, if you turn on `Also check Hexium` in the Upkeep card on the [Dashboard](Dashboard-(Hearth)). It is off on a fresh install and off after an upgrade, and while it is off nothing on this screen changes and no request is made. [Hexium](Hexium) is the whole story: what the switch says, what installing from there involves, and what BakaLoader can and cannot tell you about who published a file. This section is only what the table looks like once it is on.

With the switch on, a scan checks Hexium after Thunderstore, never instead of it, and a row can pick up one mark beside the number in the Thunderstore latest column. One at most, never two.

`newer on Hexium 1.67.0` in blue means Hexium holds a version higher than both what is installed and what Thunderstore has, so the mark only ever appears when the other site really is ahead. `newer on Thunderstore` in amber means Thunderstore has moved past a copy you took from Hexium.

Both marks are pressable, and pressing one opens the same offer the row menu carries. Both offers ask before a byte is fetched.

A mod BakaLoader installed from Hexium carries a small `Hexium` chip after its name, and its installed version sits in a blue pill. Its Status pill reads `held` in amber, rather than `Current`, once either site has moved past it. Held is the honest word: something newer exists out there and BakaLoader is deliberately not taking it. A Hexium copy nothing has moved past is genuinely current and reads that way.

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

Per mod, an update downloads the package to a temp folder, counts the bytes that arrived against the size Thunderstore published for that version, copies the mod's current folders to `BepInEx\.bakaloader-mod-backups\{Author-ModName}\{stamp}\`, empties them and puts the new files where [Where a package's files go](#where-a-packages-files-go) says they belong. If anything throws part way through it puts the backup back and logs "Restored previous version of {mod}." If even that fails, the error names the folder your old files are still sitting in.

The size check is new in 1.2.6. Neither the install path nor the update path was held to anything at all, while the Hexium path in the same file had always been held to the size that site lists and the BepInEx installer to the size and the digest. A package damaged in transit raised no exception when it was unpacked, so your working mod was backed up, cleared, and replaced by a file BepInEx would fail to load, with nothing anywhere saying why. Now the bytes are counted first and a download that does not match leaves the folder exactly as it was.

Where the size comes from is worth knowing, because it is the difference between a check that runs and a check that cannot. Thunderstore publishes a per version size on its community listing and not on the package page, and the package page is the address BakaLoader asks first, because it is never behind. So the page says which version, and the listing is then asked what that version weighs. The answer is only used when the listing's newest version is the very version the page named: a size belongs to one archive, and a size from a different build would turn every install into a failed check. When the listing is behind, or could not be read, or carries no size, the install goes ahead and the log says what came down was checked against nothing. A link that names its own version is fetched as named, and neither address publishes a size for anything but the newest build, so that one is unheld too.

The download itself carries three clocks, like every other download in the app: a wait for the headers, a wait for the whole body, and a window with nothing arriving in it. Before 1.2.6 a site that answered its headers and then stopped sending held this step for good, and on the mod step of a scheduled restart that meant the world stayed down. See [Troubleshooting](Troubleshooting).

Config files you already have are never touched. A package that ships its own config file gets it into `BepInEx\config` only when no file of that name is there yet, so the settings you changed are yours; see [Where a package's files go](#where-a-packages-files-go).

An update of a mod you switched off leaves it switched off. The new files arrive as `.dll.old`, the same as the old ones, so an update never turns a mod back on behind your back.

## Where a package's files go

New in 1.2.15, and it is how every install lands: a pasted link, an update, `Update all`, a Hexium install and the [Gale](Gale-profiles) follow.

**How to use it.** There is nothing to do. Install a mod and its files go where a mod manager such as r2modman or Gale would put them. A server you set up from BakaLoader and a player's Gale profile now hold the same files in the same folders.

**How it works.** Each file in the package is placed by the first folder in its path that names a BepInEx folder, capitals ignored. Whatever came before that folder, such as a `BepInEx` folder or a packer's own top folder, is dropped. `Author-ModName` below is the package's own name.

| The file's path in the package names | It lands in |
|---|---|
| `plugins` | `BepInEx\plugins\Author-ModName\` and the rest of its path |
| `patchers` | `BepInEx\patchers\Author-ModName\` and the rest of its path |
| `monomod` (or the file ends in `.mm.dll`) | `BepInEx\monomod\Author-ModName\` and the rest of its path |
| `core` | `BepInEx\core\Author-ModName\` and the rest of its path |
| `config` | `BepInEx\config\` and the rest of its path, with no package folder |
| none of these | `BepInEx\plugins\Author-ModName\`, by its file name alone |

So `plugins/Pets/RavenHeimPets.dll` lands as `plugins\JamesJonesTV-Pets\Pets\RavenHeimPets.dll`, `BepInEx/plugins/X.dll` as `plugins\Author-X\X.dll`, and `config/jamesjones.RavenHeimPets.cfg` as `config\jamesjones.RavenHeimPets.cfg`. The package's `manifest.json`, `icon.png`, `README.md` and `CHANGELOG.md` stay at the root of its plugins folder, which is where the table reads the version from.

Two rules sit on top of that table. **A config file that is already there is never written over**, whatever the package ships; a new one is written. And before the new files go in, the package's own folders under `plugins`, `patchers`, `monomod` and `core` are copied to `BepInEx\.bakaloader-mod-backups` and emptied, so an old layout is replaced rather than added to. If anything fails part way, every folder it touched is put back and only the config files this install wrote new are taken away. On an isolated realm `core` is a link to the base install, so a package that would write into `core` there is refused before anything moves, because writing through that link would reach every realm.

**Nested** is the name for the old layout. Up to 1.2.14 the whole package was unpacked as it came into `plugins\Author-ModName`, so a package that ships `plugins/X.dll` landed as `plugins\Author-ModName\plugins\X.dll`. BepInEx still finds a plugin buried like that, but a patcher or a config file in such a package never reached the folder it belongs in. BakaLoader counts a mod as nested when its folder holds a `plugins`, `patchers` or `BepInEx` folder of its own with a plugin file in it (a `.dll`, or a `.dll.old` on a mod that is switched off). A package that ships a `config` folder, or a folder of data with no plugin in it, is not nested. A nested mod is laid out the new way by its next update, or straight away by [Reinstall this version](#reinstall-this-version).

## Switching a mod off

New in 1.2.15 (issue 20).

**How to use it.** Stop the server, right click the mod and pick `Switch off`. The row dims and its Status reads `Off`. Pick `Switch on` from the same menu to bring it back; it loads at the next start. Both are greyed while the server is up, with the reason in the tooltip, because its files are loaded while it runs. A menu you opened while the server ran follows it: the moment the server has stopped, both come on where they stand, with no need to open the menu again, and a start greys them again just as fast. While the server is still stopping, the tooltip says it is waiting for that. New in 1.3.4.

**How it works.** It is the r2modman and Gale convention: every `.dll` in the mod's plugins folder, and in its patchers and monomod folders if it has them, is renamed to `.dll.old`, and BepInEx loads only files that end in `.dll`. Switching on renames them back. Nothing is deleted, the mod keeps its version, its folder and its row, and nothing under `BepInEx\config` is touched either way.

A switch is all or nothing. If a file that a rename would produce is already there, nothing is renamed and the toast names the two files. If a rename fails part way, the ones already done are put back. It is refused for BakaLoader's own plugins and the loader's own patchers, while a mod update is running, and for a realm you have switched away from. Each switch writes one line to the [Saga](Log-(Saga)) naming the folders and how many files it renamed.

A switched off mod stays off through an update and through `Reinstall this version`, and a [Gale profile](Gale-profiles) counts it as installed at its version, so the follow does not put it back in.

## Switching many mods at once

New in 1.3.2 (issue 33).

When a start breaks after you added a few mods, the quickest way to find the one to blame is to switch half of them off, start, and halve again. With sixty mods that used to be sixty right clicks each round. Now every row has a tick box at its left, and a bar above the table switches every ticked mod in one go.

**How to use it.** Stop the server and tick the rows you want. Hold Shift and click a second box to tick, or untick, every row between the two in the order the table shows them, so a sort by Author or by Installed on gives you a ready made half. The bar has five buttons:

- `Tick all shown` ticks every row the table is showing now.
- `Untick all` clears every tick, including any the search is hiding.
- `Tick the switched off` ticks every row on screen that is off, so you can put them all back in one go.
- `Switch off ticked` switches off every ticked mod that is on.
- `Switch on ticked` switches on every ticked mod that is off.

The bar counts what is ticked and what is shown. The two switch buttons are greyed while the server is up, with the reason in the tooltip, for the same reason the row menu's are, and they follow the server as it starts and stops. The three tick buttons and the boxes stay open while it runs, so you can get the next half ready before you stop it. A button with nothing to do is greyed, such as `Untick all` with nothing ticked.

Ticks stay put through a search, a sort and a scan. A tick on a row the search is hiding still counts, and the bar says how many are hidden. Before it switches a set that includes hidden rows, BakaLoader asks first and lists every mod it is about to switch, so nothing changes that you cannot see. Switching to another server clears the ticks, and a scan drops the tick of any mod that is no longer in the folder.

From the keyboard, Tab to a box and press Space to tick it, or Shift and Space for a range. Each box is labelled with its mod's name for a screen reader, and the count is read out when it changes.

**How it works.** The whole set goes to BakaLoader in one request and the folder is read once, not once per mod. Each mod is switched exactly as the row menu does it, all or nothing for that mod, so one locked file leaves only its own mod as it was and the rest are switched. That mod's Status reads `Failed` with the reason on hover until the next scan. A mod already the way you asked is passed over and counted as such. BakaLoader's own plugins and the loader's own patchers have no box. If the server comes up while a batch is running, the mods not yet reached are left alone. One scan follows a batch that moved anything, and one line goes to the [Saga](Log-(Saga)) naming what moved and what did not.

Switching a library off under a mod that needs it is allowed, because that is what halving is for. The row that needs it picks up a `Needs` pill on the scan that follows, so you can see what you broke. See [What a mod needs](#what-a-mod-needs).

On disk it is the same `.dll.old` rename as one switch, so a batch can be undone with one press of the other button while the ticks are still there.

## Reinstall this version

New in 1.2.15. On a Thunderstore mod, `Reinstall this version` installs the very version you have again, from Thunderstore, through the same road as a pasted link with that version in it. It is how you lay an old [nested](#where-a-packages-files-go) install out the new way without changing what version you run, and on a nested row the entry's tooltip says so: "Lays the files out the way a mod manager would". It needs the server stopped. It is not offered on a copy from Hexium or on a patcher-only row.

## The Configs section of the menu

New in 1.2.15. Above `Remove mod…` the row menu lists the config files that belong to that mod, one entry per file, with its folders in grey and the file name in bold. Click one and the [Configs](Configs-(Runes)) screen opens on that file. A mod with none says "No config files carry this mod's name".

A file belongs to a mod when its name, with capitals, the extension and every `_`, `-` and space taken out, contains the mod's name, its `author.name` pair or the name in its manifest; BepInEx names a config after the plugin's id, so `com.someModAuthor.ModName.ExtraSettings.cfg` carries the name inside it. A file whose first folder is named after the mod's own package folder belongs too. The list is asked for once per mod per scan, the first time you open that row's menu.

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

A link without a version installs the latest. A link with one installs exactly that version. Either way the files land the way a mod manager lays them out; see [Where a package's files go](#where-a-packages-files-go).

New in 1.1.0, with `Also check Hexium` turned on, a `hexium.gg` mod page address works in this same box, and the dialog body says so. It never installs straight from the paste. BakaLoader looks the package up, shows you what the download would be, and asks. With the switch off the paste is turned down, and the toast tells you where the switch is. See [Hexium](Hexium).

A failed install now says which part of the work failed. The reason used to be whatever exception came out plus a hint pointing at the mod's Versions page, and that hint was added to every failure from the download onward: a package whose bytes did not all arrive handed you ".NET's End of Central Directory record could not be found" and then sent you to a page that had nothing to tell you. The hint is only added for a failure that happened while the version was being asked for, which is the only case it is true of. An archive that would not unpack says so and suggests trying again, and the raw exception goes to the log where it belongs.

Bad links get a specific message rather than a generic failure. "Paste a Thunderstore link first." for an empty box, "That doesn't look like a link (missing https:// or ror2mm://).", "Not a thunderstore.io link.", "Download links need owner, mod name, and version, for example /package/download/denikson/BepInExPack_Valheim/5.4.2333/." and a few more in the same shape.

New in 1.2.0, a paste with no BepInEx installed is no longer simply refused. Once you have answered yes to BakaLoader looking after BepInEx, it fetches the loader first, shows you how far along it is, and then carries on and installs the mod you pasted, so you do not paste the link a second time. Before you have answered, and after a no, it asks first, in a dialog that shows the address it would fetch from so you can change it, and only then continues. Paste the loader's own Thunderstore link while BepInEx is yours to keep and it is installed as the loader rather than added as a mod, and the toast says so; paste it while BakaLoader is looking after BepInEx and nothing is fetched, because there is nothing there for you to put in by hand, and a notice says where the switch is instead. See [BepInEx](BepInEx).

From 1.2.16, when the mod you pasted needs other mods this server does not have, BakaLoader asks about them once the mod is in. See [What a mod needs](#what-a-mod-needs). Before 1.2.16 nothing did: a mod went in without the library it is built on and simply never loaded.

## Installing from a zip on this PC

New in 1.3.2, the same box takes a package zip that is already on your PC, such as a test build a mod's author sent you before it is on Thunderstore. Paste the zip's full path, or press `Browse` beside the box and pick it. Explorer's `Copy as path` works as it comes, quotes and all, and so do a `file:///` address and a network share path such as `\\nas\mods\Acme-Aurora-1.4.0.zip`. A bare file name, a relative path or one starting with `%USERPROFILE%` is not a full path, and the toast says so rather than guessing which folder you meant.

The zip has to be a Thunderstore or Hexium package: `manifest.json` at the top of the zip with a `name` and a `version_number`, and at least one .dll. A zip of the mod's folder rather than of what is inside it is turned down with the folder's name, so you know to zip the contents instead. The `__MACOSX` and `.DS_Store` leftovers a Mac adds are ignored.

Nothing goes in on the first press. BakaLoader copies the zip to a private temporary file, reads that copy, and asks you: the owner, name and version from the manifest, the file name and its size, where the owner came from, and what it would replace. Installing reads the file again from its path, so if the author's rebuild landed while the question was open, the rebuild is what goes in. The temporary copy is deleted either way, and Cancel leaves nothing behind.

A Thunderstore package's manifest does not say who publishes it, so BakaLoader takes the owner from the copy already on this server with the same name. When the server has none, the file name has to say it, in the shape a Thunderstore download has: `Acme-Aurora-1.4.0.zip`. It never guesses. An owner nobody named would make a second folder for the same plugin, and BepInEx would load both copies. If the installed copy is under one owner and the file name says another, the zip is turned down, and if two owners on this server have a mod of that name, the file name decides which one this is.

The question says what the install replaces: the installed version and the zip's, a step back to an older version said as such, the same number again (the usual case for a rebuilt test build), and a switched-off copy, which stays off after the install. The old files are backed up first, the same as an update, and your config files are kept as they are. When the package says it needs other mods, the question lists them, and once it is in BakaLoader offers whatever this server is missing, the same as for a link. See [What a mod needs](#what-a-mod-needs).

The server has to be stopped. While this realm's server is running the zip is refused, a mod the server does not have yet included, so the test build is loaded from the start the first time you see it run.

Some files are refused outright, each with its own reason: one larger than 600 MB, one that would unpack to more than 2 GB or holds more than 20,000 files, an entry whose path points outside the mod's folder, a download still in progress (`.crdownload`) or an empty file, one another program has open, and the BepInEx pack or one of BakaLoader's own plugins. A share that never answers gives up after two minutes instead of holding the window.

### The Local mark

A mod installed this way carries a `Local` tag beside its name, its Installed version sits in a dashed outline, and its status pill says `local`. It is the same kind of note the Hexium mark is: BakaLoader writes `.bakaloader-source.json` in the mod's folder with `"source": "local"` and the zip's file name. The folder the zip came from is not written there, because that note ends up in support zips.

### Why Update all leaves it alone

A test build is often numbered beside the published one, and a pre-release such as `1.4.0-beta.1` counts as older than `1.4.0`. Under the ordinary rule the next Update all, the waiting count or the unattended restart would put the published build over the one you chose to test. So a Local copy sits out all three. `Update` in its row menu is greyed with the reason, and `Reinstall this version` is not offered, because the same number on Thunderstore is the published build. `Check this mod` still asks Thunderstore, tells you its newest version, and leaves the copy as it is.

To go back to the published build, paste the mod's Thunderstore link in the same box. That install writes a Thunderstore note and the row is back on the ordinary road. Editing the mod's manifest.json by hand does the same, because the note only counts for the version it was written at.

A realm that follows a [Gale profile](Gale-profiles) compares by name and version only, so a Local copy at the profile's version reads as the same and nothing is offered for it. A build the follow had marked as gone from Thunderstore stops being offered once a zip puts it in.

## What a mod needs

New in 1.2.16. Most mods are built on other mods (a core library, Jotunn, a shared API), and every Thunderstore package lists those in its `manifest.json`. If one is missing, BepInEx writes `Could not load ... missing dependencies` into its own log and quietly skips the mod. That is how a host ended up with Someone_ModA installed by link and never loading: it needs Someone_CoreLib, and nothing on screen said so.

**How to use it.** Paste a mod's link with `Add from Thunderstore` as usual. When it has gone in and it needs something this server does not have, a dialog opens: "Someone_ModA needs these to load", with one line per mod.

- A mod that is not installed has a tick, and so does one that is installed but older than the version asked for. Untick any you do not want.
- A mod that is installed but switched off has no tick and a `Switch on` button instead, because switching it back on is the fix, not a second copy.
- `Install` fetches the ticked ones from Thunderstore, newest build, one at a time, then scans once. `Not now` closes the dialog and fetches nothing.

Nothing is fetched without that press. If you say `Not now`, the row keeps its `Needs` pill, and the row menu's `Install what it needs` opens the same dialog whenever you are ready. The server has to be stopped for the install: with it running, the dialog says so and `Install` stays greyed, because BakaLoader will not write into a plugins folder a running server has open. A switched-off mod is switched on the same way the row menu does it, which also needs the server stopped.

**How it works.** When a link install succeeds, BakaLoader reads what that build says it needs. For a link with no version that is the package page it already asked; for a link with a version on it, it asks that version's own page once, after the files are in, so a site that will not answer can never stop a pinned install that would otherwise have worked. Each dependency is then matched against the mods in this server's plugins folder by its `Owner-Name`:

- not there is `not installed`;
- there, but with a version lower than the one asked for, is `older than needed`;
- there, but switched off (its `.dll` files renamed `.dll.old`), is `switched off`;
- a copy with no version on it at all counts as good enough, since nobody can say it falls short.

The BepInEx pack every mod lists counts as there whenever BepInEx is installed or BakaLoader looks after it, because the pack never sits in the plugins folder. The walk follows the chain: a dependency already on disk is followed through its own manifest, and one that is not is followed through what its newest release says it needs, so the dialog shows a library's own library too. A shared mod is only looked at once, a loop between two mods ends, and the number of questions one install can ask the site is capped.

The pill on the table is the same check made from the manifests on disk alone, one level deep: a scan asks no site about dependencies, so it costs nothing extra. A library's own missing library shows on the library's row, not on every mod above it.

A [Gale profile](Gale-profiles) walk and a row's `Reinstall this version` never open this dialog. Both are meant to run without questions, so they install exactly what they were asked to and nothing else; a mod they put in that needs something gets its pill on the next scan like any other.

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

One kind of mod can be the exception, on a realm made before 1.2.15. Such a realm has its own
`plugins`, but its `patchers` folder is still a link to the install it was made from until
BakaLoader first writes there, and until then that folder is shared. So on such a realm a mod
that has a part under `patchers` is refused while any realm on the linked install is up, even a
realm you are not looking at, because the folder the removal would delete from is the folder
that realm has loaded. A realm made with 1.2.15 or later, or one whose patchers have already
become its own, has no such link. A mod with no patcher part is never held up by another realm.

![Removing a mod](images/modal-remove-mod.png)

The dialog says "The plugin folder is backed up to BepInEx\.bakaloader-removed, then removed." If it found config files whose names look like this mod's, it offers a checkbox, ticked, listing them: "Also delete 2 config files:" with the names underneath. Untick it to keep them. If it found none it says so.

New in 1.0.6, a removal takes both halves of the mod. If `BepInEx\patchers` holds a folder with the same name as the one being removed, it is backed up next to the plugin folder and deleted with it. From 1.2.15 the same goes for the mod's folders under `BepInEx\monomod` and `BepInEx\core`. Nothing under `BepInEx\config` is removed unless the config checkbox in the dialog is ticked. The dialog line only names the plugin folder, so this is worth knowing on its own: before 1.0.6, removing a mod that had a patcher part left that part behind, and it kept loading at every start. Only the named folder inside `patchers` is ever touched, never `patchers` itself. See [How mods are matched and updated](Mods-matching-and-updates) for the exact backup path.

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

with a `Review in Mods` button. It stays until you deal with it or dismiss it. New in 1.3.4, `Review in Mods` closes it as it takes you to the list, and on the Mods screen itself the `Dismiss` button counts ten seconds down and then closes it. The count waits while the pointer or the keyboard is on the bar and while the window is out of sight, and it stops if you leave the Mods screen, where the notice then stays. See [The condition bar](The-condition-bar#mod-updates).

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

**Why does a mod show `-` in the Thunderstore latest column?** The scanner could not match it to a Thunderstore package. Usually a renamed folder, sometimes a mod that is not on Thunderstore at all. See [How mods are matched and updated](Mods-matching-and-updates).

**A mod just released and BakaLoader will not admit it.** Right click it and pick `Check this mod now`, which asks the package's own address rather than any list. If that still says you have the newest, the release really has not landed on Thunderstore's side yet. The wider fix for this is in [Where the version list comes from](#where-the-version-list-comes-from), and the old workaround, pasting the versioned link from the mod's Versions tab, still works and is still the fastest way to force one exact build.

**A row says `not listed` and I know the mod exists.** Thunderstore's version list came back without that package in it. Nothing was removed and nothing was rolled back. Press `Check this mod now` to ask about it directly, and the next scan that finds it clears the note.

**Will it update the mods my players run?** No. This is the server's plugins folder only. Your players update their own game.

**Where do the backups of replaced mods go?** `BepInEx\.bakaloader-mod-backups` for updates, `BepInEx\.bakaloader-removed` for removals. Both are siblings of `plugins`, so they are never scanned as plugins. Nothing prunes them, so clear them out yourself when the folder gets big.

## Next

[BepInEx](BepInEx) covers the loader row above the table: how it is installed and kept up to date, what is shared between servers on one install, and what to check when the condition bar says BepInEx did not load.

[How mods are matched and updated](Mods-matching-and-updates) covers the folder naming rules, the Thunderstore index and its cache, and what to do when a mod will not match.

[For mod authors](For-mod-authors) covers what a mod needs so BakaLoader can see it, update it and list its items.
