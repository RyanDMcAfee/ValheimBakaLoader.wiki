# Gale profiles

If you and your players keep your mod list in [Gale](https://github.com/Kesomannen/gale), BakaLoader can follow that list for a server. You paste the profile's code once, and from then on BakaLoader tells you when the profile has changed and offers to bring the server into line with it. Nothing is installed until you have read the list, ticked what you want and pressed `Install what is ticked`, and nothing is ever removed.

From 1.2.16 the same dialog also shows the config files the profile carries, each against this server's own copy, and lists the mods this server has that the profile does not.

From 1.3.0 the dialog is two sections, `Mods` and `Configs`, with one button at the foot for everything you ticked in both, and a first review starts with nothing ticked.

It is per server and it is off until you paste a code.

## How to use it

Open the [Mods](Mods) screen. Beside `Add from Thunderstore` there is a button called `Follow a Gale profile`.

1. In Gale, open the profile your players use and sync it. Gale gives you a short code to share (six letters and digits) and a longer id it syncs with. Either one works.
2. Press `Follow a Gale profile`, paste the code into the small dialog and press `Follow`, or press Enter. A code that is not one is refused in the dialog, in one sentence, and nothing is saved.
3. The dialog closes, the code is saved for this server and the first check runs. The button now reads `Following a Gale profile`, and under it a line says what the check found, for example `Checked just now at 21:38: 2 to add, 1 to update. Press Review to see the list.` A second sentence says when you last approved the profile.
4. Press `Review`. The dialog has two sections, `Mods` and `Configs`. Press a section's head to fold it away or open it again. `Mods` is one table with a state for each mod: `Add` for a mod the profile has and this server does not, `Update` for one the server has at a different version (the server's version and the profile's are both shown), and `Only here` for one this server has and the profile does not. The mods that are already the same are folded under one line, for example `40 mods already the same`. The first time you review a profile nothing is ticked.
5. Tick what you want, one at a time or with `Tick all` in the section's head (`Untick all` takes them off again). The head counts as you go, for example `2 of 5 ticked`. Then press `Install what is ticked`. It stays greyed out until something is ticked. `Not now` closes the dialog and changes nothing.

Press `Following a Gale profile` any time to open or close that line, with `Check now`, `Review` and `Forget` beside it. Until 1.2.17 the box for the code sat under the BepInEx row all the time, on every server, whether it followed a profile or not. New in 1.3.4, the line is the last row of the Mods heading, under the buttons, so it stays at the top of the screen with the button that opened it. Before that it opened above the table, and on a screen scrolled down a long list it opened out of sight, behind the heading.

The mods go in one at a time, with the same progress line and the same messages the Mods screen shows when you paste a link. They load the next time the server starts.

From 1.2.15 they also land in the same folders Gale puts them in on your players' machines: plugins, patchers, monomod, core and config, by the rule on [Where a package's files go](Mods#where-a-packages-files-go). Before that a server's folders and a Gale profile's never matched, because every package was unpacked whole into its plugins folder (issue 19).

On a server with no BepInEx yet, a profile that carries the BepInEx pack gets it put in first, the way the Mods screen does, and pressing `Install what is ticked` counts as your yes to that; if the profile does not carry it, the button stays off while a mod is ticked, until you put BepInEx in from the BepInEx row. A mod whose pinned version is no longer on Thunderstore (the package was deprecated or that version removed) is reported by name and version, the rest still go in, and the next review marks it `not available` instead of offering it again. From 1.3.1 a mod Thunderstore never had at all is told apart from that, and Hexium can be asked about it: see [A mod that is only on Hexium](#a-mod-that-is-only-on-hexium).

When the profile changes again, a row comes up on the [condition bar](The-condition-bar): `Gale profile changed`, with how many mods there are to add and to update, a `Review` button that opens the same dialog, and `Dismiss`.

`Forget` stops following the profile. The code, the last approval and your unticks are all cleared, and BakaLoader asks Gale nothing more for that server. The mods it installed stay where they are. The button goes back to `Follow a Gale profile`, and to follow a profile again you paste its code in the dialog.

### What it remembers

When you press `Install what is ticked`, BakaLoader remembers what you ticked and what you left unticked, for mods and config files both. The next review starts with the same ticks. A mod you left unticked stays unticked and out of the counts, and it is still listed so you can see it is there without it going in. Tick it in a later review and it is installed like any other.

A server you reviewed before 1.3.0 only has the list of what you unticked then. If that list has anything on it, the server starts the way it did before until you next press the button there: everything you did not untick is ticked. A server where you never unticked anything starts with nothing ticked, like a new one.

### Mods the profile has switched off

A mod that is in the profile but switched off in Gale is not installed. The dialog names those in one note line under the list, so you can see they were not missed.

### When the server is running

A mod cannot be swapped while the server has it loaded. With the server up, the dialog says so and `Install what is ticked` is greyed out. Stop the server, press `Review` again and install from there.

### Dismiss

`Dismiss` on the condition bar means "not this version of the profile". The row stays down until the profile changes in Gale again. The line in the Mods screen still shows what is waiting, and `Review` there still opens the dialog.

### Config files from the profile

The second section of the dialog is `Configs`. It is open while it has files to tick and folded when everything is the same. When you open the dialog, BakaLoader fetches the profile's files from Gale (it says `Reading the profile's config files from Gale…` while it does) and lists every config the profile carries:

- **to add**: this server has no file of that name yet
- **changed**: this server has it, with different settings in it
- **the same**: nothing to do. A file that only differs in line endings, or in a newline at the end, counts as the same, because BepInEx rewrites its .cfg files that way on its own

A line above the list counts them, for example `3 to add, 5 changed, 40 the same.` The same ones are folded away under a line you can open. Each file to add or changed has a tick, its path with the folders in grey the way the [Configs](Configs-(Runes)) screen shows it, and `Show changes`, which opens a preview: lines the profile brings start with `+` and are green, lines it takes out start with `-` and are red, so it reads the same without the colours. A long preview stops at 400 lines and says how many more there are.

Tick a file to write it, or press `Tick all` in the section's head. A file you leave unticked is left as it is. `Install what is ticked` writes the ticked files after the ticked mods have gone in, so you can take the mods and leave the configs, or the other way round. If a mod install stops because the server came up, no config is written. A file you leave unticked stays unticked the next time, until you tick it. `Refresh` in the section's head fetches the profile's files again, for when you have just pushed a change in Gale.

While the server is running, the section says so in a sentence and the button is greyed out. Stop the server first: a running server can write its configs back over the new ones.

The review follows the server while it is open. Stop the server from the header and the sentence goes and the button comes on where it stands, with your ticks kept, so there is no need to close the review and open it again; start it and the button greys again. The same goes for a realm that shares this server's install. New in 1.3.4.

Before a file is replaced, the one on the server is copied into `BepInEx\.bakaloader-config-backups\<date-time>\`, under the same folders it had in `BepInEx\config`. Each apply makes its own dated folder. To go back, copy the file from there over the new one.

### Only here

The rows marked `Only here` are the mods this server has that the profile does not name, with their versions, so you can see what your players' Gale will not have. Tick one to switch it off when you press `Install what is ticked`; that happens first, before any mod goes in. It is the Mods screen's own switch: the mod's .dll files are renamed .dll.old, nothing is deleted, and you can switch it back on from the Mods screen. A mod that is already off has no tick and carries the `Off` mark the Mods table uses. Nothing is switched while the server is running.

When there are mods like this, the line under the button says how many, and `Review` opens the dialog even when there is nothing to install.

### A mod that is only on Hexium

New in 1.3.1 (issue 30). A profile can pin a mod, or a build of one, that Thunderstore does not carry, and Gale on your players' machines can still have it from [Hexium](Hexium). Before 1.3.1 the review called that row `not available` and offered nothing, and the walk left a red `Failed: ...` pill on the mod's row in the Mods table that ran out of its column and stayed there after later installs.

Now, when `Install what is ticked` reaches a mod Thunderstore does not have and [Also check Hexium](Hexium#turning-it-on) is on, BakaLoader asks Hexium about that one mod, once, and the next review shows the answer on its row:

- **on Hexium**: Hexium has the exact build the profile pins. The row has no tick, so `Tick all` and `Install what is ticked` pass it by. Under the name is an `Install from Hexium` button for that mod alone. It opens the same consent dialog the Mods screen's Hexium install does, for this one mod, and it asks again every time you press it. Once the mod is in, the profile is compared again and the row goes.
- **on Hexium, another version**: Hexium has the mod but not the version the profile pins. Nothing installs from here. `Open on Hexium` opens its page in your browser so you can see what it has.
- **not on Thunderstore**: Hexium has nothing by that name either, Hexium could not be asked, or the switch is off. Hovering the tag says which, and with the switch off it says where to turn it on. The row keeps its tick: tick it and install again to try again, and with the switch on that asks Hexium again.
- **not available**: Thunderstore had the package but no longer has that version. This is the same as before 1.3.1.

When a walk finds builds Hexium has, a toast counts them, for example `2 mods are not on Thunderstore and Hexium has the builds. Press Review and use Install from Hexium on each row.`

With the switch off, the walk asks Hexium nothing at all. A Thunderstore link you paste into `Add from Thunderstore` yourself never asks Hexium either: for a package Thunderstore never had, the toast says so and that Gale on the players' machines may still carry it.

The red pill is fixed too. A failure longer than 60 characters reads `Failed, hover for why` with the whole sentence in its tooltip, the pills a walk wrote go when the walk ends, the way `Update all`'s do, and an install from Hexium clears that mod's pill as well.

How it works: each answer is kept in the server's profile under `galeHexium`, one entry per mod and version, together with whether Thunderstore had no package by that name or only lacked that version. The review only reads what is kept, so opening the dialog never contacts Hexium. A later install of the same mod, from either site, clears its entry, and so do following another profile and `Forget`. If you switch to another server while a walk is running, nothing more is asked for the one you left.

## How it works

The profile is read from Gale's sync service at `gale.kesomannen.com`, from the address that gives a profile's mod list and the time it was last changed. Reading it needs no account and sends nothing but the code in the address.

BakaLoader asks at three moments and no others: once after the window opens, each time you open the Mods screen, and when you press `Check now`. The request runs in the background and is given ten seconds. If Gale does not answer, or answers with something that is not a profile, the line under the button says so in one sentence and nothing else happens: no condition bar row, no popup.

The comparison is made against the server's own plugins folder, read the same way the Mods screen reads it: the name and version in each mod's `manifest.json`. Names are compared without caring about upper and lower case, and versions as versions, so `1.2` on the server and `1.2.0` in the profile are the same. For each mod in the profile the answer is one of these:

- **to add**: in the profile, switched on, not on the server
- **to update**: on the server at a different version, higher or lower; the server follows the profile, and the dialog marks a step down as older
- **kept**: from 1.3.4 (issue 36-6), on the server at a newer version than the profile pins, where that copy was installed from a zip on this PC or from [Hexium](Hexium). That is a test build you put there on purpose, so it is never put back to the pin: the row says `Kept` with both versions, for example `1.3.0-rc.1, the profile pins 1.2.9`, has no tick, is left out of `Tick all` and the counts, and never raises the condition bar row on its own. Hover `Kept` for the reason. When the profile pins that version or a newer one, the row is `same` or `to update` again as usual. A copy from Thunderstore, or one whose version cannot be read as a version, is treated as before.
- **same**: nothing to do
- **unticked**: you said no to it earlier
- **switched off**: off in the profile, so skipped
- **BepInEx itself**: every Valheim profile carries the loader pack, and it is left to the [BepInEx](BepInEx) row

Mods on the server that the profile does not have are left alone.

A mod you switched off on the server (new in 1.2.15, see [Switching a mod off](Mods#switching-a-mod-off)) counts as installed at its version. Its manifest is still there, so it compares like any other, and the follow never installs it again or switches it back on; an update to it arrives switched off.

The condition bar row comes up only when there is something to add or update that you have not unticked, and only when the profile's last change time is different from the one you last approved or dismissed. It sits under every row about something going wrong right now, under the unsaved stop and the stray save folder rows, and above the mod updates and restart pending rows.

The line under the button shows `Review` whenever the dialog has something to show: mods to add or update, mods only this server has, or config files the profile would change. Until the dialog has been opened once, BakaLoader does not know about the configs, so `Review` is there then too.

`Install what is ticked` does three things, in this order: it switches off the ticked `Only here` mods, installs the ticked mods, then writes the ticked config files. It takes each ticked mod through the Mods screen's own install from Thunderstore, with the profile's version written into the address, so the download, its size check and its failure messages are the same ones you get from a pasted link. Dependencies are not resolved, the same as a pasted link: a profile from Gale normally lists them itself. What you ticked and left unticked is saved first. When every ticked mod has gone in, the profile's change time is stored as approved and the row clears. If one fails, nothing is stored, so the row and the list stay for the ones still to do. The ones that did go in are read off the server's folder again straight away, without asking Gale, so they drop out of the counts and are not offered a second time.

Each server keeps these in its profile: the code, the change time you last approved or dismissed, the mod names you ticked and unticked, and the config files you ticked and unticked. A server made with `New server` or `Duplicate` starts with none of them, and `Forget` clears them all.

### How the config files are read

The profile's files come from `gale.kesomannen.com/api/profile/<code>`, the address Gale itself shares a profile from. Gale answers with a redirect to where the file is stored, and BakaLoader follows it, over https only, so that storage host is contacted too, for this one download. It is asked only when you open the dialog or press `Refresh` in it, never at the three moments the mod list is checked. The download is given thirty seconds and at most 50 MB, goes to a temporary file, and that file is deleted once it has been read.

The download is a zip. Gale keeps a profile's configs in a `config` folder that is the game's `BepInEx\config`, so `config\Jotunn\jotunn.cfg` in the zip is `BepInEx\config\Jotunn\jotunn.cfg` on the server. Only the files under that folder are read, and only the kinds the Configs screen shows (.cfg, .yaml, .yml, .json and .md), each at most 2 MB; the others are left out and counted in one line. A zip with a path that points outside it (a `..`, a drive, a leading slash) or with a link in it is not used at all, and neither is one with more than 2000 files or more than 50 MB of configs once unpacked.

The button writes the bytes the profile has, exactly as they were in the download you were shown: nothing is fetched again between the preview and the write. Every path is checked first: it has to stay inside the server's `BepInEx\config`, with no junction or link on the way. If one does not, nothing is written. If a write fails, the apply stops there and says which file. Each file written gets a line in the Saga log, and so does the apply as a whole.

## What it never does

- It never removes a mod. There is no part of it that can.
- It never installs anything you have not seen and ticked in the dialog and pressed `Install what is ticked` for. There is no automatic install, and the scheduled restart does not reach for it.
- It never installs into a plugins folder a running server has open.
- It never installs from Hexium as part of `Install what is ticked`. A build that is only on Hexium goes in from its own button, after its own consent dialog, one mod at a time.
- It never asks Gale about a server that has no code pasted, and never asks at any moment other than the three above.
- It never sends Gale anything about you, your server or your players. The code in the address is the whole request.
- It never writes a config you have not ticked, never touches a config the profile does not carry, and never deletes a config. A file it replaces is kept in `BepInEx\.bakaloader-config-backups` first.
- It never fetches the profile's config files at start up, on `Check now` or when the Mods screen opens. Only opening the dialog, and `Refresh` in it, does.
- It never removes a mod the profile does not have. A ticked `Only here` mod is switched off, and that is a rename you can undo from the Mods screen.
- A package that ships config files of its own still gets them into `BepInEx\config` on install, as any install does, and only where no file of that name is there yet. Writing over a config only ever happens through a ticked file and `Install what is ticked`.

## Questions people ask

**Does it update my players' mods?** No. This is the server's plugins folder only. Your players keep their own Gale profile in step themselves.

**I pasted a code and it says it is not a Gale profile code.** The box only takes the six character code or the longer id Gale syncs with. Anything else is turned down before it is sent anywhere, so a typo costs nothing. Copy it from Gale again.

**It says Gale has no profile with that code.** The profile was deleted in Gale, or the code was copied short.

**I dismissed the row and it came back.** The profile changed in Gale since you dismissed it. A dismissal holds for the version of the profile you were looking at.

See [Privacy and network](Privacy-and-network) for the request itself, and [Mods](Mods) for the screen it lives on.
