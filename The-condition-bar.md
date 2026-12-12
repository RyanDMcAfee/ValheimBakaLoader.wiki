# The condition bar

A toast tells you something happened and then goes away. That is fine for confirming what you just did, and useless for something that is still true five minutes later.

So anything that is still true and still wants an answer goes into a bar above the page instead, and stays there until it is answered or dismissed. One at a time, worst first.

![A condition standing above the page](images/bar-mod-updates.png)

The order it picks from, worst first: a held start; then the three errors, a failed world save, a failed backup and a crash; then the three rows about a loader that is wrong right now, a world running without its mods, BepInEx did not load and a BepInEx file is gone; then an update running and a plugin that did not install. After those come the notices, in this order: BepInEx is looked after, a BakaLoader update, the BepInEx question, BepInEx was left as it was, a BepInEx update queued, a BepInEx update waiting, what a restart window wrote, a stop that ended without a save, a save folder an older build left behind, a Gale profile that changed, mods with updates and a restart pending.

A held start comes first because nothing else matters while the server is refusing to come up. The errors outrank the update row on purpose: a world that failed to save is worth more of your attention than a download you can watch later.

Three places in that order are worth explaining. A save folder an older build left behind is ranked by WHEN rather than by how bad it sounds. Most of what that row can say is a standing fact: worlds in two folders, or a folder the app reads that is there holding nothing, are states only you can end, with Explorer, and they sit there until you do. Both of them can be true while a server is up, so ranking the row above a world save that has just failed would mean the bar drew a sentence you had already read instead of the one with minutes of play still in memory behind it. It stays above the two rows that are only lists.

The other two are the BepInEx pair. `BepInEx is looked after` sits above the BakaLoader update because it is the one row here raised by a press you just made, and a standing BakaLoader update would otherwise leave that press with no answer at all. `BepInEx update waiting` sits below it because that row answers itself: the pack goes in the next time every server on that BepInEx is down with nobody pressing anything, and the row above the mod table says the same thing in the hall you would be looking at anyway. An app update needs a press.

The bar follows you across every screen, so a held start is not something you only see if you happen to be on the Dashboard.

## Updating

Title `Updating`. Shown while a Valheim server update is running. The message names the phase, with a real progress bar when the size is known and a working bar when it is not.

`Backing up worlds`, `Asking Steam to download the update`, `Steam is downloading: 412 of 848 MB`, `Running steamcmd`, `Verifying the install`.

![An update downloading](images/bar-update-downloading.png)

`Stop waiting` appears only while BakaLoader is waiting on the Steam client. It stops the watching, not the download. In every other phase the button is disabled and reads `Updating`, and the service refuses the stop outright, so a steamcmd run, a worlds backup and the verify pass cannot be called off. A half written install is worse than a slow one.

Stopping the wait is quiet. The row goes back to whatever stood before the update and one toast says "Update stopped. Steam keeps downloading on its own." No red row, because nothing failed.

`Hide` hides the row. Nothing is cancelled.

Full detail in [Server updates and the launch guard](Server-updates-and-the-launch-guard).

## Update waiting, or Build changed

Title `Update waiting` or `Build changed`. This is the launch guard's question when nobody was at the keyboard to answer the dialog: an automatic start, a scheduled restart, an empty server restart or a crash relaunch.

![A held start](images/bar-launch-hold.png)

The message is the same text the dialog would have shown. The buttons are the same choices: `Update server`, or `Open Steam` when BakaLoader cannot do the update itself, or `Back up worlds and start` for a build change, plus `Start anyway` or `Start without backup`.

`Not now` leaves it: "Left as it is · the server stays down until you start it."

If an update was tried from here and failed, the failure is written across the same row and the actions come back:

![A failed update, with the start still held](images/bar-update-failed.png)

## A plugin did not install

Title `A plugin did not install`. Severity warning. One of the small plugins BakaLoader puts beside the server could not be written, usually because the file was locked or the folder is read only.

The message names the first one in full, then counts the rest: "And 2 more plugins did not install." `Open the log` goes to the [Log](Log-(Saga)) screen, which has every one of them.

![A plugin that did not install](images/bar-plugin-failure.png)

The server still starts. The feature that plugin powers is off, and BakaLoader tries again at the next start. The same names also appear on the [Mods](Mods) screen, in a line that cannot be dismissed, because the gap is still there after the bar has been waved away.

Since 1.2.0 BepInEx itself is the first entry in that pass, because every plugin under it loads through the loader. So a start that tried to put BepInEx in and could not is named on this row like any other one, and the start still happens with whatever loader is there. See [BepInEx](BepInEx).

## Save folder left behind by an older build

Title `Save folder left behind by an older build`. Severity error, and added in 1.2.9. Raised when this server's worlds are sitting in a folder a build before 1.2.9 created from a path with an environment variable still in it, and the folder the app reads now is not there.

> A build before 1.2.9 put this server's worlds in H:\VGame_Modding\ValheimBakaLoader\%USERPROFILE%\AppData\LocalLow\IronGate\Valheim\servers\Sulniel_Dev, because the save folder was stored as a name with a variable in it and nothing filled the variable in. BakaLoader reads C:\Users\you\AppData\LocalLow\IronGate\Valheim\servers\Sulniel_Dev now, so those worlds are out of its sight until that folder is moved.

It is an error rather than a notice because a server started on an empty save folder generates a brand new world, and that is the state this row is warning you out of.

`Move the folder` moves it, and that is the only thing that ever moves it: the row is raised by a read and nothing happens until you press. A move that cannot be a move is refused before anything is touched, and the reason is said in words, including the one case where a server is up and writing to one of the two folders. The move also takes away the empty directory chain it lifted the folder out of, as far up as the BakaLoader folder and no further, so the repair leaves nothing behind for the next check to find. The cards built on those worlds, the Worlds list and the Dashboard's world line, are read again straight after a move rather than waiting for the next server switch.

When there are worlds in **both** folders the row says so, names both paths and offers no move. Merging two sets of worlds is a decision about worlds, so it is left to you with Explorer open, and `Check again` is how you tell the row you have done it.

There is a third thing it can say, and it is the one with real loss in it: the worlds are in the folder the old build made, and the folder BakaLoader reads **is** there and holds no worlds at all, which is what a save folder the game has never written to looks like. No move, because moving into a folder that already exists would be a merge; the sentence names which of the two folders holds the worlds, and says that a start would come up on a brand new world. Move the contents across in Explorer with the server stopped.

And a fourth, for an install that has been started from more than one working directory: the worlds are in **more than one** old folder. A shortcut carrying its own `Start in` and a service-style launch anchor a relative path in different places, so the old build left its mess wherever it happened to be running from each time. Every folder is named and nothing is moved, because moving one of them and leaving the other would look like a finished repair.

A folder holding no worlds never raises this row, whichever of the two it is. An empty directory is what a move or a by-hand repair leaves behind, and a row over one of those would be a permanent row about nothing, sitting above every other row this server has.

The bar is one row about the server on screen, so the log carries the rest: one line per server at startup for any whose worlds are in the old place, and a line after a start that refused over a missing save folder saying where that server's worlds are and which of the four shapes the bar will have a sentence for.

It is checked on the first frame, after every server switch, and after a `Save Config`, because the stored save folder is a per-server field and a save can change it. A host who already moved the folder by hand never sees the row at all.

`Check again` is on every one of the four, and it is the row's answer to "when does this go away": now, if you have just sorted the folders out. It asks the disk there and then and says what it found, so a disk that has not changed is not a button that looks broken. Dismissing the row is remembered for that exact state of the folders, which is what the unattended BepInEx notice does and for the same reason: three of the four things this row can say stand until somebody moves folders about, so a dismissal that only cleared the bar meant reading the same sentence after every launch, every server switch and every save. The moment the folders change, it is a different state and the row returns saying the new thing.

Across drives is the ordinary case for this move rather than the odd one, since the folder it is moving from is inside the BakaLoader install and the one it is moving to is under the user profile. Same drive is a rename. Different drives copy, count what landed and only then delete, so a copy that fails part way leaves the worlds where they were and the row simply offers the move again. See [Troubleshooting](Troubleshooting) and [Settings (World)](Settings-(World)).

## World save failed

Title `World save failed`. Severity error. The server reported a failed save.

> The server could not write the world to disk (4200ms). Everything played since the last good save is only in memory. Check free disk space, and whether anything else has the world files open.

![A failed world save](images/bar-save-failed.png)

This one deserves attention immediately. Everything since the last good save is only in RAM, and a crash or a hard kill loses it. The usual causes are a full disk, a backup tool holding the files, or antivirus scanning the save folder.

`Open the log` goes to the log.

## Backup failed

Title `Backup failed`. Severity error. The pre-launch or pre-update copy aside did not work, so the server was not started.

> The worlds could not be copied aside, so the server was not started.

![A failed backup](images/bar-backup-failed.png)

`Backups` opens the Barrow. See [Worlds, backups and restore](Worlds-backups-and-restore).

The server staying down is the point. A backup that quietly copied nothing used to let the start through. It does not any more.

## Server crashed

Title `Server crashed`. Severity error.

> The server process stopped on its own. BakaLoader is relaunching it.

or, with Restart on Crash off:

> The server process stopped on its own. It stays down until you start it.

![A crash with a relaunch pending](images/bar-crash-relaunch.png)

`Open the log` goes to the log, where the reason usually is.

## The BepInEx rows

New in 1.2.0. BepInEx is the loader every mod runs under, and a restart window can now move it while nobody is watching, so what that window came to has to be said somewhere that outlives the moment. These nine rows are that somewhere. What each of them is really about is on [BepInEx](BepInEx); this is the list of what you can meet on the bar.

Title `This world is running without its mods`. Severity warning. The server is up, this profile has mods, and the loader under it is missing, broken or unrecognised.

> BepInEx is not loading here, so all 14 mods on this server are doing nothing and the people on it are playing plain Valheim. Stop the server, put BepInEx back, and start it again.

There is nothing to press but `Dismiss`, because the fix is to stop the server, and no button on a bar should do that to a world with people on it.

Title `BepInEx did not load`. Severity warning. The server has been up a while with BepInEx installed and the loader never wrote its log, so nothing in the mods list ran. `Read the wiki page` opens the list of what to check.

Title `A BepInEx file is gone`. Severity warning. A file BakaLoader's own note lists is no longer on disk, and it names it: "winhttp.dll is gone from this install, so BepInEx would not load. An antivirus taking that file is the usual cause." `Put the missing files back` fetches the exact version the note names and puts it back.

Title `BepInEx is looked after`. Severity information. Raised by a press rather than by something standing: you handed BakaLoader a BepInEx pack address of your own, by pasting the pack's own link into `Add from Thunderstore` or by typing another one into the install dialog, while BakaLoader is already looking after the loader. Your link is neither quietly obeyed nor quietly ignored. Instead the row says where the setting is, and `Open the setting` opens the Upkeep card and lights the switch.

The question row has no fixed title, because the question depends on what is on your disk: `Let BakaLoader look after BepInEx?` with nothing installed, or `BepInEx is already here. Let BakaLoader look after it?` with a loader already there. It stands on the bar until you answer it, for the sake of a host who never presses Start and would otherwise never be asked. The two buttons are `Yes, look after it` and `No, I will handle it`, and either one answers it everywhere. `Dismiss` is not an answer: nothing is written, the setting is left exactly as it was, and the row comes back with the next status read.

Title `BepInEx update queued`. Severity information, or a warning once a try has not run. You said yes to a write while a server on this install was up, and it goes in the next time every one of them is stopped. The row names the version and the servers still up, and why the last try did not run when one did not. `Stop, install and start again` stops them, writes and starts again the ones it stopped; `Cancel the update` takes the queue off. It sits just above the waiting row, because it is your own press and the waiting row is not.

Title `BepInEx update waiting`. Severity information. A newer pack is ready and another server on this install is still up, so the write is waiting for it, because every server on an install loads the same loader. The row names the version, and the servers it is waiting for while it still has a list of them to name. From 1.3.3 it goes in on its own at the next moment all of them are down: a restart window, the stop of the last one, or just before the next start, while BakaLoader keeps BepInEx up to date. Two servers that restart on their own schedules are never both down by themselves, so the row carries `Stop, install and start again`, the same press the queued row has: players get a one-minute warning, the servers stop, BepInEx goes in and the same servers start again.

Title `BepInEx was left as it was`. Severity information, or a warning when the window actually failed at something. A restart window looked at the loader and wrote nothing, and this is the reason, whether that is a pack too new to take unwatched, a pre-release, a file something had open, an install another mod manager drives, or a core newer than the pack. What it offers depends on the reason: `Install it now` where the pack is simply one you may take now (with a server on this BepInEx up, it asks whether to queue the write or stop the servers now, and the row stays until that is answered), `Try again` where a file was locked, and `Read the wiki page` where the next move is yours to choose rather than a button away. `Close` puts it away.

Title `BepInEx was updated at a restart`. Severity information. What the last unattended write came to, said once, because you were not at the keyboard for it: which version it went from and to, and the backup folder holding everything it replaced. A write that stopped part way and was undone takes the same slot under its own title, `A BepInEx write here did not finish`, and says what is true of that case, which is that the loader you have is the one you had and nothing was updated. `Close` is what tells BakaLoader to stop sending it.

## BakaLoader update

Title `BakaLoader update`. Severity information. New in 1.0.1: this appears when a newer release exists.

The row names the version and then says what will actually happen. Rewritten in 1.0.7, because what can happen turns on whether a world is up as much as on the two Upkeep switches, and the old wording promised an install that could not run.

With both switches on:

> BakaLoader 1.0.9 is available. It installs the next time you close the app.

With update checking on, installing off, and a server up:

> BakaLoader 1.0.9 is available. It will not install while a world is up. Open Update BakaLoader to set it for the next restart, or turn auto-update on in Upkeep.

With update checking on, installing off, and nothing running:

> BakaLoader 1.0.9 is available. It will not install on its own. Install it now with Update BakaLoader, or turn auto-update on in Upkeep and it goes in the next time you close the app.

With update checking off:

> BakaLoader 1.0.9 is available. Update checking is off in Upkeep, so nothing installs itself until you turn it back on.

![The row in the second of those states, with both Upkeep switches in frame](images/condition-app-update-running.png)

`Update BakaLoader` opens the update dialog, which says what installing would cost before it does anything, offers the release notes, and offers the one thing you can safely do about the release from where you are standing. Before 1.0.7 this button read `See what changed` and went straight to a browser, which skipped the part where you find out that installing closes the app and takes the server with it.

`Upkeep settings` goes straight to the switches. `Dismiss` hides the row.

The row is redrawn whenever the answer behind it changes: on every server start and stop, when either Upkeep switch is flipped, and after the dialog's own actions. When a later check finds nothing newer, it is cleared outright.

The whole of it, including what the dialog offers in each state, is on [Updating BakaLoader](Updating-BakaLoader).

## Gale profile changed

Title `Gale profile changed`. Severity information. Only for a server that follows a Gale profile, and only when a check found mods to add or update that you have not unticked and the profile has changed since you last approved or dismissed it. The message gives both counts, for example `2 to add, 1 to update.` `Review` opens the approval dialog. A check that could not reach Gale never raises it, and takes down one an earlier check raised.

Unlike the other rows, dismissing this one is written to the server's profile: it holds until the profile changes in Gale again, across a reload and a restart. See [Gale profiles](Gale-profiles).

## Mod updates

Title `Mod updates`. Severity information.

> 2 mods have newer versions on Thunderstore. New versions load the next time the server starts.

`Review in Mods` goes to the [Mods](Mods) screen and closes the row on the way, the same as `Dismiss` (new in 1.3.4): the same number of updates does not raise it again.

New in 1.3.4, while the row stands with you on the Mods screen, where the list it talks about is already in front of you, `Dismiss` counts down from ten, for example `Dismiss (7)`, and closes the row when it reaches nothing, the same as a press on it. The count waits while the pointer is on the bar or a button of it has the keyboard, while the window is behind another one or minimized, and while another row has the bar. Leave the Mods screen and the count stops and the row stays, with a plain `Dismiss`; come back with the row still up and it starts from ten again.

## Restart pending

Title `Restart pending`. Severity information. New in 1.0.8, and the lowest priority row of them all, so it never stands in front of anything that matters more.

> Saved settings differ from what the running server started with. They apply at the next restart.

![Settings saved while the world was up](images/restart-pending-row.png)

Valheim reads its whole configuration off the command line when it launches, so a running server keeps what it started with no matter what is on disk. The change you saved is real, it is written, and it is simply not in force yet. This row is where you find that out, instead of wondering why the world plays the same as it did before you saved.

`Restart` is the same warned restart the Hearth button runs, not a bare stop. It refuses while a server update is running, asks the [launch guard](Server-updates-and-the-launch-guard), and then counts down with warnings to the players in game. An empty server restarts straight away.

### What it compares

BakaLoader builds the command line the profile would launch with right now, from the settings saved on disk, and compares it flag by flag with the one the live server is actually running. Order does not count, because two sets of modifiers in a different order launch the same server and saying otherwise would ask you to restart for nothing. The comparison is made for each server against its own profile, so a background realm is judged on its own settings rather than on whichever one you happen to be looking at.

Anything it cannot read or cannot compare is answered as no difference. A restart you did not need turns everyone on the server out for nothing, so the doubt falls that way.

The command line carries your server password, so what travels to the page is a short fingerprint of it and never the line itself.

**It covers** the server name, port, world name, visibility, save folder, save interval, the three backup values, the password, crossplay, the world preset or the five modifier dials, world keys, and any extra launch arguments.

**It does not cover** anything that never reaches the command line: RCON and its port and password, Restart on Crash and its delay, Empty-Server Restart and its delay, Scheduled Restart and its interval, writing server logs to file, the server executable path, and the password validation switch. Change one of those while the server is up and no row appears. The restart still picks them up, because a relaunch reads the whole profile again. It is only the noticing that is limited to the command line.

A stopped server is never pending. Its next start reads the profile anyway.

### Dismissing this one

Dismissal is keyed to the settings themselves, not to the row. Wave it away and that exact saved set stays quiet. Save a different change and the row comes back, because it is news again. It also comes back on a page reload, and it clears itself when the server stops, when a restart takes the settings in, or when you put the settings back the way they were. Switching to another server clears it too, because the settings you waved away belonged to that realm.

See [Settings (World)](Settings-(World)) and [Running the server](Running-the-server).

## Dismissing

Every condition has a dismiss button, usually labelled `Dismiss`, sometimes something more specific like `Hide` or `Not now`.

Dismissing hides the row. It does not fix anything and it does not cancel anything. A held start that you dismiss leaves the server down. An update that you hide keeps updating. A plugin failure you dismiss comes back as news if the same plugin fails again with a different error.

Two rows remember what you waved away rather than simply hiding. A dismissed `BakaLoader update` is not raised again by the checks that keep running every few hours, because a version is announced once per run: only a newer release asks again. A dismissed `Restart pending` is keyed to that exact set of saved settings, so the next change you save raises it again. Both come back on a page reload, because nothing about a dismissal is written to disk.

The BepInEx rows added in 1.2.0 behave differently from each other, and each in the way that row deserves.

Dismissing the question is not an answer at all: nothing is written, the setting is left as it was, and it is put again the next time the window opens. That is the same bargain the dialog makes with Escape.

`BepInEx was updated at a restart` and `BepInEx was left as it was` carry their own `Close` beside the usual `Dismiss`, and the two are not the same press. `Close` tells BakaLoader that outcome has been read and it stops sending it, so the row does not come back on a page reload. `Dismiss` only takes it off the bar, and the next status push puts it straight back, because as far as BakaLoader knows nobody has read it yet. Neither is written to disk, so closing and reopening BakaLoader clears that outcome whether you read it or not.

The rest are facts about the install rather than announcements: they clear when the install stops being that way, and not before.

## Questions people ask

**Only one shows at a time. What about the others?** They are queued by severity. Deal with the one showing and the next appears.

**The bar pushed my page down.** By design. It sits above the page rather than over it, so it never covers a button you were about to press.

**Can I turn it off?** No. Every condition in it is something that needs an answer. Dismiss the individual ones you have read.
