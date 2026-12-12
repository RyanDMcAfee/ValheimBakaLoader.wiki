# Release notes

The full notes for every release are on the [releases page](https://github.com/RyanDMcAfee/ValheimBakaLoader/releases). These are the ones that matter for anything written in this wiki.

## 1.3.4

**Reduce motion.** Settings, App tab, This computer has a new switch, Reduce motion (issue 37). It holds the fire on the Dashboard on one still frame and stops the glowing letters, the blinking cursor and the log lines sliding in, so nothing in the window keeps repainting while a server sits idle. Turn it on when you manage the server PC over a remote desktop connection, where every moving pixel has to cross the link. It is off by default and takes effect at once. The window already went still when it was minimized or behind another window; this is for when you are looking at it. Turning animation effects off in Windows now does the same while BakaLoader is open, not only at the next launch, and covers every endless animation, not some of them. A still fire no longer goes blank after the window changes size.

**Toasts keep their place over a dialog.** Installing from the Gale profile review or from Add from link fired toasts and then opened a second dialog a moment later, and the toasts already on screen rode up to that dialog's buttons and back (issue 35). A toast on screen now never travels upward, and a toast fired by a dialog's OK appears after that dialog has closed, at the foot where it belongs.

**Menus and dialogs follow the server.** An open right click menu, the tick bar, the Remove confirm, the needs dialog and the Gale review each read whether the server was running once, when they opened, so after a stop you had to close and reopen them before Install, Remove or Switch off would work (issue 36). They now follow the server as it stops and starts, with what you ticked or typed left alone. While the server is still stopping, the greyed action says so.

**Mods page.**

- The line that Following a Gale profile opens is now part of the head that stays at the top of Mods, so it shows wherever you have scrolled to.
- Review in Mods on the mod updates bar also closes the bar. When the bar stands while you are already in Mods, its Dismiss button counts down from ten and the bar tidies itself. The count waits while the pointer is on the bar or the window is in the background.
- In the Gale review and the test copy review, a mod you installed from a zip or from Hexium that is newer than the version the profile pins is shown as Kept. It is never ticked and never counted as waiting, so following a profile no longer offers to roll a test build back. When the profile catches up, the row goes back to normal by itself.

**A test copy can replace its earlier test character.** Making a test copy with a character that already has a test character used to stop there. You can now choose to replace it with a fresh copy. BakaLoader first backs the old one up into its own backups folder and reads the backup back; if that fails, nothing is replaced. The dialog says where the backup goes and the log records the path. Only the test character BakaLoader itself made from that same character can be replaced, never the original, and never while the Valheim game is running on this PC.

**A server's own copy follows a game update.** After Steam updated the Valheim dedicated server, a server that runs from its own copy of the game folder could fail to start with a Unity version error, because the copy still held the server program and Unity files from before the update. The copy now follows the main install at every start, and when an old server window or crash box still holds a file it names that file instead of starting a server that would crash. The host's own doorstop_config.ini and start scripts are left alone. [Multiple servers](Multiple-servers#what-separate-install-actually-does)

This release carries language packs for Japanese, Russian, Simplified Chinese and Traditional Chinese, and the client companion zip.

## 1.3.3

**Install now for BepInEx, with a warning for players.** An update found by a restart or by Check BepInEx now only ever went in at a scheduled restart, and with two servers on one BepInEx a restart of one always met the other still up, so it never went in at all (issue 31). The BepInEx row now offers Install now beside Check BepInEx now as soon as a newer pack is known, and the waiting bar offers Stop, install and start again. With nothing up, Install now writes at once. With a server up it asks first, and Stop, install and start again gives players on each server the same one-minute warning a manual restart gives, stops the servers and saves their worlds, puts BepInEx in once all of them are down, and starts the same servers again. An empty server stops without the wait. A restart countdown already running on a server is replaced by this one, so players hear one countdown and the server comes back once.

**A found update goes in at the last stop or the next start.** While BakaLoader keeps BepInEx up to date, a newer pack it already knows about now goes in the next time every server on that BepInEx is down: at a restart as before, when the last of them stops, or just before the next start. The 72 hour wait for unwatched installs still applies. A stop or a start never asks Thunderstore anything unless a newer pack is already known.

**Mods table sorting.** Status sorts by a fixed order that is the same in every language (issue 34): Update, Held, Not listed, Not checked, Local, Off, Current, Bundled on the first click, and the reverse on the second. It used to sort only on whether an update was waiting, so a list with no updates never moved. Updated and Installed on treat an empty date as the lowest value, the way Thunderstore latest treats an empty version, so Hexium-only and Local rows no longer sit at the bottom both ways round. The sentence that named the sort no longer takes room in the head, where it shifted the search box and the buttons on every click; the header's arrow and colour say it, and screen readers still hear it.

**Restarts when RCON cannot be reached.** With RCON switched on but not answering, a scheduled restart, or a restart with players online, logged that it was restarting without the in-game warning and then left the server running. It now restarts, as the line says.

This release carries language packs for Japanese, Russian, Simplified Chinese and Traditional Chinese, and the client companion zip.

## 1.3.2

**A BepInEx update waits for the next stop.** The bar a restart raises for a pack too new to put in unwatched arrives while the server is starting again, so its Install it now always met a running server, failed in a toast and left nothing behind (issue 31). Now it asks whether to queue the update. A queued update goes in the next time every server on that BepInEx is stopped, inside a restart, at a plain stop or before the next start, and survives BakaLoader closing. The bar offers Stop, install and start again, which starts again only the servers that were running, and Cancel the update. Check BepInEx now asks Thunderstore by hand. A refusal names each server once. [BepInEx](BepInEx)

**Add from link takes a zip on this PC.** Paste the full path of a .zip, or press Browse, to install a Thunderstore or Hexium package a Gale profile cannot carry, such as a test build (issue 32). BakaLoader reads a copy, refuses any path that leaves the mod's folder, shows what it read first and backs up a copy it replaces. The mod is marked Local, so Update all and the unattended restart leave it alone. A zip install is refused while the server runs and is not counted in the heartbeat. [Installing from a zip](Mods#installing-from-a-zip-on-this-pc)

**Tick many mods and switch them in one go.** A tick column, Tick all shown, Untick all, Tick the switched off, and Switch off ticked and Switch on ticked, with Shift-click for a range (issue 33). One request and one rescan for the whole set: fifty mods went from 3.5 seconds to a seventh of a second. A locked file leaves only that mod as it was, marked Failed with the reason. [Switching many mods](Mods#switching-many-mods-at-once)

## 1.3.1

**Stop when empty.** In Settings > Advanced two new switches sit beside the Restart when empty row (issue 28). Stop when empty for N min uses the same Empty Delay box, and Shut Windows down after the stop can only be turned on while the stop is on. When the last player leaves, a timer starts; if nobody joins before it runs out, BakaLoader saves the world and stops the server, and the server stays stopped. With the second switch on, Windows then shows its own shutdown notice for one minute, and shutdown /a in a command prompt cancels it. Restart and Stop are one choice, so turning one on turns the other off, and both now count from the next time the server empties without a restart of the server. [Automatic restarts](Automatic-restarts)

**A Gale profile mod that is only on Hexium.** The review used to call that mod removed and offer nothing (issue 30). Now, with Also check Hexium on, the walk asks Hexium about that one mod once and the review shows what it found: an Install from Hexium button for the exact build, which asks first and covers that mod alone; a button that opens its page when Hexium has another version; otherwise not on Thunderstore, with the reason in the tooltip and where to turn the switch on when it is off. A long failure on a mod row reads Failed, hover for why, with the whole sentence in its tooltip, and the review walk clears the notes it wrote when it ends. [Gale profiles](Gale-profiles)

**Toasts come back down after a dialog closes.** A toast fired after a dialog had closed landed mid-screen, where the dialog's buttons had been, until the next dialog or a resize (issue 29). The fading copy a dialog leaves behind was being measured as the dialog itself.

**The page comes back after a restore on a PC with two displays.** Restoring a maximized BakaLoader from the taskbar could leave a blank window that took no clicks until it was dragged or moved with Win and an arrow key (issue 26). While the window was coming back, Windows could not yet say which display it was on and answered with the other one, so the page was placed outside the window. The window now asks by its own rectangle, and an answer that is not where the window is no longer moves the page.

## 1.3.0

**The sidebar opens into its sections.** Click the hall you are on and its sections roll down under it as round bronze buttons; press one and the hall folds the others and opens that one, landed in view. Rest the pointer on another hall and its buttons slide out beside the rail. The arrows on the page still work, and several sections can stand open; only the sidebar buttons fold the rest.

**Every section heading stays on screen.** Headings stick at the top and the bottom of the hall as you scroll, and an opened section lands fully in view after its roll (issue 27).

**Statistics stands under the map** on the Map hall, so the Dashboard is the overview and the Log (issue 27). Saved answers carry over.

**The Log reads newest first**, with the command line on top and the full date and time on every line from the host's clock. Scrolling back pauses the Log where you are; a chip leads back to the top and a Live button shows the state (issue 27).

**The Gale review is two sections**, Mods and Configs, each with Tick all and Untick all; the mods only on this server are rows with a switch. A first review starts with nothing ticked, and one button installs what is ticked (issue 27).

**Test copies are named after the realm**, show their source, allow a rename that only changes the case, and always get their own install and save folder; the character dropdown lists Steam Cloud characters too (issue 27). See [Multiple servers](Multiple-servers#making-a-test-copy).

**Changes come back from a test copy.** On the source realm's Mods hall, Follow my test copy makes Check now, Review and Install read the test copy instead of a Gale profile; the world is never copied back (issue 20).

**The page comes back with the window** after a minimize (issue 26), and the heartbeat now also says which language and settings are in use; see [Privacy and network](Privacy-and-network).

## 1.2.18

**The Settings screen names the right world after a realm switch.** The Editing line could show the previous realm's world for a moment, and a Save pressed in that moment could have kept it; both now use the realm on screen (issue 25).

## 1.2.17

**A simpler sidebar.** It holds Dashboard, Players, Map, Mods and Settings. Statistics and the Log are sections on the Dashboard, Configs is a section on the Mods screen, and Discord is a section at the foot of Settings. Each section folds with the arrow beside its heading and remembers how you left it, and anything that points at a folded section opens it and makes it glow for a moment.

**Nothing jumps any more.** Things that appear when you tick a box or press a button roll or fade in, and everything below moves with them.

**The Discord screen is one simple card per realm.** A switch, the webhook it posts through, what the post shows and which messages it also sends, each with its own boxes rolling in under it when ticked, a preview beside Publish and a (?) on every heading. The every-realm switch is gone and your setup carries over. See [Discord (Herald)](Discord-(Herald)).

**Configs find their mod.** A mod is paired with its config files by the plugin ID inside its DLL, the same name BepInEx gives the file. See [Configs (Runes)](Configs-(Runes)).

**The window snaps** like any Windows window: drag it to the top to maximize, to a side or a corner to snap, and hover the maximize button for Windows 11's snap layouts.

**Following a Gale profile is a button** beside Add from Thunderstore. See [Gale profiles](Gale-profiles).

## 1.2.16

**The Herald works per realm.** Each realm has its own switch, webhook, thread and status post, and the Discord screen edits the realm on screen. Updating changes nothing in your channel: the realm your post described keeps it, and every other realm starts off. See [Discord (Herald)](Discord-(Herald)).

**Event posts in three kinds.** Routine news, crashes and players joining or leaving each have their own switch, webhook and thread per realm; a crash can ping one role, and a new post lists mods an update moved. The old Event posts switch carries over for the realm that keeps your post.

**Forum channels and a preview.** A forum webhook gives each realm one forum post with routine news as replies, and the Discord screen previews the post before anything is sent.

**A mod says what it needs.** An install offers the dependencies a mod is missing, and a Mods row whose dependency is missing, too old or switched off says so. See [Mods](Mods).

**Gale profiles bring their config files**, each with a preview, backed up before replacing, never touching files the profile does not carry; the mods only your server has are listed beside them. See [Gale profiles](Gale-profiles).

**Make a test copy of a realm**, unlisted, with its own world, mods and save folder, and optionally a `_bakaT` copy of a character. See [Multiple servers](Multiple-servers).

**The Saga keeps two running realms apart.**

## 1.2.15

**The Atlas reads Valheim 1.0.20 worlds.** 1.0.20 writes world version 42, and the Map and the Dashboard's world card turned such a world down with "outside the supported chunked range 40-41". 42 changed what the cheated mark is and nothing about how a save is laid out, so a 1.0.20 world reads the way a 1.0.19 one does (issue 23). See [World file formats](World-file-formats#valheim-1020-worlds-world-version-42).

**The three bundled plugins follow the game's new cheated mark.** 1.0.20 keeps the mark as a number and counts an object as cheated only when it is 2, so a spawn the host asked to mark came out unmarked. Commander 1.9.3, Kill all 1.8.3 and Spawn helper 1.5.1 write the number, and Clear cheat marks takes off either shape. They go on at the next server start. See [The bundled plugins](Bundled-plugins#what-valheim-1020-changed-about-the-cheated-mark).

**Packages land the way a mod manager lays them out.** Each file goes by the first plugins, patchers, monomod, core or config folder in its path, the rule r2modman and Gale share, so a patcher package finally reaches `patchers` and a package's config reaches `BepInEx\config`. A config file already there is never written over, and Reinstall this version lays an old install out the new way (issues 19 and 20). See [Where a package's files go](Mods#where-a-packages-files-go).

**A mod can be switched off and on.** From its row menu, with the server stopped: its plugin files are renamed `.dll.old`, the row reads Off, and nothing is removed. An update leaves it off. See [Switching a mod off](Mods#switching-a-mod-off).

**Patchers belong to their realm.** A patcher installed on one realm is on that realm only. An older realm's shared patchers folder becomes its own the first time BakaLoader writes into it, with a line in the Saga. See [Multiple servers](Multiple-servers#patchers-belong-to-their-realm).

**The Mods table reads better.** It rests on Name, A to Z, has Author, Installed on and Updated columns, says how it is sorted when it is not resting, puts the installed version in a pill that says where it came from, and calls its Latest column Thunderstore latest (issue 20). See [The table](Mods#the-table).

**The Configs screen lists folders, and `.yaml`, `.yml`, `.json` and `.md` files.** Each file shows its folder first, and a mod's row menu has a Configs section that opens its files here (issue 20). See [Configs](Configs-(Runes)).

**Smaller things from issue 20.** Settings rows with a button line up with the rest, the window's resize edge no longer sits over the scrollbar, and the Dashboard, Mods and Settings heads stay put while the page scrolls.

**A realm chip can carry a rune and a colour.** `Customize look…` on the chip's menu (issue 20). See [The chip menu](Multiple-servers#the-chip-menu).

**Language packs.** Catalog 15. The launcher stays the frozen 1.2.6 host.

## 1.2.14

**A server can follow a Gale profile.** Paste a synced profile's id once in the Mods screen. BakaLoader reads the profile's mod list from the Gale sync service when it starts, when the Mods screen opens and on Check now; when the profile has changed and there is something to add or update, a row in the condition bar says so, Review lists each mod with the profile's version against the server's, unticks are remembered, and Install runs the Mods screen's own download per mod at the profile's version. Nothing is ever removed and disabled mods are not installed. See [Gale profiles](Gale-profiles).

**The Herald post has a face.** A display name, an avatar (BakaLoader's logo by default), a title, a status line, and an author line linking to the BakaLoader page, all on the Discord tab. A changed name or picture re-creates the status post once, because Discord fixes those when a post is made. The Discord mod code accepts every Gale id shape. See [Discord (Herald)](Discord-(Herald)).

**Long sweeps tell you how they ended.** Clear ground items, Kill all and Clear cheat marks on a big world used to finish in silence, because BepInEx console output is off on the server. The page now follows the sweep until it ends and shows the counts, the plugin echoes its final line through the game's own log so the Saga carries it, and the ground-items radius box says what it keeps. Commander 1.9.2 and KillAll 1.8.2 go on at the next server start. See [Dashboard (Hearth)](Dashboard-(Hearth)).

**The spawner finds the exact name first.** Searching "Iron" puts Iron at the top, then the names that start with it, then the rest.

**Language packs.** Catalog 14. The launcher stays the frozen 1.2.6 host.

## 1.2.13

**The self update is the app's own work.** A self update used to be carried out by a PowerShell script that wrote files beside the launcher, started the launcher and left a startup entry in place, the shape antivirus heuristics score as a dropper. From this release the app downloads and checks the release itself, unpacks it into an update-pending folder beside the install, and starts a second copy of itself through the Microsoft-signed dotnet host to swap the files and start the app again, through the launcher when it is there and unchanged, otherwise through dotnet. A small window shows the steps, no startup entry is ever written by an update, and the next start's Saga says what happened. A release that carries SHA256SUMS.txt is checked against it first. See [Updating BakaLoader](Updating-BakaLoader).

**Language packs.** Catalog 12. The launcher stays the frozen 1.2.6 host.

## 1.2.12

**BakaLoader keeps running when an antivirus takes the launcher.** On 2026-10-11 Windows Defender's cloud heuristic began quarantining the launcher, ValheimBakaLoader.exe, the stock unsigned .NET launcher every release since 1.2.8 has shipped unchanged; a static scan of the file is clean and a false positive report is with Microsoft. Until it clears, the launcher is optional: BakaLoader.cmd beside the exe starts the app through the Microsoft-signed dotnet host, the self update relaunches through dotnet and no longer rolls back when the launcher is taken, Start with Windows survives a quarantine with a plain dotnet entry, and a Saga line at startup says the launcher is missing. See [Troubleshooting](Troubleshooting).

**A Defender scan gate before every release.** The release script runs Defender's own scanner, read only and with remediation off, over the staging folder and the zip, and lists any file Defender has flagged on the author's PC before.

**Language packs.** Catalog 11. The launcher stays the frozen 1.2.6 host.

## 1.2.11

**A mod profile code on the Discord post.** The Discord tab takes the code players paste into their mod manager, with a choice between a Thunderstore code and a Gale code, and the status post carries it as a copyable line beside the mod count. The code belongs to the realm, so each server can carry its own, and a blank box means no line. See [Discord (Herald)](Discord-(Herald)).

**Duplicate opens on the source world's own settings.** With Copy the world on, the five dials start on the source world's values, Normal is sent as a real choice so it can bring a Casual or Hard source back to Normal, and a dial or field changed away from the source is marked in the highlight colour with the source value named under it. Switch the copy off and the dials return to plain Normal. See [Multiple servers](Multiple-servers).

**A delete with files says what it left behind.** Deleting the realm currently on screen kept its own save folder in silence, because the check meant to protect the shared folder was reading the on-screen realm's folder as the shared one. That is fixed, the realm's session is let go before any file is touched, and when a folder survives the delete refuses with a sentence naming it and keeps the realm so you can press Delete again. See [Multiple servers](Multiple-servers).

**Mods and Configs follow a changed Server Executable directory.** Saving a different path re-reads both lists, and both pages carry a refresh control that reads the disk again. See [Mods](Mods) and [Configs (Runes)](Configs-(Runes)).

**Language packs.** Catalog 10. The 1.2.11 packs for Japanese, Russian, Simplified Chinese and Traditional Chinese ship beside this release with the new strings translated. The launcher stays the frozen 1.2.6 host.

## 1.2.10

**Clear ground items.** A new button in the Dashboard's World upkeep group removes dropped items across the whole world, not only the zones players are standing in: the arrows, trophies, wood and stone stacks that pile up over months and that the game never cleans away. It asks first. Build pieces, containers and what is inside them, item stands, carts, ships, creatures, fish and eggs are never touched. Two switches are on by default: `Keep gear`, so weapons, armour, tools, shields and anything crafted or upgraded stay where they lie, and `Keep items near players`, within a radius that starts at 32 metres. The toast counts what was removed and what was kept. On a big world the answer is that the sweep has started, and the result goes to the server log. It needs a running server. The command is `baka_cleardrops`, new in Commander 1.9.0, and a server still on an older Commander says unsupported until its next start installs the new one. See [Clear ground items](Dashboard-(Hearth)#clear-ground-items) and [The bundled plugins](Bundled-plugins).

**Clear cheat marks moved.** The button and its armed switch were on the Players screen. They act on the world, not on a player, so they now sit in the World upkeep group beside the new button. What they do did not change. See [Players (Vikings)](Players-(Vikings)#clearing-the-marks-that-are-already-out-there).

**Mod folder.** The Mods screen has a `Mod folder` button that opens the realm's BepInEx plugins folder in Explorer. It is greyed out until BepInEx is installed. See [Mods](Mods).

**BakaLoader sits lighter behind the game.** The hearth flame on the Dashboard ran at the display's full frame rate whenever the window was visible, even behind the game, and the ember glow animations ran with it. Together they held about a tenth of a core each for the browser's renderer and its graphics process the whole session. The flame and the glow now pause while another window is in front, the flame runs at thirty frames a second when it does run, and the first frame after you come back is drawn at once.

**The downloads badge on GitHub.** The badge on the README asked for the all-time total across every release, which took longer than GitHub's image proxy allows, so it often showed nothing and could not be clicked. It now shows downloads of the latest release and answers at once. The all-time total is still on the Releases page.

**Language packs.** Catalog 9. The 1.2.10 packs for Japanese, Russian, Simplified Chinese and Traditional Chinese ship beside this release with the new strings translated. An install that keeps its 1.2.9 packs shows the new strings in English until it fetches the new ones. The launcher stays the frozen 1.2.6 host.

## 1.2.9

**A save folder written as `%USERPROFILE%` is a folder, not a name.** The app wide save folder is
stored as `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim` on every fresh install, and Windows only
reads that as `C:\Users\<you>\...` once something fills the variable in. Until then it is a
**relative** path. Some readers filled it in and some did not, and the ones that did not handed the
raw text to the call that creates folders, which anchored it at whatever folder BakaLoader was
running from. A tester who duplicated a server got a real directory called `%USERPROFILE%` inside his
BakaLoader install with the copied world in it, after which the worlds list threw about a folder in
LocalLow, adding an admin failed with a path through the install folder, and `Open` said
`Folder not found: %USERPROFILE%\AppData\...`. There is one place now that turns a stored path into a
folder: it trims it, fills in the variables and anchors anything left over, and every reader goes
through it. The lines under the Directories boxes, the worlds list, the player lists, `Open`, the
launch arguments and the folder a new server's own save folder is made at all answer the same place.
What you typed is still what is stored, so a path with `%USERPROFILE%` in it stays portable between
machines; a folder BakaLoader makes for a server of its own is written out in full, because it is a
concrete place. See [Settings (World)](Settings-(World)#directories).

**And the worlds a 1.2.8 install already put in the wrong place are offered a move.** Filling the
variable in means the app looks in the real folder from here on, which leaves those worlds out of its
sight rather than lost. On the first frame, after every server switch and after a `Save Config`,
BakaLoader checks for exactly that shape and raises a row in the condition bar: it names the folder
the worlds are in, names the folder it reads now, and offers one button. Nothing is moved until you
press it, and the move takes the empty `%USERPROFILE%` directory chain away with the folder, as far
up as the BakaLoader folder and no further. The row has four things it can say and only one of them
has that button: worlds in the old folder with nothing at the new one is the button; worlds in **both**
is said out loud with no move, because which set to keep is a decision about worlds; worlds in
the old folder with the new one sitting there holding no worlds is said as an error, because a start
would come up on a brand new world while the real one is on the same disk; and worlds in **more than
one** old folder, which an install started from two different working directories can have, names
every one of them and moves nothing, because moving one and leaving the other would look like a
finished repair. A folder with no worlds in it never raises the row at all, whichever it is: an empty
directory is what a repair leaves behind, and a row over one would stand for ever over nothing. The
bar only ever speaks about the server on screen, so the log names any server whose worlds are
in the old place at startup, and a start that refused over a missing save folder is followed by a line
saying where that server's worlds are. A host who already moved the folder by hand sees no row. See
[Troubleshooting](Troubleshooting#a-userprofile-folder-appeared-inside-the-bakaloader-folder).

**That row is ranked by when rather than by how bad it sounds, and it remembers being dismissed.**
Most of what it says is a standing fact: worlds in two folders, or a folder the app reads that is
there holding nothing, are states only you can end with Explorer, and both of them can be true while
a server is up. So the row sits below everything that is happening right now, a failed world save, a
failed backup, a crash, an update, a held start, and above the two rows that are only lists. Ranked
over them, the bar would have drawn a sentence you had already read instead of the one with minutes
of play still in memory behind it. It also carries `Check again`, which asks the disk there and then
and says what it found, because the row never goes away on its own and owes you a press that is
faster than a relaunch. And dismissing it is remembered for that exact state of the folders, the way
the unattended BepInEx notice remembers the fact it was about, so the same sentence is not stood back
up after every launch, every switch and every save; the moment the folders change it is news again.
A save that pointed a running server's worlds somewhere else now says so on the save that moved it,
rather than on every save made afterwards while the server is still up.

**Two paths written differently are one folder to every rule that compares them.** The checks that
ask "is another server using this folder" compared the stored text after anchoring it, so a server
holding `%USERPROFILE%\...` and one holding the same folder written out read as two different places.
That was the wrong answer in the two places a wrong answer costs something: the clash check in front
of a start, which would let two servers load one world, and the guard that stops deleting a server's
files when another server keeps its worlds in the same folder.

**A save folder changed while the world is up says what is really true.** The save lands and
BakaLoader follows the new folder from the next read on, while the server that is up was handed its
save folder on the command line at launch and goes on writing its world to the old one until it
restarts. The toast after the save says both of those out loud rather than confirming the save and
leaving the two to disagree in silence.

## 1.2.8

**A launcher that never changes, so a virus scanner has nothing new to judge.** On 2026-10-04
Windows Defender's local scoring model looked at a freshly self-updated 1.2.7
`ValheimBakaLoader.exe` on a host's PC, called it `Trojan:Win32/Bearfoos.A!ml`, quarantined it and
took BakaLoader and the live world it was running down with it, along with the Start with Windows
entry and the taskbar pin. The exe is not the program: it is a launcher the build tools generate,
whose only job is to load the library beside it, and the 1.2.6 and 1.2.7 copies of it differ in
exactly fourteen bytes, all of them the version number written inside. So what was really scored
was a brand new file nothing had ever seen, written by a script, unsigned, with a startup entry
pointing at it.

From 1.2.8 that file is frozen. Every release ships the same launcher, the 1.2.6 bytes that have
been running on hosts' machines since the end of September with nothing said about them anywhere,
and an update compares the launcher it downloaded with the one you have and does not write the file
at all when they match. One qualification: the script that swaps the files is written by the version
you are leaving, so the update INTO 1.2.8 copies the launcher one last time, and every update after
that leaves it alone. The release is not code signed yet, which is the proper answer to this and a
separate piece of work.

Two things follow for anyone reading file properties. The exe's own version reads `1.2.6` whatever
release you are on, because that is the launcher's version and the only place it appears, and
BakaLoader's version is the library's: it is what the window, the sidebar, the status bar and the
log show. And a host who was hit by this can get their copy back, with the steps written out under
[Windows Defender quarantined BakaLoader after an update](Troubleshooting#windows-defender-quarantined-bakaloader-after-an-update).
A pre-release or a draft on GitHub is still not something BakaLoader will update into, which is
what kept the flagged 1.2.7 off every other machine the day it was found.

## 1.2.7

**The RCON line no longer floods the log.** The roster poller reconnects every five seconds for as
long as a world is up. 1.2.6 moved the line it wrote each time from Information to Debug, but Debug is
the level every install writes at, so `RCON reconnected` was still half of the application log and
most of the Saga on screen. It is written only while `Detailed log` is on now, and so is the retry
against a world that is down. One `RCON connected` line when it comes up and one `RCON lost` when it
goes away remain.

**A bigger text size no longer takes the map's place names away.** The chart hides names once there
is too little room to read them, and that decision was made in CSS pixels while `Text size` is a page
zoom, so the same world in the same window drew every portal and altar name at `Normal` and none of
them at `Large`. It is made in screen pixels now, so a chart of the same size on the glass shows the
same names at every size. See [Map (Atlas)](Map-(Atlas)).

**The Waypoints list says what a map-table pin is called.** Valheim stores the pins it drops for you
as its own internal names, so the list printed `$enemy_gdking` and `$hud_pin_hildir1` two rows under
an altar reading `The Elder`. They are words now, the same words the game uses, and a name BakaLoader
has not met is made readable rather than printed raw. The altars group reads the same entry per place
as the pins do, so in a language other than English the altar and the pin for one boss still say the
same thing. See [Map (Atlas)](Map-(Atlas)).

**A language pack older than the app is offered the newer one.** A host holding the 1.2.0 Japanese
pack was told "newer sentences in English until the 1.2.6 pack is out" while BakaLoader was holding
the published list that named the 1.2.6 pack with every line in it. The row says what is really
there and carries an **Update** button, and the background refresh now asks about the language the
window is reading rather than the one that was saved when it opened. That refresh shows itself while
it runs: the row draws the same bar a pack you pressed draws, and no row offers an **Update** while
a pack is being written, so a press can no longer be refused for a download nothing had mentioned.
See [Languages](Languages).

**Every switch says what it is to a screen reader, and the ones in dialogs answer a keyboard.** The
window's switches said they were switches and which way they were set, and never what they were
about. Each is tied to its own label now. The four switches in the new-realm dialog were still
mouse-only, which meant a host working from the keyboard could not list a new realm publicly or stop
it inheriting the mods of the realm they were standing on; every switch a dialog draws goes through
the same road as the rest, and one a dialog has turned off because the server side refused it
answers neither `Enter` nor `Space`.
See [Command palette and shortcuts](Command-palette-and-shortcuts).

**Smaller things.** The command palette's landings on `Text size`, `Interface language` and
`Start with Windows` scroll the row into view, mark it and focus the control instead of leaving you
to find it. The band naming the realm you are editing stands down on the Settings screen's App tab,
where nothing belongs to a realm. The empty `World saves` chart keeps to its own row instead of
pushing its rune onto the line above when the card is short. A scan that found one mod says `1 mod`.
`3h ago at 0937` is written `3h ago at 09:37`, through the same clock format as everything else. The
loader row reads `Shares this BepInEx with 3 other servers`. And the log went quieter: the three
ways a restart window can end without updating BepInEx (another server up, the window ran out,
another write already running) are written out loud once and at `Debug` on a repeat, the way that
window's other three endings already were; and the note about a world with no readable header,
which one start wrote nine times, is written once per start of that world, with the repeats inside
one start going to `Detailed log` rather than being dropped.

## 1.2.6

1.2.5 was never published on its own, so everything it fixed is in this release too and its
notes are folded in below.

**The "BepInEx was left as it was" bar is said once per fact rather than once per launch.** A
scheduled restart window asks BepInEx whether there is anything to do every time it runs, and on an
install whose loader BakaLoader did not put down every one of those windows declines for the same
reason. The bar stood up again after every launch, about a decision you had already taken, with two
buttons beside it that did the same thing. Closing it writes the fact down now, so that same fact
never comes back; a NEW fact (a different reason, a new pack, a write, a failure) is still said
once, properly. The line in the log follows the same rule: Information the first time a realm ends a
window on a reason, Debug for every window after that which ends the same way. And the four reasons
a press cannot help with carry the wiki link inside the sentence and one button, Close. See
[BepInEx](BepInEx).

**Every switch in the window can be reached from a keyboard.** They answered a mouse and nothing
else, which is a whole class of host who could not move a single one of them. Tab reaches them,
Enter and Space move them, each one shows that it is focused, and each one tells a screen reader
what it is and which way it is set.

**The log is readable again.** `RCON connected` was written on every one of the poller's
re-connects, which on a machine that leaves a world up all evening was nearly the whole
application log; it is one line per change of state now, with a `RCON lost` line when a
connection goes away. Every name and path in a log line had a second set of quotation marks
wrapped around it. The connection test printed the raw name of its verdict sentence instead of
the sentence. The routine language pack check wrote a red failure line for the 404 it expects
from a release page that is not up yet, and said nothing about the fallback that works. A
realm switch claimed to read the community listing when it had reused the one already held.
See [Troubleshooting](Troubleshooting).

**A new realm gets a password of its own.** The forge has a `Realm password` box, required,
with a `Roll one` button beside it, and a `List in the community browser` switch that is off
and stays off however the realm you are standing on is set. Before this the form asked for
neither, and the new realm silently inherited both from whichever realm you happened to be
standing on: a realm founded from a listed one went up listed, on a password nobody had been
told, sharing an RCON secret with its parent. The RCON password is generated fresh for every
new realm. `Duplicate…` has its own heading and its own button now, shows the source realm's
password and listing filled in, and asks whether the world can be copied when the dialog
opens rather than failing at the end. An empty realm name says `Give the realm a name.` under
the box. See [Multiple servers](Multiple-servers).

**The two cards you look at first tell the truth after a realm switch.** World saves keeps its
write times per realm, so the time beside `last rune-check` and the chart under it are always
the same realm's and always agree; a realm that has never saved says so in both halves.
Uptime is counted from the moment the server process came up rather than from the moment the
window first looked at it, so a world that has been up all evening reads that way after a
switch. The Mods card counts the mods on disk, so it is filled in before you have opened the
Mods screen on that realm. See [Dashboard](Dashboard-(Hearth)).

**A mod download is now really held to what the site published.** The size check added earlier in
this release read a field the package page does not carry, and the package page is the address
BakaLoader asks first on every ordinary install and update, so in practice nothing was ever
compared and a damaged archive still went over a working mod. The size lives on the community
listing instead, so the listing is now asked what the version the page named weighs, and the
answer is used only when it is that very version. A download that comes up short leaves the mod
folder exactly as it was, and when neither address published a size the log says what came down
was checked against nothing. See [Mods](Mods).

**A restart step that runs out of time is stopped, not walked away from.** The ceiling on the two
restart window steps stopped the waiting and let the work carry on, so the server was started
over the folders that work was still emptying and refilling, and a library the server had just
loaded could not be replaced. The step is told to stop now, it stops between mods and before any
folder is touched, and the relaunch waits for it to let go of the install. Everything already
replaced stays replaced. See [Troubleshooting](Troubleshooting).

**The launch's self-update has a clock that fits the download inside it.** The step was held to
the ordinary forty five seconds while the release zip it fetches is allowed far longer, so on a
slow line the step was given up on every time: the window opened with nothing staged, the work
behind it carried on and armed the update watchdog anyway, and the watchdog could then do nothing
but wait for an app that was not closing and give up. Every launch fetched the whole zip again.
The step now gets the time the download is allowed, and staging refuses itself outright once the
windows are up, because the swap works by closing the app and an open window may be holding a
live server. An update that arrives too late goes in at the next launch.
See [Updating BakaLoader](Updating-BakaLoader).

**A world whose files disagree with its own index says so.** A 1.0 world writes an index
naming every chunk file and how many objects each holds. When a file holds fewer than its own
index claims, the world has lost the difference, and BakaLoader now names the files and both
counts in front of a start and on the Settings screen, and points at the backups. It is a note
and never a refusal: the world still loads and the start goes ahead once you have read it.
See [Worlds, backups and restore](Worlds-backups-and-restore).

**Removing a mod is refused while a server is up.** Windows will not let a plugin that is
loaded be deleted, so the folder came half away and the install was left in a state nobody
asked for. It was a warning you could walk past; it is a refusal with a reason now. See
[Mods](Mods).

**Smaller things.** `Scan Thunderstore` reads `Scanning…` and is disabled while a scan is
out, and a press that arrives while one is running is answered instead of swallowed. A
language pack cut for an older release is used rather than left on the shelf, and the globe
menu says which version it came from and that the newer sentences read in English until a pack
for this version is out. The config list grows with the window and every row carries its full
file name as a tooltip. The `Possibly outdated` column folds away when no row has anything to
put in it. Every dropdown is drawn in the dark theme instead of the system light one. A Saga
filter that hides every line says `No lines match` and offers a button that shows them all
again. `Share anonymous usage stats` has a paragraph under it saying exactly what is sent, how
often, and that turning it off sends nothing.

**Every download now carries its own clock.** A site that answers its headers and then stops
sending was not covered by anything: the five minute ceiling BakaLoader set is released the
moment the first line comes back, so a stalled body simply never ended. The worst of it sat on
the splash screen, because the self-update check is one of the steps the window waits for: no
window, no server, and nothing to do but end the app from Task Manager. Every download in the
app is held to three clocks now, a wait for the headers, a wait for the whole body, and a
window with nothing arriving in it, and the last of those starts again on every byte, so a
large pack on a slow line is never cut off for being slow. Each launch step has its own
deadline too, so a step that runs over writes one line and the window opens without it. A
scheduled restart's loader step and mod step are given the same treatment: the world comes back
up with what is on disk rather than staying down. The second mod site's index read is bounded,
and so is the wait for its turn, so a scan that cannot reach it costs seconds instead of the
rest of the session. `Install the mods BakaLoader needs` goes out on the app's own client, so
the Connection card's two switches and the Detailed log reach it, and it writes to a file under
a size limit instead of holding the whole download in memory. See
[Troubleshooting](Troubleshooting).

**A damaged download is never installed.** GitHub publishes the size of every file on a
release, and BakaLoader read that number and did nothing with it. A self-update zip that
arrived short passed the only check there was, the watchdog unpacked it, and the app that came
back could not load its own library: the window never reappeared. The bytes are now counted
against the published size, and against the release's digest where there is one, and a download
that does not match is refused with the version you are on left exactly as it was. The button
says so in its own words rather than "BakaLoader is already on the newest release it can see",
which was a false statement about your machine and contradicted the pill beside it. The
watchdog reads whether the copy worked, puts the old files back when it did not, and leaves a
line BakaLoader reports the next time it starts. A Thunderstore mod is held to the size the
site published before its folder is replaced, the way a Hexium download always was. A failed
install says what stage it failed at instead of handing you a zip-internals sentence and a link
to a page that has nothing to tell you. See [Updating BakaLoader](Updating-BakaLoader) and
[Mods](Mods).

**A four-part version tag no longer switches updating off.** One release tagged `v1.2.9.0`
would have told every host it was already up to date, forever, and written the same claim into
the log, because the comparer the self-updater used cannot read a fourth number and answered
"unreadable", which fell into the same branch as "nothing newer". BakaLoader already ships a
comparer the mod side has always used that reads that shape, and the self-updater and the
language pack lookup use it now. A tag that is genuinely not a version is still not one, and it
is excluded from the pack lookup rather than treated as older than you: a release tagged
`nightly` used to be able to become the manifest every digest and address in that flow was read
from. A language pack that names a minimum app version BakaLoader cannot read is refused rather
than installed. The release list is asked for a page at a time, so a pack published on an older
release than the last thirty is still found. See
[Updating BakaLoader](Updating-BakaLoader) and [Languages](Languages).

**A realm switch no longer carries the previous realm's work into the next one.** The Configs
screen kept the file you had open and its unsaved text while the list redrew for the new realm,
so one press of `Save` wrote the previous realm's file into this realm's folder with nothing
said. The difficulty dials were remembered by the world's NAME alone, so a set you had
abandoned on one realm rode into a realm with a world of the same name, was shown as saved, and
was written by that realm's `Save Config`. Both are fixed at the source and both are refused a
second time on the way out: a save names the realm it was read from and the host side turns
down a write for any other. A switch away from unsaved work in the Settings screen or the
Configs screen now asks first instead of throwing it away while the unsaved band was still up.
And six things that only misled: a mod scan still running lands its rows on the realm it was
for, an `Update all` on one realm no longer freezes another realm's Mods screen, a cleanse no
longer refuses every other realm's `Cleanse` button, a dismissed mod-updates bar no longer
suppresses the next realm's, and a failed scan's sentence no longer tells the next realm
Thunderstore could not be read for a scan it never ran. See
[Configs](Configs-(Runes)), [Settings](Settings-(World)) and [Multiple servers](Multiple-servers).

**A new realm is born with its own facts.** A realm provisioned with no mods inherited the
other realm's item list, so the spawn picker offered mods it does not have and the spawn was
accepted for a prefab the server has never heard of. A realm writes its own list at its first
start, and until it has the picker says so. Switching to a realm that has never started drops
the previous realm's list rather than keeping it, and a spawn is checked against the realm it
is on. Turning `Give it its own save folder` off while standing on an isolated realm used to
point the new realm at THAT realm's private folder, which is neither its own nor the shared
one: the worlds mingled, the note claimed they never would, and afterwards neither realm could
be deleted with its files. Off now means the shared folder, and a realm pointed at another
realm's folder is warned about whether or not the two share a world name. The Barrow shows the
first realm's worlds as claimed and as raiding when they are, and does not offer a `Delete` the
host side would refuse. The note under the Directories boxes speaks about the install and the
save folder separately, because either can be this realm's own on its own. An isolated realm no
longer gets a copy of the base install's loader backup folder or its loader log. See
[Multiple servers](Multiple-servers) and [Worlds, backups and restore](Worlds-backups-and-restore).

**Clear cheat marks can wait for a quiet moment.** The button needs you at the window when
nobody is playing, and on a server people use that moment is four in the morning. A switch
beside it, `Clear cheat marks when the realm is next empty`, arms the same sweep and leaves it:
BakaLoader watches the player count, runs it once the realm has been empty for a minute, writes
the counts to the Saga, shows them if the window is open, posts them to Discord when the Herald
is on, and turns itself off. It is a setting on that realm, so it survives closing the app, and
somebody walking back on leaves it armed for the next empty moment rather than spending it. See
[Players](Players-(Vikings)).

**A client companion for what the server cannot reach.** A player's inventory lives in their
character file on their own machine, so no sweep on the server will ever take a mark off
somebody's axe. `BakaLoaderUncheat` is a small plugin they drop into their own BepInEx folder: it
runs once per character, clears the marks, writes one line saying what it did, and never runs for
that character again. It ships as its own download beside BakaLoader, in the Thunderstore layout.
See [Client companion](Client-companion).

**Text size, and every word in the window measured for contrast.** `Text size` on the Settings
screen's new App tab offers Normal, Large and Extra large, zooms the whole window including the
map's own labels, takes effect at once and raises the window's smallest size to match. And five
of the colours words are drawn in were under the accessibility floor on the lighter cards, one of
them everywhere: the second reading tier, the quietest one, the blue, the red and the bronze a
rune beside a card heading used are all lifted, every ten pixel size carrying words came up to
eleven, and the whole thing is measured on every build rather than looked at. See
[Settings](Settings-(World)#the-app-tab) and [Map](Map-(Atlas)).

**The Dashboard's Upkeep card is about updates again.** It had grown to twelve switches, a button
and a dropdown, so a host opening it to look for an update read past the Windows proxy, the
detailed log, the startup entry and the interface language first. Upkeep keeps the five rows that
are about keeping something current; the three connection switches and the test are their own
`Connection` card beside it, folded by default; and `Start BakaLoader with Windows`,
`Start minimized`, `Share anonymous usage stats`, `Show Norse names` and `Messages to players`
are on a new `App` tab in the Settings screen with the interface language and `Text size`. Every
one of them keeps its name and does exactly what it did. See
[Dashboard](Dashboard-(Hearth)) and [Settings](Settings-(World)).

**The anonymous beat says which parts of the window get used.** Beside the three fields it has
always sent, it now carries how many times each command was pressed since the last beat, counted
per realm under a one way key. Counts and nothing else: a number of kicks and never a name, never
an argument, and never the realm's own name. The same switch turns off the counting as well as
the sending. See [Privacy and network](Privacy-and-network).

**Smaller things, second batch.** The time beside `last rune-check` is written in the same
notation as every other time in the window. The world integrity check runs under a clock and its
answer is remembered until the save is written to, so it can never hold a start for long. The
`Possibly outdated` column is decided by the whole mod list rather than by whatever a search has
narrowed it to, so it stops appearing and disappearing as you type. An RCON connection that
cannot be made writes one warning rather than one per attempt. A failed outbound call records
the kind of failure and the reason underneath it rather than the clock's own sentence about
itself. A partial download left in the temp folder by a failed `Install the mods BakaLoader
needs` is cleared rather than left there, and that install is held to the size and the digest
Thunderstore published, the way the update path beside it already was. The webhook post and the
anonymous beat each carry a clock of their own rather than running on the hundred seconds
HttpClient defaults to, and the steamcmd installer download goes to a file under a cap instead of
into one unbounded byte array. Every failure path in the self-update watchdog now puts the old
files back, writes down why, and starts the copy of BakaLoader that was there, including the
three that used to leave a host with no BakaLoader and nothing to read. A language pack whose
manifest names an unreadable minimum version says the manifest is damaged instead of telling you
your BakaLoader is too old, which it is not.

This release carries language packs for Japanese, Russian, Simplified Chinese and Traditional
Chinese, and the client companion as a second download. Every other language shows the new
sentences in English until a pack is cut for it.

## 1.2.5

`Start BakaLoader with Windows` writes only the entry for your own account, and a save of any other switch on the Upkeep card writes nothing to the Windows registry, which also ends the `Could not read the startup entry under HKEY_LOCAL_MACHINE` line that filled the application log; a launch from a folder the app has been moved into puts the old entry right on its own, and writes it again when it has gone missing altogether. An entry left in the machine wide key by an elevated run gets a note under the switch saying how to take it away, because until now turning the switch off left BakaLoader starting with Windows and said nothing. Five more notes join it: a machine wide entry naming a different copy, your own entry naming another copy that is still installed, which BakaLoader leaves alone because choosing between two copies is yours to make, that same entry of yours left standing beside a machine wide entry for the copy you are in because Windows refused to remove it, a write Windows refused outright, and your own entry still standing with the switch off, which a removal Windows refused leaves behind and which used to let BakaLoader go on starting itself in silence. Every one of them is worked out again each time the card opens, and when the machine wide key and your own account are both wrong the two notes stand together rather than the first hiding the second. Your own account's entry is written and kept right whatever that machine wide one names, so the copy you are in starts as well. Opening the Mods screen, switching realm and the re-scan after an install no longer walk past the wait a failed scan sets, so only `Scan Thunderstore` and `Try again` ask the site again inside it. See [Troubleshooting](Troubleshooting), [Dashboard](Dashboard-(Hearth)), [Settings reference](Settings-reference) and [Mods](Mods).

This release carries language packs for Japanese, Russian, Simplified Chinese and Traditional Chinese. Every other language shows the new sentences in English until a pack is cut for it.

## 1.2.4

`Detailed log`, a third switch in the Upkeep card's connection block, writes a line into the application log when a web request goes out and a line when it comes back, so a machine that cannot reach Thunderstore can be read rather than guessed at; `ValheimBakaLoader.exe --verbose` does the same for one session. A duplicated world is given its own world id, so the copy is a separate world to the game instead of the same one under another name. A mod scan that could not reach the site keeps your mod table on screen, marks the Status column `Not checked` instead of reading level, and says in a toast and in the Saga log which kind of failure it was and how long BakaLoader will leave the site alone. `Clear cheat marks` runs in slices on a big world, so the server keeps ticking while it works and the window waits for the counts instead of looking as though nothing came back. See [Troubleshooting](Troubleshooting), [Dashboard](Dashboard-(Hearth)), [Multiple servers](Multiple-servers), [Mods](Mods) and [Players](Players-(Vikings)).

This release carries language packs for Japanese, Russian, Simplified Chinese and Traditional Chinese. Every other language shows the new sentences in English until a pack is cut for it.

## 1.2.3

A scan that could not reach Thunderstore is over in seconds instead of ninety minutes, and it says so rather than falling back to the panel that means nothing has been scanned yet. The Upkeep card has a connection test and two switches for a machine .NET cannot get out of. A server start is never held up by the BepInEx version check. `Duplicate…` copies the world it was opened from. `Clear cheat marks` takes the 1.0.9 to 1.1.2 spawn marks back off a world. See [Mods](Mods), [Troubleshooting](Troubleshooting), [Multiple servers](Multiple-servers) and [Players](Players-(Vikings)).

This release carries no language packs of its own, so the new sentences are shown in English until the next release that cuts packs.

## 1.2.2

Updating from inside the app works again. Since 1.2.0 a release carries language packs beside the app, and the updater took the first zip it found, which was a language pack, so hosts on 1.2.0 or 1.2.1 got a download error and stayed put. It now picks the app by name. This release carries no language packs of its own, because the words did not change since 1.2.1. See [Updating BakaLoader](Updating-BakaLoader).

## 1.2.1

A language that would not load, two things people reported, and three small ones from 1.2.0.

**Language packs load.** On 1.2.0 every language answered "could not be downloaded: what arrived is not a language pack for that language", whichever one you picked. The download and the install were working the whole time and the files were on disk: what failed was reading them back. The packs were served from the window's own address, and that address is handed whole to the part of the embedded browser that serves the interface folder, so the code meant to answer a pack request was never called once. Packs now have an address of their own. The packs you downloaded on 1.2.0 were never broken, but 1.2.1 adds sentences of its own, so its catalogue revision went up and it fetches its own pack once for the language you are reading. A later release that adds no sentences keeps the revision, and then the pack on disk is reused rather than downloaded again. See [Languages](Languages).

**A sortable header keeps working after you switch servers.** Every column on [Players](Players-(Vikings)) and the four on [Mods](Mods) stopped sorting the first time you moved to another realm: the header still highlighted under the pointer, the rows did not move, and only closing and reopening BakaLoader put it right. Both tables are wired once when the window opens, and switching realms handed them a fresh sort state the headers could no longer reach. That was issue 14.

**The five world switches are in the app.** No build cost, Player based raids, Passive enemies, No map and Fire hazards, under the difficulty dials on [Settings](Settings-(World)), named after the key each one sets. Before this there was nowhere in the window to set one, and that lost work rather than just hiding a feature: BakaLoader clears the world's whole starting key list at every start, so a switch you had set in the game client was gone at the first BakaLoader start. They are saved with the world like the dials, they ride along with `Save Config`, and they go in at the next start. That was issue 15. See [World modifiers](World-modifiers).

**A world that already had its own settings is read, not wiped.** The first time BakaLoader starts a world it has never met, it reads that world's own starting keys off the world itself and fills the dials and switches in from them, before the start. It never holds a start up and never asks, because an autostart or a scheduled restart has nobody to ask, and it says once on the World modifiers card what it brought in. A key no dial and no switch stands for, like `carryweightrate 150`, is kept, still goes out at every start, and is named on the card.

**Nothing is asked of Thunderstore about BepInEx until you have said yes.** In 1.2.0 one version question still went out from each restart window whatever you had answered, because the answer was read after it. It is read first now, and without a yes the install is not read and the site is not asked anything. See [Privacy and network](Privacy-and-network).

**A repair that cannot happen says so.** When a note names a BepInEx pack Thunderstore has since taken down, putting the missing files back is impossible, and that was swallowed as an ordinary "the site did not answer". It has its own row now, naming the pack this install was written from and offering the one that is served.

**The row says why an install BakaLoader wrote reads as Outside.** Usually a write that did not finish its note. That fact was being sent from the first version of the row and never drawn.

## 1.2.0

BakaLoader in your own language, BepInEx looked after for you, worlds you can name and copy, a settings form that says when it has something to save, and a title bar that behaves like one.

1.1.1 and 1.1.2 were never published on their own, so what they fixed is in here as well: the interface always showing the version you installed, and the whole Thunderstore freshness problem.

### Your language

**A globe in the title bar.** It sits just left of the Command chip. Press it and you get every language BakaLoader knows about, each written in its own name, with a line under it saying where it stands: the one you are reading, one already on your machine, one that would cost a download and what it weighs, or one there is no pack for yet. Pick a row and the window is in that language.

**Nothing reloads.** The [Log](Log-(Saga)) keeps its scrollback, both search boxes keep what you typed, and anything unsaved in the config editor is still unsaved afterwards. Every other window on the machine follows, as it should. The one you pressed in no longer redraws twice for one press.

**A language other than English arrives as a pack**, downloaded once from the release it belongs to and kept beside your settings rather than in the install folder, so an update or a reinstall cannot take it with it. The row turns into a progress bar while it comes down, sweeping rather than sitting at zero for the second or two before anything knows the size, with a Cancel on it.

**Cancel leaves nothing behind.** The half a file goes, and a pack you already had is exactly where it was. There is one moment it cannot help, which is the couple of seconds the finished pack is being put into place, because stopping halfway there would leave you with half a language. The button goes grey for those seconds with the reason on it, and if you press it in the instant before that and the install had already begun, BakaLoader says so rather than telling you it stopped something it did not.

**Every pack is checked before a word of it is used**, against the checksum and the byte count published with it. If either is out the download is thrown away and nothing on your machine changes. A download that fails leaves the reason on the row in a sentence, with a `Try again` beside it, rather than a pop up you have to catch.

**BakaLoader asks the release page what is published when you open something drawn from that answer**: the globe, or the Upkeep card, whose `Messages to players` list comes from the same place. A window that merely started asks for nothing, and neither does one sitting on the Dashboard with Upkeep shut. There is one exception, and it only exists once there is a version after this one: if you are reading a language other than English and BakaLoader updates itself, the pack for the new version is fetched quietly in the background on the next start, and `Check for BakaLoader updates` in Upkeep is the switch that governs that one.

**A pack carries the sentences that existed when it was cut**, so after a BakaLoader update anything new is still English until a matching pack arrives. You are told how many lines that is, twice: a note at the bottom of the menu, and a small amber dot beside the version in the corner with the same sentence on its tooltip. It is never a pop up, because it is a standing fact about the words on your screen rather than something that just happened.

**A sentence a pack left blank reads in English**, whichever way it was left blank: no key, an empty one, a translator tool's placeholder sitting where the sentence should be, or a plural filled in for some counts and not others. What none of those can do any more is put the name a sentence is filed under on your screen, the dotted `hearth.head.title` sort of thing. Two halls were photographed that way before anyone noticed, and a pack being half finished is the normal state of one while it is being translated.

**The window is never written in English on its way to your language.** The page used to go up before its words were read, so for about a tenth of a second it was the English written into the page that you saw, with your own language landing four painted frames later. BakaLoader now hands the window your language before the page exists and keeps the contents hidden until they have been written in it, laid out at full size the whole time so nothing jumps when they appear. If a pack cannot be read, or never arrives at all, the window comes back anyway after a second and a half, in English. An English window has no hiding and no delay and comes up exactly as fast as it always did.

**The globe's line for the language you are reading now says which pack it is drawing from** when that pack was cut for an older BakaLoader: `Current, using the pack from 1.1.9`. It used to say only `Current`, so the one host who most needed to know their window was running on an older pack was the only one it did not tell.

**A pack a machine produced and no native speaker has read through says so on its row.** Corrections are welcome on GitHub.

Full detail: [Languages](Languages).

#### Messages to players

The globe changes your interface. Your players never see it. What they see is the restart countdown in the game chat, and what your Discord channel sees is the status post and the event posts, and those now have a setting of their own: **Messages to players**, in Upkeep, right under **Show Norse names**.

It offers `Same as the interface`, which is the default and what everyone has today, `English`, and every language you have a pack for. English is in the list without a pack because it is built into the app. Set it to Japanese and the countdown your players read is Japanese while your own window stays in English, or the other way round. They are two different audiences and they are two independent choices. Your players install nothing; Valheim draws the chat itself.

The countdown chip on BakaLoader's own window is deliberately not part of this. That one is yours and follows the interface, so a restart counting down says the same thing twice at once: once in the chat in your players' language, once on your window in yours.

### Mods and BepInEx

**Updating to 1.2.0 changes nothing about the BepInEx you already have.** Nothing is written and nothing is replaced until you answer one question with a yes. Say no, or close the question without answering it, and BakaLoader never writes to your loader at all. One request does go out whatever you answered: inside a restart window BakaLoader asks Thunderstore which BepInEx pack is current. It names the package and nothing about you or your install, and nothing is downloaded. That is a leftover in 1.2.0, and the next release asks only after a yes. Everything below happens after that yes.

**BepInEx is the loader every Valheim mod runs under, and until now BakaLoader said nothing about it at all.** There is a row above the mod table now that says whether it is installed, which version you have, whether anything is wrong with it, and whether BakaLoader is keeping it current. It is the same row on every server, because it is the same BepInEx: servers set up from one install share one copy of it through links on disk, so there is only ever one answer to give.

**If BepInEx is missing, the row has an Install button**, and the [Mods](Mods) hall stops saying you have no mods. What it says instead is that you have no mod loader yet, which is the thing actually standing between you and a mod.

**Paste a Thunderstore link with no BepInEx installed and BakaLoader no longer just refuses.** With the new switch on it fetches BepInEx first, shows you how far along it is, and then carries on and installs the mod you pasted. You do not paste the link again. With the switch off it asks first, shows you the address it would fetch from so you can change it, and only then continues.

**The new switch is in Upkeep, right under Update mods at scheduled restarts:** `BepInEx kept up to date by BakaLoader`. The question is put in two places, because a host who never presses Start would otherwise never see it: as a dialog on the first server start, and as a row on the [Dashboard](Dashboard-(Hearth)) that stands there until it is answered. Both carry the same two answers, and moving the switch by hand answers it too. Escape, a click outside the dialog and dismissing the row are **not** answers: nothing is written and the question comes back. Until you answer, the switch reads off and nothing runs unattended.

**The question tells you the truth about what you actually have.** With nothing installed it reads as it always did. With a BepInEx already there it names the version on disk, says a yes replaces the core and the loader files with the current Thunderstore pack at the next scheduled restart, and lists what is kept: your BepInEx.cfg, every mod, every mod config, the patchers folder and your own doorstop_config.ini, unless the new pack needs a different one, and then yours goes into the backup with everything else and a line says so when the write is over. With an install another mod manager drives it says BakaLoader leaves it alone whichever way you answer.

**With it on, a newer BepInEx goes in during a scheduled restart**, and now at every restart that has a window rather than only when a mod update happened to be pending. Nothing is ever written while a server on that install is up, because they all load the same files: if one is running you get a note saying the update is waiting and which server it is waiting for. A server BakaLoader did not start counts too. Every button that would write BepInEx says the same thing on hover rather than failing when you press it.

**A pack has to have been listed for three days before a restart takes it.** Somebody else finds the bad upload first. Pre-releases and packages Thunderstore has flagged as ones to move away from are never taken unwatched either, and neither is a download whose size the site never published. All four say so on the row, with the date the wait is up, and none of them holds back the button.

**BepInEx installed by Gale, r2modman or by hand is recognised for what it is,** and from 1.2.0 that means more than one thing. BakaLoader reads your `doorstop_config.ini` now. If it points into another mod manager's profile folder, that install is **never** written to at a restart, whatever the switch says, because writing there would swap the whole mod set that tool looks after and it would not know. The same goes for a core that is not a BepInEx 5 at all, a folder of files BakaLoader does not recognise, and an install somebody else has written to since BakaLoader put it there. A plain hand install with the switch on is brought into BakaLoader's care at the next scheduled restart, and the row says so with the switch one press away so you can stop it first.

**Every manual write over an install BakaLoader did not put down asks before it writes.** The question names the version on disk, the pack that would go in, what is kept, and where a copy of everything replaced goes. It is not a manner: those answers travel with the write and BakaLoader refuses the write without them.

**An install that is already on the current pack is adopted without a single file being written.** BakaLoader compares what the pack would put down against what is on disk by content first, and when they match it writes only its note. That is the common case and it costs the install nothing.

**Nothing goes backwards without you saying so.** If what you have is newer than what Thunderstore is offering, a restart writes nothing and the button refuses until you answer a second question that names both versions.

**Nothing is written if a file is locked.** Every file the write is about to touch is opened and closed first, the ones the pack replaces and the ones it moves aside, and if anything has one of them open the write stops there and names the file. The old code found this out the hard way: with a core file held open it removed eight files and could not put them back. Nothing is emptied and refilled any more either. The new core is unpacked beside the old one, the old one is moved into the backup, and the new one is moved into its place.

**Everything a write replaces is kept**, in `BepInEx\.bakaloader-bepinex-backups\` under a folder named for the date and time, with the core and the loose loader files side by side. The three most recent are kept, and the copy of the BepInEx you had before BakaLoader is kept for good beside them. A broken or unrecognised install with a saved copy gets a **Put the saved copy back** button on the row, and putting one back saves what is there now first, so you can go forwards again.

**A write that did not finish heals itself.** BakaLoader marks the folder before the swap and holds that mark open for the whole write, so a machine that lost power part way is put back at the next status read, start or restart window, and a mark left over a core that is perfectly whole puts nothing back. You are told once, in its own words: a write stopped part way, the copy from before it went back, and the loader you have is the one you had.

**A loader file taken by antivirus is named.** `winhttp.dll` beside the executable is the whole loading mechanism on Windows and it is quarantined more often than anything else in this list. An install missing it now says exactly which file went and that antivirus is the usual cause, on the row and on [the condition bar](The-condition-bar), with a button that puts it back. On an install BakaLoader looks after, the next start or restart window puts it back on its own as well, out of the pack that install already runs rather than out of whatever the site is offering that day.

**If a BepInEx pack ever ended up unpacked in the plugins folder**, where it does nothing, the row says so and offers to remove it. The real install is left alone.

**And if a server comes up and BepInEx never writes its log, you are told.** That used to be silent: the server ran, no mod loaded, and nothing anywhere said why. The notice carries a button that opens the [wiki page](BepInEx) listing what to check. A world that is up with its loader missing or broken gets a plainer one: the mods on it are doing nothing and the people playing are on plain Valheim.

Full detail: [BepInEx](BepInEx).

#### A mod updated on Thunderstore and BakaLoader would not admit it

This one came in as a report and was fixed in 1.1.2, which was never published. A host watched XPortalNetworks put out three releases in one afternoon. The mod's own page showed each new version within minutes. BakaLoader went on reporting the older one for hours, `Scan Thunderstore` changed nothing, and deleting the mod and adding it again from the same link installed the old version right back.

Two things were behind it, and they stacked. Thunderstore's full package listing, the one BakaLoader read, is not the live site: it is a snapshot the site rebuilds on a timer and then serves from a cache, so it can sit hours behind what the package page shows. On top of that BakaLoader kept its own copy of that snapshot for fifteen minutes, and pressing Scan inside those fifteen minutes read the copy instead of asking again. So a host could press Scan, watch it finish, and be no closer to the truth than before.

**Where the version list comes from now.** BakaLoader reads Thunderstore's listing index instead. That hands back a short list of files, each one named after a hash of what is inside it, so a file that changed is a different name and a stale one is not something the site can serve. It is rebuilt far more often than the full listing, so it catches up with the package pages in minutes rather than hours. The old full listing is still there as the fallback for when the new path or any of its pieces does not answer, and the line under the Mods heading says which one answered if you hover it. Only Thunderstore's own domain is ever contacted: every address in that list is checked before anything is fetched from it, and anything that comes back from anywhere else is dropped unread.

**Scan really scans now.** The button asks the site again rather than reading whatever BakaLoader was holding. If [Hexium](Hexium) is switched on it is asked again as well, and if it is switched off nothing is sent there, the same as before. Pressing it twice in a row is still one trip out to each site, because the second press inside a minute reuses what the first one just read. The line under the Mods heading now reads when the version list was actually read, not when you pressed the button. Those used to be the same thing, and now they are not.

**Check this mod now.** Right click any mod and there is a new action on the menu. It asks Thunderstore about that one package directly, which is the same answer the package page shows, and it says what it found in plain words: either the newest version number, or that you already have the newest, or that Thunderstore is not listing it at the moment. A copy you installed from Hexium is told apart from both of those, because BakaLoader leaves those files alone whatever Thunderstore has. It updates that one row and downloads nothing. One question per click, and the same mod cannot be asked about twice inside ten seconds.

**Add from Thunderstore asks Thunderstore.** A link with no version on it now asks the package's own address for the newest build before it falls back to any list. This is the part that made the whole thing so confusing: removing the mod and adding it again looked like the most thorough thing you could do, and it quietly put the old version back. A link that names a version is fetched exactly as named, with no lookup at all, which is why pasting the versioned link worked all along and still does.

**A mod Thunderstore has stopped listing.** If a package is not in a version list that did come back, the row says so on hover of the Latest column, its status reads `not listed` rather than `Current`, and it offers no update. A row whose latest version nobody knows is not up to date and does not claim to be. Nothing is removed, nothing is rolled back, and the next scan that finds the package clears the note. A list that never came back, or one that has been sitting unread long enough to be out of date, is a different thing, and the row says nothing rather than something wrong.

**With Hexium checking switched on, the two buttons in the Mods header say what they actually do:** `Scan mod sites` and `Add from link`, because with that switch on they reach both sites and not only Thunderstore.

Full detail: [Mods](Mods).

### Worlds

**A world you can name yourself.** The World box on [Settings](Settings-(World)) was a list and nothing else: you could pick a world that already existed, and that was the whole of it. Its last entry now reads `New world…`, and picking it opens a box to type a name into. Press `Save Config` and the name is written with the rest of the settings; the server makes the world itself the first time it starts, with a seed of its own. Founding a whole new realm in the Forge was the only road to a new world before this.

**The box says what is wrong with a name while you are still typing it:** a character Windows will not put in a folder name, a name already taken in that save folder, or one past 64 characters. The Forge's own world box now says the same things, which it never did. A name that could not be used used to get as far as the first start and fail there instead.

**And a copy of one.** There is a `COPY AS` chip beside the World box, and one on every world's row in the Barrow. Press it, give the copy a name, and the world is duplicated beside itself under that name. It is a world of its own from that moment: it is in the list, any server can be pointed at it, and deleting one of the two leaves the other where it is. The world you copied is not touched, and its backups stay with it, because they belong to the world that is staying. This is the thing to reach for before you try something you might regret.

**Copying a world is not a plain file copy**, because a world's name is written down twice: once as the file or the folder it sits in, and once inside the world's own header, which is what the game carries while it runs and what it names the biome cache after. So the name inside the copy is rewritten as well, in both save formats, and in every generation of a 1.0 world folder rather than only the newest one. Everything else in the header is left exactly where it was, the seed above all, because the seed is what makes the copy the same world. The biome cache comes along under the new name too, so the copy does not start with the long first boot that builds one.

**Nothing takes the new name until the whole copy is finished.** Every file lands under a temporary name, the header is rewritten on that, and only then is the copy moved into place. A world whose header cannot be read is turned down before anything moves, and so is a name already in that save folder, and so is a world a server is playing right now: a copy taken from under a running server would be half of one save and half of another.

Full detail: [Settings (World)](Settings-(World)) and [Worlds, backups and restore](Worlds-backups-and-restore).

### Settings

**The two Directories boxes say what they are actually using.** Finish the first time setup, open Settings and fold out Directories, and both boxes were empty. Nothing was lost: the setup writes its two answers to the app wide settings, and those boxes are an override for one server, which nobody had filled in. But there was nothing on screen saying so, and an empty box under a heading you just answered a wizard about reads as a setting that went missing.

Above each box there is now a line beginning `Currently`, showing the path BakaLoader will really use for that server, with any `%VARIABLES%` filled in, and one word at the end saying where it came from: `default`, meaning the app wide setting every server falls back to, or `set for this server`. `Open` moved onto that line, because that line is the folder Open opens, and its tooltip names the folder rather than leaving you to guess which one. If you have typed a new path into the box and not saved it yet, Open's tooltip says so: it names the folder it is about to open and tells you the path below has not been saved. That was the other half of the report. A path typed, Open pressed, the old folder opened, and no word said anywhere.

Both boxes now have a placeholder showing the default they fall back to, and a line under the section saying in words what an empty box means. The boxes are still an override and an empty one is still the normal, correct state. There is a `Browse` button beside each one, which opens Windows' own picker: the file picker filtered to `valheim_server.exe` for the first, the folder picker for the second. What it finds goes into the box and waits for `Save Config` like anything you typed by hand.

And while there is something in a box, a line underneath says what is actually at that path: a real server install, the game's own launcher rather than the server's, no file there at all, a program copied out of its install with nothing beside it to load, a folder that will not take a write, a folder that is not there yet and will be made on first start, or a path Windows will not take. It never stops you saving. It is there so you find out now instead of at the next start. The section unfolds itself when a box inside it has something unsaved or something to say, because a warning folded away is a warning nobody reads. Fold it back and it stays folded.

**Settings tells you when something is unsaved.** Saving on the Settings hall is manual and stays manual. What was missing was any sign that there was something to save. The glow on the box you were typing in reads as "stored" if you are not looking for it, and you could leave the hall with a form full of edits believing the opposite.

Change anything now and the field keeps a small ember dot beside its label and a rule down its left edge, and both stay there after you click away. A notice appears in the bottom left corner of the hall, diagonally opposite `Save Config`, saying there are unsaved changes and that `Save Config` writes them. The button itself breathes. And the Settings entry on the rail grows a dot, so the state is readable from any other hall.

Nothing stops you leaving. There is no dialog, walking to another hall and back leaves everything exactly as you typed it, and the dot on the rail is there so you know it is waiting. Everything clears the moment a save lands, and the moment the form is filled again from what is saved. If you have asked Windows for less animation, the breathing button is a steady outline instead.

### Players

**Spawning something for a player no longer costs them their achievements.** Valheim stamps anything its own spawn command conjures as summoned through cheating. An item carrying that stamp says so in its tooltip, and while it sits in somebody's inventory their achievement progress is paused. Both of BakaLoader's spawn plugins copied that behaviour, so handing a player a replacement axe quietly cost them their achievements. Nothing BakaLoader spawns is stamped now.

If you want the stamp, it is one setting, `MarkSpawnedAsCheated` under `[Spawning]`, in each plugin's own file in `BepInEx\config`: `com.baka.commander.cfg` for spawns issued through BakaLoader's own window, and `com.baka.spawnhelper.cfg` for the ones the Spawn Helper's console command serves. BakaLoader rewrites `com.baka.commander.cfg` from your server settings every time a server starts, and it now carries that whole section across with every line in it as you wrote it, comments and all, the same way it has always carried your bind address. It used to be deleted before the plugin ever read it, so there was no way to put the mark back on a spawn issued through the app at all.

**A player whose name is not written in English can be kicked again, and the roster spells them properly.** BakaLoader learns every player from the server's console output, and it was reading that output with whatever code page Windows is set to rather than as UTF-8. A player named with two Greek letters arrived as four accented Latin characters, and that is what the roster showed, what the statistics counted and what the kick was sent as, so the kick matched nobody and the player stayed exactly where they were while the window said they had been thrown off.

The output is read as UTF-8 now. Names already stored in `players-cache.json` and in the statistics journal are repaired the first time this version starts, and a player who was seen under both spellings becomes one row again rather than two. A name that was never broken is left alone: an accented French or Norse name is not touched. The repair is made only where it can be proved rather than guessed, and which code page did the damage is your machine's: a Russian or a Japanese Windows broke its names differently, and on a Japanese or Chinese one the page loses a byte on the way in, so those names cannot honestly be put back. They are left exactly as they are rather than turned into somebody else's name, and they come right the moment that player joins again, when BakaLoader has the real name to match the stored row against.

A kick now goes out as the platform id the roster learned from the connection line, written the way the server knows it (Steam_76561198..., or the same shape for a console player), and falls back to the name only when the server says nobody has that id. The toast is what the server said rather than what the button hoped: it names the player who was disconnected, or it tells you nobody of that name is on the server. Banning somebody who is online reads the same answer before it writes "kicked" into the log. The server half is the bundled Commander plugin, which goes to 1.7.0 for this and is replaced at your next server start like [the other bundled plugins](Bundled-plugins).

**Kill all monsters asks first, and tells you what happened.** `Kill all monsters` in the [command palette](Command-palette-and-shortcuts) sent the command the moment you pressed it. That command really does strike every hostile in every zone the server has loaded, for every player online at that moment, which is a great deal more than most people mean when they clear a raid off their own base.

It asks now, and the question says exactly that. You pick one of three: everywhere, everything hostile inside a radius around one player who is online (100 metres by default), or every one of a single creature you name. Players, tamed animals, passive wildlife, dvergr, player summoned allies and training dummies are spared whichever you pick, as they always were, and so is any creature faction a future game update adds that this plugin has not met.

And the message afterwards is what the server actually said rather than what the button hoped. It used to say `KillAll unleashed` the instant the command was carried over RCON, which it said just as cheerfully when the sweep was refused, when it was already running, when it fell over part way, and when you named a creature the game has never heard of. You now get the three counts when it finished, a line saying it is still walking and its result will land in the log when the world was too big to finish inside the answer, and a plain refusal when it was refused. The server's own words go into the log either way.

The three counts are slain, out of reach and spared. **Out of reach** is its own number rather than folded into either of the others, because a creature nobody has loaded cannot be damaged by anybody, and counting it as slain is the lie that hid the bug this command was rewritten for. A large world with two players in one corner of it reports a lot of these, and that is correct.

The sweep is asked about wherever it is started from. `baka_killall` also sits in the list inside `Send console command…`, where a command with no arguments is sent on the click, and that row was one tap and the whole world. It opens the same question now. A line you type into that box yourself is still your own line and goes straight out. `Save world now` reads its reply the same way for the same reason.

Full detail: [Players (Vikings)](Players-(Vikings)).

### The window

**The title bar behaves like a title bar.** Double click it to maximize the window, and double click it again to put it back the size it was. BakaLoader draws its own title bar rather than using the one Windows draws, which is why this never worked; it now counts the two presses itself, using the double click speed and the slack you set in Mouse properties rather than a number picked here.

Drag the title bar of a maximized window and the window comes back down to its old size under your pointer and keeps following it, so you can move it to another screen without going near the small button in the corner first. That was the one that hurt on an ultra wide monitor, where dragging a maximized window did nothing at all.

The maximize button now shows which of the two things it is about to do. It drew the same empty square whether the window was maximized or not, and it now swaps to the overlapping pair while maximized, with `Restore` on the tooltip. Clicking a maximized title bar once still does nothing, and the Command chip and the three window buttons are left alone by all of it, exactly as before.

**The interface always shows the version you installed.** Fixed in 1.1.1, which was never published on its own. The halls you look at are ordinary web files, and the browser built into Windows that draws them keeps a copy of its own on disk. Nothing about those files' addresses changed when you updated, so the window could come up drawing last week's interface out of that copy: a fix you had just installed was simply not there, and the version line in the corner was the only hint anything was off.

Both files now carry the version they shipped with in their address, so every release is something the browser has never fetched before. On top of that, the first time a version you have not run before starts up, BakaLoader throws away what the browser had kept. It does that once per version and then leaves the copy alone, so ordinary launches are as quick as they ever were. Nothing about this is something you do. There is no button, no setting and nothing to clear by hand.

**Show Norse names works properly now.** The switch in Upkeep that turns the Norse names off used to work by rewriting the screen: a list of phrases, run over whatever text happened to be showing. It got most of them, and it got some of them wrong, and it missed a few outright. Every sentence in BakaLoader now simply carries both wordings, and the switch picks one.

Nine places that still said realm or realms with the switch off now say world, which is what the rest of the window has always said: renaming, archiving, deleting and restoring a server, the name box when you found a new one, and the note under the server strip. The tooltip on `Copy join info`, the Log settings button, the search box on the Log hall, the placeholder in the config editor, the command box, the note under the password rule, the tooltip on Event posts, the line that says how many log lines you copied, and the players line on Statistics all kept their Norse wording with the switch off, and all of them read plainly now.

Three places read as nonsense with the switch off and no longer do. The horn of mead tooltip offered to pour the analytics a drink. The note under the switch itself said it keeps Dashboard, Players and Console beside their plain names, which is not what it does. And the layer bar on the Map hall was renamed Backups, after a feature on a different hall entirely. Three placeholders that never followed the switch at all now do: the two search boxes on Mods and Configs, and the find box inside a config file.

**The status bar clock reads in your own time zone.** The clock in the bottom right had the letters JST written into it, which was correct on one machine in the world and wrong everywhere else. It now reads the time the way your own machine writes it, and names your own zone after it.

**English messages everywhere.** Some messages in BakaLoader do not come from BakaLoader. When Windows refuses to open a file, or a download fails, or a settings file will not read, the sentence comes from .NET, and .NET writes it in whatever language Windows is set to. So if your Windows is Japanese, you were already being shown the occasional Japanese sentence in the middle of an English interface, with nothing to say where it had come from. Those sentences are now always English, to match the rest of the window. This changes nothing about how your machine writes numbers, dates, money or the order things sort in: that stays exactly as your Windows has it.

**Clearer refusals.** When something BakaLoader will not do comes back as a message on screen, that message now carries a name of its own alongside the words. Nothing looks different: you read the same sentence you always did. But a sentence is not something a program can look up, and a name is, so this is what lets the same refusal be written in another language later without every one of them having to be rewritten again. The messages you meet most often are the ones done first: creating, renaming, archiving and deleting a server, deleting a world, scanning and updating mods, spawning an item, and rendering the map.

A held start now says the same sentence in the toast that the banner beside it says. The toast used to print whatever the update service had reported, or a single fixed line about the build having changed when it had reported nothing, while the banner worked its wording out from the facts of the hold. The server update bar now uses its own wording for every step it recognises, and falls back to whatever the update itself reported only when something went wrong in a way the bar has no wording for; several sentences that were already written had never actually been shown.

**Two fixes to the pop up messages.** One whose first word was an ordinary word, rather than one of the little rune marks, used to print that word in ember as if it were the mark; the mark is now recognised for what it is, so a message with no mark simply reads as a sentence. And they now escape everything they show. Nothing in BakaLoader ever put anything dangerous through there, but a message assembled from a mod name or a world name went through unchecked, and that is not a thing to leave standing.

**Layout that no translation could have fixed.** The player table on [Statistics](Statistics-(Skald)) gave three of its five columns less room than their own English headers needed at the smallest window BakaLoader opens at, and since an English header is one unbreakable word it simply ran over the column beside it. The five columns are now sized from the longest each header gets in any language BakaLoader can be read in, measured in a browser: at the 480 pixel floor they give 115, 96, 91, 79 and 98 pixels against needs of 84, 96, 91, 77 and 97. If the card is ever narrower than that the table scrolls sideways inside it rather than being crushed again.

The left rail clips a label too long for it rather than painting it over the hall beside it. While measuring that, the ember bar that marks the hall you are on turned out to be sitting two and a half of its three pixels outside the window; it is inside the rail now and visible for the first time. A status pill, a filter pill and a button on the condition bar all size to their own words on one line, whatever those words are: `Update available` needed 101 pixels of the 92 it was budgeted for and `Update BakaLoader` needed 137 of 120, both in English, so these were never going to survive a language that runs a third longer. The title on the condition bar was the last label of its size with no per language rule at all, drawing a twelve character Japanese title at 9 pixels with letter spacing on it, and it follows the same floor every other small label does now. Russian labels on the rail hold at 10 pixels at every window height: they used to drop to 9 on a short window on the assumption the longest would not otherwise fit, and measured in the real rail at the smallest window, the longest of the nine needs 68.5 of its 76 pixels.

**How long the server has been up is written by one piece of code now** instead of four, and the `h` and the `m` in `4h 32m` are sentences a translator can reach. Nothing changes in English: it reads exactly as it did. The Upkeep card's `Messages to players` box reads `Same as the interface` from the first frame, where it used to show the internal name of that line until the words arrived.

### Needs a server restart to take effect

The two plugin side changes in this release, the cheat mark and the kill sweep, arrive with the plugins, and the plugins are written into your server the next time it starts. So:

- **Start the server once after updating.** The rebuilt Commander, Spawn Helper and KillAll plugins go in at that start, like every other bundled plugin. Until then, spawns still carry the cheat mark and `Kill all monsters` still behaves the old way on the server side.
- **A change to `MarkSpawnedAsCheated` takes effect at the next server start**, not when you save the file. BepInEx parses a plugin's config once, while the plugin is loading, and keeps no watcher on it.
- **A BepInEx update waits for every server on that install to stop.** They all load the same files, so nothing is written while one of them is up, and the condition bar names the ones it is waiting for.

Everything else in this release is in the app and is live the moment you open it.

### Known limits

- **The packs shipped with this release are machine translated** and have not been read through by a native speaker. Each one says so on its own row in the globe menu. They are usually fine and occasionally strange. Corrections are welcome as issues on GitHub, and the English sentence plus what it should say is enough to find the line.
- **Anything spawned before this version keeps its cheat mark.** The flag is written into the item and onto the creature rather than into the setting, so turning the setting off cannot reach back and clear what is already out in the world. Replace the item if it matters.
- **A pack carries only the sentences that existed when it was cut.** Anything added to the interface after that reads in English until a matching pack is published, and the menu and the dot in the corner say how many lines that is.
- **The title bar behaviours and the two native file pickers were verified in the test suite and in the preview harness, not yet on a live window.** Double click to maximize, double click to restore, dragging a maximized window down under the pointer, and the Browse buttons in Directories are the four to try first on a real window and to report if anything reads wrong.
- **A BepInEx you installed yourself is brought into BakaLoader's care at the next restart window once you have said yes.** Nothing happens until you answer the question, and the row on the Mods screen says the restart is coming with the switch one press away. If you keep BepInEx yourself, answer no, or turn that switch off before the next scheduled restart. An install another mod manager drives is never taken over either way.
- **BakaLoader gives up an install rather than fighting over it.** If something other than BakaLoader writes to a BepInEx it put down, BakaLoader stops looking after that install and says so on the row. It does not take it back on its own; a manual write you confirm is what puts it back in its care.

### The language packs on this release

The four packs are published as assets on this release alongside `lang-manifest.json`, which is the list BakaLoader reads. The app fetches them by the addresses in that manifest and never builds one itself.

| Language | Pack file | Size | SHA-256 |
| --- | --- | --- | --- |
| Русский (Russian) | `lang-ru-1.2.0.zip` | 113,562 bytes | `2b7d125b9488eabcb76845808a058796f3bce0273685d50803ac26ec8237b418` |
| 日本語 (Japanese) | `lang-ja-1.2.0.zip` | 509,342 bytes | `015270e0bc7af744c988276b988f317fd9669c5dff666423483bc9c05115a497` |
| 简体中文 (Simplified Chinese) | `lang-zh-hans-1.2.0.zip` | 682,634 bytes | `2e65ccbe67e85fb630ecbbd937892a44e8a8f778ea39b2d714dfe9cd8f86f94b` |
| 繁體中文 (Traditional Chinese) | `lang-zh-hant-1.2.0.zip` | 760,255 bytes | `ff3f8f862cf1b02acf8fb47c6b6b86d350285b01732a2ed7c7c2d69b84805659` |

### Unchanged on purpose

The line under the map that says how old the render is still reads `40s ago`, `4 min ago`, `1.5 h ago` and `3 days ago`, exactly as it always has. It is worth saying because it moved house: the wording now comes out of the same place every other sentence does, and there was every chance of it quietly coming out as `4m ago` on the way past.

Nothing you have set changes. English is still English, and a window that has never been near the globe asks the release page for nothing and downloads nothing.

## 1.1.0

A second mod site you can turn on, a search box on two halls, and text in any alphabet over RCON.

### Also check Hexium

Some mods turn up on Hexium before they turn up on Thunderstore, and a few only ever turn up there. The Upkeep card on the [Dashboard](Dashboard-(Hearth)) has a switch for it now, `Also check Hexium`, sitting between `Update mods at scheduled restarts` and `Start BakaLoader with Windows`. It is off on a fresh install and off after an upgrade, and while it is off BakaLoader does not open a connection to hexium.gg at all: not for the index, not for a download, not to open a page in your browser.

The switch says the whole of what it means, because turning it on is the agreement and there is no second notice to click through. The words under it: Hexium is a second mod site. Whoever runs it is not named on the site, and its accounts are Discord sign-ins, so BakaLoader cannot tell you that an author there is the same person as the author of the same name on Thunderstore. With this on, your machine contacts hexium.gg about four times an hour while BakaLoader is open, and that site says it keeps request logs for up to ninety days. Nothing is installed from Hexium unless you ask for it and accept what it is.

With it on, a scan asks Hexium after Thunderstore and never instead of it. A row whose package Hexium holds at a higher version than both what you have installed and what Thunderstore carries picks up a blue mark on the Latest cell naming that version, and the row menu gains `Open on Hexium`. Nothing else about the row changes.

Full detail: [Hexium](Hexium).

### Nothing is installed from Hexium on its own

There is no automatic Hexium update of any kind. A mod installed from Hexium sits out `Update all`, is not in the waiting updates count, and is never touched by the scheduled restart or the empty server restart. The mark is an offer and it waits for you.

Choosing to install one opens a dialog that names the owner as Hexium spells it, the package, the version, the size of the download when the site gives one, whether a folder is about to be replaced, and what the package says it needs. It says plainly that this is not Thunderstore and that BakaLoader cannot tell you who published it. Nothing is fetched until you press `I accept the risk, install`. That answer is good for ten minutes, only for the exact package and version you were shown, and it is spent the moment it is used.

A mod that came from Hexium wears a `Hexium` chip beside its author. Its Status reads `held` in amber rather than `Current` once either site has moved past it, because `Current` beside a Latest cell showing a higher number read as though the row were level with the world when BakaLoader is deliberately leaving it alone. If Thunderstore moves past it the row says so, and the menu offers `Install the Thunderstore build`, which asks first and hands the mod back to the ordinary update path.

A download has to come from an address on hexium.gg before the first request, at every redirect and again at the end, and it stops at 600 MiB. When the site named a size and what arrives is not that size, nothing is installed and the copy you already had is left exactly as it was. An existing folder is backed up before it is replaced, and put back if anything fails.

Mods you installed by hand are untouched by all of this. BakaLoader treats a folder as a Hexium install only when it put the files there itself and left its own note inside the folder saying so, and it stops believing that note the moment the folder's version stops matching it.

Full detail: [Hexium](Hexium) and [How mods are matched and updated](Mods-matching-and-updates).

### Pasted links

`Add from Thunderstore` takes a hexium.gg mod page address as well, once the switch is on. It never installs from the paste: it looks the package up and shows you the same dialog to answer. With the switch off, a pasted hexium.gg address says so and tells you where the switch is. If you never turn it on, nothing anywhere in BakaLoader names Hexium except the switch itself.

### Version numbers are compared properly

BakaLoader used to cut a version at the first `-` and throw the rest away, so `2.0.13-beta.1` and `2.0.13` looked equal. Versions are now compared the way semantic versioning says they should be: a beta ranks below its own release, `beta.2` comes before `beta.10` rather than after it, `1.0.666` is higher than `1.0.7`, anything after a `+` counts for nothing, and a version that cannot be read at all sorts lowest and is never treated as newer than what you have.

For nearly every mod this changes nothing. The one case it does change is a mod folder sitting on a suffixed version such as `2.0.13-beta.1`, where the plain `2.0.13` release is now correctly offered as an update. Before this the two looked equal and the update was never offered.

### A search box on the Mods hall

[Mods](Mods) carries a search box in its header, beside the line that counts them. Type and the table narrows as you go. It looks at everything the row shows: the mod's name, its author, the folder it sits in, every version number on the row, and every tag and chip, so `patcher`, `bundled`, `hexium` and `update` all find what you would expect them to. Capitals do not matter, and every word you type has to match somewhere, so `jere world` finds JereKuusela's WorldEditCommands whichever order you type the two words in.

`showing 2 of 10` stands beside the box while anything is typed, so the table never quietly understates how much is there. Escape empties it. `/` anywhere on the hall puts the cursor in it, unless you are already typing into something else, in which case a slash is just a slash.

The search narrows what is on screen and nothing else. The loaded count, `Update all`, the badge in the sidebar, the waiting updates notice and every unattended path all read the whole list. With a search on, `Update all` says on hover that it updates every mod with an update, not only the ones shown. A row action finds its mod by name rather than by where the row happens to sit, so every action lands on the row you clicked. The box empties itself when you turn the helm to another realm, because a search you typed about one server's mods is not about the next one's.

The waiting updates notice on [the condition bar](The-condition-bar) now stays dismissed, keyed to the count. It used to come back on the next redraw of the hall, which meant it came back on every letter typed into the search. A mod that picks up an update afterwards changes the count and raises it again.

### A search box on the Configs hall, and a find bar in the file

The file list on [Configs](Configs-(Runes)) has its own search box over it, working the same way: live, several words, `showing 1 of 3` beside it, Escape to empty, `/` to reach it. It matches the file name, the pieces of the file name on their own, so `extraslots` finds `shudnal.ExtraSlots.cfg`, and the mod a scan matched to that file, so an author's name finds their config even when the file is named after the plugin.

The open file gained a find bar above the editor. Type and it marks the first match and brings it into view, Enter walks to the one after it, Shift and Enter walks back, the `next` chip does what Enter does, and the count beside it reads `3 of 12`, or `no match`. The keyboard stays in the find bar the whole way through. It never puts the cursor into the config text, never selects any of it and never writes a letter to it, so nothing you type while you are searching can land in the file. The match is painted on a layer behind the text rather than selected, and editing the file clears the mark, because it no longer stands over the words it was found in. Save, Reload and everything else act on the whole file exactly as it stands, whatever either box happens to be showing.

### Configs moved up the sidebar

Configs now sits directly under Mods, so the two halls you move between while fitting a mod out are next to each other. Settings and Map each moved down one. Nothing was renamed and no link changed. The entry simply moved.

### Names and messages in any alphabet

BakaLoader and its Commander plugin used to send text to and from the server in a form with no room for anything but the basic Latin letters, so every other letter turned into a question mark on the way. A player named in Cyrillic, Japanese or Chinese came back into the roster as `???`, and the name BakaLoader then sent back for a spawn, a teleport or a kick was the question marks, which match nobody, so the action failed. A broadcast or a restart warning written in any of those alphabets reached the world unreadable, and accented Latin letters were losing their accents the same way.

Both ends now speak UTF-8. Long replies are still split across packets, and a split never cuts a letter in half any more. Plain English is byte for byte what it always was, so nothing that worked before changes. The bundled Commander plugin goes from 1.3.0 to 1.3.1 for this, and it is replaced the next time the server starts, the way the other bundled plugins are.

Full detail: [The bundled plugins](Bundled-plugins).

## 1.0.9

Spawning works again on Valheim 1.0.12, item quality and stacks reach the world, and a spawn the server turned down now says so.

### Spawning works again on Valheim 1.0.12

Valheim 1.0.12 changed one line inside the game that BakaLoader's two spawn plugins were built to read. They were built before that line moved, so the first thing the server did with them was fail. What a host saw was a spawn that half happened: you asked for six meads and one mead appeared, you asked for a two star boar and a plain boar appeared, every item arrived at base quality, and nothing in the app said anything was wrong. The server log had the reason in it, a "Field not found" error, once per spawn.

Both plugins now ask the running game what that line looks like rather than carrying a reference to it, so this shape of game change cannot take spawning down again. There is nothing to install by hand: the plugins are rebuilt against the current game and go into each server the next time it starts.

Full detail: [The bundled plugins](Bundled-plugins) and [Troubleshooting](Troubleshooting).

### A check that would have caught it

The build now reads the shipped plugin files against the installed game and refuses to pass when one of them names something the game no longer has. A name that still exists but is no longer the same kind of thing fails it too, because that is exactly what happened here. A machine with no dedicated server installed has nothing to read against, so the check says it was skipped rather than passing quietly, since a check that looked at nothing must never look like a check that passed.

### Item quality now actually arrives

The spawn window has always offered a Quality box for tools, weapons and armour, and the number you typed into it was thrown away on the way to the server. Every item arrived at quality 1, whatever you asked for.

The quality now goes through and is applied the way the game's own spawn command applies it, and the item arrives at the full durability for that quality rather than the base one, so a quality 4 axe no longer turns up visibly worn. A modded item that goes past quality 4 keeps its own ceiling instead of being cut down to 4, and asking for more than an item allows says so in the reply: `at quality 4 (the most this item allows)`. An item that has no quality at all, a mead or a pile of wood or a trophy, is not given one and the reply does not mention it.

Star levels for creatures were never affected by this and behave as before. The fourth number carries both meanings, the way the game's own spawn command does: a star level on a creature, counted from 0, and a quality on an item, counted from 1. The console help says as much now.

### Stackable items arrive as stacks

Asking for six meads used to drop six separate meads on the ground, and 150 wood used to drop 150 separate pieces of wood, which is a pile of individual objects for the server to keep track of and a long walk of pickups for the player. Stackable items now arrive stacked: six meads is one pile of six, and 150 wood is three stacks of fifty. Anything that does not stack, and every creature, is spawned one at a time exactly as before.

### The app reads what the server actually said

Any reply at all used to count as a success, refusals included. The app now takes the first line the server spoke and counts it as a success only when it opens with `Spawned` or `Queued spawn`, which is how both plugins open their success line and nothing else the console can say does. That line is what you see in the toast, so the confirmation names the stack count and the quality it settled on rather than repeating the count you typed. A failure writes a line to the log as well, and the two failures that happen before the command is even sent carry their own sentences, `nothing was chosen to spawn` and `could not find that viking's position, so nothing was spawned`. An empty answer reads as `no reply from the server`.

Full detail: [Players (Vikings)](Players-(Vikings)).

## 1.0.8

Settings you save while a server is up now go in at the next restart, and the app says so in three places instead of leaving you to guess.

### A restart is enough

Every automatic restart, meaning the scheduled one, the empty server one, crash recovery and the one that applies mod updates, used to come back up on the settings the session was started with. So did the `Restart` button. A change saved while the world was up sat in the file doing nothing until somebody pressed Stop and then Start, or closed and reopened the app. World difficulty was the painful one: a new set of modifiers could be ignored for a whole day of restarts.

A relaunch now reads the profile off disk again in the moment before it launches, so what you saved is what comes back up. It reads the profile belonging to the server being relaunched rather than whichever one you happen to be looking at, so a background realm restarting while you work on another one still gets its own settings. An armed retry refreshes the same way, since a held launch can fire hours after the one it is retrying.

If the settings cannot be read, the relaunch keeps the ones the server is already running and writes a line to the log rather than refusing to restart. A restart that was handed its own settings, which is how a few paths inside the app work, keeps those for that one relaunch and no longer.

Full detail: [Running the server](Running-the-server) and [Automatic restarts](Automatic-restarts).

### The app says when the running server is behind what you saved

A line sits directly above `Save Config` on the [Settings](Settings-(World)) screen while the server is up: "The server is running. Saved changes apply the next time it starts." The rest of the time it is not there at all.

Saving while a world is up now confirms with "Saved. The running server keeps its current settings until it restarts." rather than a plain "saved", which read as though the change were already in force.

A `Restart pending` row appears on the condition bar when what is saved differs from what the live server started with. It reads "Saved settings differ from what the running server started with. They apply at the next restart." and its `Restart` button runs the same warned restart the Hearth button runs, with the countdown that warns players in game, never a bare stop. It sits below every other notice, it can be waved away, and a later change raises it again because the dismissal is keyed to the settings themselves rather than to the row.

The row watches what reaches the server's command line: name, port, world, visibility, save folder, save interval, the three backup values, password, crossplay, the preset or the five modifier dials, world keys and additional launch arguments. The same modifiers saved in a different order are not a difference, because they launch the same server. RCON, the restart rules, writing server logs to file and the server executable path never reach the command line, so changing one of those raises no row, even though the next relaunch does pick it up. What travels from the app to the page is a short hash of the command line and never the line itself, because the line carries your password.

Full detail: [The condition bar](The-condition-bar).

### A world difficulty that did not get saved

`Save Config` only writes the World Modifier dials when the dials on screen belong to the world being saved, which is right: one world's difficulty should never be pushed onto another. When they do not match it used to skip them quietly under a success toast, so a difficulty you had just set looked saved and was not. It now says "World difficulty was not saved for this world. Reopen Settings and save again.", and the rest of the save still goes through.

Full detail: [World modifiers](World-modifiers).

## 1.0.7

BakaLoader can tell you a newer BakaLoader is ready, show you what installing it would cost before it does anything, and install it on the spot when no server is running.

### You can see when a newer release is ready

Two places light up when a check finds a newer release. A pill in the Server card's button row names the version and ends in `ready`, beside the Valheim server's own `Update available` pill and in its own colour so the two are never confused. The version at the foot of the left rail names it as well and glows the same way. Clicking either opens the update dialog, and the sidebar line answers Enter and Space too. With nothing waiting, the version line is plain text and does nothing.

### The update dialog says what it will do first

With every server stopped, `Update and relaunch now` downloads the release, closes BakaLoader, swaps the files and opens the new version. Your profiles, worlds and mods are left alone.

With a world up the only offer is `Update on the next restart`, which turns on `Auto-update BakaLoader` so the new version goes in the next time BakaLoader closes. No button in the dialog stops a server. Taking a world down stays your call, on the server controls.

`View release notes` opens that release's own page on GitHub. `Later` closes the dialog.

The dialog asks the app for a fresh answer every time it opens, so what it offers is never a stale reading, and when it cannot do what you asked it writes the reason under the body rather than failing in silence: a server or a Steam update still running, update checking switched off in Upkeep, a check less than a minute ago, nothing newer on the other end, or GitHub out of reach. With checking off the button is dimmed from the start, with the reason on it, instead of after a press that could not work.

### It checks every six hours while it is open

Update checking used to run at launch and then once a day. It now looks again every six hours while the app is open, on an hourly tick that mostly costs nothing, so a release published while you are hosting turns up the same day. `Check for BakaLoader updates` in the Upkeep card stops the next one.

An update you ask for in the dialog goes out without waiting for the six hours, with a sixty second floor under that so it cannot be asked over and over. The floor belongs to the whole app, not to one window.

### Safer with more than one window open

BakaLoader opens a window for every profile set to start with the app, and both halves of its own update used to think in terms of one window.

The "is a server running" check read only the sessions in the window you clicked in. A second window whose own profile was stopped answered "nothing is running" while the first window had a live world, and the update went ahead on that answer. The check now covers every server in the app, and it counts more than Running: a server that is stopping, one sitting between a restart's stop and its relaunch, a start the launch guard has not answered yet, and a held automatic start with its retry armed. A Valheim server update rewriting any install counts too.

Closing one window is not the same as exiting, either. The app stays up while any window remains, so the window you clicked in closed, the process carried on, and the part that swaps the files wrote the new release over a running install and then failed on the locked executable. Half old, half new, no relaunch. An update now closes every window, stopping each window's server the graceful way with a final save, and ends the application once the last window has gone. The file swap also checks one last time after its two minute wait: if the process is somehow still there it leaves the install completely alone, because a staged update costs nothing to do again and a half written folder costs you the app.

### The condition bar row

The `BakaLoader update` row now reads differently depending on the two Upkeep switches and on whether a world is up. It either installs the next time you close the app, or will not install while a world is up, or will not install on its own, or is waiting for update checking to be turned back on. Its button is `Update BakaLoader` and it opens the dialog rather than sending you to a browser, which used to skip the part where you find out what updating would cost you. A row you dismiss is not raised again every few hours for the same version: only a newer release asks again.

Full detail: [Updating BakaLoader](Updating-BakaLoader).

## 1.0.6

World difficulty, explained where you set it and applied fresh on every start. 1.0.5 was never released on its own and everything in it is here.

### Every modifier dial explains itself

The five World Modifier dials on the [Settings](Settings-(World)) screen, Combat, Death Penalty, Resources, Raids and Portals, now carry a line under them saying what the selected option does. The `?` beside a dial's label opens a panel listing every option that dial has, what each one does in plain words, and the game settings it applies in grey under each line. The same dials and the same panel are in the "Found a new realm" dialog, so you can read them while you are making the server rather than after.

All of that wording comes from one table in the app, so the label on the dial, the line under it and the panel cannot drift apart. [World modifiers](World-modifiers) has the full text of every option.

### Labels that say what really happens

Death penalty `Hard` now reads "Hard, unequipped items are deleted", which is what it does: what you are wearing goes into a tombstone you can recover, everything else in your inventory is deleted for good and never reaches the tombstone, and skill loss is one and a half times normal. `Hardcore` reads "Hardcore, items and skills lost": every item you were carrying is deleted and all of your skills reset to zero, and your character itself is not deleted. The old label called that one permadeath, which was wrong, and it is gone.

### BakaLoader applies the difficulty on every start

Valheim keeps these settings in the world rather than in the launch command, so a setting you turned off used to stay behind in the world. Lowering Death penalty from Hard back to Normal left the hidden `deathdeleteunequipped` key in there, and players went on losing their inventory on a setting that no longer said they would.

Every start now clears the world's difficulty keys and writes back exactly what the dials say. `-resetmodifiers` goes on the command line first, ahead of the flags that set your choices, because the game reads the reset and those flags in one pass in the order they appear, so a reset sitting after them would wipe what they had just set. One start on 1.0.6 is enough to clear an old key out of a world.

The other side of that: a difficulty change made with the in-game console does not survive a restart, since the next start applies the dials again. Change these settings in BakaLoader. The note under the dials says as much. Only the server option keys are reset, so boss and progression keys are out of its range and stay untouched.

A `-resetmodifiers` typed into Additional launch arguments is taken back out, with the reason written to the log. Extra arguments go last on the command line, so a second reset down there would clear the settings BakaLoader had just applied.

### Removing a mod removes its patcher folder too

A removal now takes the mod's folder under `BepInEx\patchers` as well as the one under `plugins`. Before this, a patcher type mod kept loading after it was removed because only half of it was gone. Smoothbrain's StartupAccelerator is the one most people ran into. The patcher folder is backed up under `BepInEx\.bakaloader-removed` first, the same as the plugin folder.

Patcher mods are in the list now. A mod that ships both parts is one row with its patcher folder attached to it, not two rows. A mod that is only a patcher gets its own row with a `patcher` tag beside its name. `Update mod` is greyed on those rows with "Patcher mods are not updated here.", and Remove and Open Thunderstore page work as they do everywhere else. The BepInEx pack and HookGenPatcher are never listed and cannot be removed here, because they are the framework itself.

Worth knowing if you run more than one server: `BepInEx\patchers` is shared between isolated installs through a junction, while `plugins`, `config` and `cache` are real copies per server. Removing a patcher mod takes it out for every server at once. See [Multiple servers](Multiple-servers).

Full detail: [World modifiers](World-modifiers) and [Mods](Mods).

## 1.0.3

Four changes to the Mods screen.

### Progress when updating all mods

`Update all` now shows a bar above the table with the mod it is on and the count, and each row moves through `Queued`, `Updating` and then a green `✓ 1.9.5 → 1.9.7` or `Failed:` with the reason, instead of one spinner and a summary at the end. A mod that fails names the reason in its own row, and the rest carry on. The bar clears and a fresh scan redraws the table when the run ends.

### Update one mod

`Update mod` in a row's right click menu updates just that mod, with the same in row progress. It is greyed with "This mod is already up to date." when the row has nothing newer to fetch.

### The "Possibly outdated" column

A new column reads `Yes` when a mod's newest Thunderstore version came out before Valheim was last updated, so it may not account for the current game version. It is blank the rest of the time, and blank when a mod is not on Thunderstore or the game's update date cannot be read. It is a hint, not proof a mod is broken: right after a game patch it can read `Yes` for most of your mods, because their authors have not published yet, and a mod can keep working with no new release. Treat it as a shortlist to check, not a verdict. It folds away below 1100 pixels of width. Full detail: [How mods are matched and updated](Mods-matching-and-updates).

### Removing a mod warns about what depends on it

When you remove a mod, the dialog now lists the installed mods that depend on it and may stop working, and offers to remove them too, off by default. The list follows the dependency chain and comes from the mods you already have installed, not a network lookup. If you do choose to remove them, the dependents go first so none is orphaned partway through.

## 1.0.2

### Upkeep

Three new switches in the Upkeep card on the Dashboard.

`Check for BakaLoader updates` asks GitHub for a newer release, at launch and again before a scheduled restart, so a machine that never closes the app still finds out. It only checks. `Auto-update BakaLoader` is what installs one, and it is now dimmed while checking is off, with the reason on the row. The standing update notice reads both switches, so it no longer promises an install that cannot happen.

`Update mods at scheduled restarts` is the one switch behind both automatic mod update paths: during a scheduled restart, and once the server has sat empty for ten minutes.

`Start minimized` opens the window minimized to the taskbar. There is no tray icon, so it waits there rather than in the notification area.

### Settings

`Require a 5 character password` sits under the password box. Valheim wants a password of at least 5 characters that does not contain the server name or the world name, and a public server needs one at all. With the switch on BakaLoader stops the start and names the rule that was broken. With it off it starts anyway and leaves the last word to the game.

### Deleting a world

`Delete world` in the World Saves dialog and in the Barrow. It takes the world folder or the legacy pair, any world of the same name in the other worlds folder, and the biome cache the game keeps for it. `Also delete its backups` is off by default. You have to type the world's name exactly to confirm.

It is refused while a server is running that world, and while any realm still selects it, and the button is greyed with the reason rather than offered and then turned down.

### Statistics

`Reset statistics` clears every counter for every server, since they are all counted in one journal, and sets the old journal aside as `analytics.json.bak-<stamp>` rather than throwing it away. One copy is kept.

## 1.0.1

### Update the server from the app

When Steam has a Valheim Dedicated Server update queued, the start prompt now offers `Update and start`. BakaLoader copies your worlds aside, runs the update, then starts the server. The same action sits in the condition bar, on the Dashboard as an `Update available` pill, and in the command palette.

A server installed through your Steam library is updated by Steam itself: BakaLoader asks Steam to verify the install and watches the download until it is whole. A standalone install is updated with steamcmd, which BakaLoader downloads once, checks for Valve's signature, and runs with its output streamed into the log.

Progress shows in the condition bar with the phase and the download so far. A failed update keeps the server stopped and tells you why.

It never runs steamcmd against a Steam library, never starts the server while a download is pending, and always copies the worlds aside first.

Full detail: [Server updates and the launch guard](Server-updates-and-the-launch-guard).

### Launch guard

An unreadable Steam manifest no longer clears the guard. The binaries are fingerprinted instead.

A server nested under a Steam library no longer borrows a neighbouring install's build id.

A change in how the build is identified is no longer reported as a new build, and the fingerprint of the last launched build is remembered so the comparison always has something to compare against.

The same backup question is no longer asked twice after a real build change. A start you triggered yourself is no longer posted to Discord as an unattended hold.

Two launches can no longer race into one world. Adopted servers record their build.

A backup that copied nothing when worlds exist now stops the start and says so.

### Worlds and backups

Backup names are classified with the game's own rules, so a real backup is never listed as a live world and a world whose name ends in a stamp is never hidden.

Copying a world into a folder that already holds one is refused instead of merging two save histories. Deleting a converted world also removes the legacy pair beneath it.

A backup layer that lost its world file is shown as damaged: it cannot be restored, but it can be deleted.

The biome cache is keyed the way the game keys it.

Full detail: [Worlds, backups and restore](Worlds-backups-and-restore) and [World file formats](World-file-formats).

### Map

Ashlands terrain now uses the game's final height formula, with the game's own noise functions, instead of the pregeneration approximation. Coastlines match the world you play in.

Corrupt or oversized saves are rejected before they can exhaust memory. A save that rotated mid read is retried, a genuinely corrupt one is reported as such. Chunk files read faster.

The map explains why it cannot draw: no save yet, a save that exists but could not be read, or the reader's own diagnostic.

Full detail: [How the map is drawn](How-the-map-is-drawn).

### Players

Live positions in the roster while the server runs with RCON on, refreshed every few seconds, never stale.

Platform names read the same everywhere: Steam, Xbox, PlayStation, Nintendo Switch, Apple Game Center, Crossplay.

Admin, allow and ban lists refuse entries that would split a line or read as a comment, and an upgrade that could not complete is retried instead of being marked done.

Row menu actions that need the player online are greyed out for an offline player with the reason in the tooltip, rather than failing when you press them. Heal, Smite, Teleport and Spawn item want a character in the world and say "Only works while the player is online." Kick only needs them connected and says "Only works while the player is connected." Promote, allow, ban and copy id stay available either way.

Full detail: [Players (Vikings)](Players-(Vikings)).

### Mods

The mod row menu gained `Open Thunderstore page`, which opens that mod's own page in your browser. A mod the scanner could not match to a package shows it greyed with "Not on Thunderstore" rather than opening nothing.

Full detail: [Mods](Mods).

### Interface

Toasts moved to the bottom right in a fixed width column that never covers a dialog's buttons or the status bar.

The BakaLoader update notice now appears when a newer release exists, with a link to what changed.

A plugin that could not be installed is named in the server log and in a condition bar notice.

Resize handling and dialog observers were tightened. Long sessions no longer accumulate detached dialog nodes.

Copy fixes across the app. "Advanced" replaces the Norse only section title.

### Plugins

The Max Players count you saved while the old mod was still locked is kept.

The plugin build script builds all five plugins by default and the verify script checks the patched constants.

Spawned items carry the same cheat marking as the game's own spawn command. Kill all spares training dummies. Trinkets are classified as equipment.

### From the review round

Start and Restart are refused everywhere while an update is rewriting the install, with one sentence: "An update is running for this install. Wait for it to finish." That covers the automatic restarts too. Steam only flags the manifest well into a run, so the launch guard could not have caught this on its own.

Closing the app during an update is refused until it finishes, and steamcmd now runs outside the job object that ties the server to the app, so a crash of BakaLoader no longer leaves half of one build and half of another.

Stopping an update is honest about what it can stop. Only a wait on the Steam client can be called off; a steamcmd run, a worlds backup and the verify pass refuse. A stopped wait is quiet: the previous notice comes back untouched and one toast says "Update stopped. Steam keeps downloading on its own."

steamcmd's signature is verified with Windows rather than only read, and it runs from its own folder so its bootstrapper unpacks beside itself. The five minute stall clock only counts once bytes have moved, so a queued download is no longer failed while Steam works through its own queue.

The backup manager gained a **Backups without a world** section. Layers left behind by a world that is gone were on disk but nowhere on screen. Restore one to bring the world back, or delete it to take the space.

A file pair named `{world}_{stamp}` is a rolling save the game files under the trimmed name and never opens as a world. It is now listed as a layer of that world instead of being offered as an adoptable realm that would never load.

A legacy layer is damaged when either half of its pair is missing, not only when the `.fwl` is gone.

The condition bar is ordered worst first for real: a held start, then a failed save, a failed backup and a crash, then the update row and a plugin failure, then the two notices.

Max Players refuses cleanly. When it cannot patch this build of the game it keeps the vanilla 10 everywhere, including the advertised and crossplay lobby capacity, rather than advertising slots it would then refuse. It says so on the server's output, and BakaLoader raises that as a warning in the log, so the number in the settings can no longer look like the truth while the server quietly caps at 10. The migration off the old third party mod installs the replacement before removing it. The crossplay lobby was one slot short and is not any more.

Kill all spares the same set from the console as it does over RCON. Arrows and utility items are classified as equipment, so a utility item keeps its quality box.

The access list writer never authors a line starting with `#`, and can still see and remove one that is already in the file.

### Documentation

A full wiki, a reworked README and a complete screenshot set of every screen and dialog.

## 1.0.0

The app left its 0.x phase alongside Valheim 1.0. This one was about the interface.

Every screen leads with a plain name (Dashboard, Players, Mods, Settings, Map, Configs, Log, Discord, Statistics) with its Norse name as a caption, and a `Show Norse names` switch hides the captions.

A persistent header on every screen shows the active server, its state, uptime and players online, with one Start or Stop button.

Conditions that stay true moved out of toasts and into a bar above the page, with their action attached. Toasts are kept for confirmations.

Empty areas say what they are waiting for and what to do next.

The roster became a real sortable table with session time, total playtime, last seen, deaths and position, and the actions menu reachable from a button as well as a right click.

The window sizes itself by Windows display scaling, so 125 and 150 percent give the same working area as 100 percent, and the layout stays usable well below the old minimum.

The dashboard flame became a particle fire that changes with the server state.

## 0.10.0

Valheim 1.0 support. The release that taught BakaLoader the new save format, the new id matching and the new log lines.

1.0 stores each world as a folder rather than a `.fwl` and `.db` pair. The world picker, the seed display, the orphan world scan and the backup manager all list both formats side by side. Backups of folder worlds are folders too.

The launch guard arrived: BakaLoader remembers which build it last started, asks before starting on a different one, explains that worlds are upgraded one way, and offers to back up first. Automatic starts hold instead of running unattended.

1.0 only matches Steam ids written as `V_<steamid>`, and old files with bare ids look like everyone being banned. BakaLoader writes both forms and upgrades existing files.

PlayStation and Nintendo Switch players appear in the roster. The roster shows each player's platform.

The save complete message changed in 1.0, so save timing, the World saves card and everything that waits for a save were fixed against it, and a failed save is reported.

The map reads 1.0 world folders. The terrain generator followed the 1.0 Deep North changes.

The bundled server plugins were rebuilt against 1.0. The item indexer, which feeds the spawn picker with your installed mods' items, shipped for the first time.

Known limit at the time, now fixed in 1.0.1: the Ashlands coastline was drawn from the pregeneration formula, so its shape was approximate.
