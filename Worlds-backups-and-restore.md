# Worlds, backups and restore

Valheim writes a lot of backup copies of your world and gives you no way to look at them. This page is about the two places BakaLoader shows them: the World saves card on the [Dashboard](Dashboard-(Hearth)), and the backup manager behind it, which the app calls the Barrow.

Everything here is file copying. BakaLoader never edits a world in place, and it never deletes a live world.

![The Barrow, showing every backup layer for one world](images/modal-barrow-world.png)

## Where the files are

Worlds live in your save data folder, which is `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim` unless you pointed the profile somewhere else on the [Settings](Settings-(World)) screen. Inside it BakaLoader looks in `worlds_local` first and `worlds` second. A dedicated server writes into `worlds_local`.

There is no separate backups folder. Every backup sits in the same folder as the world it belongs to, as a sibling file or a sibling directory. That is Valheim's design, not BakaLoader's. It is also why a world folder gets big: the world plus four automatic snapshots plus a pre-update copy is six copies of the same save.

## The backup layers

A layer is one saved copy of one world. BakaLoader shows six kinds, and it labels each one so you can tell who wrote it.

A file pair named `{world}_{stamp}` with no `_backup_` in it is a rolling save. The game writes it, files it under the trimmed name, and never offers it as a world of its own. BakaLoader does the same: it is listed here as a layer of `{world}`, not as a world in the world picker. See [World file formats](World-file-formats).

`AUTO SNAPSHOT` is the game's own rolling backup, written as it saves. The file is named `{world}_backup_auto-{stamp}`. How many are kept and how often they are taken is controlled by three settings on the Settings screen: Backups Kept, Backup Interval: Short (s) and Backup Interval: Long (s). Those go straight to the server as `-backups`, `-backupshort` and `-backuplong`. A fresh profile uses 4 backups, 7200 seconds and 43200 seconds.

`LAST GOOD` is the game's pre-1.0 last known good pair, `{world}.fwl.old` and `{world}.db.old`.

`PRE-RESTORE` is BakaLoader's own safety copy, `{world}_backup_restore-{stamp}`. It is written automatically the moment before any restore, so a restore you regret is itself undoable.

`PRE-1.0 ORIGINAL` is the world exactly as it was before Valheim 1.0 converted it, `{world}_backup_{stamp}` with no kind word in the middle. The game renames the old pair aside during the conversion. See [World file formats](World-file-formats) for what conversion means.

`CLOUD COPY` is the game's cloud sync conflict copy.

`PRE-UPDATE SNAPSHOT` is BakaLoader's copy, `{world}_backup_preupdate-{stamp}`, taken before the server is started on a build that has not opened this world before, and before the app updates the server for you. See [Server updates and the launch guard](Server-updates-and-the-launch-guard).

The stamp format is `yyyyMMdd-HHmmss` in local time. Local, not UTC, because the game writes its own layers with local time and a UTC stamp would sort and read wrong sitting next to them.

## The World saves card

The card on the Dashboard shows the countdown to the next save, the size and time of the last save, and a bar chart of how long the last twelve saves took to write. A slow save is worth noticing. If the bars climb steadily, the world is growing faster than the disk likes.

`OPEN` opens the save data folder in Explorer. Clicking the card itself opens the World Saves dialog, which lists the world's own files with sizes and times, the last five backups, and the folder path. From there, `Backups` opens the Barrow, `Open folder` opens Explorer and `Close` closes it.

If the world has never saved you get "world files not found yet, they are created on the first save", which is normal for a world you just named. A world with no backups yet says "No backups yet. The game lays down a snapshot as it saves, and BakaLoader copies the worlds aside before a build change."

![The World Saves dialog before anything has been saved](images/empty-saves.png)

## When a world's files disagree with its own index

A Valheim 1.0 world keeps an index naming every chunk file and how many objects each one
holds, and then writes the files themselves. The two are a statement and its evidence, so when
a file's own header declares fewer records than the index claims for it, the world on disk has
lost exactly the difference.

From 1.2.6 BakaLoader compares the two. When they disagree it says so in two places, naming
each chunk file with both numbers: as a dialog in front of a start, once per world per
session, and as a panel on the [Settings](Settings-(World)) screen under the World field, so a
host who never presses Kindle still finds out. The panel follows the world the field is
pointed at: pick another world, or switch realm, and it is cleared and asked again, so it can
never leave one realm's warning sitting on another realm's card. The files themselves are read
once per world per session, however many times the panel is painted.

    00_01__0_40.chunk . index says 812, file holds 4

Nothing is stopped over it. The world still loads, the note has a `Start anyway` button, and
the start goes ahead once you have read it. The reason it is loud is timing: a backup taken
before the loss still holds what is missing, and every save from here on writes over a little
more of it, so the Barrow is the first place to go.

## The Barrow

`Backups` in the World Saves dialog, `World backups` in the command palette, or the Backups button on a failed backup notice all open the same overview. It lists every world BakaLoader can see across every profile, with the owning profile, the number of layers, the total size on disk, and when it last changed. A world another profile is running shows a green marker beside it.

If no worlds have been found at all: "No worlds found on disk. BakaLoader looks in each realm's save folder. Start a server once and its world appears here."

![The backup manager with no worlds](images/empty-barrow.png)

Click a world and you get its own panel: the live world at the top, then every layer with its kind badge, size, in game day, and age. Each layer row has `RESTORE` and a red delete chip.

Until 1.2.6 the first realm on a machine was an exception to all of that, and not a small one. Every one of its worlds read as unclaimed, a world it was running right then never showed the green marker, and `Delete` was offered for a world the host side would refuse the moment you had typed its name into the confirm box. The reason was that the first realm keeps no save folder of its own by design, it uses the app wide one, and the overview compared that blank against the folder it was walking, which can never match. The delete gate had always applied the fallback the blank means; the overview did not. It does now, so the realm every host starts on is listed exactly as an added one is.

![The backup overview, listing every world on disk](images/modal-barrow.png)

## Restoring

`RESTORE` asks first. The dialog says: the live world is copied to a fresh safety layer, then the layer you picked replaces the live files, and every restore is itself reversible from the Barrow. Confirm with `Restore`.

![The restore confirmation](images/modal-restore.png)

Some layers add a warning line to that dialog:

A pre-1.0 layer restored onto a converted world says "This is the world as it was before Valheim 1.0. Restoring it puts the old files back, and the game converts the world again on its next save." That is true and it matters. Restoring an old layer un-converts the world, and the next save converts it again.

A pre-update layer says "This is the world as it was just before the server ran a newer build. Restoring it undoes everything played since then."


Under the hood the order is: refuse if a running profile owns this world, copy the live world aside as `{world}_backup_restore-{stamp}`, stage the chosen layer into a sibling folder, prove the staged copy holds a finished save, then swap it in. A failure part way through leaves the original world exactly where it was. You get a toast and a log line naming the safety copy.

## When RESTORE is greyed out

The button tells you why in its tooltip.

"Stop the server first" means a profile is running this world right now. Restoring under a live server would be overwritten by the next save.

"This snapshot holds no finished save, so there is nothing to restore from it yet." means the game was still writing that snapshot when you looked. Valheim writes the `.ok` marker last, so a folder without one is incomplete by definition.

"This layer lost its world file, so there is nothing to restore from it. You can still delete it." means a legacy pair lost one of its halves. Either the `.fwl` survived without its `.db`, or the `.db` survived without its `.fwl`. Both are damaged in the same way, and neither can be put back. The row shows `no world file` beside the size. BakaLoader keeps damaged layers listed on purpose, because a damaged layer can be as big as the world and you should be able to see the space and reclaim it.

## Backups without a world

Delete a world, or move it off this machine, and its backup layers stay behind. Nothing on the machine showed them, and until 1.0.1 nothing here did either, so the disk they held could not be seen or reclaimed.

The Barrow now ends with a section headed **Backups without a world**, described as "layers left behind by a world that is no longer on disk. Restore one to bring that world back, or delete one to reclaim the space.". Each set is listed under the world it names, marked `no world on disk`, with its layer count and total size, and every layer sits on the same row as a live world's layers with `RESTORE` and the delete chip.

A world only counts as gone when it is missing from both worlds subfolders. Every live name in `worlds_local` and in `worlds` is gathered first, and a world in either one claims its layers wherever those layers sit. So a world you keep in `worlds` with its backups in `worlds_local` is not an orphan, and never shows up here.

Restoring one brings that world back. There is no live world to copy aside first, so the layer is simply written out under the world's own name, and the restore is refused if something else has claimed that name while you had the panel open. Deleting one takes the space.

A damaged layer here behaves exactly as it does inside a world: greyed for restore, still deletable. So a set that is only an orphaned `.db` is delete only.

## Deleting a world

`Delete world` sits beside `Backups` in the World Saves dialog and in the Barrow's own panel for a
world. It asks you to type the world's name, keeps the backups unless you say otherwise, and is
refused while a realm is running that world or still selects it. The whole thing is on
[Deleting a world](Deleting-a-world).

## Deleting a layer

The red chip asks "Delete this layer?" and names the file, plus "and everything inside it" for a folder or "and its paired .db" for a legacy pair. It is permanent. Nothing else is touched: deleting a layer never touches the live world.

![Deleting a damaged layer](images/modal-barrow-damaged-delete.png)

## A worked example

Someone dies in a cave and the world reloads without their gravestone. You want the world as it was an hour ago.

Stop the server. Open the Dashboard, click the World saves card, click `Backups`, click Midgard. The panel lists `Midgard_backup_auto-20260711-060000` with the `AUTO SNAPSHOT` badge, 44.9 MB, day 411, 5 hours ago, and one from 6 hours before that. Click `RESTORE` on the 06:00 one, read the confirmation, click `Restore`.

BakaLoader writes `Midgard_backup_restore-20260711-113022` from the current live world, then puts the 06:00 snapshot in its place. Start the server. If it turns out the wrong hour was picked, the restore layer you just created is sitting in the same list.

## Questions people ask

**Do I have to stop the server to restore?** Yes, if the profile that owns that world is running. BakaLoader refuses the restore rather than letting a live save overwrite what it just put back.

**Does BakaLoader delete old backups?** No. The only thing that prunes backups is Valheim's own `-backups` count for its automatic snapshots. BakaLoader's own layers, and every damaged layer, stay until you delete them.

**Where did all my disk space go?** Six or seven layers of a 48 MB world is 300 MB or more, per world, per profile. Open the Barrow and look at the size column.

**Can I copy a world in from another machine?** Copy the world files into the profile's `worlds_local` folder while the server is stopped. BakaLoader refuses to copy a world into a folder that already holds one of the same name, and says so, rather than mixing two save histories together.

**Is there a delete world button?** Not yet. You can delete a backup layer, or delete a whole profile with its isolated save folder. Deleting one world out of a shared folder is a file manager job for now.

## Next

[World file formats](World-file-formats) covers the 1.0 folder format, the one way conversion and how BakaLoader decides what is a world and what is a backup.
