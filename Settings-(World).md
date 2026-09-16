# Settings (World)

Everything the server is started with, in one form. Name, password, port, world, difficulty dials, restart rules, RCON and folders.

These are per server. Each profile has its own copy. Nothing here reaches a running server: Valheim is handed its whole configuration on the command line when it launches, and it keeps that until it launches again. A restart is what puts a change in force, and since 1.0.8 any restart will do.

![The Settings screen](images/screen-settings.png)

`Save Config` is top right. It writes the file straight away, and the next restart is what reads it.

## Saving while the server is running

You do not have to stop the server to change something. Save it, and the next restart comes back up on it.

![The note above Save Config while the server is running](images/settings-running-note.png)

While the server is up, a line sits directly above `Save Config`:

> The server is running. Saved changes apply the next time it starts.

Press the button and the confirmation says the same thing, instead of a plain "saved" that reads as though the change were already in force:

> Saved. The running server keeps its current settings until it restarts.

The change is on disk from that moment. What reads it is the next restart, and that means every kind: the `Restart` button, the scheduled one, the empty server one, the relaunch after a crash, the restart that carries mod updates in with it, and a held launch that gets retried later.

Before 1.0.8 none of those helped. A relaunch reused the settings the session had been started with, so a change sat on disk doing nothing until somebody pressed Stop and then Start, or closed and reopened BakaLoader. World difficulty was the one that hurt: a new set of dials could be ignored for a whole day of restarts, and nothing on screen said why.

If what you saved differs from what the live server started with, a `Restart pending` row appears on the [condition bar](The-condition-bar) with a `Restart` button on it. That button runs the same warned restart the Dashboard one does, never a bare stop.

### How it works

The note follows the server's status. It is there while the server is Running or Starting and gone the rest of the time, so the header keeps its height either way.

A relaunch asks this profile for its saved settings in the moment before it launches, and builds the command line from those rather than from the ones the old session started with. The profile it reads is the session's own, so a second realm relaunching in the background comes back on its own settings and not on whichever ones are on screen.

It is best effort on purpose. If the saved settings cannot be read at all, the relaunch keeps the ones the server is already running and writes a line to the [log](Log-(Saga)) rather than refusing to restart:

> The saved settings for this profile could not be read, so the relaunch uses the ones the server is already running.

When the refresh does change the command line, the log says so once:

> Relaunch uses the settings saved on disk

The `Restart pending` row sees less than the relaunch does. It works by comparing command lines, so it covers the settings that reach one: server name, port, world, visibility, save folder, save interval, the three backup values, password, crossplay, the world preset or the five difficulty dials, world keys, and additional launch arguments. RCON and its port and password, the three restart rules and their delays, the server log switch and the executable path raise nothing, because none of them appear on the command line. A relaunch still picks those up. It is only the row that cannot see them.

### A world difficulty that did not get saved

`Save Config` writes the world dials only when the dials on screen belong to the world being saved, which is right: one world's difficulty must never be stamped onto another. When they do not belong to it, the save used to skip them in silence under a success toast, and a difficulty you had just set looked saved and was not. Now it says so:

> World difficulty was not saved for this world. Reopen Settings and save again.

The rest of the save still goes through. Reopen Settings so the dials load for the world named in the **World** box, check them, and save again. See [[World-modifiers]].

## Server

**Server Name** is what shows in the community browser and in the join info. It cannot be the same as the world name.

**World** is a dropdown of the worlds in this profile's save folder. Type a name that does not exist and the server creates it on first start.

**World Seed** is read only with a `COPY` chip. A world's seed is set when it is created and can never change. The one exception is a world that has not been created yet, where the first run wizard can set one.

**Password** with a `SHOW` chip, and under it a switch, **Require a 5 character password**.

The rule is Valheim's, not BakaLoader's. A public server needs a password. It has to be at least 5 characters, and it may not contain the server name or the world name. With the switch on, BakaLoader stops the start and names the rule that was broken: "The password needs at least 5 characters.", "The password may not contain the server name ('Baka Gaijin').", "The password may not contain the world name ('Midgard').", or "Community (public) servers require a password. Set one, or turn off the Community Server option."

With it off, BakaLoader starts the server anyway and leaves the last word to the game, which will turn the password down itself. The switch is app wide: it applies to every realm, not just this one.

**Port** defaults to 2456. The server also silently uses the port above it, so if you run two servers space their ports at least 2 apart.

**Visibility** is one switch, "Public, listed in community browser". Off means friends need the address, which is most private servers.

**Crossplay** adds the crossplay backend, which is what gives you a join code that works from consoles.

**Save Interval (s)** is how often the world is written, 600 seconds by default. This is your real crash exposure. Ten minutes means up to ten minutes lost if the machine dies.

**Backups Kept**, **Backup Interval: Short (s)** and **Backup Interval: Long (s)** are Valheim's own automatic backups, passed straight through as `-backups`, `-backupshort` and `-backuplong`. A fresh profile uses 4, 7200 and 43200. The save interval has to be less than or equal to both intervals, and short has to be less than or equal to long.

## World modifiers

Click the heading to open it.

![The world modifier dials](images/settings-modifiers.png)

**Combat**, **Death Penalty**, **Resources**, **Raids** and **Portals** are Valheim's own world modifier dials, the same ones the game offers when you create a world. They are saved per world, not per server.

Every dial carries a line underneath describing the option you have selected, and a `?` beside its name. Put the pointer on the `?` and a panel opens with the whole category: every option, what each one does, and the game settings each one applies. The same dials, lines and panels are in the "Found a new realm" dialog, so a world can be created the way you want it from the start.

Two options are worth knowing before you pick them. Death Penalty **Hard** deletes everything you were not wearing when you died: equipped gear still goes to the tombstone, the rest of the inventory is gone for good. **Hardcore** deletes every item and resets all of your skills, though your character itself is not deleted. The old permadeath wording is gone, because that is not what the setting does.

Under the dials: "BakaLoader applies these settings every time the server starts, and clears any leftover difficulty keys first. A difficulty change made with the in-game console does not survive a restart." That reset is why lowering a dial now actually takes, instead of leaving the old setting's key behind in the world.

Every option, what it sets, and what BakaLoader does with it at start: [[World-modifiers]].

**Max Players** defaults to 10, which is the game's own cap. Setting it higher installs a small bundled plugin that raises the cap. The note under the dials says so: "modifiers saved per world · max players above 10 installs a small bundled server plugin · applies the next time the server starts".

A count you saved while an older third party max players mod was still locked by the running server is kept and migrated at the next start rather than lost. That was a real bug in 1.0.0, and so was the order of the swap: the bundled plugin is now installed before the old mod is removed, so a failure leaves you with the working old one rather than neither.

The number in this box is what you asked for, not proof it took. If the game's code is not the shape the plugin's patch expects, it refuses and keeps the vanilla 10 for that session, and says so on the server's output. BakaLoader raises that as a warning on the [Log](Log-(Saga)) screen rather than leaving it in the chatter:

> Max Players could not be raised on this build of the game, so this server keeps the vanilla limit of 10 players. The number saved in the World hall is not in force for this session.

So if the cap looks wrong, filter the log to `Warn` after a start, or search it for "vanilla limit". See [The bundled plugins](Bundled-plugins).

## Advanced

Click `ADVANCED` to open it. Everything here is about how the server behaves on its own.

![The Advanced section](images/settings-advanced.png)

**Empty-Server Restart** with **Empty Delay (min)**. Restart the server when the last player has been gone this long. The label updates as you type, so it reads "Restart when empty for 5 min".

**Scheduled Restart** with **Restart Interval (h)**. Restart every N hours with an in game countdown. The countdown is timed so the restart lands on the hour rather than starting its warnings then.

**Restart on Crash** with **Crash Delay (s)**. Relaunch after a crash, after waiting this long.

**Server Logs** writes the server's own output to a file per session. See [Log](Log-(Saga)).

**Autostart** starts this profile when BakaLoader launches. A brand new profile always has this off, so a server you just created never surprises you by starting.

**RCON** with **RCON Port** and **RCON Password**. RCON is how BakaLoader sends commands to the running server: broadcasts, the restart countdown, player actions and live positions. The port defaults to 25575 and must not clash with the game port. The label reads "Bound on port 25575" or "Not bound".

**Process Priority** is Above Normal, Normal or High for the server process.

## Directories

![The Directories section](images/settings-directories.png)

**Server Executable** is the path to `valheim_server.exe` for this profile, with an `Open` button that opens the folder. Blank means use the app wide path from the setup wizard.

**Save Data Folder** is where worlds live for this profile. Blank uses the Valheim default, `%USERPROFILE%\AppData\LocalLow\IronGate\Valheim`.

**Additional Launch Args** are appended to the command line verbatim, last of everything. Four of them never reach the server and it is worth knowing why. `-logFile` would take away the output stream BakaLoader reads to know what the server is doing, so a start with it in the box is turned down. The other three are taken back out as the command line is built, with the reason written to the log: `-demomode` turns off all world saving, `-joinserverwithcharacter` makes the game try to join a server instead of hosting one, and `-resetmodifiers` is already sent by BakaLoader ahead of your world settings, so a second one down here would land after them and clear what they had just written, leaving the world with no modifiers at all. See [[World-modifiers]].

## Run first-time setup again

A red button at the bottom, behind two confirmations. It clears the saved setup answers and runs the guided setup again. The note beside it is accurate: "resets setup answers only · server files and worlds are never touched".

## Where the settings live

One file: `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\userprefs.json`. Plain JSON, holding the app wide settings, every server profile and every world's modifier choices.

**Passwords are stored in plain text in that file.** Both the server password and the RCON password. There is no encryption. If that matters to you, that file is the one to think about. The only place a password is masked is in the log, where the launch command line is written with the password replaced by asterisks.

Every read, change and write of that file goes through one lock, because the whole document is loaded, changed and written back, and two threads doing that at once would lose one of the changes.

For the pref key behind every field and exactly what each one does to the command line, see [Settings reference](Settings-reference).

## A worked example

You want a private server for six friends, restarting nightly, with a password.

Set Server Name to something that is not the world name. Set Password. Leave Port at 2456. Turn Visibility off so it is not listed. Turn Crossplay on if anyone is on a console.

Leave Save Interval at 600, or drop it to 300 if the machine is not reliable.

Open Advanced. Turn on Scheduled Restart, set Restart Interval to 24. Turn on Restart on Crash. Leave RCON on so the countdown actually reaches people in game.

Press `Save Config`, then `Restart` on the Dashboard.

## Questions people ask

**I changed a setting and nothing happened.** The server reads its settings when it starts. Save, then restart, and any restart will do, including the automatic ones. While the server is up, the line above `Save Config` says so, and the condition bar raises `Restart pending` once what is saved differs from what the server started with.

**I saved a difficulty and it was not saved.** If the toast said the world difficulty was not saved for this world, the dials on screen belonged to another world, or to no world yet. Reopen Settings, check the dials, and save again. The rest of that save went through.

**Can I change the seed of an existing world?** No. That is Valheim's rule, not BakaLoader's. Create a new world if you want a different seed.

**Why can two servers not share a port?** Valheim uses the port you give it and the one above it. Space them by at least 2. BakaLoader picks free ports for you when you create a profile and warns about overlaps while you edit.

**Do I need RCON?** Only for anything that talks to the running server: broadcasts, restart countdowns, player actions and live positions. Everything else works without it.

**Is my password safe in userprefs.json?** It is plain text. Treat that file the way you would treat any file with a password in it.
