# Automatic restarts

Three things can restart the server without you: it emptied, the clock came round, or it crashed.
All three are switches on the [Settings](Settings-(World)) screen, and all three go through the
[launch guard](Server-updates-and-the-launch-guard) the same way a restart you pressed does. A fourth
switch stops the server instead once it has sat empty, and can shut Windows down after it: see
[Stop when empty](#stop-when-empty).

None of them can run while a Valheim server update is rewriting the install. They are refused with
the same sentence every other start gets: "An update is running for this install. Wait for it to
finish." See [Updating the server](Updating-the-server).

## What a restart comes back up on

Whatever you last saved. A relaunch reads the profile again in the moment before it launches, so a
setting changed while the world was up is in force the moment the server is back. That covers all
three restarts on this page, the restart that carries mod updates in with it, the `Restart` button,
and a held launch that gets retried later.

Before 1.0.8 it did not. A relaunch reused the settings the session had been started with, so a
change saved while the server was up did nothing until somebody pressed Stop and then Start, or
closed and reopened BakaLoader. World difficulty was the worst of it: a new set of dials could be
ignored through a whole day of scheduled restarts, with nothing on screen to explain why.

### How it works

The relaunch asks the profile for its saved settings and builds the command line from those instead
of reusing the ones in hand. It is the session's own profile that is read, so a realm restarting in
the background comes back on its own settings rather than on whichever ones are on screen.

It never refuses over this. If the settings cannot be read, the relaunch keeps the ones the server is
already running and writes a line to the [Log](Log-(Saga)):

> The saved settings for this profile could not be read, so the relaunch uses the ones the server is already running.

When the refresh does change the command line, that is logged as well, and only then, so a nightly
restart of an untouched profile does not say the same thing forever:

> Relaunch uses the settings saved on disk

While the server is up and what is saved differs from what it started with, the
[condition bar](The-condition-bar) carries a `Restart pending` row with a `Restart` button on it. You
do not have to use it. The next scheduled or empty server restart takes the change in by itself.

## Restart when empty

Turn on Empty-Server Restart and set a delay, 5 minutes by default. When the last player leaves, a timer starts. When it fires, BakaLoader checks the server is still running and still empty, asks the launch guard, and restarts with no countdown because there is nobody to warn.

An empty server is also checked for pending mod updates, which is a separate thing from this switch. See below.

## Stop when empty

New in 1.3.1 (issue 28). For a server that should not sit up all night with nobody on it.

### How to use it

Open Settings, then `ADVANCED`. Under Restart when empty there are two more switches:

- **Empty-Server Stop**, "Stop when empty for 5 min". It uses the same Empty Delay box as the restart.
- **After the Stop**, "Shut Windows down after the stop". It can only be moved while the stop switch is on.

Press `Save Config`. You do not need to restart the server for either switch: they are read from the
saved profile each time the last player leaves.

When the last player leaves, a timer starts. If somebody joins before it runs out, the timer is
cancelled, and the next time the server empties it starts again from the beginning. If nobody comes
back, BakaLoader saves the world and stops the server, and it stays stopped until you start it.

With After the Stop on, Windows is asked to shut down once the server has stopped. Windows shows its
own notice for one minute first, with the words "BakaLoader: the Valheim server stopped after sitting
empty. Windows shuts down in one minute; run shutdown /a to cancel." To keep the PC on, open a command
prompt and type `shutdown /a` before the minute is up. When the minute runs out Windows closes any
programs that are still open without asking them to save, the way every timed shutdown does, so do
not leave unsaved work open on a machine with this switch on.

Restart when empty and Stop when empty are one choice. Turning one on turns the other off.

### How it works

The timer starts on the moment the last player leaves, the same as the restart timer. A server that
comes up and is never joined has nobody leaving, so it is not stopped. When the timer runs out,
BakaLoader checks again that the server is still running, still empty, and that Stop when empty is
still on in the saved profile. A switch you turn off during the wait is off when it ends.

The stop goes the same way as pressing Stop. With RCON on, the world save is asked for first and the
close request waits for the save line; with RCON off, the close request goes out at once and Valheim
saves on its own way down. Nothing is launched, so the launch guard is not asked anything. The stop is
one you asked for, so Restart on Crash does not treat it as a crash and does not bring the server back.

The empty server check for mod updates (below) stands aside while a stop is due. Restarting for updates
would bring the server back up with nobody on it and nobody leaving to start the stop again, so it would
run empty all night. The stop goes first, and the log says the updates were left for later.

Windows is only asked after the server has really stopped. If the stop hangs, Windows stays on. If
Windows refuses the shutdown (one is already pending, or the account is not allowed to shut the PC
down), the log says so and the server stays stopped.

If both switches are on in a profile (a file edited by hand can say that), the stop wins and the log
says once that the restart switch was ignored.

The log lines, in order, look like this:

> Server is empty; stopping in 5 minute(s), then Windows shuts down.

> Server still empty; stopping now.

> The server stopped after sitting empty; Windows shuts down in 60 seconds. Run shutdown /a in a command prompt to cancel.

and a join during the wait writes "A player joined; the empty-server stop is cancelled."

## Restart on a schedule

Turn on Scheduled Restart and set an interval in hours, 6 by default.

The timer is deliberately set to fire early: it works out how long the countdown needs and starts the countdown that much before the mark, so the restart happens on the hour rather than starting its warnings then.

## Relaunch after a crash

A crash is a non zero exit that was not the result of a stop you asked for. If Restart on Crash is on, BakaLoader waits the crash delay, 10 seconds by default, and starts the server again through the launch guard.

Either way the condition bar says what happened: "The server process stopped on its own. BakaLoader is relaunching it." or "The server process stopped on its own. It stays down until you start it."

## When the guard holds one

An automatic restart still has to answer the launch guard's question, and there is nobody at the
keyboard to answer it. So the question goes into the [condition bar](The-condition-bar) and the
restart is held.

It is not dropped. The question is asked again later, and the gap follows whatever triggered it: a
scheduled restart waits its own interval, an empty server restart waits its own delay, a crash
relaunch waits its own delay. Every one of them is floored at ten minutes, so a server crashing in
a loop cannot turn into a stream of prompts.

A retry can fire hours after the launch it is retrying, so it asks for the saved settings again the
same way any other relaunch does rather than carrying an old command line back up with it.

## Restarts and mod updates

One switch drives both halves of this: `Update mods at scheduled restarts`, in the Upkeep card on the
[Dashboard](Dashboard-(Hearth)). It is app wide, not per realm.

A scheduled restart carries pending mod updates with it when that switch is on, and the countdown says
so: each warning gains " (2 mod updates pending)".

The empty server check is the other half, and it is separate from the Empty-Server Restart switch. It
starts watching whenever the last player leaves, whether or not that restart rule is on. Ten minutes
later, and every ten minutes after that while the server stays empty, BakaLoader looks for mod updates.
If there are any it restarts and applies them in the gap while the process is down, unless a
[stop when empty](#stop-when-empty) is due, in which case the stop goes first. With
`Update mods at scheduled restarts` off, the count comes back as zero and nothing happens. That is the only mod update path that is safe by
construction, because nothing touches a plugin file while the server has it open. See
[Mods](Mods).

## Restarts and BepInEx

New in 1.2.0, and it is a separate step from the one above with a separate switch behind it.
BepInEx is the loader every mod runs under, and once you have answered yes to the question
BakaLoader asks about it, the restart window is where a newer pack goes in.

The step runs in the same gap the mod updates use, with the process down, and it runs first,
because moving the loader after the mods would leave one restart where new plugins meet an old
core. It runs at **every** restart that has a window: scheduled, manual, empty server and crash
recovery. It does not read `Update mods at scheduled restarts` and it does not wait for a mod
update to be pending. Those are two different questions, and a host who keeps their mods by hand
still wants the loader under them kept current.

Three things can come of it. Nothing, which is the ordinary case: there is nothing newer, or
Thunderstore did not answer, or this is not an install BakaLoader writes to. A write, when
there is a newer pack and every server on that install is down, or when a file the install's
own note lists has gone missing and is put back. Or a wait, when another server on the install
is still up, because they all load the same files: the [condition bar](The-condition-bar) then
carries a `BepInEx update waiting` row naming the version and the servers it is waiting for,
and the next window with all of them down takes it.

A pack Thunderstore listed less than 72 hours ago is not taken here, and neither is a
pre-release, a package flagged as one to move away from, or a version that has been pulled. A
restart is the write with nobody watching, so somebody else finds the bad upload first. None of
those hold back the button on the row above the mod table.

Nothing here is a reason for a restart not to happen. If the step throws for any reason, the
server still comes back up and the bar says what did not land. An unreachable Thunderstore
writes nothing at all. Until you have answered the question with a yes, the step writes nothing
and fetches no pack, whatever the preference behind the switch happens to default to. The whole of it is on
[BepInEx](BepInEx).

## Questions people ask

**My server restarts on its own and I did not set that up.** Check Advanced on the Settings screen
for Scheduled Restart and Empty-Server Restart. Both are off on a new profile.

**Nobody got warned before a scheduled restart.** The warnings go through RCON. With RCON off there
is no announcement at all, and the restart just happens. Check the Network card on the
[Dashboard](Dashboard-(Hearth)) for whether RCON is bound.

**It restarted while people were online even though it was set to restart when empty.** That is the
scheduled restart, not the empty one. They are separate switches.

**A crash loop keeps restarting it.** Turn off Restart on Crash and read the [Log](Log-(Saga)). A
mod is the usual cause.

**I saved a setting while people were online. Will the nightly restart use it?** Yes. Every restart
reads the profile again before it launches, so the change is in force when the server comes back.
You can watch for the `Restart pending` row on the condition bar if you want to take it in sooner.
