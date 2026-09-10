# Dashboard (Hearth)

The Dashboard is the screen you leave open. It shows whether the server is up, who is on it, when it last saved, what address to give your friends, and the last few lines of the log, all at once.

![The Dashboard](images/screen-dashboard.png)

## The header strip

Across the top of every screen, not just this one: the server name, a status pill, uptime, how many players are online, and one button that starts or stops the server. That button is the only lifecycle control that follows you around. Restart lives on this screen and in the [command palette](Command-palette-and-shortcuts).

The status pill reads Running, Starting, Stopping, Stopped or Crashed.

## Copy join info

Top right of the page, `Copy join info` puts everything a friend needs on the clipboard in one block: server name, world, address, password and crossplay code. Paste it into Discord and you are done. This is the button you will use most.

## The Server card

The big one on the left, with the fire in it. The fire is the server state, drawn as a fire because it is easier to read across a room than a word.

| | State |
|---|---|
| ![Stopped](images/flame-stopped.png) | **Stopped.** Cold blue glints, no flame. |
| ![Starting](images/flame-starting.png) | **Starting.** A small flame catching, sparks in bursts. |
| ![Running](images/flame-running.png) | **Running.** Full flame, steady heat, embers rising. |
| ![Stopping](images/flame-stopping.png) | **Stopping.** Low red coals and thicker smoke. This is also what a restart countdown looks like. |
| ![Crashed](images/flame-crashed.png) | **Crashed.** No flame, ash and one red coal pulsing. |

Under it: the state and uptime, the process id and executable name, and the game and network version read from the server's own startup banner.

`Restart` restarts the server, warning players in game first. `Stop` stops it.

An `Update available` pill appears here when Steam has a server update waiting. It is disabled while the server is running, with the tooltip "Stop the server to update". See [Server updates and the launch guard](Server-updates-and-the-launch-guard).

## The Players card

The four most recent players with a dot for online or offline, and a pill in the corner reading `2 / 10 online`. Click the card to go to the [Players](Players-(Vikings)) screen.

Empty, it says "Nobody has joined yet. Players appear here as soon as they connect."

## The World saves card

A countdown to the next save, the time and size of the last one, and a bar chart of how long the last twelve saves took to write.

That chart is worth glancing at. Save times climbing steadily means the world is growing faster than the disk likes.

`OPEN` opens the save folder in Explorer. Clicking the card opens the World Saves dialog with the world's own files, the last five backups and a way into the backup manager.

![The World Saves dialog](images/modal-saves.png)

See [Worlds, backups and restore](Worlds-backups-and-restore).

## The Network card

Your public address, your LAN address, the local address and the RCON binding, each with a `COPY` chip. A crossplay invite line appears when the server publishes one. A custom domain line appears above them all if you set one up.

The pill at the bottom says whether RCON is bound. `DOMAIN` opens the [custom domain](Custom-domain) wizard, which walks you through pointing a name like `valheim.your-domain.com` at this server so friends do not have to remember an IP.

Click the card for the Network dialog, which adds the Steam query port, the game and network versions, traffic counters the server reports about every ten minutes, and a row per connected player.

![The Network dialog](images/modal-network.png)

One honest limit is stated in the domain wizard: Valheim resolves a name but has no SRV support, so the port always travels with it. Friends join with `name:2456`. See [Custom domain](Custom-domain).

Here is the same screen on a real server, running, with the header strip showing uptime:

![The Dashboard on a running server](images/real-dashboard-running.png)

## The Mods card

The number of mods loaded through BepInEx, with an amber pill when some have updates. Click it to go to [Mods](Mods).

## The CPU and RAM card

Two sparklines, sampled from the server process itself, not the whole machine. A modded Valheim server on a fresh world sits around 2 GB. An old world with a lot built on it and ten players can reach 10 to 12 GB. CPU is usually the quiet one.

## The Upkeep card

Click the header to expand it. Seven switches, in reading order.

![The Upkeep card expanded](images/dashboard-upkeep.png)

`Check for BakaLoader updates` asks GitHub for a newer release. It runs at launch and again before a scheduled restart, so a machine that never closes the app still finds out. Nothing is installed by this switch alone.

`Auto-update BakaLoader` is what installs one. It is dimmed while checking is off, because there would be nothing to install from: the row carries the reason as its tooltip, "turn on update checking above to let BakaLoader install a new version", and clicking it says "update checking is off. Turn it on to let BakaLoader install a new version".

![The Upkeep card with update checking off](images/dashboard-upkeep-checking-off.png)

The standing update notice reads both switches, so it tells you the truth rather than promising an install that cannot happen. With both on, "It installs the next time you close the app." With checking on and installing off, "Auto-update is off, so it waits until you turn that on in Upkeep." With checking off, "Update checking is off in Upkeep, so nothing installs itself until you turn it back on."

`Update mods at scheduled restarts` installs waiting Thunderstore updates during a scheduled restart, and once the server has sat empty for ten minutes. See [Automatic restarts](Automatic-restarts).

`Start BakaLoader with Windows` adds an entry under the Windows Run key. It is applied the moment you flip it, and it moves itself if you move the app.

`Start minimized` opens the window minimized to the taskbar. There is no tray icon, so it waits on the taskbar rather than in the notification area.

`Share anonymous usage stats` controls the heartbeat. Exactly three fields, every five minutes: a one way hash of your MAC address and machine name, the app version, and whether a server is running. Nothing else. See [Privacy and network](Privacy-and-network).

`Show Norse names` keeps the Norse caption under each plain label. Turn it off for plain English only.

![The Dashboard with Norse names off](images/screen-dashboard-plain.png)

## The Recent log card

A live tail of the server log. `Open log` goes to the [Log](Log-(Saga)) screen for the full thing with filters and a console line.

## The condition bar

Anything that is still true and still wants an answer sits in a bar above the page until you deal with it: a held start, an update downloading, a failed save, a crash waiting to relaunch, a plugin that did not install, mods with updates, a new BakaLoader version.

Toasts are only used to confirm what you just did. Anything that outlives that moment goes in the bar.

![The mod updates condition](images/bar-mod-updates.png)

See [The condition bar](The-condition-bar) for every kind it can show and what each one means.

## The sidebar

The chips at the top are your servers. Click one to switch. `+` adds a new one, and the arrow below it restores an archived server or brings back a world no profile owns. Right click a chip for rename, duplicate, archive and delete.

Below that are the nine screens. At the bottom, the app version.

See [Multiple servers](Multiple-servers).

## The status bar

Along the bottom: the app version, the world name, the mod count, the RCON state, the server's tick rate and a clock.

## A worked example

You sit down and want to know whether anything needs you.

The header says Running, up 4h 32m, 2 of 10 online. The fire is burning. No condition bar, so nothing is waiting on you.

The World saves card says 04:12 until the next save and the last one was 8.4 MB at 22:05. The bars are level.

The Mods card shows an amber `2 updates` pill. You leave it, because updating mods needs a restart and there are people on.

Later the server empties. You open Mods, press `Update all (2)`, then `Restart` on the Dashboard. Done.

## Questions people ask

**What do the fire states mean?** Cold is stopped, a small flame is starting, a full fire is running, a dying fire is stopping, embers are crashed.

**Does the fire cost anything to draw?** It stops drawing when nothing is looking at it.

**The CPU and RAM numbers do not match Task Manager.** They are the server process only, not the whole machine.

**Uptime reset but I did not restart.** Check the log for a crash. A crash with relaunch on will restart the server and the uptime starts again. The condition bar will have said so.

**Can I hide the Norse names?** Yes, `Show Norse names` in Upkeep.
