# Privacy and network

BakaLoader starts a server process, edits files in your Valheim folders and talks to a few services. Here is exactly what it touches, so you can decide for yourself.

The source is in the repository and every release is built from it. If you would rather read the code than this page, that is a reasonable thing to do.

## Every network connection it makes

**`thunderstore.io`** for the mod index, for the per package lookups, and to download mod files you asked for, plus **`valheim.thunderstore.io`** for the older index address, which is now the fallback. The index read hands back a short list of files that together make up the Valheim community package list; the parsed result is held in memory for 15 minutes, and pressing `Scan` walks past that window with a floor of one minute between two presses. Nothing about you or your server goes out with any of it. See [Where the version list comes from](Mods#where-the-version-list-comes-from).

The same host serves BepInEx. From 1.2.1 nothing at all is asked about it until you have answered yes to BakaLoader looking after the loader: inside a restart window your answer is read first, and without a yes the install is not read and Thunderstore is not asked anything. In 1.2.0 that one question went out whatever you had answered, because the answer was read after it rather than before. It named the package `denikson-BepInExPack_Valheim` and nothing at all about you or your install, and nothing was downloaded, but it went out, and it does not any more.

Once you have said yes, the version question goes out inside each restart window, and the pack itself is downloaded when there is a newer one, when the install beside your server has no note saying which pack it came from, or when a file that install should have is gone. After a no, and before you answer, nothing is downloaded and nothing is written unless you press a button. See [BepInEx](BepInEx).

**`hexium.gg`**, and only if you turned on `Also check Hexium` in the Upkeep card. New in 1.1.0 and off until you move that switch. See [Hexium](Hexium) for the whole of it; the network half is below.

**`api.github.com/repos/RyanDMcAfee/ValheimBakaLoader`** to see whether a newer BakaLoader release exists, and GitHub's own download addresses to fetch one when you let it. The same two addresses serve [language packs](Languages), covered below.

**`https://api.ipify.org?format=json`** to find your public address. That is what fills the Public line on the Network card. It returns your IP and nothing else. Your LAN address is found locally, by looking at your own network adapters, and contacts nothing.

**`https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip`**, once, if you ever use Update and start on a standalone install. That is Valve's own address for steamcmd.

**Steam itself**, for a Steam library install, through the `steam://validate/896660` link. That hands the update to the Steam client you already have.

**Your own Discord webhook**, only if you set one up on the [Discord](Discord-(Herald)) screen, and only the post it says it will send.

**DNS**, when the custom domain wizard checks whether the name you typed resolves to this server.

**`https://heartbeat-production-766c.up.railway.app/heartbeat`**, an anonymous heartbeat, covered below.

**`gale.kesomannen.com`**, only for a server you have pasted a Gale profile code into, and only at three moments: once after the window opens, when you open the Mods screen, and when you press `Check now`. It reads that profile's mod list and nothing is sent but the code in the address. See [Gale profiles](Gale-profiles).

**The storage host behind a Gale profile's files**, from 1.2.16, only when you open the Gale dialog on a server that follows a profile, or press `Refresh` in it. Gale answers the profile's address with a redirect to where the profile's zip is kept, and BakaLoader follows it, over https only, to download the zip and read the profile's config files. Nothing is sent but the request for that file. The check at the three moments above still talks to `gale.kesomannen.com` and nothing else. See [How the config files are read](Gale-profiles#how-the-config-files-are-read).

That is the complete list.

## The second mod site

`Also check Hexium` is the one switch on this page that adds a host, so it gets its own section. It is off on a fresh install and off after an upgrade, and while it is off BakaLoader makes no request to any hexium.gg host on any path. Not a lookup, not a download, not even opening a page there in your browser.

With it on, two kinds of request exist and no others.

**The index.** One fetch of the whole Valheim package list from `https://valheim.hexium.gg/api/v1/package/`, held for 15 minutes and shared, so your machine reaches the site about four times an hour while BakaLoader is open, however many mods you have installed. The matching is done here, on your machine, against the list that came back, so the request itself says nothing about which mods you run. A failed fetch keeps whatever was already held and backs off rather than hammering the site.

**A download you asked for.** Only after you press `I accept the risk, install`, only from the address the index gave, and only while that address is https on a hexium.gg host, checked before the first request, again at every redirect and again on the final address.

What goes out with a request is a user agent naming what this is, and nothing else about you:

```
BakaLoader/1.2.0 (+https://github.com/RyanDMcAfee/ValheimBakaLoader)
```

What the site does with that is the site's business, and it is worth knowing before you turn the switch on: whoever runs Hexium is not named on it, its accounts are Discord sign-ins, so a name there is not proof of the same person on Thunderstore, and the site says it keeps request logs for up to ninety days. That is the whole of the disclosure, and it is printed beside the switch itself rather than buried here.

Turning the switch back off stops it immediately. See [Hexium](Hexium).

## Language packs

New in 1.2.0. English is built into the app and needs no file, so a window that has never been near the globe in the corner asks for nothing here and downloads nothing. Everything below is about a window that has picked another language, and the last paragraph is the one request BakaLoader makes here without being asked.

Open the globe, or open the Settings screen's App tab, and BakaLoader makes two reads, both to the addresses already listed above. First it asks the GitHub API for the release matching the version you are running, because the manifest is an asset found on that release by name rather than an address somebody typed into the source. Then it downloads that manifest, `lang-manifest.json`, which is the list of published packs with a size and a checksum for each. The manifest is taken at its word for six hours rather than fetched on every glance, the same floor the update check keeps, and a copy is kept on disk so a machine with no network still draws the menu out of what it saw last time.

Pressing a language makes the third request: the pack file itself, from the same release, checked against the size and the checksum the manifest published before anything is written. A pack that does not weigh or hash what was promised is not installed.

New in 1.2.1: the folder installed packs live in has an address the window can read from, which is what lets a pack's fonts load at all. Be exact about what that means. Everything under `languages` is readable by the interface: every pack, every font in the shared store, the licence texts and the manifest cache. None of it is yours; it is translation data BakaLoader downloaded. `userprefs.json`, the logs and the caches sit beside that folder rather than inside it, so they are not reachable that way, and a pack is trimmed on the way in to its catalogue, its `pack.json`, the faces it lists and a licence text.

Those three are every kind of request this feature makes. The requests carry the same user agent naming BakaLoader and its version that every other GitHub request carries, and nothing else. They do not say which language you are reading, which one you picked, what your server is called or that you have a server at all. The pack you install is a file of sentences; it runs nothing, and it is read only by the lookup that writes words on your screen.

There is no separate switch for it, and it is worth being exact about what `Check for BakaLoader updates` in the Upkeep card does and does not stop, because it is easy to read it as more than it is.

It governs what BakaLoader does on its own account, which is the paragraph below this one. It does not govern the three requests above, because those are you asking. With the switch off, opening the globe still reads the release page and the manifest, which is what puts a size and a coverage figure on the rows, and pressing a language still downloads that pack. That is the same rule the update check itself keeps: the switch stops the unattended request, never the one you made. The menu says as much at its foot.

The unattended one is this. If you are reading a language other than English and BakaLoader updates itself, there is no pack for the new version on your machine yet, so on the next start it fetches one in the background without your pressing anything. Same two reads, same pack file, same addresses, same user agent. That request is what the switch governs: with `Check for BakaLoader updates` off it does not happen, the globe menu says so in a footer note, and the pack you already have keeps being used with the new version's lines in English.

## The heartbeat

Every five minutes while the app is open, starting twenty seconds after launch, BakaLoader sends four fields, and since 1.2.6 a fifth when you have pressed anything since the last beat:

```
{
  "deviceHash": "...",
  "appVersion": "1.2.6",
  "serverRunning": true,
  "setup": { "language": "en", "autoUpdateApp": true, "autoUpdateMods": false, "startWithWindows": true, "discord": false, "realms": 2, "testCopies": 0 },
  "commands": { "8f2a1c4e9b70d356": { "kick": 3, "restart": 1, "modUpdate": 2 } }
}
```

`deviceHash` is a one way hash of your MAC address and machine name. It cannot be turned back into either. `appVersion` is the version of the app. `serverRunning` is a true or false.

`setup`, since 1.3.0, is how the install is set up: the interface language as one of the app's own codes (`en`, `ru`, `ja`, `zh-Hans`, `zh-Hant`, or `other` for anything else), whether the app and the mods update themselves, whether BakaLoader starts with Windows, whether any realm posts to Discord, and how many realms and test copies there are. Switches and counts only, so no realm name, webhook or folder travels with it.

`commands` is how many times each host command was pressed since the last beat, per realm. Pressed, not ran: the count is taken when the button is pressed, so a command the server refused is still one press. Counts and nothing else. The realm is a one way key over a random value this install keeps to itself and the realm name together, sixteen characters of a SHA-256, so two realms on one machine are told apart without either NAME leaving it, and the same realm name on two machines is two different keys. That random value is made once, the first time a count is taken, kept in `userprefs.json` as `analyticsSalt`, and never sent anywhere. Until 1.2.6 the key was salted with `deviceHash` instead, which travels in the same beat as the counts: anybody holding one beat held the salt and could hash a list of server names against it until one matched, so the counts were anonymous and the key beside them was not. A key whose salt is published beside it is not a one way key. The command names are a fixed short list of BakaLoader's own (`kick`, `cleanse`, `restart`, `modRemove` and so on), never an argument: a count of kicks travels and never who was kicked. A console line you type yourself is counted under its VERB and nothing after it, so `rcon.baka_spawn` travels and the prefab, the coordinates and the player name do not. That verb is the only key a host types, so it is held to plain ASCII letters, digits, underscores and dots, cut to twenty four characters: a line whose first word carries any other character is not counted at all rather than counted with that character taken out, because most of a name is still a name and Valheim names are very often written in a script that is not ASCII. At most sixty four different keys per realm, so a line you mistyped all evening cannot grow the beat. A command that names its own realm (a config write, a start, a realm save) is counted against THAT realm rather than against whichever one the window happens to be showing.

The counts live in memory and nowhere else. Closing BakaLoader throws away whatever had not been sent, and only a beat the backend actually accepted clears them. With the switch off nothing is counted at all, not held back for later.

It is there so there is some idea of which parts of the window anybody uses, which is what decides where the next release's work goes.

No addresses, no server name, no world name, no passwords, no player names, no world data. Nothing else is in the request.

It exists so there is some idea of how many people are running which version, which is the thing that decides whether a version has to keep being supported.

Turn it off with `Share anonymous usage stats`, on the Settings screen's [App tab](Settings-(World)#the-app-tab) since 1.2.6 and in the Dashboard's Upkeep card before that. The switch is read fresh on every beat and again on every press, so turning it off stops both the sending and the counting immediately.

If the send fails, nothing happens. It is logged at debug level and never shown to you.

## What stays on your machine

The [Statistics](Statistics-(Skald)) journal, `analytics.json`, is never uploaded. Playtime, deaths, sessions, crash counts, mod history, all of it is a local file that only the app reads.

New in 1.1.0, a mod installed or updated from [Hexium](Hexium) writes `src: "hexium"` on its own line in that journal, so the two sources can be told apart afterwards. The key is simply absent for a Thunderstore install. It goes in the same local file as everything else there, and that file still goes nowhere.

New in 1.3.2, a mod installed from a zip on this PC (see [Installing from a zip on this PC](Mods#installing-from-a-zip-on-this-pc)) is not counted anywhere. It is not a press in the heartbeat's `commands`, neither when the zip is read nor when it is installed, and it is not a line in the Statistics journal's mod history. A test build is between you and the mod's author. Reading the zip connects to nothing: the file is copied to a temporary file on this PC, read there, and deleted. Once it is in, the mods its manifest says it needs are looked up on Thunderstore when this server does not have them, the same question a link install asks, and that question names those mods and not the zip. A link pasted in the same box is counted the way it always was.

The [Map](Map-(Atlas)) is rendered locally from your world file. It is not served over the network, there is no web server, and nothing about your world is sent anywhere.

Your player list, your worlds, your configs and your logs are all local files.

A test copy keeps its own install and save folder, so nothing done on it reaches the realm it came from until you take its mods back from that realm's Mods hall. A test copy made before 1.3.0 with `Separate install` or `Separate save folder` switched off keeps sharing that folder with its source. BakaLoader does not move it apart for you: delete that copy and make a new one, which gets an install and a save folder of its own.

## Files it writes

**Its own settings and logs** under `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\`: `userprefs.json`, `analytics.json`, `players-cache.json` and a `logs` folder.

**Any language pack you have downloaded**, in a `languages` folder beside those, along with `manifest-cache.json`, the small list of what is published that the globe menu is drawn from when there is no network. They sit there rather than in the install folder so an update or a reinstall cannot take them with it. A pack is a file of sentences and fonts; it runs nothing. See [Languages](Languages).

**Your server's BepInEx folders** when you install, update or remove mods, and when it puts its own small plugins in place at each server start.

**BepInEx itself**, when you press `Install BepInEx`, `Update to the current pack`, `Put the missing files back` or `Put the saved copy back`, or inside a restart window once you have said yes to BakaLoader looking after it. That writes four loose files beside the server executable, the whole of `BepInEx\core`, and `BepInEx\config\BepInEx.cfg` only when there is not one already. Your own `doorstop_config.ini` is one of those four and is kept exactly as you have it, unless the new pack needs a different one. Everything a write replaces goes into `BepInEx\.bakaloader-bepinex-backups` first, under a folder named for the date and time of the write: the three most recent are kept, and beside them the copy of the BepInEx you had before BakaLoader, which is kept for good. Your plugins, patchers and mod config files are not touched. See [BepInEx](BepInEx).

**`.bakaloader-bepinex.json`**, one small file at the root of an install whose BepInEx BakaLoader wrote. It names the pack, its version, when it went in, the address it came from and every file that install wrote, with a checksum of what each one held. It is how the app knows whether a newer pack is out, since nothing a correct BepInEx install leaves behind records which pack it came in. Nothing about you is in it and it is never sent anywhere.

Two more of BakaLoader's own small files can turn up beside it, and neither holds anything about you either: `BepInEx\.bakaloader-bepinex-writing` while a write is actually running, which is what lets an interrupted write be undone at the next read, and `.bakaloader-bepinex.json.stale`, the note set aside when something other than BakaLoader writes to an install it had been looking after. See [BepInEx](BepInEx).

**`.bakaloader-source.json`**, one small file inside a mod folder BakaLoader installed, from Thunderstore, from [Hexium](Hexium) or from a zip on this PC. It records where those files came from, which is how the app knows to leave a Hexium or a zip copy out of its own updates. It names the schema, the writer, the source, the owner, name and version, the address it came from, the size and the time. For a zip the address is the zip's file name only, never the folder it sat in. Nothing about you is in it, and it is never sent anywhere.

**Your Valheim save folder** for backups and restores, always as copies beside the world, never editing a world in place. And, during a restore, writing the world back.

**`%LocalAppData%\ValheimBakaLoader\`** for its own copy of steamcmd and for the rendered map cache.

**The Windows Run key**, only if you turn on Start BakaLoader with Windows.

## Passwords

Your server password and your RCON password are stored in plain text in `userprefs.json`. There is no encryption.

They are masked in the log, where the server's launch command line is written with the password replaced by asterisks. They are not masked on disk.

The Discord post can carry your server password if you turn that switch on, and then everyone who can read that channel can read it. The switch says so.

## Ports

Valheim uses the game port you set, 2456 by default, **and the one above it**, over UDP. Both need forwarding for people outside your network.

The Steam query port is the game port plus one.

RCON is TCP on 25575 by default and is bound to `127.0.0.1`, so it is only reachable from your own machine. Nothing needs forwarding for it, and nothing should.

Crossplay does not need port forwarding. That is the point of a join code.

## Firewall and router

Windows Firewall usually asks the first time the server starts. Allow it on the network types you use.

For friends outside your network, forward UDP 2456 and 2457 to the machine running the server, in your router's port forwarding page.

![A router port forwarding page](images/router-1.png)

![The forwarding entry itself](images/router-2.png)

![A Windows Firewall rule](images/firewall-1.png)

If you would rather not open ports at all, turn on crossplay and give people the join code instead.

## SmartScreen

Windows may warn on first run, because the release is not code signed. Code signing certificates cost money per year and this is a free tool.

Check the download against the release page, read the source if you want to, and decide. There is no way for a free unsigned build to avoid that dialog.

## Questions people ask

**Does it phone home with my server details?** No. The heartbeat is four fields, plus a count of button presses per realm under a one way key, and none of them are about your server beyond whether one is running, how many realms you have and whether one posts to Discord.

**Can I run it fully offline?** Mostly. Mod scanning and updates need Thunderstore, the update check needs GitHub, and the public address line needs ipify. Everything else works with no network at all.

**Is RCON exposed to the internet?** Not by default. It binds to `127.0.0.1`. If you change that, understand what you are doing.

**Why does it need my public IP?** To show it on the Network card and in the join info, so you can paste it to friends. It is looked up, not stored anywhere but in memory.

**What does it send to Thunderstore?** A plain request for the package index, a per package lookup when you press `Check this mod now` or paste a link with no version on it, and a download request when you ask for a package or for BepInEx. Nothing about you goes out with any of them.

**Does BakaLoader download BepInEx without asking?** Only after you have answered yes to the question it asks about looking after BepInEx. That question comes up as a dialog on your first Start press, and it stands as a row on the Dashboard until it is answered, so a host who never presses Start still meets it. Closing it is not an answer. With a yes, a restart window fetches a newer pack and a server starting with no loader gets one. Until you answer, and after a no, no pack is downloaded, nothing is written unless you press a button, and from 1.2.1 nothing is asked of Thunderstore about BepInEx at all. See [BepInEx](BepInEx).

**What does it send to Hexium?** Nothing at all unless you turned the switch on. With it on, the same two kinds of request: the package index, about four times an hour, and a download you asked for and accepted. The only thing identifying the request is the user agent, which names BakaLoader, its version and the repository.

**Can I run it with Hexium off forever?** Yes, and that is how it ships. Nothing in the app mentions the site while the switch is off except the switch itself.

**Does picking a language tell anyone which one I picked?** No. The pack is a plain file download from the release page, the same as any other release asset. Which language you are reading is a line in your own `userprefs.json` and goes nowhere. See [Languages](Languages).
