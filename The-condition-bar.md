# The condition bar

A toast tells you something happened and then goes away. That is fine for confirming what you just did, and useless for something that is still true five minutes later.

So anything that is still true and still wants an answer goes into a bar above the page instead, and stays there until it is answered or dismissed. One at a time, worst first.

![A condition standing above the page](images/bar-mod-updates.png)

The order it picks from, worst first: a held start, then the three errors, a failed world save, a failed backup and a crash, then the two warnings, an update running and a plugin that did not install, then the two notices, a BakaLoader update and mods with updates.

A held start comes first because nothing else matters while the server is refusing to come up. The errors outrank the update row on purpose: a world that failed to save is worth more of your attention than a download you can watch later.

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

## BakaLoader update

Title `BakaLoader update`. New in 1.0.1: this appears when a newer release exists.

> BakaLoader 1.0.2 is available. It installs the next time you close the app.

With auto update off it says the truth instead:

> BakaLoader 1.0.2 is available. Auto-update is off, so it waits until you turn that on in Upkeep.

![A BakaLoader update available](images/bar-app-update.png)

`See what changed` opens the releases page in your browser. If the app cannot reach a browser it opens the Upkeep card instead and says so, rather than showing an error. `Upkeep settings` goes straight to the switch.

## Mod updates

Title `Mod updates`. Severity information.

> 2 mods have newer versions on Thunderstore. New versions load the next time the server starts.

`Review in Mods` goes to the [Mods](Mods) screen.

## Dismissing

Every condition has a dismiss button, usually labelled `Dismiss`, sometimes something more specific like `Hide` or `Not now`.

Dismissing hides the row. It does not fix anything and it does not cancel anything. A held start that you dismiss leaves the server down. An update that you hide keeps updating. A plugin failure you dismiss comes back as news if the same plugin fails again with a different error.

## Questions people ask

**Only one shows at a time. What about the others?** They are queued by severity. Deal with the one showing and the next appears.

**The bar pushed my page down.** By design. It sits above the page rather than over it, so it never covers a button you were about to press.

**Can I turn it off?** No. Every condition in it is something that needs an answer. Dismiss the individual ones you have read.
