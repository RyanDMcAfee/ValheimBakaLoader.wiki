# Dashboard (Hearth)

**From 1.2.17:** the sidebar holds Dashboard, Players, Map, Mods and Settings. The Dashboard carries the Log as a section below it, folded until you open it; each section remembers whether you left it open, and anything that points at a folded section opens it and makes it glow for a moment. Statistics stood here too until 1.3.0, when it moved under the map on the [Map](Map-(Atlas)) screen.


The Dashboard is the screen you leave open. It shows whether the server is up, who is on it, when it last saved, what address to give your friends, and the last few lines of the log, all at once.

![The Dashboard](images/screen-dashboard.png)

## The header strip

Across the top of every screen, not just this one: the server name, a status pill, uptime, how many players are online, and one button that starts or stops the server. That button is the only lifecycle control that follows you around. Restart lives on this screen and in the [command palette](Command-palette-and-shortcuts).

The status pill reads Running, Starting, Stopping, Stopped or Crashed.

## Copy join info

Top right of the page, `Copy join info` puts everything a friend needs on the clipboard in one block: server name, world, address, password and crossplay code. Paste it into Discord and you are done. This is the button you will use most.

## World upkeep

Just left of `Copy join info`, behind a thin line, sits a small group labelled World upkeep. It holds the tools that act on the world itself rather than on the server process or on a person: the things a host does every so often to keep a long lived world tidy.

- `Clear ground items` clears the items lying on the ground across the whole world. It asks first, and by default it keeps gear and anything near a player. It needs a running server and is greyed out, with a tooltip saying why, when there is none. New in 1.2.10. Details are in [Clear ground items](#clear-ground-items) below.
- `Clear cheat marks` takes the cheat mark that BakaLoader 1.0.9 to 1.1.2 put on things it spawned back off the world. It asks first and needs an empty server. How it works, what it reaches and what it cannot is on the Players page, under [Clearing the marks that are already out there](Players-(Vikings)#clearing-the-marks-that-are-already-out-there).
- `Clear cheat marks when the realm is next empty` is a switch that arms the same sweep and leaves it: once the realm has been empty for a minute it runs, writes what it cleared to the Saga log and turns itself off. It belongs to the server you are looking at, so switching servers shows that server's own setting. See [Arming it for the next quiet moment](Players-(Vikings)#arming-it-for-the-next-quiet-moment).

The two cheat mark controls stood at the top right of the Players screen until 1.2.10. They moved here because they act on the world, not on a player; they work exactly as they did, and the command palette still reaches all three.

### Clear ground items

**How to use it.** Press `Clear ground items`. A dialog opens and says what goes and what stays. It has two switches and one box:

- `Keep gear` is on by default. Weapons, armour, tools, shields and utility items stay where they lie, and so does anything upgraded or made by a player.
- `Keep items near players` is on by default. Anything within the radius of a player who is online stays, so a stack somebody just put down is not swept away.
- `Keep items within this many metres of each online player` starts at 32. The note under the box says what the number means: 32 is enough for a stack somebody just set down, and a large number keeps most of the world. The radius is measured around every player who is online, one circle each, so at 900 metres everything near a base somebody is standing in stays where it is and the sweep looks as if it did nothing. The dialog takes a number above 0 and up to 1000. To stop the near player rule from applying, switch `Keep items near players` off. Over RCON, a radius of 0 does the same.

Press `Clear` and read the toast. It counts how many items were removed, how many pieces of gear were kept, how many items were kept for being near a player, and how many objects the sweep looked at in all. When more items were kept near players than were cleared, the toast leads with the kept count and says a smaller radius clears more, because that is what such a result is telling you. When nothing needed clearing it says so and still gives the kept counts.

What goes is items lying on the ground anywhere in the world, whether anybody has that part of the map loaded or not: dropped stacks, loot nobody picked up, bones, resin and the rest. What never goes is build pieces, containers and everything in them, item stands and armour stands, carts, ships, creatures, fish and eggs.

The button needs a running server, because the sweep runs inside it. Without one the button is greyed out and the tooltip says so.

**How it works.** The button sends `baka_cleardrops` to the Commander plugin over RCON, with `keepgear=0|1` and `radius=<metres>` taken from the dialog. The Commander walks every object the server knows about, not only the zones players are standing in, and treats an object as a ground item when its prefab carries the game's item component. Anything else is left alone. An item whose data cannot be read is kept, and the toast says how many were left for that reason.

On a small world the answer comes back at once and the toast carries the counts. On a big world the sweep takes longer than one answer allows, so the Commander answers that it has started and says how many items it is walking, and a first toast says so. From BakaLoader 1.2.14 (Commander 1.9.2) the window then asks the Commander how far the sweep has got every two seconds, with `baka_cleardrops_status`, and when the sweep is done it shows the same toast a small world gets at once. It stops asking after ten minutes; the sweep still finishes on its own, and the toast says where the result will land. If the server stops answering or restarts while the window is waiting, the toast says that instead.

The result also lands in the Saga log in two places, so it is there after the window is closed and reopened: BakaLoader writes it into its own log as an `[RCON]` line, and the server prints it on its own output as a line that opens `[BakaLoader Commander] cleardrops:`. That second line reaches the Saga even when nobody had the window open, and when the window is open but was not waiting on that sweep (one typed at the console, or one that outlasted the ten minutes) it also shows the toast. Before 1.2.14 the result of a big sweep went only to the BepInEx log file, which BakaLoader does not read, so a host could clear thousands of items and hear nothing about it. `Kill all monsters` works the same way, with `baka_killall_status`.

If you press the button while a sweep is running, the toast says to wait. If the sweep stops part way, the toast says so and gives what it had cleared by then.

A Commander older than 1.9.0 does not know the command and answers that it is unsupported. The toast then tells you to restart the server. BakaLoader puts Commander 1.9.0 in place at the next server start, and the button works after that. See [The bundled plugins](Bundled-plugins). The same action is in the [command palette](Command-palette-and-shortcuts) as `Clear ground items`.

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

Both halves of this card are that realm's, and they agree with each other. The time beside
`last rune-check` and the chart under it are read from one set of numbers, kept per realm, so
switching realm and coming back brings that realm's own write times back rather than a blank
chart under the other realm's clock. A realm that has never saved says `not yet` in the header
and shows the empty state in the body, both at once. New in 1.2.6: the header kept the
previous realm's measurement while the body said nothing had been measured.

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

The count is read off the plugin folder, so it is filled in whether or not you have opened
the Mods screen on this realm. New in 1.2.6: it read `-` until the first scan, while the Mods
screen counted the same mods perfectly well one click later.

## The CPU and RAM card

Two sparklines, sampled from the server process itself, not the whole machine. A modded Valheim server on a fresh world sits around 2 GB. An old world with a lot built on it and ten players can reach 10 to 12 GB. CPU is usually the quiet one.

Uptime is counted from the moment the server process came up, not from the moment this window
first looked at it, so switching realm and coming back shows the true uptime. New in 1.2.6: a
world that had been up all evening read as freshly started after every switch.

That holds for a server BakaLoader did not start, too. Close the window over a running world
and open it again and BakaLoader adopts the server it finds; the uptime is read off the
process, so an evening old world reads as an evening old rather than as freshly found. If
Windows will not answer for that process, which happens when it has already gone, the count
starts from the adoption, which is the old behaviour and the only honest fallback.

## The Upkeep card

Click the header to expand it. Five switches, in reading order, and every one of them is
about keeping something current. 1.1.0 added one and 1.2.0 added another.

**1.2.6 moved nine rows off this card**, which is what the list below adds up to. It had grown to twelve switches, a button and a
dropdown, which meant a host who opened it to look for an update read past the Windows
proxy, the detailed log, the startup entry and the interface language to get there. The
three connection switches and the test are their own [Connection card](#the-connection-card)
beside this one, and the preferences that are about BakaLoader rather than about updates are
on the Settings screen's [App tab](Settings-(World)#the-app-tab). Every one of them does
exactly what it did, is saved by exactly the same means, and keeps the name it had; only
where it stands has changed.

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

![The Also check Hexium switch, the last row of the Upkeep card, under BepInEx kept up to date](images/hexium-upkeep-switch.png)

## The Connection card

Its own card beside Upkeep since 1.2.6, and a block at the foot of Upkeep before that.
Click the header to expand it: it arrives folded, so on a window wide enough for the six column
Dashboard this card costs no height at all. It shares the last row with Upkeep and the Recent
log, and all three fit across six columns. Below 1264px the Dashboard drops to four columns,
Upkeep and Connection take a row between them, and the Recent log moves down to a row of its
own, so there the Dashboard is one row taller than it was before this card existed. It is about how BakaLoader reaches Thunderstore, GitHub, the
language packs and BepInEx, and the line under the heading says to leave both switches off
unless the test tells you otherwise.

![The Connection card open: the two switches, Detailed log, and the Test connection button](images/dashboard-connection.png)

`Do not use the Windows proxy for Thunderstore` sends requests straight out instead of through the proxy settings Windows holds. `Connect over IPv4 only` asks for IPv4 addresses and nothing else. Both are off until you move them, and both apply to everything BakaLoader fetches rather than to Thunderstore alone.

`Test connection` asks thunderstore.io the same questions BakaLoader asks it, one step at a time, and its last line says which of the two switches would have made the difference. The whole result is written to the application log as well, so you can paste that instead of describing the card.

`Detailed log` is new in 1.2.4 and is the one row here that changes nothing about how BakaLoader reaches anything. With it on, every web request writes a line when it goes out and a line when it comes back: the address and the proxy in front of it on the way out, then the status, the size of the answer and how long the answer took to start arriving, or the exception when it failed. It takes effect the moment you move it, with no restart. Leave it off unless you are chasing a problem, because the lines arrive fast. Starting `ValheimBakaLoader.exe --verbose` holds it on for the whole session whatever the switch says, and while that is in force the row is drawn on, cannot be moved, and says underneath that the command line set it. See [Troubleshooting](Troubleshooting).

The five rows that used to follow this block are on the Settings screen's
[App tab](Settings-(World)#the-app-tab) now, with the interface language beside them and
`Text size` under it. What each of them does is written there.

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

**Can I hide the Norse names?** Yes, `Show Norse names` on the Settings screen's [App tab](Settings-(World)#the-app-tab).
