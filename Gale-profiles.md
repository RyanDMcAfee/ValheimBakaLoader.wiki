# Gale profiles

If you and your players keep your mod list in [Gale](https://github.com/Kesomannen/gale), BakaLoader can follow that list for a server. You paste the profile's code once, and from then on BakaLoader tells you when the profile has changed and offers to bring the server into line with it. Nothing is installed until you have read the list and pressed `Install`, and nothing is ever removed.

From 1.2.16 the same dialog also shows the config files the profile carries, each against this server's own copy, and lists the mods this server has that the profile does not.

It is per server and it is off until you paste a code.

## How to use it

Open the [Mods](Mods) screen. Beside `Add from Thunderstore` there is a button called `Follow a Gale profile`.

1. In Gale, open the profile your players use and sync it. Gale gives you a short code to share (six letters and digits) and a longer id it syncs with. Either one works.
2. Press `Follow a Gale profile`, paste the code into the small dialog and press `Follow`, or press Enter. A code that is not one is refused in the dialog, in one sentence, and nothing is saved.
3. The dialog closes, the code is saved for this server and the first check runs. The button now reads `Following a Gale profile`, and under it a line says what the check found, for example `Checked just now at 21:38: 2 to add, 1 to update. Press Review to see the list.` A second sentence says when you last approved the profile.
4. Press `Review`. The dialog lists every mod the profile has that this server does not, and every mod the server has at a different version, with the profile's version beside the server's. Each one is ticked.
5. Untick anything you do not want on the server, then press `Install`. `Not now` closes the dialog and changes nothing.

Press `Following a Gale profile` any time to open or close that line, with `Check now`, `Review` and `Forget` beside it. Until 1.2.17 the box for the code sat under the BepInEx row all the time, on every server, whether it followed a profile or not.

The mods go in one at a time, with the same progress line and the same messages the Mods screen shows when you paste a link. They load the next time the server starts.

From 1.2.15 they also land in the same folders Gale puts them in on your players' machines: plugins, patchers, monomod, core and config, by the rule on [Where a package's files go](Mods#where-a-packages-files-go). Before that a server's folders and a Gale profile's never matched, because every package was unpacked whole into its plugins folder (issue 19).

On a server with no BepInEx yet, a profile that carries the BepInEx pack gets it put in first, the way the Mods screen does, and pressing `Install` counts as your yes to that; if the profile does not carry it, `Install` stays off until you put BepInEx in from the BepInEx row. A mod whose pinned version is no longer on Thunderstore (the package was deprecated or that version removed) is reported by name and version, the rest still go in, and the next review marks it `not available` instead of offering it again.

When the profile changes again, a row comes up on the [condition bar](The-condition-bar): `Gale profile changed`, with how many mods there are to add and to update, a `Review` button that opens the same dialog, and `Dismiss`.

`Forget` stops following the profile. The code, the last approval and your unticks are all cleared, and BakaLoader asks Gale nothing more for that server. The mods it installed stay where they are. The button goes back to `Follow a Gale profile`, and to follow a profile again you paste its code in the dialog.

### Unticking a mod

A mod you untick stays unticked. The next time the profile changes it is listed again, with its tick off, so you can see it is there without it going in. Tick it again in a later review and it is installed like any other.

### Mods the profile has switched off

A mod that is in the profile but switched off in Gale is not installed. The dialog names those in one note line under the list, so you can see they were not missed.

### When the server is running

A mod cannot be swapped while the server has it loaded. With the server up, the dialog says so and `Install` is greyed out. Stop the server, press `Review` again and install from there.

### Dismiss

`Dismiss` on the condition bar means "not this version of the profile". The row stays down until the profile changes in Gale again. The line in the Mods screen still shows what is waiting, and `Review` there still opens the dialog.

### Config files from the profile

The second part of the dialog is `Config files from the profile`. When you open the dialog, BakaLoader fetches the profile's files from Gale (it says `Reading the profile's config files from Gale…` while it does) and lists every config the profile carries:

- **to add**: this server has no file of that name yet
- **changed**: this server has it, with different settings in it
- **the same**: nothing to do. A file that only differs in line endings, or in a newline at the end, counts as the same, because BepInEx rewrites its .cfg files that way on its own

A line above the list counts them, for example `3 to add, 5 changed, 40 the same.` The same ones are folded away under a line you can open. Each file to add or changed has a tick, its path with the folders in grey the way the [Configs](Configs-(Runes)) screen shows it, and `Show changes`, which opens a preview: lines the profile brings start with `+` and are green, lines it takes out start with `-` and are red, so it reads the same without the colours. A long preview stops at 400 lines and says how many more there are.

Untick a file to leave it as it is. Press `Apply configs` to write the ticked ones. It is a button of its own, apart from `Install`, so you can take the mods and leave the configs, or the other way round. A file you untick stays unticked the next time, until you tick it again. `Refresh` fetches the profile's files again, for when you have just pushed a change in Gale.

`Apply configs` is greyed out while the server is running, with a sentence that says so. Stop the server first: a running server can write its configs back over the new ones.

Before a file is replaced, the one on the server is copied into `BepInEx\.bakaloader-config-backups\<date-time>\`, under the same folders it had in `BepInEx\config`. Each apply makes its own dated folder. To go back, copy the file from there over the new one.

### On this server only

The third part lists the mods this server has that the profile does not name, with their versions. It says `Gale does not have these. BakaLoader never removes them.` and that is all it is for: a list, so you can see what your players' Gale will not have. Each row has `Switch off` (or `Switch on` for one that is already off, which carries the `Off` mark the Mods table uses). That is the Mods screen's own switch: the mod's .dll files are renamed .dll.old and back, nothing is deleted. It is greyed out while the server is running.

When there are mods like this, the line under the button says how many, and `Review` opens the dialog even when there is nothing to install.

## How it works

The profile is read from Gale's sync service at `gale.kesomannen.com`, from the address that gives a profile's mod list and the time it was last changed. Reading it needs no account and sends nothing but the code in the address.

BakaLoader asks at three moments and no others: once after the window opens, each time you open the Mods screen, and when you press `Check now`. The request runs in the background and is given ten seconds. If Gale does not answer, or answers with something that is not a profile, the line under the button says so in one sentence and nothing else happens: no condition bar row, no popup.

The comparison is made against the server's own plugins folder, read the same way the Mods screen reads it: the name and version in each mod's `manifest.json`. Names are compared without caring about upper and lower case, and versions as versions, so `1.2` on the server and `1.2.0` in the profile are the same. For each mod in the profile the answer is one of these:

- **to add**: in the profile, switched on, not on the server
- **to update**: on the server at a different version, higher or lower; the server follows the profile, and the dialog marks a step down as older
- **same**: nothing to do
- **unticked**: you said no to it earlier
- **switched off**: off in the profile, so skipped
- **BepInEx itself**: every Valheim profile carries the loader pack, and it is left to the [BepInEx](BepInEx) row

Mods on the server that the profile does not have are left alone.

A mod you switched off on the server (new in 1.2.15, see [Switching a mod off](Mods#switching-a-mod-off)) counts as installed at its version. Its manifest is still there, so it compares like any other, and the follow never installs it again or switches it back on; an update to it arrives switched off.

The condition bar row comes up only when there is something to add or update that you have not unticked, and only when the profile's last change time is different from the one you last approved or dismissed. It sits under every row about something going wrong right now, under the unsaved stop and the stray save folder rows, and above the mod updates and restart pending rows.

The line under the button shows `Review` whenever the dialog has something to show: mods to add or update, mods only this server has, or config files the profile would change. Until the dialog has been opened once, BakaLoader does not know about the configs, so `Review` is there then too.

`Install` takes each ticked mod through the Mods screen's own install from Thunderstore, with the profile's version written into the address, so the download, its size check and its failure messages are the same ones you get from a pasted link. Dependencies are not resolved, the same as a pasted link: a profile from Gale normally lists them itself. Your unticks are saved first. When every ticked mod has gone in, the profile's change time is stored as approved and the row clears. If one fails, nothing is stored, so the row and the list stay for the ones still to do. The ones that did go in are read off the server's folder again straight away, without asking Gale, so they drop out of the counts and are not offered a second time.

Each server keeps these in its profile: the code, the change time you last approved or dismissed, the mod names you unticked, and the config files you unticked. A server made with `New server` or `Duplicate` starts with none of them, and `Forget` clears them all.

### How the config files are read

The profile's files come from `gale.kesomannen.com/api/profile/<code>`, the address Gale itself shares a profile from. Gale answers with a redirect to where the file is stored, and BakaLoader follows it, over https only, so that storage host is contacted too, for this one download. It is asked only when you open the dialog or press `Refresh` in it, never at the three moments the mod list is checked. The download is given thirty seconds and at most 50 MB, goes to a temporary file, and that file is deleted once it has been read.

The download is a zip. Gale keeps a profile's configs in a `config` folder that is the game's `BepInEx\config`, so `config\Jotunn\jotunn.cfg` in the zip is `BepInEx\config\Jotunn\jotunn.cfg` on the server. Only the files under that folder are read, and only the kinds the Configs screen shows (.cfg, .yaml, .yml, .json and .md), each at most 2 MB; the others are left out and counted in one line. A zip with a path that points outside it (a `..`, a drive, a leading slash) or with a link in it is not used at all, and neither is one with more than 2000 files or more than 50 MB of configs once unpacked.

`Apply configs` writes the bytes the profile has, exactly as they were in the download you were shown: nothing is fetched again between the preview and the write. Every path is checked first: it has to stay inside the server's `BepInEx\config`, with no junction or link on the way. If one does not, nothing is written. If a write fails, the apply stops there and says which file. Each file written gets a line in the Saga log, and so does the apply as a whole.

## What it never does

- It never removes a mod. There is no part of it that can.
- It never installs anything you have not seen in the dialog and pressed `Install` for. There is no automatic install, and the scheduled restart does not reach for it.
- It never installs into a plugins folder a running server has open.
- It never asks Gale about a server that has no code pasted, and never asks at any moment other than the three above.
- It never sends Gale anything about you, your server or your players. The code in the address is the whole request.
- It never writes a config you have not ticked, never touches a config the profile does not carry, and never deletes a config. A file it replaces is kept in `BepInEx\.bakaloader-config-backups` first.
- It never fetches the profile's config files at start up, on `Check now` or when the Mods screen opens. Only opening the dialog, and `Refresh` in it, does.
- It never removes a mod the profile does not have. The `On this server only` list can switch one off, and that is a rename you can undo with `Switch on`.
- A package that ships config files of its own still gets them into `BepInEx\config` on install, as any install does, and only where no file of that name is there yet. Writing over a config only ever happens through `Apply configs`.

## Questions people ask

**Does it update my players' mods?** No. This is the server's plugins folder only. Your players keep their own Gale profile in step themselves.

**I pasted a code and it says it is not a Gale profile code.** The box only takes the six character code or the longer id Gale syncs with. Anything else is turned down before it is sent anywhere, so a typo costs nothing. Copy it from Gale again.

**It says Gale has no profile with that code.** The profile was deleted in Gale, or the code was copied short.

**I dismissed the row and it came back.** The profile changed in Gale since you dismissed it. A dismissal holds for the version of the profile you were looking at.

See [Privacy and network](Privacy-and-network) for the request itself, and [Mods](Mods) for the screen it lives on.
