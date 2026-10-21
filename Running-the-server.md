# Running the server

What actually happens when you press Start, Stop or Restart, how the server process is tied to the app, and what the automatic restarts do. This is the detail behind the buttons on the [Dashboard](Dashboard-(Hearth)).

## Starting

The Start button builds a command line from the profile's settings and launches `valheim_server.exe` with no window. The line looks like this:

```
-nographics -batchmode -name "Baka Gaijin" -port 2456 -world "Midgard"
-public 1 -savedir "C:\Users\you\AppData\LocalLow\IronGate\Valheim"
-saveinterval 600 -backups 4 -backupshort 7200 -backuplong 43200
-password "hunter2" -crossplay -modifier combat hard
```

Every value comes from the [Settings](Settings-(World)) screen. The whole line is written to the log with the password replaced by asterisks.

One environment variable is set, `SteamAppId=892970`, which is the Steam app id of the dedicated server. Process priority is raised to above normal.

Two launch flags are stripped out of Additional Launch Args if you type them, and it is worth knowing why. `-demomode` turns off all world saving, so every minute played would be thrown away when the server stops. `-joinserverwithcharacter` makes the game try to join a server instead of hosting one, which a dedicated server cannot do. `-logFile` is also refused, because it would take away the output stream BakaLoader reads to know what the server is doing. `-public` and the value after it are taken out too: the Public switch in Settings decides whether the server is listed, the game obeys the last `-public` on the line, and the extra arguments go last, so one typed here would quietly overrule the switch (and list a test copy, which must never be listed).

Just before the launch, while the folder is still free, BakaLoader writes its own companion plugins beside the server. Since 1.2.0 BepInEx is the first thing in that pass, because everything else in it loads under the loader: a server about to start with no BepInEx gets one put in first, but only once you have said yes to BakaLoader looking after it, and never over a loader somebody else put there. A start is not where that decision is made. See [BepInEx](BepInEx) and [The bundled plugins](Bundled-plugins).

That whole line is built when the session starts, and the running server keeps what it was launched with. Saving a setting while the server is running writes the file and leaves the live server alone. Everything on the Settings screen takes effect at the next restart instead, and since 1.0.8 any restart will do, because the relaunch reads the profile again on its way back up. See [Settings](Settings-(World)).

## Starting is refused while an update runs

From the moment a Valheim server update starts rewriting the install, Start and Restart are refused everywhere, with one sentence:

> An update is running for this install. Wait for it to finish.

That is the Dashboard buttons, the header strip button, both palette entries, and the automatic paths: a scheduled restart, an empty server restart and a crash relaunch. It is enforced on both sides, so a reloaded page or a second window cannot get around it. See [Updating the server](Updating-the-server).

## The server cannot outlive the app

When BakaLoader starts the server it puts the process into a Windows job object created with the kill on close flag. When BakaLoader's process ends, by any route including a crash or Task Manager, Windows kills everything in that job.

That is why you do not end up with an orphaned `valheim_server.exe` eating 8 GB after BakaLoader closes. It is also the reason for the close guard below: a job object kill is instant, and an instant kill does not save the world.

## Closing the app

If any server is still running when you close BakaLoader, you get a dialog rather than a close.

The heading reads "Vikings are still online" when someone is on, "The server is still running" when nobody is, or "Servers are still running" with more than one. When players are online the body starts with how many will be disconnected. Then either "The world will be saved and the server shut down gracefully before BakaLoader closes." or the plural version for several servers.

Buttons: `Save & shut down` and Cancel.

Choosing to shut down stops every server the same way `Stop` does, save first included, and waits, checking four times a second. The wait is the save wait described under Stopping plus 60 seconds, so 90 seconds for most worlds and never more than three minutes. That deadline is deliberate. A wedged server should not be able to trap you in a window that refuses to close. If anything is still running when the time is up, the app closes and the job object takes the rest.

Closing during a server update is refused instead: "An update is running. BakaLoader will close when it finishes." It then closes by itself once the update is done. A second close click within ten seconds insists and closes anyway, unless steamcmd is writing files at that moment, which is the one thing that will not be cut short. steamcmd is also started outside the job object, so even a crash of BakaLoader leaves it running to the end rather than splicing two builds together.

A crash of BakaLoader itself skips all of that. The job object fires, the server dies immediately, and the world loses whatever was played since the last periodic save. That is the argument for a sensible save interval.

## Stopping

`Stop` issues `taskkill` on the server process **without** `/F`. That is a close request, not a termination, which gives Valheim the chance to write a final save on its way down. It is not forceful on purpose, and it should stay that way.

There is no timeout after that request on this path. The process exits when it has finished saving.

### The save on stop

How to use it: turn RCON on for the server in the World hall and press Stop or Restart as usual. The Dashboard shows the server as stopping while it saves. If the Saga then says the server stopped without reporting a world save, and the condition bar says the last stop ended without a save, the world may be up to one save interval behind what the players last saw. Close the row once you have read it. It also goes away by itself the next time this server starts and saves.

How it works: with RCON on, Stop, Restart and closing the app first ask the running server for a save through the Commander plugin's `baka_save` command, which needs Commander 1.9.1 or newer (the BakaLoader 1.2.12 `save` never reached the game on a dedicated server), then wait for the save line in the log ("World save (5/5) done", or "World saved" on a server from before 1.0). The wait is 30 seconds, or three times the last save the server reported when that is longer, and never more than two minutes. The close request goes out as soon as the line arrives, at once when the server answers that it could not run the save, or when the wait runs out, and the reason is written to the application log whenever no save was confirmed. With RCON off there is nothing to ask with, so the close request goes out at once as it always did. Either way BakaLoader watches the log from the moment you pressed Stop, and a save line from before that moment does not count. A server that was adopted from outside BakaLoader is not watched, because its log never reaches the app.

## Restarting

`Restart` stops the server and starts it again when it has fully exited. The launch guard runs again on the way back up, so a build that changed while it was down is still caught. See [Server updates and the launch guard](Server-updates-and-the-launch-guard).

The gap while the process is down is the restart window, and it is where the work that cannot be done under a running server happens, in this order: BepInEx, then pending mod updates, then the settings are read again and the server is launched. The BepInEx step is new in 1.2.0 and it runs on every restart that has a window, this button included, once you have said yes to BakaLoader looking after the loader; the mod step only runs when this restart was raised because mod updates were pending. The loader goes first because everything in the mods folder loads under it. Neither step can hold the restart up: if one of them throws, the server still comes back and the [condition bar](The-condition-bar) says what did not land. See [BepInEx](BepInEx) and [Automatic restarts](Automatic-restarts).

In the moment before the relaunch, the profile is read again. A setting saved while the server was running is in force when it comes back, and that holds for the automatic restarts as well as this button. If the saved settings cannot be read at all, the relaunch keeps the ones the server is already running and writes a line to the log rather than refusing to restart. While what is saved differs from what the live server started with, the [condition bar](The-condition-bar) carries a `Restart pending` row whose own `Restart` button runs this same countdown.

Every restart also checks whether a newer BakaLoader is waiting, and stages it when `Auto-update BakaLoader` is on. If one is staged, the restart is abandoned and every BakaLoader window closes, so the file swap starts from a stopped app and the new version comes up and starts the server itself.

That check refuses in two cases. Another window's server counts: nothing is staged while any server anywhere in the app is running, restarting or about to launch, not just the one in this window. A Valheim server update counts too, so while steamcmd is rewriting any profile's install the app will not replace itself either. See [Multiple servers](Multiple-servers) and [Updating the server](Updating-the-server).

### The countdown

If RCON is on and players are online, a restart warns them in game first.

An automatic restart (scheduled, empty server or crash recovery) warns at 30 minutes, 5 minutes and 1 minute.

A restart you pressed warns at 1 minute, 30 seconds and 10 seconds. A full hour of countdown on a button you just pressed would make the button feel broken.

The messages are:

```
Server restarting in 5 minutes!
Server restarting NOW!
Server restart cancelled.
```

If an automatic mod update is riding along, each message gains " (2 mod updates pending)".

Those are quoted in English because that is what everyone has by default. From 1.2.0 the words your players read are written in whatever `Messages to players` on the Settings screen's App tab is set to, which follows your interface language unless you pick another one for them, and the same setting covers the Discord posts. The countdown chip on BakaLoader's own window is not part of it: that one is yours and follows the interface, so a restart counting down says the same thing twice at once, once in your players' language in the chat and once in yours on your window. Your players install nothing for this, because Valheim draws the chat itself. See [Languages](Languages).

Pressing Restart again during a countdown skips to the end: it sends "Server restarting NOW!" and restarts. Cancelling sends the cancelled message instead.

With RCON off there is no announcement. The restart just happens.

Each announcement takes the same single file lock every other command uses, so the roster's five second position poll can no longer land between the countdown reconnecting and sending, which used to be able to cut a warning off.

The one Restart button decides for itself: a countdown running means skip to the end, nobody online means restart now with no announcement, players online means run the 60, 30, 10 countdown.

## Adopting a server that is already running

If BakaLoader finds a `valheim_server.exe` already running from the exe path this profile is configured for, it asks:

> A Valheim dedicated server is already running (PID 15042).
>
> This can happen if BakaLoader was closed without stopping the server, or if the server was started outside of BakaLoader.
>
> Yes = Adopt this server (monitor and manage it)
> No = Kill it so you can start fresh

Adopting registers the process, puts it in the job object so it now dies with the app, and shows it as Running.

There are real limits. BakaLoader did not start that process, so it never got its output stream. Everything that comes from reading the log is unavailable for an adopted session: player joins and leaves, the save timings, the version banner, the crossplay join code. Players already connected are invisible to the roster. Crash auto restart is deliberately off for an adopted process, because relaunching it with settings it was not started with is not a safe assumption.

RCON is unaffected. Positions, broadcasts, kicks, heals and the rest all work over the network regardless of who started the process, as long as the port and password match.

So if you have been launching with a batch file, the cleaner path is to let BakaLoader launch it. Adoption is a recovery route, not the normal one.

If BakaLoader finds another live BakaLoader instead, it does not offer adoption at all. It explains that the other instance owns the server and offers one button to close this window.

## The three automatic restarts

Restart when the server empties, restart on a schedule, and relaunch after a crash all live on the
[Settings](Settings-(World)) screen, and all three go through the same guard a restart you pressed
does. What each one waits for, and what happens when the guard holds one, is on
[Automatic restarts](Automatic-restarts).

## Two things this depends on

The server's own console output, which is where the roster, the save timings and the version banner all come from. The lines it looks for are listed on [Log (Saga)](Log-(Saga)). Since 1.2.0 that stream is read as UTF-8, which is what the server actually writes, rather than with whatever code page Windows is set to. That is what makes a player named in Greek, Cyrillic, Japanese or Chinese reach the roster spelled properly instead of as accented Latin. A kick for that player also goes out as the platform id the roster learned from the connection line, written the way the server knows it, and falls back to the name only when the server says nobody has that id, so it no longer depends on the spelling matching at all. See [Players (Vikings)](Players-(Vikings)).

RCON, which is how every command reaches a running server. How that works, and the plugin that answers it, are on [The bundled plugins](Bundled-plugins).

## Questions people ask

**I closed BakaLoader and the server kept running.** It should not. If it did, it was started outside BakaLoader. Open BakaLoader and it will offer to adopt or kill it.

**Does Stop save the world?** Yes. With RCON on it asks for a save first and waits for it, and either way it asks the server to close rather than killing it, so Valheim writes a final save on the way down. If no save line appears, the Saga and the condition bar say so. A hard kill, including the job object firing after a BakaLoader crash, does not save.

**Can I run two servers at once?** Yes, with separate profiles on separate ports. See [Multiple servers](Multiple-servers).

**Does a restart pick up a setting I saved while the server was up?** Yes. The relaunch reads the profile again just before it launches, so the `Restart` button and the automatic restarts all come back on what is saved.

**The restart countdown never appears in game.** RCON is off, or the port or password do not match what the plugin is using. Check the Network card on the Dashboard for whether RCON is bound.

**Why does it need a plugin at all?** The dedicated server has no built in remote control. Everything remote goes through RCON, and RCON on Valheim comes from a plugin. BakaLoader ships its own so you do not have to hunt for three third party ones.
