# Server updates and the launch guard

Two things go wrong around a Valheim update. You start the server on the old build and nobody can join, or you start it on a new build and it upgrades your world before you have a copy of it. The launch guard exists for both. New in 1.0.1, BakaLoader can also run the update for you.

Everything on this page is about the Valheim dedicated server. BakaLoader updating itself is a separate thing with its own pill, its own dialog and its own page: [Updating BakaLoader](Updating-BakaLoader). The two do stay out of each other's way. While an update is running for any install, BakaLoader refuses to update itself, for the same reason it refuses to call the server update off: a half written install is worse than a slow one.

![The start prompt when Steam has an update waiting](images/guard-update-standalone.png)

## What the guard checks

Every time a server is about to start, BakaLoader reads the install fresh and compares it against what this profile actually launched last time.

It looks for Steam's manifest, `appmanifest_896660.acf`, in the two places it can legitimately be: beside the install in `<install>\steamapps\` for a steamcmd install, or two levels up in `<library>\steamapps\` for a Steam library install. A manifest found anywhere else is only trusted if its `installdir` key names the exact folder your `valheim_server.exe` sits in. That check exists because a server nested under a Steam library used to pick up a neighbouring install's build id.

From the manifest it reads `buildid`, `TargetBuildID`, `StateFlags`, `BytesToDownload`, `BytesDownloaded`, `LastUpdated` and `installdir`.

If there is no manifest at all, because the install was copied here by hand, BakaLoader fingerprints the binaries instead: a SHA-256 over `valheim_server.exe` and `valheim_server_Data\Managed\assembly_valheim.dll`, names and lengths included. That fingerprint takes the place of a build id.

Then it compares. There are three answers.

**Proceed.** Nothing changed. The server starts with no prompt.

**An update is waiting.** The manifest says Steam has one queued: the update-required flag is set, or `BytesToDownload` is larger than `BytesDownloaded`, or the installed `buildid` no longer matches `TargetBuildID`. This outranks everything else, because starting now runs the old build and players who already updated cannot join it.

**The build changed.** What is on disk now is not what this profile last launched. A brand new profile with no worlds is let through. A profile that already owns worlds and has no recorded build is treated as changed, because assuming otherwise is the expensive assumption.

In 1.0.1 the fingerprint of the last launched build is remembered alongside the build id, so if the manifest becomes unreadable between two launches the app re-hashes the binaries instead of reporting a build change that never happened.

## The three prompts

### An update is waiting

Title: **A server update is waiting**. Body: "Steam has a Valheim server update waiting (848 MB). Starting now runs the old build, and players who already updated cannot join." The size is only shown when Steam actually reports bytes outstanding.

What comes next depends on how the server was installed.

For a **standalone install** (one steamcmd made) you get an extra line, "BakaLoader copies the worlds aside, updates this install with steamcmd, then starts the server", and three buttons: `Update and start`, `Start anyway`, `Not now`.

For a **Steam library install** the line reads "BakaLoader copies the worlds aside, asks Steam to download the update, then starts the server", the same three buttons appear, and there is also an `ᛊ Open Steam` link.

![The same prompt for a server installed through Steam](images/guard-update-steam-library.png)

For an **install BakaLoader cannot classify**, there is no `Update and start`. The body adds "BakaLoader cannot tell how this server was installed, so it cannot update it for you. Open Steam and update Valheim Dedicated Server there", and you get `Start anyway`, `Not now` and the Steam link.

![The prompt when the install cannot be identified](images/guard-update-unknown.png)

### The build changed

Title: **The server build changed**. Body: "The Valheim server changed from build 19067022 (0.220.5) to build 19412553. Starting will upgrade your worlds to the new version. Older servers cannot read upgraded worlds." If the profile has worlds it adds "A backup copies every world in this server's save folder aside first, and the Barrow can put one back."

Buttons: `Back up worlds and start`, `Start without backup`, `Not now`.

![The prompt after the server build changed on disk](images/guard-build-changed.png)

### A held start

When the start was not yours, an automatic start on launch, a scheduled restart, an empty server restart or a crash relaunch, nobody is at the keyboard to answer a dialog. So the same question goes into the condition bar and stays there until it is answered. It carries the same text and the same buttons, plus a `Not now` that leaves the server down and says so.

![The held start in the condition bar](images/bar-launch-hold.png)

A start you pressed yourself is never posted to Discord as an unattended hold. That was wrong in 1.0.0 and is fixed.

## What happens next

`Update and start` copies your worlds aside, runs the update through Steam or steamcmd depending on how the server was installed, then starts the server. The whole flow, the progress phases, and every failure message are on [Updating the server](Updating-the-server).

While that runs, every way of starting the server is refused with one sentence, "An update is running for this install. Wait for it to finish.", including the automatic restarts. The guard cannot help there, because Steam only flags the manifest well into a run.

## What a server update can do to BepInEx

Worth knowing from 1.2.0, because BakaLoader now has something to say about it. Verifying the
game files through Steam removes BepInEx, and a server update does it in some setups too: the
loose loader files sit beside `valheim_server.exe`, which is exactly the folder Steam puts back
the way it thinks it should be. Your mods, mod configs and patchers are not in that folder and
are left where they are, so what you are left with is a full mods folder and nothing to load it.

Every start prepares the companion plugins just before the launch, and since 1.2.0 BepInEx is
the first thing in that pass. So if you have answered yes to BakaLoader looking after the
loader, the start that follows the update puts it back before the server comes up, and you have
nothing to do. If you have not, nothing is written and the row above the mod table says the
loader is missing, with a button that puts it in. Either way, if the server does come up with
no loader under it, the [condition bar](The-condition-bar) says so rather than leaving you to
work out why every mod stopped. See [BepInEx](BepInEx).

## Keeping the answer fresh

The install is re-checked whenever the server changes state and whenever you switch to another server, not only at launch. So the `Update available` pill and the palette entry come alive the moment the server stops, rather than sitting there with "Stop the server to update" until you restart the app.

## Questions people ask

**Does BakaLoader update Valheim itself?** For a standalone install, yes, with steamcmd. For a Steam library install it asks Steam to do it and waits. For anything else, no, and it says so.

**There are two update pills on the Hearth. Which is which?** The amber `Update available` is Valheim and is what this page covers. The ember one names a BakaLoader version and belongs to [Updating BakaLoader](Updating-BakaLoader).

**Can I skip the backup?** For a build change, yes, with `Start without backup`. For `Update and start` the copy aside always happens first.

**Why does it refuse to run steamcmd on my Steam library install?** Because Steam owns that folder and will undo or fight anything steamcmd writes there. Let Steam do it.

**It says my build changed and I did not update anything.** Verify the install in Steam, or a mod manager that replaces `assembly_valheim.dll` will do it too. Once you answer the prompt once, the new build is recorded and the question stops.

**Where do the pre-update copies go?** Beside each world, as `{world}_backup_preupdate-{stamp}`. Restore them from the Barrow. See [Worlds, backups and restore](Worlds-backups-and-restore).
