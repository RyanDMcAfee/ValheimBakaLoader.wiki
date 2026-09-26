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

New in 1.0.7, a second pill can appear beside it when BakaLoader itself has a newer release, reading `BakaLoader 1.1.0 ready`. It is ember rather than amber and it names the version, so the two are never mistaken for each other. Unlike the Valheim one it is never disabled: clicking it always opens the update dialog, and the dialog decides what it may offer. With a world up the only offer is the next restart. See [Updating BakaLoader](Updating-BakaLoader).

![The BakaLoader update pill on the Hearth](images/update-pill-hearth.png)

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

That count is Thunderstore updates. A mod installed from [Hexium](Hexium) is deliberately left out of it, because BakaLoader will not replace that one on its own and a number promising otherwise would be a lie.

## The CPU and RAM card

Two sparklines, sampled from the server process itself, not the whole machine. A modded Valheim server on a fresh world sits around 2 GB. An old world with a lot built on it and ten players can reach 10 to 12 GB. CPU is usually the quiet one.

## The Upkeep card

Click the header to expand it. Twelve switches, a button and one dropdown, in reading order. 1.1.0 added a switch, 1.2.0 added another one plus the dropdown at the bottom, 1.2.3 added the `Connection` block with two switches and the test button, and 1.2.4 added a third switch to that block.

![The Upkeep card expanded](images/dashboard-upkeep.png)

`Check for BakaLoader updates` asks GitHub for a newer release. It runs at launch, and, new in 1.0.7, every six hours while the app is open, so a machine that never closes the app finds out the same day rather than at its next launch. Nothing is installed by this switch alone.

`Auto-update BakaLoader` is what installs one. It is dimmed while checking is off, because there would be nothing to install from: the row carries the reason as its tooltip, "turn on update checking above to let BakaLoader install a new version", and clicking it says "update checking is off. Turn it on to let BakaLoader install a new version".

![The Upkeep card with update checking off](images/dashboard-upkeep-checking-off.png)

The standing update notice reads both switches, and since 1.0.7 it reads the server as well, so it tells you the truth rather than promising an install that cannot happen. With both on, "It installs the next time you close the app." With checking on and installing off it depends on the hearth: with a world up, "It will not install while a world is up. Open Update BakaLoader to set it for the next restart, or turn auto-update on in Upkeep."; with nothing running, "It will not install on its own. Install it now with Update BakaLoader, or turn auto-update on in Upkeep and it goes in the next time you close the app." With checking off, "Update checking is off in Upkeep, so nothing installs itself until you turn it back on."

An update you ask for yourself in the update dialog needs only `Check for BakaLoader updates`, because pressing the button answers the question the second switch exists to answer. The whole of it is on [Updating BakaLoader](Updating-BakaLoader).

`Update mods at scheduled restarts` installs waiting Thunderstore updates during a scheduled restart, and once the server has sat empty for ten minutes. Thunderstore only: a mod you took from Hexium is never in that path. See [Automatic restarts](Automatic-restarts).

`BepInEx kept up to date by BakaLoader` is new in 1.2.0, and it sits directly under `Update mods at scheduled restarts`. BepInEx is the loader every mod runs under, and this switch is what lets BakaLoader put it in when it is missing and move it to a newer Thunderstore pack inside a restart window. The two are not the same switch and the loader does not follow the mod one: the loader step runs at every restart that has a window, whatever the mod switch is set to.

This is the one switch on the card that is not simply yours to flip on and off. Nothing is looked after until you have answered the question that goes with it, and until you have, the switch reads off however the preference behind it is stored and nothing runs unattended. The question is put in two places, because a host who never presses Start would otherwise never see it: as a dialog on the Start press, and as a row on the condition bar that stands there until it is answered. Moving this switch by hand is an answer too. Closing the dialog or dismissing the row is not, and the question comes back. One BepInEx is shared by every server on an install, so whichever way you answer covers all of them. The whole of it is on [BepInEx](BepInEx).

`Also check Hexium` is new in 1.1.0 and off until you move it. Hexium is a second mod site, and with this on a mod scan looks at it as well as Thunderstore. The paragraph under the switch is the whole of the disclosure, word for word:

> Hexium is a second mod site. Whoever runs it is not named on the site, and its accounts are Discord sign-ins, so BakaLoader cannot tell you that an author there is the same person as the author of the same name on Thunderstore. With this on, your machine contacts hexium.gg about four times an hour while BakaLoader is open, and that site says it keeps request logs for up to ninety days. Nothing is installed from Hexium unless you ask for it and accept what it is.

Turning that switch on is the agreement. There is no second notice anywhere, no page of terms and no box to tick later, which is why the text beside it carries so much. With it off, BakaLoader does not contact that site on any path, and its name appears nowhere else in the app. Flipping it says so either way: "Hexium is on. Scan again to see what it holds." or "Hexium is off. BakaLoader will not contact it."

Nothing is ever installed from there on its own, and a mod you did install from there sits out `Update all`, the waiting updates count and every unattended restart. The whole of it is on [Hexium](Hexium).

![The Also check Hexium switch, between scheduled mod updates and Start with Windows](images/hexium-upkeep-switch.png)

### The Connection block

Under the Hexium switch is a small block headed `Connection`, new in 1.2.3. It is about how BakaLoader reaches Thunderstore, GitHub, the language packs and BepInEx, and the line under the heading says to leave both switches off unless the test tells you otherwise.

`Do not use the Windows proxy for Thunderstore` sends requests straight out instead of through the proxy settings Windows holds. `Connect over IPv4 only` asks for IPv4 addresses and nothing else. Both are off until you move them, and both apply to everything BakaLoader fetches rather than to Thunderstore alone.

`Test connection` asks thunderstore.io the same questions BakaLoader asks it, one step at a time, and its last line says which of the two switches would have made the difference. The whole result is written to the application log as well, so you can paste that instead of describing the card.

`Detailed log` is new in 1.2.4 and is the one row here that changes nothing about how BakaLoader reaches anything. With it on, every web request writes a line when it goes out and a line when it comes back: the address and the proxy in front of it on the way out, then the status, the size of the answer and how long the answer took to start arriving, or the exception when it failed. It takes effect the moment you move it, with no restart. Leave it off unless you are chasing a problem, because the lines arrive fast. Starting `ValheimBakaLoader.exe --verbose` holds it on for the whole session whatever the switch says, and while that is in force the row is drawn on, cannot be moved, and says underneath that the command line set it. See [Troubleshooting](Troubleshooting).

`Start BakaLoader with Windows` adds an entry under the Windows Run key. It is applied the moment you flip it, and it moves itself if you move the app.

`Start minimized` opens the window minimized to the taskbar. There is no tray icon, so it waits on the taskbar rather than in the notification area.

`Share anonymous usage stats` controls the heartbeat. Exactly three fields, every five minutes: a one way hash of your MAC address and machine name, the app version, and whether a server is running. Nothing else. See [Privacy and network](Privacy-and-network).

`Show Norse names` keeps the Norse caption under each plain label. Turn it off for plain English only.

![The Dashboard with Norse names off](images/screen-dashboard-plain.png)

`Messages to players` is the dropdown at the bottom of the card, new in 1.2.0, and it is the only row here that is not a switch. The line under it says what it covers: the language of the in-game restart countdown and of the Discord posts. It offers `Same as the interface`, which is the default, English, which is in the list without a download because it is built into the app, and every language you have a pack for. Your own window follows the globe in the title bar instead, so the two are independent: you can read English while the people on your server are counted down in Japanese. Your players install nothing, because Valheim draws the chat itself. See [Languages](Languages).

## The Recent log card

A live tail of the server log. `Open log` goes to the [Log](Log-(Saga)) screen for the full thing with filters and a console line.

## The condition bar

Anything that is still true and still wants an answer sits in a bar above the page until you deal with it: a held start, an update downloading, a failed save, a crash waiting to relaunch, a plugin that did not install, mods with updates, a new BakaLoader version, settings you saved while the world was up.

1.2.0 adds a set about BepInEx: the question about looking after it, which stands there until you answer it and goes the moment you do; a world that is up with its loader gone, so the mods on it are doing nothing; a server that came up and never wrote a BepInEx log; a loader file that has gone missing since BakaLoader wrote it, which is usually an antivirus; a pack that is ready and waiting for every server on the install to stop; what a restart window wrote, or why it wrote nothing; and a write that stopped part way and was undone. They are listed on [The condition bar](The-condition-bar), and what each one means is on [BepInEx](BepInEx).

Toasts are only used to confirm what you just did. Anything that outlives that moment goes in the bar.

![The mod updates condition](images/bar-mod-updates.png)

See [The condition bar](The-condition-bar) for every kind it can show and what each one means.

## The sidebar

The chips at the top are your servers. Click one to switch. `+` adds a new one, and the arrow below it restores an archived server or brings back a world no profile owns. Right click a chip for rename, duplicate, archive and delete.

Below that are the nine screens. Since 1.1.0, Configs sits directly under Mods rather than further down, so the two halls you move between while fitting a mod out are next to each other. Nothing was renamed and no link changed. At the bottom, the app version.

![The nine screens in the order they sit in from 1.1.0](images/sidebar-order.png)

That version line is also a control since 1.0.7. When a newer BakaLoader release has been found it names that one as well, ends with `ready`, and smoulders, and clicking it opens the update dialog. The rest of the time it is a plain version string and does nothing. See [Updating BakaLoader](Updating-BakaLoader).

![The sidebar version with a release waiting](images/sidebar-version-glow.png)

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
