# Multiple servers

One BakaLoader window can run several servers. Each one is a profile with its own settings, its own world, its own ports and, if you want, its own copy of the install and its own mods.

There is one wrinkle worth knowing before anything else on this page. At launch BakaLoader opens a window for every profile with Autostart on, so two auto-starting realms means two windows, each sitting on one of them. It is still one application behind both, which is why an update waits for every server in every window rather than only the one in front of you.

The chips down the left of the sidebar are your servers. Click one to switch.

![Creating a new server](images/modal-add-server.png)

## Creating one

`+` in the sidebar opens the new server form.

**Realm name** has to be unique. It is what the profile is called, not necessarily what the server advertises.

**World** defaults to a safe version of the name. Leave it and a new world is created with that name.

**Realm password** is this realm's own, and it is required. `Roll one` fills the box with a
random password made of letters and digits that do not look like each other, which is worth
using when somebody else has to read it off a screen and type it. The rules are the game's:
at least five characters, and it may not contain the realm name or the world name. BakaLoader
says which rule a password breaks before anything is created rather than at the first start.

New in 1.2.6. Before this the form had no password box at all, and the new profile was seeded
from whichever realm you happened to be standing on, so it came up on that realm's password.
A realm you had never told anybody the password of was reachable by everybody who knew the
other one's.

**List in the community browser** is off, and it stays off however the realm you are standing
on is set. On, the game lists this realm in its public server browser and anyone can find it
and try the password. Off, players join it by address or through the invite the Dashboard
hands you. This was inherited from the standing realm too, so a realm forged from a listed one
went up listed with nobody asking.

The RCON password is generated fresh for every new realm. Two realms sharing one would mean
the secret you hand out for one of them opens the other as well.

**World seed** only applies to a world that does not exist yet. A world's seed is fixed forever once it is created.

Three switches, all on by default.

**Separate install (own mods)** gives this server its own copy of the install so its mod set is independent. See below for what that actually means on disk.

**Copy this server's mods to start** seeds the new install with the mods the current server has. It turns itself off when Separate install is off, because there would be nothing to copy into.

**Separate save folder (own worlds/backups)** puts this server's worlds in `<save folder>\servers\<name>` instead of the shared one. Off means the SHARED folder, which is the only other thing it can honestly mean.

That last sentence is new in 1.2.6 and it used to be untrue. The new profile is seeded from the settings of the realm you are standing on, and turning this switch off left that field alone, so founding a realm from an isolated one with the switch off pointed the new realm at THAT realm's private folder: not its own and not the shared one. The worlds were written into the other realm's folder, its world list showed the other realm's worlds, the note under the Directories boxes said their worlds never mix, and from then on neither realm could be deleted with its files because each named the other as sharing the folder. The collision warning stayed silent because it only fired when the two realms also shared a world NAME. Off now clears the field, so the new realm falls back to the app wide folder, and a realm pointed at another realm's private folder is warned about whether or not the world names happen to match.

If you leave the realm name empty the form says `Give the realm a name.` under the box and
marks it, rather than moving the cursor and saying nothing.

Ports are picked for you and the field note shows what they will be. `Forge realm` creates it.

A new profile never has Autostart on, so a server you just made never surprises you by starting on the next launch.

## Duplicating one

`Duplicate…` on the chip menu opens the same form with the realm it came from behind it. From
1.2.6 it says so: the heading reads `Duplicate <name>` and the button reads `Duplicate realm`,
so a form that is about to copy a realm no longer looks like the form that founds a new one.
The password box and the community-listing switch arrive filled in from the source realm, so
you can see what the duplicate is about to keep before you create it, and change either.

Whether the source world can be copied is asked the moment the dialog opens. If that realm is
running it right now, or the world is not in its save folder any more, the copy switch is
already off with the reason under it. Before this the copy was attempted at the end, failed
there, and left a stack trace in the log.

## Making a test copy

New in 1.2.16 (issue 20). A test copy is a second realm made from one you already have, so you can try an Iron Gate update or a new mod on it without backing up and restoring the real one.

**How to use it.** Right click the realm's chip and pick `Make a test copy…`. The dialog is the Duplicate one with everything set for a test:

- The name is the realm's in-game name (the `Server Name` box in Settings) with `_bakaT` on the end, so `Second Sunset` saved as `Default` is offered `Second Sunset_bakaT`. Characters that cannot go in a folder name are left out; a name with nothing left after that falls back to the profile name. The world is copied as `<world>_bakaT`. Both can be changed, and a typed name is cleaned the same way before it is used. A name another realm already has is refused with "There is already a server named ... A test copy needs a name of its own."
- Under the note, `Source:` names the realm you are copying, with the profile it is saved as beside it when the two differ: `Source: Second Sunset (profile Default)`.
- `Separate install` is on and is seeded from that realm's own BepInEx: its plugins, its patchers and its configs, even when another realm is the one on screen.
- `Separate save folder` is on, and the password is the realm's own. From 1.3.0 both switches are held on with the reason under them: "A test copy always gets an install and a save folder of its own, so these two stay on." A settings save that would point a test copy's install or save folder at a shared one is refused and the two boxes go back to what is stored.
- `List in the community browser` is off and cannot be turned on. The reason sits under it: "A test copy never shows in the server list."
- `Copy a character for it (optional)` lists the characters on this PC and, from 1.3.0, the ones in Steam Cloud, marked `(Steam Cloud)`. Pick one and BakaLoader writes a copy of it called `<name>_bakaT` once the realm is made; a Steam Cloud character's copy is written to `characters_local`. Leave it on `No character` to skip that. The note under it says: "Characters saved on this PC and in Steam Cloud are listed. A character you do not see here was last saved on another PC; open Valheim once on this one so it is downloaded."
- From 1.3.4 (issue 36-5) a character whose `_bakaT` copy is already there, and is BakaLoader's own copy of it, can be copied again over that copy. The option says so, for example `Ragnar, replaces Ragnar_bakaT`, and a `Replace the earlier copy` switch comes up under the pick, switched on. The note under it names the backup and its folder: "Ragnar_bakaT is written over with a fresh copy of Ragnar. The old Ragnar_bakaT is backed up first, to ..., and if that backup fails nothing is replaced. Ragnar itself is never changed." Switch it off to keep the earlier copy as it is; the dialog then asks you to switch it on or choose `No character`. A file under the copy's name that is not BakaLoader's copy of that character is never offered a replace, whatever the switch says.

Press `Make the test copy`. You land on the new realm the way Duplicate leaves you, under the name BakaLoader stored (which is the cleaned one if you typed something it had to clean). Its chip carries a small `T`, and the title bar says `test copy of Second Sunset` beside its name: the source's in-game name, or its profile name when it had none. In the game, pick the `_bakaT` character when you join the test copy.

A test copy made before 1.3.0 with `Separate install` or `Separate save folder` switched off keeps sharing that folder with its source. BakaLoader does not move it apart for you: delete that copy and make a new one, which gets an install and a save folder of its own.

Truncated also asked for a way to stop the main character joining the test realm. That cannot be done: Valheim's admin, ban and permit lists are by platform id, not by character, so any list that kept the main character out would keep you out too.

### Taking the mods back from a test copy

New in 1.3.0. Once the update or the new mod works on the test copy, the real realm can take the mods and configs back from it.

**How to use it.** Stand on the real realm (the source) and open its Mods hall. Beside `Follow a Gale profile` there is `Follow my test copy <name>` for each of its test copies. Press it. From then on that button reads `Following the test copy <name>`, and the status line, `Check now`, `Review` and the dialog all read the test copy on this PC instead of a Gale profile. The dialog's head says `From the test copy <name>`. A mod the copy has and this realm does not is an add, a newer one is an update, and one with the same version number but other files is an update marked `new files`. Tick what you want and press the one button: the ticked mods are copied over from the test copy (what this realm had of each is moved into `BepInEx\.bakaloader-mod-backups` first), then the ticked config files are written. `Forget` lets go of the test copy; a Gale code the realm had before is kept. The world is not merged: "The world is not copied back; keep the test world or copy the save by hand."

**How it works.** The follow is stored on the source realm (`followTestCopy` in its settings), with its own approval, its own ticks and its own unticks, kept apart from the Gale profile's, so a tick given on one never starts a row ticked on the other. Nothing goes to the network: the test copy's plugins, patchers and `BepInEx\config` are read off this PC, each mod folder hashed so a rebuilt one is seen. A mod is copied as a whole folder into a staging folder first and only then put in place, and a mod that fails half way is put back as it was. The copy is refused while the realm's server runs, when the copy is gone, when it is no longer a test copy of this realm, or when it runs on this realm's own install. Renaming the test copy, even only its case, keeps the follow; deleting it lets the follow go.

**How it works.** A test copy is made by the same create Duplicate uses, with one more field, `testCopyOf`, that names the source realm. The source is looked up by name, so its BepInEx folder is the one the install is seeded from and its settings are what the copy starts from, whichever realm you were standing on. The world copy is the Duplicate copy, so the test world has its own world id and each player's map of it starts blank. The copy is never listed, and that is held by BakaLoader rather than by the dialog: create turns listing off for a test copy whatever it is sent, every settings save of a test copy turns it off again, and every start passes `-public 0` for one, so a hand edit of the settings file cannot list it either. A `-public` in Additional launch arguments is taken out of every start line, its value with it, because the game obeys the last `-public` it reads and the extra arguments go last; the copy takes the source's extra arguments as they are, so this is what keeps a `-public 1` there from listing it. Renaming the source updates its copies. Deleting the source leaves the copy standing; its `T` turns to an outline and the title bar says `test copy, source gone`. That stays true if you later make a new realm with the old source's name: the copy remembers that its source was deleted, so the new realm does not quietly become its source.

The character copy reads the game's own character files, in `characters_local` (and `characters`, where Steam Cloud keeps them) under the Valheim save folder, and changes none of them. The layout is the game's own (PlayerProfile.SavePlayerToDisk in the 0.221 game): the character's data as one block with its length in front, then a SHA-512 of that block. The name sits in the middle of the block, so BakaLoader walks every field the game would, for every character version the game still loads, and only trusts the place it found the name in when the walk ends exactly at the end of the block. Anything it cannot walk that way is refused rather than guessed at. The copy is the same bytes with the name changed and the hash made again, so it keeps the character's player id: anything the character built or warded on the copied world still answers to it. It is written under the file name the game itself gives a character, the name in lower case (`ragnar_bakat.fch`), as a new file only, and always into `characters_local`, also for a character read from Steam Cloud. If that file is already there the copy is refused with "BakaLoader never writes over a character", and the file is left as it was, unless you asked for the replace below.

### Replacing an earlier test character

New in 1.3.4 (issue 36-5). Before 1.3.4 a second test copy of the same character was refused, because the first copy's file was already there. Now the earlier copy can be replaced, on these terms, and on no others:

- Only BakaLoader's own copy is replaced: the file must sit in `characters_local` under the copy's file name, read as a Valheim character, and carry exactly the copy's name (`Ragnar_bakaT` for `Ragnar`). The character it came from is never written to, and neither is any other file. A copy file that is a link, or sits in a folder that is a link, is refused. So is a pick whose copy would be the source file itself.
- The dialog has to say so first: the `Replace the earlier copy` switch is on and the note names the backup. Without that switch nothing is ever written over, and the refusal is the one before 1.3.4 word for word.
- Valheim must be closed. The game saves a character when it quits, so a running game could write its own copy of the old file back over the new one. The press asks first, and while the game runs it says "Valheim is running on this PC. Close the game first, so it cannot save over Ragnar_bakaT while it is being replaced." and makes no realm. It asks again just before the file is written.
- The old copy is backed up first and read back. It goes to `backups\characters\<date-time>\characters_local\` in BakaLoader's data folder, one dated folder per replace (the time is UTC). If the backup cannot be written, or does not read back the same bytes, nothing is replaced and the message says why: "The old 'ragnar_bakat.fch' could not be backed up, so it was not replaced: ...".
- The new copy is written beside the old one under a temporary name, read back, and then put in place in one rename, so a failure part way leaves the old copy where it was and no temporary file behind.

The toast and the [Saga](Log-(Saga)) both name the backup's full path, for example "Ragnar copied as Ragnar_bakaT, replacing the earlier Ragnar_bakaT. The earlier one is backed up at ...". To go back, close Valheim and copy the file from that folder over the new one. BakaLoader leaves the backups where they are.

Why `_bakaT` and not a shorter suffix: Truncated asked for something nobody would type by chance, which `_test` is not. The game's own code holds a new character's name to three letters or more and nothing else; which keys the name box takes is set in the game's scene, not in its code, and the game loads whatever name a character file holds. So the copy keeps `_bakaT` as asked.

## What "separate install" actually does

BakaLoader does not copy the whole 2 GB game. It builds a new folder and fills it selectively.

Every top level folder except `BepInEx` is a Windows directory junction pointing at the original: `valheim_server_Data`, `MonoBleedingEdge` and the rest. Those are the big read only game files and they are never duplicated.

Inside `BepInEx`, `core` is a junction too. `plugins`, `patchers`, `config` and everything else are real copies. `cache` always starts empty, because it is keyed to the plugin set.

The loose files in the root, including the exe itself, are hard linked if they are on the same drive, or copied if not.

A hard link does not follow a game update by itself: Steam writes each new file beside the old one and swaps it in, so the link keeps the old bytes. From 1.3.4 every start of a server with its own install first brings those root files in line with the main install, and links any new top level folder the update added. Your own `doorstop_config.ini` and start scripts (`.bat`, `.cmd`, `.sh`) are only put back when missing, never overwritten. If an old server window or a crash box still holds one of the server's `.exe` or `.dll` files, the start is refused with that file named: close the window or the box and start again.

So two servers with separate installs share the game and share nothing that matters: installing a mod on one never touches the other, and each has its own configs.

Three things deliberately do not travel into a new install, all of them from 1.2.6. `items.json` is the item list BakaLoader's indexer plugin writes at the BepInEx root, and it describes the mod set of the install it sits in: a realm provisioned with no mods inherited the other realm's list, so the spawn picker offered mods this realm does not have and a spawn was accepted for a prefab the server has never heard of. A realm writes its own list at its first start, and until it has, the picker says so. `LogOutput.log` is the loader's record of what it loaded, and a new realm opening its loader log to read a copy of another realm's session is the same kind of lie. And `.bakaloader-bepinex-backups` is bookkeeping about the BASE install's loader, tens of megabytes of it, which nothing in an instance will ever read, restore or prune.

### Patchers belong to their realm

New in 1.2.15. A patcher mod installed on one server is on that server only, the same as a plugin.

**How to use it.** Nothing to do. Install, update, switch off and remove patcher mods on the realm you are looking at, and the other realms are left as they are.

**How it works.** Up to 1.2.14 every separate install got `BepInEx\patchers` as a junction to the base install, so there was only one patchers folder behind all of them. A patcher installed on one realm landed in the base install and loaded on every realm, and removing it from one took it from all of them. A realm made with 1.2.15 gets a real copy of the base's patchers folder instead (seeded from the realm it was copied from, when it copies mods). A realm made before keeps its junction until the moment BakaLoader is about to write under its `patchers` folder, for an install, an update, a removal or a switch off or on. Then the base's patchers are copied into a staging folder beside it, the link alone is removed (never what it points at), the copy moves into its place, and the [Saga](Log-(Saga)) carries one line:

> The patchers folder of `<realm folder>` is now its own copy instead of a link to `<base install's patchers>`, so a patcher installed there loads on that server only.

If that move fails, the old link is put back rather than leaving the realm with no patchers folder. Until it has happened, a realm made before 1.2.15 still shares the base's patchers, which is why a removal of a patcher mod there can still be held up by another realm that is running. See [Patcher mods](Mods#patcher-mods).

BepInEx itself is still shared, and 1.2.0 is where BakaLoader started saying so. `core` is a junction and the loose loader files beside the exe are hard links, so there is one BepInEx behind every server on an install, not one each. That is why the row above the mod table reads the same on all of them, why the answer you give about looking after the loader covers all of them, and why a write to BepInEx is refused while any of them is up, including a server BakaLoader did not start. The unattended path does not force it either: it waits, and the [condition bar](The-condition-bar) names the servers it is waiting for. A profile on another drive holds real copies of the loose loader files rather than hard links, so after every write that finished those copies are refreshed from the base and a profile never runs a new core under an old `winhttp.dll`. A profile with its own real `BepInEx\core` rather than a link to the base's is left entirely alone. See [BepInEx](BepInEx).

With separate install off, the profile points straight at a shared install. That does mean shared mods and shared configs, and the collision check will tell you so.

## Ports

Valheim uses the port you give it and the one above it. So game ports need to be at least 2 apart.

BakaLoader picks free ones for you: it starts at 2456 and walks up in steps of 2 until neither that port nor the one above it is used by another profile. RCON ports start at 25575 and walk up past anything already taken.

While you edit a profile, a live check warns about overlaps without blocking you:

"Game port 2456 overlaps 'Final Sunset' (uses 2456-2457). Space game ports at least 2 apart."

Two profiles on the same RCON port, two profiles pointing at the same install ("Shares its install (valheim_server.exe) with 'Final Sunset', so their mods and configs would collide. Give this realm its own install."), and two profiles pointing the same world name at the same save folder all get their own warning.

## The chip menu

Right click a server chip.

![The server chip menu](images/server-menu.png)

`Turn helm here` switches to it. Greyed for the one you are on.

`Rename…` renames the profile. Needs it stopped.

`Duplicate…` opens the new server form seeded from this one.

`Make a test copy…` opens the same form set up for a test: names ending in `_bakaT`, never listed, and an optional character copy. New in 1.2.16. See [Making a test copy](#making-a-test-copy).

From 1.2.3 that form carries a switch, `Copy the world from <world>`, on by default. With it on the new realm starts with a copy of that world in its own save folder: the same map, the same buildings, the same chests, and the world's own seed, difficulty and switches come across with it. The world it was copied from is left exactly as it is. Turn the switch off and the new realm starts on a brand new, empty world, which is what `Duplicate…` always did before this and what nothing on the form used to say. A world somebody is running right now cannot be copied, because a copy taken while a server is writing to it is a copy of half a save: stop that server first.

From 1.2.4 the copy is written with its own world id, so the game treats it as a separate world: explored ground and the pins a player has made themselves are kept per world inside that player's own character file, and without a new id both realms would have shared them. Each player's map of the copy therefore starts blank. What somebody wrote on a cartography table is a different thing, because that lives in the world save rather than in a character file: it comes across with the copy, the [Atlas](Map-(Atlas)) on the new realm draws the same recorded ground and the same table pins as the old one, and the first player to read that table in game gets that ground back. Anything anyone does on the copy leaves the world it came from alone.

`Customize look…` changes how the chip looks. New in 1.2.15 (issue 20).

**How to use it.** Pick `Customize look…`, choose a rune and a colour, and press Save. The dialog shows the chip as it will look while you choose. `The letter` puts back the first letter of the name, and `As it was` puts back the chip's own colour.

**How it works.** The fourteen runes on offer are the Elder Futhark runes no screen in the sidebar already uses as its own mark (Uruz, Thurisaz, Ansuz, Gebo, Wunjo, Naudiz, Isa, Eihwaz, Algiz, Berkanan, Ehwaz, Laguz, Ingwaz and Othala), so a realm chip is never mistaken for a way into a screen. Perthro is left out too, because nobody agrees what it means, and a rune on a chip should mean something. Hover one for what it stands for. The eight colours (Ember, Gold, Amber, Moss, Frost, Blood, Bronze and Bone) are the interface's own, so every one reads against the sidebar. The choice is saved with that server's settings, as `lookRune` and `lookColor`, and nothing else in its settings is saved with it. Choosing a look for a realm you are not on switches to that realm first, the way `Duplicate…` does. A name the page does not know, from a hand edit, falls back to the letter and the chip's own colour.

`Archive` hides it from the sidebar without deleting anything. Needs it stopped.

`Delete…` opens the delete dialog. Needs it stopped.

## Deleting

![Deleting a server](images/modal-delete-server.png)

By default it removes only the saved settings, and says so: "By default this removes only the saved settings. The realm can be re-adopted later from its world files."

If the profile has isolated files, a red switch offers to take them too: "Also delete this realm's isolated worlds, backups & install", with an exact file count and size underneath.

A profile that shares its install has nothing isolated to remove, and the dialog says that instead.

BakaLoader refuses to delete the last remaining server. Archive it instead. It also refuses if another profile's worlds live in the same save folder, and it names the other profile.

When it does delete an isolated install, junctions are unlinked rather than followed, so the shared game files behind them are never touched even though they appear to live inside the folder being deleted.

Before 1.2.11 a delete with files could leave a folder behind and still say it had worked. Deleting the realm you were standing on, which is where Duplicate leaves you, kept that realm's save folder, because the check that protects the shared save folder read "shared" off the realm on screen and so took the realm's own folder for it. Now the check reads the app wide folder, the realm's server is let go of before its files are touched, and after the delete BakaLoader looks at the disk. If a folder is still there, the realm is kept and the dialog names the folder: "These folders of 'Dup' are still on disk, so the realm was kept". Close whatever has a file open in it and press Delete again. A realm made later under the same name gets its plain folder back rather than one ending in -2.

## Bringing one back

The arrow under `+` opens the restore dialog.

![Bringing back an archived realm or an old world](images/modal-restore-realm.png)

**Archived realms** can be restored with one click, or deleted from here.

**Past worlds on disk** are worlds no profile currently owns. The note says what happens: "Worlds no realm currently owns. Bringing one back makes a fresh isolated server. The original files are left untouched."

`Bring back` asks for a new realm name, offers to copy the current server's mods into it, and reminds you that the world files are copied and the original stays put.

If there is nothing to restore you get a toast rather than an empty dialog: "Nothing to restore: no archived realms or past worlds found."

## Running two at once

Nothing stops you. Start one, switch chips, start the other. The header strip and the chips both show which are up.

Practical notes from people who do it: give each its own ports and its own save folder, keep an eye on RAM because that is the resource Valheim actually eats, and remember that a server update is refused while a profile is running, and only one update at a time can run against one install folder.

If two profiles share an install folder, only one update can touch it at a time, and that is enforced.

## A BakaLoader update waits for all of them

Updating BakaLoader means closing BakaLoader, and every Valheim server it started is a child of that
process, so an update while a world is up would take the world down with it.

Since 1.0.7 the question the update asks is whether any server anywhere in the app is busy, not just
the server in the window you clicked from. Busy means more than Running: a server that is stopped
with a relaunch already scheduled, a crash recovery waiting out its delay, a launch the guard has not
answered yet and a held launch with a retry armed all count. A Valheim server update counts too, so a
steamcmd run against any profile's install holds the app update as well.

Before 1.0.7 that check read only the sessions belonging to the window it was asked in. A second
window whose own profile was stopped answered "nothing is running" while the first window had a live
world, and the update went ahead on that answer.

When an update does run, every window is asked to close and the app exits fully, so the file swap
starts from a stopped install. Each window shuts its own servers down the graceful way on its way
out, world saved first, rather than leaving them to be killed when the process ends. Before 1.0.7
only the window you clicked in closed, the app stayed up because another window was still open, and
the swap ran against files the app was still holding: the unlocked files were replaced, the locked
exe was not, and what was left on disk was half one version and half the other.

## A worked example

You have Final Sunset running on 2456 and you want a second server for a fresh world.

Press `+`. Name it `Proving Grounds`. Leave the world blank so it takes the name. Leave all three switches on. The note says it will use ports 2458 and 25576. Press `Forge realm`.

BakaLoader builds an isolated install, junctions the game data, copies the plugins from Final Sunset, and makes `...\Valheim\servers\proving-grounds` for its worlds.

Switch to the new chip. Open [Settings](Settings-(World)), set a password, save. Press Start. Both servers are now up, on separate ports, with the same mod set and separate configs.

Update a mod on one and the other keeps the version it had.

## Questions people ask

**Can I run servers with different exe names, like `valheim_server2.exe`?** Yes. Each profile has its own Server Executable path and it does not care what the file is called. Give each its own game port and RCON port.

**How many can one machine run?** Valheim's dedicated server is light on CPU and heavy on RAM. A fresh world is around 2 GB. An old, heavily built world with ten players can be 10 to 12 GB. Count in RAM, not cores.

**Do they share mods?** Only if you turn off Separate install. With it on, each has its own plugins, patchers and configs (patchers since 1.2.15; an older realm's become its own the first time BakaLoader writes there). BepInEx itself is shared, because `BepInEx\core` is shared by junction.

**Can I keep one server on an older BepInEx?** Not on a shared install, and not on an isolated one either, because an isolated profile still shares `core` with the base. Two BepInEx versions on one machine means two separate installs of the game server. See [BepInEx](BepInEx).

**Can I move a world between profiles?** Copy the world files into the target profile's `worlds_local` with the server stopped, or use `Bring back` on a world no profile owns. See [Worlds, backups and restore](Worlds-backups-and-restore).

**What happens to a running server when I switch chips?** Nothing. Switching changes which one the screens are showing. It does not start or stop anything.

**Why did BakaLoader open two windows?** One per profile with Autostart on. Turn Autostart off in Advanced on the [Settings](Settings-(World)) screen for any realm you would rather start by hand.

**The update says a server is still running and the one I am looking at is stopped.** Check the other window. The update waits for every server in the app, and it also waits for a Valheim server update and for a relaunch that is scheduled but has not fired yet.
