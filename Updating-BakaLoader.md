# Updating BakaLoader

This page is about BakaLoader updating itself. Updating Valheim is a different job with its own page, [Server updates and the launch guard](Server-updates-and-the-launch-guard).

BakaLoader is a folder you unzipped, and an update is that folder being rewritten. The app has to be closed while that happens, and closing the app stops any server it is running. Everything on this page follows from that one fact. New in 1.0.7, BakaLoader tells you a release is waiting, shows you what installing it would cost, and lets you pick the moment, instead of picking one for you.

## How you find out

Three places say the same thing, because all three read the same answer. When there is nothing newer, none of them show anything at all.

### The pill on the Hearth

![The BakaLoader update pill on the Hearth](images/update-pill-hearth.png)

A pill appears in the Server card's button row, beside the Valheim server's own `Update available` pill, reading `BakaLoader 1.0.9 ready`. It is ember rather than amber and it names the version, so the two are never mistaken for each other. Click it to open the update dialog.

Its tooltip already tells you what to expect. With a server up, "A newer BakaLoader is ready. Open it to choose when it installs." With nothing running, "A newer BakaLoader is ready. Open it to install now."

### The version in the sidebar

![The sidebar version with a release waiting](images/sidebar-version-glow.png)

The version at the foot of the left rail normally reads the release you are on and nothing else. When a newer one has been found the line grows: your version, the one that is waiting, and the word `ready`, and it smoulders. Hovering stills the glow and brightens it.

Click it, or tab to it and press Enter or Space, and the same dialog opens. With no update waiting it is a plain version string and does nothing at all.

### The row on the condition bar

![The standing update row with a server running](images/condition-app-update-running.png)

Title `BakaLoader update`. It names the version and then says what will actually happen, which depends on your two Upkeep switches and on whether a world is up.

- Both switches on: "It installs the next time you close the app."
- Checking on, installing off, a server running: "It will not install while a world is up. Open Update BakaLoader to set it for the next restart, or turn auto-update on in Upkeep."
- Checking on, installing off, nothing running: "It will not install on its own. Install it now with Update BakaLoader, or turn auto-update on in Upkeep and it goes in the next time you close the app."
- Checking off: "Update checking is off in Upkeep, so nothing installs itself until you turn it back on."

`Update BakaLoader` opens the dialog. `Upkeep settings` opens the Upkeep card on the Dashboard. `Dismiss` hides the row.

The sentence follows the server. Start or stop a world and the row is rewritten, so it never promises an install that cannot happen. Flip either Upkeep switch and it is rewritten too. When a later check finds nothing newer, the row goes entirely.

A dismissed row is not raised again every few hours for the same release. Only a newer one asks again. Reloading the page does bring it back, because the app replays the announcement on every load.

### When it checks

At launch, during the splash, before any window is shown. Then a timer ticks every hour while the app is open, and a tick asks GitHub only if it has been at least six hours since the last time. Most ticks cost nothing.

The launch step carries a clock, like every step on the splash, and this one's clock is set from what the download inside it is allowed to take rather than from the ordinary forty five seconds. It has to be: a release zip is four megabytes, and on any line slower than about ninety kilobytes a second a forty five second step was given up on every single time, while the work behind it carried on and armed a swap that could then do nothing but give up. So the splash can be held for a minute or two while a new BakaLoader genuinely comes down, which is the point of it. A site that goes quiet does not hold it anywhere near that long: the download's own header deadline and its window with nothing arriving end a dead read inside a minute. Both halves are new in 1.2.6.

That six hour floor is new in 1.0.7. It used to be a day, so a release published while you were hosting could wait until your next launch.

Every tick reads `Check for BakaLoader updates` fresh, so turning it off in Upkeep stops the next one with nothing else to do. Those two, the launch check and the hourly timer, are the only things that go looking for a release on their own. An update that is actually being installed asks GitHub again at that moment, so what goes in is the release that is there then.

New in 1.2.0, that switch governs one more thing BakaLoader does on its own account, and it is the only one. If you are reading a language other than English and BakaLoader has just updated itself, the window opening on the new version finds it has no pack for that version, and fetches one quietly in the background: no bar, no toast, no splash step. With `Check for BakaLoader updates` off, that fetch does not happen either and you keep reading the pack you already have. Opening the globe or the Upkeep card yourself is a different matter: that is you asking out loud, so it reads the release page for the list of published packs whatever the switch says, unless it already has a recent enough answer to hand. What it never does there is fetch a pack you did not press for. See [Languages](Languages).

## The dialog

Opened from the pill, from the sidebar version, or from `Update BakaLoader` on the standing row. It asks the app for a fresh answer every time it opens, so it is never showing you something that stopped being true an hour ago.

It says what it will do before it does anything, and there is no button in it that stops a server.

### With every server stopped

![The update dialog with nothing running](images/update-dialog-stopped.png)

> Nothing is running, so this can happen now. BakaLoader closes, swaps itself for the new version and opens again.
>
> Your profiles, worlds and mods are left alone.

The button is `Update and relaunch now`. Press it and BakaLoader downloads the release, closes every window, swaps the files and starts the new version. A toast confirms it on the way out: "Fetched. BakaLoader closes and opens again on the new version". Any profile with Autostart on comes back up as usual.

Stopped means every server in the app, not just the one in the window you clicked from. Several windows, further down, has the detail.

### With a world up

![The update dialog with a server running](images/update-dialog-running.png)

> Installing it restarts BakaLoader, and that stops your server, so BakaLoader will not do it while a world is up.
>
> Set it for the next restart and the new version installs itself the next time BakaLoader closes.

The only offer is `Update on the next restart`. It does not invent a schedule of its own: it turns on `Auto-update BakaLoader` in Upkeep, which is the switch that already does this job, and you will see that switch flip. The toast reads "BakaLoader installs the new version the next time it closes". If the setting cannot be written the dialog says "That setting could not be saved. Try the Upkeep card." and leaves the button where it was.

On a default install that switch is already on, so the button is confirming what is already true.

Stopping the server is your call, made from the server controls. The dialog will not make it for you and does not offer to.

### Release notes

`View release notes` opens the GitHub page for the release this check actually found, in your browser, so what you read is the version you were just offered rather than whatever is newest on the repository today. When the check handed over no address, the button falls back to the releases page. When neither can be opened, the dialog says "The release page could not be opened from here." instead of doing nothing.

### Later

`Later` closes the dialog and changes nothing. The pill, the sidebar line and the standing row are all still there.

### When it says no

A line under the body says why, in a sentence rather than a code.

| What it says | What it means |
|---|---|
| "A server or a Steam update is still running. Try again once it has finished." | A server somewhere in the app is not fully stopped, or steamcmd is rewriting some profile's Valheim install. |
| "Update checking is off in Upkeep. Turn it back on and BakaLoader can fetch this." | `Check for BakaLoader updates` is off, so nothing may reach out. |
| "BakaLoader just checked. Give it a minute and try again." | The sixty second cooldown on an update you asked for. |
| "Nothing newer came back. BakaLoader is already on the newest release it can see, or the release has not finished publishing yet." | GitHub answered and had nothing newer, or the release has no files on it yet. |
| "The download did not arrive whole, so nothing was installed. BakaLoader is still on the version it was, and trying again in a little while is safe." | The release was found and is newer, and the file that came down did not match the size, or the digest, the release published. Nothing was written over. |
| "BakaLoader could not reach GitHub. Check the connection and try again." | The request failed, or one of the download's clocks ran out. |
| "BakaLoader could not fetch the update right now. Try again later." | Anything else. |

One of them is said before you press anything. With `Check for BakaLoader updates` off, the button is disabled the moment the dialog opens, its tooltip reads "Update checking is off in Upkeep.", and the sentence is already written, rather than waiting for a click that was always going to fail.

## The two switches in Upkeep

They live in the Upkeep card on the [Dashboard](Dashboard-(Hearth)). Both are on in a fresh install.

`Check for BakaLoader updates` decides whether BakaLoader may ask GitHub anything at all. `Auto-update BakaLoader` decides whether a run with nobody watching may install what it found. The second is dimmed while the first is off, because there would be nothing to install from.

| Check for BakaLoader updates | Auto-update BakaLoader | What you get |
|---|---|---|
| On | On | The default. It finds releases, tells you, and installs one the next time the app closes with no server running. You can also install on the spot from the dialog with everything stopped. |
| On | Off | It finds releases and tells you, and installs nothing by itself. The dialog's `Update and relaunch now` still works with every server stopped, because you asked for that one yourself. |
| Off | either, and dimmed | Nothing new is looked for and nothing is installed. A release found earlier in the same run still shows, with the row saying so and the dialog's button disabled. Watch the [releases page](https://github.com/RyanDMcAfee/ValheimBakaLoader/releases) yourself and unzip over the folder when you want to. |

There is one deliberate gap between the two. An update you ask for in the dialog needs only `Check for BakaLoader updates`, because pressing the button is you answering the question the second switch exists to answer. An update nobody asked for needs both.

## How it works

### Finding the release

The check asks GitHub for the latest release of the BakaLoader repository and compares its tag with the version you are running. Newer means an update is available. Anything else, including a repository with no releases at all, counts as up to date. The version you see quoted in the pill, the sidebar and the row is that tag.

The release page address it hands on is kept only when it starts with this project's own releases address, so the notes button cannot be sent somewhere else.

That one answer, the version, the address, whether a server is running and the state of both switches, is built once and read by the pill, the sidebar line, the standing row and the dialog. That is why no two of them can disagree about what is waiting.

The first time a version is seen it raises the row. Later checks that find the same version keep the answer fresh and say nothing, which is what stops a row you dealt with coming back every few hours. A check that gets through and finds nothing newer clears that memory, so a release that was pulled and put back can announce itself again. A check that failed does not clear it, so an outage cannot make the app repeat itself.

### What counts as a server running

Anything that is not fully stopped. Running, Starting and Stopping, obviously. Also a restart in the gap between the old process exiting and the relaunch firing, which is where a crash with Restart on Crash on sits: the status already reads Stopped and a relaunch is scheduled. Also a launch the [launch guard](Server-updates-and-the-launch-guard) has not been given an answer for yet, and an automatic launch that was held and has a retry armed.

A Valheim server update counts too. While steamcmd is rewriting any profile's install, a BakaLoader update waits, for the same reason the server update itself cannot be called off: a half written install is worse than a slow one.

The check is deliberately generous, and it answers "yes, something is running" whenever it cannot work the answer out. Saying a server is up when none is costs you an update that waits a little longer than it had to. Saying none is up when one is costs somebody their world under a file swap.

### Staging

Whether you pressed the button or an unattended run decided to install, the work is the same, and in this order.

1. Read both switches.
2. Ask GitHub for the latest release and compare the tag with the running version.
3. Take the release asset named `ValheimBakaLoader-<version>-win-x64.zip`. A release carries other zips too, the language packs and the client companion, so when nothing has that exact name the fallback is the app's own name SHAPE: `ValheimBakaLoader-` at the front and `-win-x64.zip` at the back, which a release cut under any version string still satisfies and which nothing else this project publishes does. When nothing matches either, the release is reported as carrying no app to install rather than installing whatever else was lying on it. (From 1.2.0 to 1.2.1 the updater took the first zip it found and got a language pack. 1.2.2 made the fallback "the first zip that is not a language pack", which was only right while the packs were the only other thing on a release; 1.2.6 put the client companion there, which sorts first by name and is not a language pack, and the name shape is what replaced it.)
4. Make `%LOCALAPPDATA%\BakaLoaderUpdate` and download the zip into it, under three clocks: a wait for the headers, a wait for the whole body, and a window with nothing arriving in it. The last one starts again on every byte, so a slow line is never mistaken for a dead one. (Until 1.2.13 this was `%TEMP%\BakaLoaderUpdate`.)
5. Count the bytes that arrived against the size GitHub published for that file, and, when the release carries a digest, take the SHA256 of what landed and compare it too. A download that does not match is refused here, and the version you are on is left exactly as it was.
6. When the release carries `SHA256SUMS.txt`, fetch it and hold the zip to the line it gives that file. A release without one is held to step 5 alone, as every release before 1.2.13 was, and nothing is said about it. New in 1.2.13.
7. Open the zip and confirm it really contains BakaLoader: the library `ValheimBakaLoader.dll`, or the launcher.
8. Work out the folder the running app lives in.
9. Ask whether this is still the right moment, and stop if it is not. Step 4 can take minutes on a slow line, and by the end of it the launch may have gone on without this step and opened a window. The swap works by closing the app, and a window that is open may be holding a live server, so once the windows are up this refuses itself: the log says so, and the update goes in the next time you start BakaLoader. New in 1.2.6.
10. Unpack the zip into `update-pending` inside the BakaLoader folder, after clearing out anything an earlier update left there. Every name in the zip is checked before a byte is written, and a name that would land outside that folder refuses the whole release. The launcher is left out when it is the frozen one every release ships, so no update writes that file. New in 1.2.13.
11. Ask step 9's question once more, and start the updater described below only if the answer is still yes.

Only when all of that has worked is the update staged, and only then does BakaLoader close. Nothing in the install has been written over yet: the new files are sitting in `update-pending`, and the copy you are running is untouched. Anything that throws while checking or downloading is reported as a connection problem, and a release that could not be unpacked or an updater that would not start is reported as an update that could not be fetched right now. Either way nothing is touched.

Step 5 is new in 1.2.6, and until then there was nothing of the kind. GitHub reports the size of every file on a release and BakaLoader read that number and never used it, so a zip that arrived short went into step 7, which reads only the archive's own table of contents and passed it. The file swap then unpacked it, wrote a truncated library, and returned success; the app that came back could not load its own code and the window never reappeared. What you were told, meanwhile, was that BakaLoader was already on the newest release it could see.

The size catches a body that arrived short. The digest is the only thing that catches one that arrived at the right length with the wrong bytes in it, which is what a rewriting proxy or a broken cache object produces, and it is compared when the release publishes one. `SHA256SUMS.txt` is the same check from the project's own side, published with the release from 1.2.13 on. All three come from the same release as the zip, so they catch a download damaged on the way rather than one somebody swapped; code signing is what will catch that. A release that publishes none of them is still held to the archive's own readability, exactly as before.

### Closing every window

BakaLoader opens one window per profile with Autostart on, so closing a window is not the same as closing the app: the app stays up while any window remains.

A staged update now shuts the whole thing down. The exit is marked first, before anything is asked to close, because a window can go down between the first ask and the last. Then every open window is asked in turn, each inside its own guard, so one window that will not take the message does not strand the others. Each window shuts its own servers down the proper way, saving the world and stopping the server, rather than being closed out from under them. When the last window has gone, the app exits explicitly rather than trusting the message loop to end on its own.

Before 1.0.7 only the window you clicked in closed. The process stayed alive, and the file swap eventually wrote the new release over a running install.

### The updater

The swap cannot be done by the app while it is running, because the app is the thing being replaced. So staging starts BakaLoader a second time, as the updater: the same library, `ValheimBakaLoader.dll`, started through `dotnet` with `--apply-update`, the process number of the app, the `update-pending` folder and the BakaLoader folder. It opens a small window of its own titled `Updating BakaLoader`, with one line saying what it is doing, and closes it when it is done. The window only appears for a real update: started with nothing waiting in `update-pending`, the updater writes down why and ends without one. It does this.

1. Wait up to four minutes for BakaLoader's process to disappear, which is longer than the slowest world save a close can wait for, then one more second.
2. Look again. If the process is still there, write nothing at all, start nothing, write down why, and stop.
3. Copy every file in `update-pending` into the BakaLoader folder, the launcher last. Each file that is already there is moved aside into `update-rollback` first, so there is something to put back.
4. When a file cannot be set aside or written, put back every file it has already replaced, remove any it added, and write down which file stopped it and why.
5. The launcher is the one exception. A launcher in the download that cannot be read, or that cannot be written into the folder, is let go: the one already installed is kept and the rest of the update stays in, because BakaLoader itself is the library beside it. A launcher with the same bytes as the one installed is not written at all.
6. Remove `update-pending` and, as far as it can, `update-rollback`.
7. Write `RESULT.txt` in `%LOCALAPPDATA%\BakaLoaderUpdate`, saying what happened.
8. Start BakaLoader: through the launcher when it is there and it is the frozen launcher every release ships, otherwise through `dotnet` and the library. A launcher that is taken out from under the start in its first few seconds is followed by a start through `dotnet`.
9. Close its window and end.

The next time BakaLoader starts it reads `RESULT.txt`, writes what it says into the Saga, and deletes it: one ordinary line naming the version you are now on when the update went in, and a warning for anything else, a rollback, an app that would not close, a launcher that was let go or missing, a start that went wrong. [Troubleshooting](Troubleshooting#what-resulttxt-says) has every line it can say. Whatever the updater could not delete from `update-rollback` goes at the same start, or at the next update.

Why it works the way it does. Until 1.2.13 the swap was a small PowerShell script, windowless and self deleting, that BakaLoader wrote into a temp folder and started hidden. On 2026-10-11 Windows Defender scored a self update as a dropper, and the verdict came from what happened rather than from any file: `powershell.exe` fetching a zip, writing files beside an exe, starting that exe, and a startup entry naming it. Every self update on every PC repeated that shape. Now nothing in an update is a script and nothing is hidden. The download and the unpacking are BakaLoader's own code while it is running; the copy is BakaLoader's own code under `dotnet`, the host Microsoft signs, in a window you can see; and no part of an update touches the startup entry at all. Start with Windows is only ever changed by its own switch.

The updater is loaded from the very library it replaces. Windows lets a file that is running as part of a program be renamed even though it cannot be written over or deleted, which is why every file is moved aside rather than written over in place, and why `update-rollback` can still hold a file or two until the updater has ended.

The part of an update that swaps the files belongs to the version you are LEAVING, not the one arriving. So the update INTO 1.2.13 is still swapped by 1.2.12's PowerShell watchdog, which leaves its note in `update-report.txt` as it always did, and 1.2.13 reads that note too. The first update the updater does is the one out of 1.2.13.

The copy goes into the folder BakaLoader runs from, which is why that has to be a folder you can write to. Program Files is not. See [Install and first run](Install-and-first-run).

### The launcher never changes, from 1.2.8

`ValheimBakaLoader.exe` is not the program. It is a launcher the build tools generate, 353,280 bytes of generic startup code whose only job is to load `ValheimBakaLoader.dll` beside it, and that library is where all of BakaLoader actually lives. The only thing in the launcher that ever changed from one release to the next was the version number written inside it: the 1.2.6 and 1.2.7 launchers differ in fourteen bytes, and all fourteen are that number.

Fourteen bytes was enough to cost somebody their server. On 2026-10-04 Windows Defender's local scoring model looked at a freshly written 1.2.7 launcher on a host's PC, decided it was a trojan, quarantined it, and took BakaLoader and the live world it was running down with it. The file had no history anywhere, it is not signed yet, a script had just written it, and a startup entry pointed at it, which is a shape that model does not like.

So from 1.2.8 the launcher is frozen. Every release ships the same bytes, the ones from 1.2.6 that have been running on hosts' machines since the end of September with nothing said about them anywhere. And because every release ships the same launcher, the update finds the two hashes equal and does not write the file at all, and from 1.2.13 it is left out when the release is unpacked, so it never even reaches the updater: no new bytes, no new timestamp, nothing for a scoring model to form an opinion about. A future release that genuinely needs a new launcher hashes differently and is copied exactly as before.

One update still writes the launcher, and it is the update into 1.2.8 itself. The script that swaps the files is written by the version that is installed, so what runs is 1.2.6's or 1.2.7's watchdog, and neither of those knows to compare hashes. Coming from 1.2.6 the launcher is copied once more: the same bytes over the same bytes, so the file ends up with a new write time and nothing else, and the hash on your disk never changes. Coming from 1.2.7 the frozen launcher replaces the 1.2.7 one, which is the last time that file changes at all, and the bytes it changes to are the ones that have been running everywhere since the end of September. From 1.2.8 on it is 1.2.8's watchdog that runs, and no update writes the file again; from 1.2.13 on it is the updater above, which leaves it alone the same way.

One thing to expect from this. Right click `ValheimBakaLoader.exe`, open Properties, look at Details, and the version it shows reads `1.2.6` whatever release you are on. That is the launcher's own version and the only place it appears. BakaLoader's version is the library's, and it is what the window shows, what the sidebar and the status bar read, what the log says, and what the update check holds against the newest release on GitHub. If you want to know which release you are on, read it in the app.

BakaLoader is still not code signed. A signature is the proper answer to this whole class of trouble and it is a separate piece of work; freezing the launcher is what could be done now, for everybody, without waiting on it.

### The sixty second cooldown

An update you ask for goes out straight away instead of waiting for the six hour floor the quiet checks honour. Sixty seconds is the floor under that. Press the button twice inside a minute and the second press says "BakaLoader just checked. Give it a minute and try again."

The clock belongs to the app rather than to a window, so every window's button shares it.

It only starts once a request is really about to go out. A press that was turned down because a server is running does not burn a minute you never spent.

### Several windows

Every server session, in every window, registers itself with one list that belongs to the whole app. A profile that is removed, a profile that is renamed and a window that closes all take their sessions back out of it. The list is keyed by the session itself rather than by name, because two profiles in two windows can carry the same name and both of their servers are real.

When something asks whether a server is running, it reads that list together with the window's own. Before 1.0.7 it read only the window's own, so with two profiles set to Autostart the second window answered "nothing is running" while the first had a live world, and the update went ahead on that answer.

See [Multiple servers](Multiple-servers).

### Updates that install themselves

Two paths, both needing `Auto-update BakaLoader` on.

**At launch.** The splash checks for a release before any window is shown. If one was staged, the app closes instead of opening windows, and the updater brings the new version up.

**On a restart.** Every restart path asks first. If the switch is on, no other server anywhere in the app is busy, and no Valheim update is running, it stages the update, closes every window and abandons the restart. The new version comes up and starts the server itself. If any of those is not true the restart happens normally, and the update waits for another one.

## Questions people ask

**Will it stop my server to install an update?** No. With a world up the dialog's only offer is the next restart, and no automatic path installs while anything is running either. Stopping is yours to do.

**It says a server is still running and I only have one.** Check the other windows: BakaLoader opens one per profile with Autostart on. Then check that the one you know about is really stopped rather than mid restart, held by the launch guard, or waiting on an armed retry after a crash. A Valheim server update running for any profile also counts.

**The update button is greyed out.** `Check for BakaLoader updates` is off in Upkeep. The dialog says so in the line under the body and in the button's own tooltip.

**It closed for an update and came back on the old version.** The Saga says why, from what the updater wrote in `RESULT.txt`. The updater waits four minutes for the app to exit and refuses to write anything if the process is still there, and a file it could not replace puts every other file back. Both are the safe outcome rather than a broken one, and nothing was half written. Try again, and if it keeps happening look for a window or a server process that is not going away, or at what the Saga names.

**Where does the download go?** `%LOCALAPPDATA%\BakaLoaderUpdate`. The zip is deleted as soon as it is unpacked into `update-pending` in the BakaLoader folder, and `update-pending` is deleted once the updater has copied it in. `RESULT.txt` stays in `BakaLoaderUpdate` until BakaLoader next starts and reads it.

**What is the small Updating BakaLoader window?** The updater, copying the new files in while the app is closed. It closes itself once BakaLoader is started again. A console window can flash for a moment as it starts; BakaLoader closes it rather than hiding it.

**Does updating touch my worlds, mods or profiles?** No. None of those live inside the BakaLoader folder. The update rewrites the app folder and nothing else. Your language packs are safe for the same reason: they are kept beside `userprefs.json` rather than in the install, so neither an update nor a reinstall can take them with it.

**Can I just update it by hand?** Yes. Turn both switches off, download the zip from the releases page and unzip it over the folder with the app closed. It is the same files the updater would copy.

**What is the difference between this and the `Update available` pill next to it?** That one is Valheim. This one is BakaLoader. See [Server updates and the launch guard](Server-updates-and-the-launch-guard).
