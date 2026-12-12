# Settings reference

Every setting, its key in `userprefs.json`, what it actually does, and when it takes effect. The friendly version is on the [Settings](Settings-(World)) page.

All of it lives in one file: `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\userprefs.json`. Plain JSON. App wide settings at the top, a `servers` array of profiles, a `worlds` array of per world modifier choices.

Every field is optional on disk. A key that is missing falls back to the built in default, so an old file never needs migrating.

## Per server settings

These are read when the server session starts and handed to the server on its command line, so a running server keeps what it launched with. **Every one of them takes effect at the next restart.** Saving while the server runs writes the file at once and leaves the live server alone.

| Field on screen | Key | What it does |
|---|---|---|
| Server Name | `name` | `-name "<value>"` |
| World | `world` | `-world "<value>"` |
| Public | `community` | `-public 1` or `-public 0` |
| Port | `port` | `-port <value>` |
| Crossplay | `crossplay` | adds `-crossplay` |
| Password | `password` | adds `-password "<value>"` when not blank |
| Save Interval (s) | `saveInterval` | `-saveinterval <value>` |
| Backups Kept | `backupCount` | `-backups <value>` |
| Backup Interval: Short (s) | `backupIntervalShort` | `-backupshort <value>` |
| Backup Interval: Long (s) | `backupIntervalLong` | `-backuplong <value>` |
| World modifiers | on the world entry, not the server | `-resetmodifiers` first, every start, then `-preset X` or one `-modifier key value` per dial, then `-setkey key`. A preset wins and the two are never combined. The dials read Combat, Death Penalty, Resources, Raids and Portals, each option labelled by what it does, and Death Penalty Hard deletes unequipped items while Hardcore deletes everything and resets skills. Full list in [[World-modifiers]]. |
| Additional Launch Args | `additionalArgs` | appended verbatim after sanitizing |
| Server Executable | `valheimServerPath` | overrides the app wide exe path for this profile. Blank inherits. |
| Save Data Folder | `valheimSaveDataFolder` | overrides the app wide save folder for this profile. Blank inherits. |
| Server Logs | `writeServerLogsToFile` | writes `ServerLogs-<profile>-<stamp>.txt` for the session |
| Autostart | `autoStart` | start this profile when BakaLoader launches. Read at app launch. |
| Restart on Crash | `autoRestart` | relaunch after a non zero exit |
| Crash Delay (s) | `autoRestartDelay` | wait before that relaunch. Default 10. |
| Empty-Server Restart | `emptyServerRestart` | restart when the last player has been gone a while |
| Empty Delay (min) | `emptyServerRestartDelayMinutes` | how long. Default 5. Shared with the stop below. |
| Empty-Server Stop | `emptyServerStop` | stop the server, with a world save, when the last player has been gone that long, and leave it stopped. Wins over `emptyServerRestart` when both are true. Missing reads as false. New in 1.3.1. See [Stop when empty](Automatic-restarts#stop-when-empty). |
| After the Stop | `emptyServerStopShutsDownWindows` | once that stop has landed, ask Windows to shut down with a minute's notice (`shutdown /a` cancels). Read only while `emptyServerStop` is true. Missing reads as false. New in 1.3.1. |
| Scheduled Restart | `scheduledRestart` | restart on an interval with a countdown |
| Restart Interval (h) | `scheduledRestartHours` | the interval. Default 6. |
| RCON | `rconEnabled` | written into the Commander plugin's config at every server start |
| RCON Port | `rconPort` | the same. Default 25575. |
| RCON Password | `rconPassword` | the same. Plain text on disk. |
| Customize look, on the realm chip's menu | `lookRune` | the rune the sidebar chip shows in place of the first letter of the name, by its name (`uruz`, `ansuz`). Missing means the letter, and a name the page does not know falls back to the letter. New in 1.2.15. Not a launch setting: the chip changes the moment you press Save, no restart. See [The chip menu](Multiple-servers#the-chip-menu). |
| Make a test copy, on the realm chip's menu | `testCopyOf` | the profile name of the realm this one is a test copy of. Missing for a realm that is not one. Set when the test copy is made and moved along when the source is renamed; a deleted source leaves it standing. While it is set the realm is never listed, whatever `community` says. New in 1.2.16. See [Making a test copy](Multiple-servers#making-a-test-copy). |
| Customize look, on the realm chip's menu | `lookColor` | the colour the chip's letter or rune is drawn in, by name (`ember`, `moss`). Missing means the chip's own colour. New in 1.2.15, and like `lookRune` it shows at once. |
| This realm, on the Discord screen | `heraldOn`, `heraldWebhookUrl`, `heraldThreadId`, `heraldShareAddress`, `heraldSharePassword`, `heraldTitle`, `heraldStatusLine` | the realm's own Discord post: its switch, its webhook and thread (blank means the app-wide ones), whether the post carries the address and the password, and its title and status line. Missing means off, the app-wide webhook, the address shared and the password not. New in 1.2.16. Not a launch setting: the post is edited within seconds. See [Discord (Herald)](Discord-(Herald)#this-realm). |
| This realm's event posts, on the Discord screen | `heraldRoutineOn`, `heraldRoutineWebhookUrl`, `heraldRoutineThreadId`, `heraldCrashOn`, `heraldCrashWebhookUrl`, `heraldCrashThreadId`, `heraldCrashRoleId`, `heraldPlayersOn`, `heraldPlayersWebhookUrl`, `heraldPlayersThreadId` | the realm's three kinds of event post (server news, crashes, players joining and leaving): each one's switch, and its webhook and thread (blank means the realm's own), plus the role a crash post pings. Missing means off and no ping. New in 1.2.16. Read when each post is sent. See [Discord (Herald)](Discord-(Herald)#event-posts). |
| (no control) | `archived` | hides the profile from the sidebar. Set by the archive action. |
| (no control) | `isolatedInstall` | whether BakaLoader provisioned this profile its own install |
| (no control) | `modManifest` | the mod set this server was last seen running |
| (no control) | `lastLaunchedServerBuild`, `lastLaunchedServerFingerprint`, `lastLaunchedGameVersion` | the launch guard's memory of what actually last ran |

### When they take effect

Every row above takes effect at the next restart of that server, and it does not matter what caused the restart. Since 1.0.8 a relaunch reads the profile again in the moment before it launches, so the scheduled restart, the empty server restart, crash recovery, the restart that carries mod updates and the `Restart` button all come back up on what is saved. Before that they reused the settings the session had been started with, and only a stop and a start would do.

If the file cannot be read, the relaunch keeps the settings it is already running and writes a line to the log rather than refusing to restart.

`autoStart` is the one that works the other way round. It is read when BakaLoader launches, so it matters the next time the app starts rather than the next time this server does.

The four empty server keys, `emptyServerRestart`, `emptyServerStop`, `emptyServerStopShutsDownWindows` and `emptyServerRestartDelayMinutes`, do not wait for a restart either. Since 1.3.1 they are read from the saved profile each time the last player leaves, and the stop reads its two again when its wait runs out, so a switch saved while the server is up counts from the next time it empties.

The `Restart pending` row on the [condition bar](The-condition-bar) is narrower than that. It works by comparing command lines, so it only notices a change to something that reaches one: `name`, `world`, `community`, `port`, `crossplay`, `password`, `saveInterval`, `backupCount`, `backupIntervalShort`, `backupIntervalLong`, `valheimSaveDataFolder`, the world modifiers and keys, and `additionalArgs`. `rconEnabled`, `rconPort`, `rconPassword`, `autoRestart`, `autoRestartDelay`, `emptyServerRestart`, `emptyServerRestartDelayMinutes`, `emptyServerStop`, `emptyServerStopShutsDownWindows`, `scheduledRestart`, `scheduledRestartHours`, `writeServerLogsToFile` and `valheimServerPath` never appear on the command line, so saving one of them while the server is up raises no row. The next restart still picks them up, and the four empty server keys are picked up sooner, as above.

### What is checked before a start

Server name must not equal the world name. Password rules apply when password validation is on. Port must be 1 to 65535. RCON port must differ from the game port. Save interval must be no larger than either backup interval. Short backup interval must be no larger than long. World preset, modifier and key names must be ones the game knows. `-logFile` in Additional Launch Args turns the start down outright. Four more are taken back out of the command line as it is built, each with its reason written to the log: `-demomode`, `-joinserverwithcharacter`, `-resetmodifiers`, because BakaLoader already sends a reset ahead of the world settings and a second one, appended last, would clear them, and `-public` with its value, because the Public switch owns the listing and the game obeys the last `-public` it reads.

## App wide settings

| Field on screen | Key | What it does | Takes effect |
|---|---|---|---|
| Check for BakaLoader updates (Upkeep) | `checkForUpdates` | asks GitHub for a newer release, at launch and again every six hours while the app is open. A restart asks as well when `autoUpdateBakaLoader` is on, because that is the path that installs one | Immediately, read fresh on every check |
| Auto-update BakaLoader (Upkeep) | `autoUpdateBakaLoader` | allows the self update to download and install on its own. Both this and `checkForUpdates` have to be on before anything installs itself unasked. An update you ask for in the update dialog only needs `checkForUpdates`, since you have answered the question the switch is there to answer | Immediately, read fresh each time |
| Update mods at scheduled restarts (Upkeep) | `autoUpdateMods` | installs waiting Thunderstore updates during a scheduled restart, and once the server has been empty for ten minutes | Immediately, read fresh each time |
| BepInEx kept up to date by BakaLoader (Upkeep) | `bepInExMaintained` | what your answer was to the question about looking after the loader. Never read on its own: see below | Immediately, read fresh at every start and at every restart window |
| (the switch again, the other half of it) | `bepInExMaintenanceAsked` | whether there is an answer at all. False means nobody has been asked yet | The same |
| Messages to players (App tab) | `playerMessageLanguage` | the language of the in-game restart countdown and of the Discord posts. `same` follows the interface, `en` pins it to English, and a language code pins it to that language | Immediately, read fresh when a sentence is written |
| (the globe in the title bar) | `language` | the language the interface is shown in: `en`, or the code of a pack you have installed | Immediately, with no reload |
| Start minimized (App tab) | `startMinimized` | the window opens minimized to the taskbar | Next app launch |
| Reduce motion (App tab) | `reduceMotion` | holds the Dashboard fire on one still frame and stops the endless glows, the blinking cursor and the log line slide. Turning off Animation effects in Windows does the same, and either one is enough. For a window watched over a remote desktop connection, where every moving pixel crosses the link. Off when the key is missing | Immediately |
| Require a 5 character password (Settings) | `enablePasswordValidation` | stops a start whose password breaks Valheim's own rule, rather than letting the game turn it down | Next server start |
| Start BakaLoader with Windows (App tab) | `startWithWindows` | writes or removes the Windows Run entry for your own account | Immediately, and only when this switch itself moved |
| Share anonymous usage stats (App tab) | `shareAnonymousStats` | allows the heartbeat | Immediately, read fresh on every beat |
| Show Norse names (App tab) | `plainTerminology`, inverted | swaps Norse labels for plain English | Immediately |
| Logs folder (Log settings) | `logsFolderPath` | where both log kinds are written. Blank is the default. | Immediately for the app log, next session for a server log |
| Keep BakaLoader's own log (Log settings) | `writeApplicationLogsToFile` | writes `ApplicationLogs_<date>.txt` | Immediately |
| Discord fields and toggles | `discordSharingEnabled`, `discordEventPosts`, `discordWebhookUrl`, `discordWebhookThreadId` | the master switch over every realm, the old single event posts switch (read once, when 1.2.16 turns it into the three kinds on the realm that took the post), and the app-wide webhook and thread every realm posts through unless it has its own. `discordShareAddress`, `discordSharePassword`, `discordTitle` and `discordStatusLine` are still in the file and still read, once, when 1.2.16 hands the old single post to its realm; after that each realm's own keys above are used. See [Discord](Discord-(Herald)) | Immediately |
| Custom domain (the DOMAIN chip) | `customJoinDomain` | shown in place of the raw public address | Immediately |

### The two BepInEx keys are read together

`bepInExMaintained` defaults to true, and on its own it would say yes on behalf of somebody
who has never been asked anything: a host upgrading from 1.1.x would be maintained from the
first second, and a profile that starts with the app never reaches the question at all. So
nothing in BakaLoader reads it alone. Every path that is about to write the loader, and every
surface that says BakaLoader is looking after it, asks for both keys together, and the answer
is yes only when `bepInExMaintenanceAsked` is true **and** `bepInExMaintained` is true.

That makes three states out of two keys, not two. Unanswered is its own: nothing unattended
happens in it, the switch in Upkeep is drawn off whatever the preference says, and a click on
another switch on that card does not quietly write an answer into this one. Answering the
question, either in the dialog on a Start press or on the row on the condition bar, writes both
keys at once, and so does moving the switch by hand. Both keys keep their names, their types
and their defaults, so a file written by 1.1.x still reads. See [BepInEx](BepInEx).

### Keys with no control on screen

These are real and they work. They just have no switch at the moment.

`darkMode` themes the native window chrome, the splash and the system dialogs. The main screen has its own dark styling and does not follow it. Defaults on. Nothing re-applies it after a change, so it would need an app restart.

`setupCompleted` is the first run wizard's own flag, set by finishing or resetting setup.

`windowBounds` and `windowMaximized` are window geometry, saved when you resize or close.

`discordStatusMessageId` was the id of the one Discord post before 1.2.16. Each realm now keeps its own as `heraldStatusMessageId` (with `heraldStatusMessageSignature` beside it), so it can be edited rather than re-posted; the old key is left as it was so a build from before can still find the same post. `heraldPerRealmMigrated` says the hand over has been done.

`saveProfileOnStart` is present in the file and round trips, but nothing reads it.

`bepInExQueuedUpdate` is a BepInEx update you queued while a server was up, new in 1.3.2. It holds the version you were shown, when you said yes and the answers your press carried, and it is taken off when the write goes in or is cancelled. A file from 1.3.1 has none. **Check BepInEx now**, under the BepInEx switch in Upkeep, writes nothing here or anywhere. See [BepInEx](BepInEx#the-queued-update).

## Where else things are written

The Windows Run key, `SOFTWARE\Microsoft\Windows\CurrentVersion\Run`, holds a value named after the app when Start with Windows is on. From 1.2.5 BakaLoader writes that value under `HKEY_CURRENT_USER` and nowhere else, because the setting belongs to your account and needs no administrator rights, and it goes near the registry only when this switch itself moved, so an ordinary save of the App tab writes nothing there at all. It reads both `HKEY_CURRENT_USER` and `HKEY_LOCAL_MACHINE`, read only, so it can tell you when an entry written by an elevated run before 1.2.5 is still in the machine wide key. If you move or rename the app's folder, the next launch replaces the stale entry with the new path, and it writes the entry again when the switch is on and there is none at all. It does that only when the copy the entry names has gone from disk: if that copy is still installed the entry is left alone and a note on the App tab names it instead, so opening an old copy once cannot take startup back from the one you moved to. Every road that cannot finish what the switch says puts a note under it rather than going quiet, a write Windows refused and a removal Windows refused among them, and the App tab works those notes out again each time it is opened rather than showing them once. Two can stand together, the machine wide key's and your own account's, because both can be wrong at the same time.

`analytics.json`, beside `userprefs.json`, is the statistics journal. See [Statistics](Statistics-(Skald)).

`players.json`, in the same folder, holds the player records the roster is built from.

`%LocalAppData%\ValheimBakaLoader\steamcmd\steamcmd.exe` is BakaLoader's own copy of steamcmd, downloaded once.

`%LocalAppData%\ValheimBakaLoader\AtlasCache` holds rendered map images. Nothing prunes it.

`%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\languages` holds the language
packs you have downloaded, one folder per language and version. It sits beside `userprefs.json`
rather than in the install folder so an update or a reinstall cannot take it with it. See
[Languages](Languages).

`<server folder>\BepInEx\.bakaloader-bepinex-backups` holds a copy of every file a BepInEx
write replaced, one folder per write, named for the date and time. The three most recent are
kept, plus the copy of the BepInEx you had before BakaLoader, which is kept for good. See
[BepInEx](BepInEx).

## Questions people ask

**Can I edit userprefs.json by hand?** Close BakaLoader first, or your edit will be overwritten by whatever the app writes next. Keep a copy.

**Which settings apply without a restart?** All the app wide ones. None of the per server ones, because the running server was handed those on its command line when it launched. Every one of them is picked up by the next restart though, automatic ones included, so a stop and a start is no longer the only way in.

**Where is the setting for X?** If it is not on the Settings screen or in Upkeep, check the list of keys with no control above. Some real behaviour has no switch yet.

## Added in 1.2.6

| Setting | Where | Default | What it does |
| --- | --- | --- | --- |
| `Text size` | Settings, App tab | Normal | Zooms the whole window: Normal, Large, Extra large. Raises the window's smallest size by the same factor. |
| `Clear cheat marks when the realm is next empty` | Dashboard, World upkeep | off | Per realm. Runs the cheat-mark sweep once the realm has been empty for a minute, then turns itself off. |

Nothing was renamed and nothing was removed. Nine rows moved off the Dashboard's Upkeep card
in 1.2.6, which is the number the list below adds up to: the three connection switches and the
test are their own Connection card on the Dashboard, and `Start BakaLoader with Windows`,
`Start minimized`, `Share anonymous usage stats`, `Show Norse names` and `Messages to players`
are on the Settings screen's [App tab](Settings-(World)#the-app-tab) with the interface language
and `Text size`. Each of them
keeps its name, its default and what it does.
