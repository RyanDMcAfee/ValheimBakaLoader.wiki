# Log (Saga)

**Where it is from 1.2.17:** the Log is a section at the foot of the Dashboard, folded until you open it with the arrow beside its heading. BakaLoader remembers whether you left it open.


The live server log, with the noise filtered out, a search box and a console line you can type into. When something goes wrong this is the first place to look.

![The Log screen](images/screen-log.png)

## The filter pills

`All`, `Info`, `Warn`, `Error`, `Net`. Click one to show only that level. Click `All` to go back.

![The log filtered to network lines](images/log-filtered.png)

## Search

Type in the search box to keep only lines containing what you typed. It works with a level filter, so `Error` plus `world` shows error lines mentioning the world.

## With two realms running

The Saga shows the realm on screen. Each line BakaLoader writes says which realm it was written for, a start, a stop, a sweep, a mod install or an update, and a line from another realm waits hidden until you switch to that realm, where the lines the Saga has held all along are in place, in order, with the switch divider still marking where you turned. Lines from before the page opened, or older than the Saga keeps, are fetched again and land after the divider rather than where they first happened. The Saga keeps about twelve hundred lines, and when it is full the line that goes is the oldest one of whichever realm has the most, so a realm that is starting up and printing thousands of lines in the background cannot push the realm you are reading off the top. Lines that belong to no realm, like a language download or a change to the text size, show on every realm. The filter pills and the search box work the same on top of that, and the Dashboard's recent log card follows the same rule. Nothing is written into the lines themselves, so what you copy is still the log exactly as it happened.

## Following the log

The log follows the newest line by default. Scroll up and it stops, so a line you are reading does not jump away. A `↓ 12 new` pill appears in the corner counting what arrived while you were reading. Click it to jump back to the bottom and start following again.

`copy` puts the visible lines on the clipboard. Visible, so a filter and a search narrow what you copy, which is what you want when you are pasting into an issue.

`streaming` in the corner is the connection state.

## The console line

At the bottom, `ᛒ›` with a text field. Type a command and press Enter to send it to the server over RCON.

This needs the server running with RCON on. Without it the field is disabled and says so.

The [command palette](Command-palette-and-shortcuts) has a fuller version of this with a list of the commands worth knowing.

## Log settings

`Log settings` opens the settings for where logs are written.

![The log settings dialog](images/modal-vellum.png)

**Logs folder** is a full path, like `D:\ValheimLogs`. Blank uses the default. The note is exact: new files land in the new folder, and a session that is already writing keeps writing its current file.

**Keep BakaLoader's own log** writes the app's own log to a file, `ApplicationLogs_<date>.txt`, one per day, kept for 30 days.

The note under it explains the other half: each server session writes its own file, `ServerLogs-<profile>-<start time>.txt`, also pruned after 30 days. That one is controlled by `Write server logs to file` in the profile's [Settings](Settings-(World)), not here.

Saving a folder that cannot be created or written gets you: "could not save: the folder must be a full, writable path (e.g. D:\ValheimLogs)".

`Logs folder` in the toolbar opens the folder in Explorer.

## Where log files live

By default, `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\logs\`.

`ApplicationLogs_20260910.txt` is BakaLoader's own log, one per day.

`ServerLogs-Final Sunset-20260910-144012.txt` is one server session. The timestamp in the name is when the session started, so there is one file per run rather than a rolling file.

Both are kept for 30 days. The server logs are pruned by name and date every time a new session opens a log, because each session's own logger can only see its own file.

BepInEx keeps a log of its own and it is not one of these. Its preloader rewrites `BepInEx\LogOutput.log` beside the server at every launch, and that file is how BakaLoader tells whether the loader actually ran: one whose last write is older than the process that should have written it means it never did, and the condition bar says so. It is not shown on this screen and BakaLoader does not prune it. See [BepInEx](BepInEx).

## What gets filtered out

The server's raw output is noisy. Three kinds of line are dropped before you see them: Unity source location spam that starts with `(Filename:`, lines beginning `Console: `, and blank lines. The game's own date prefix is stripped too, since BakaLoader stamps its own time on every line.

Each line is tagged by severity, and BakaLoader's own lines are prefixed with `[BakaLoader]` or the subsystem that wrote them, like `[Thunderstore]` or `[Herald]`.

The lines themselves are English on every install, whichever [language](Languages) the window is in. A log line is a record of what happened on this machine, so it reads the same for you as it does for whoever you paste it to, and the server's own output is English regardless. The screen around the log, the pills, the search box, the buttons and the settings dialog, follows your language like the rest of the window.

The output is read as UTF-8. Until 1.2.0 BakaLoader never said how to read it, and a redirected stream with nothing said about it is decoded with whatever code page the machine is set to, so a line carrying a name written in Greek, Cyrillic or Japanese arrived as one accented Latin character per byte, here and everywhere this stream feeds. Names in any alphabet now read on this screen the way they were written. See [Players](Players-(Vikings)).

## When there is nothing yet

"No log lines yet. BakaLoader and the server both write here. Start the server and the first lines arrive within seconds." with a `Start the server` button.

![The log before anything has been written](images/empty-log.png)

New in 1.2.6, there is a second one. A pill and the search box between them can hide every
line, and the screen used to go to about thirteen hundred pixels of black with no word on it,
which reads as broken rather than as narrow. It now says "No lines match" with a
`Show every line` button that empties the search box and puts the pill back on All. It stays
up while the server keeps writing, because the lines that arrive are hidden by the same pill
and the panel is still empty; the moment a line arrives that the pill does show, the note goes
and the line is there.

## How the roster and the timings are read from this log

The server's console output is parsed line by line. Some of these are worth knowing because they explain where things on screen come from.

`Game server connected` means startup finished, and the status goes from Starting to Running.

`Valheim version: 0.220.5 (network version 39)` gives the version shown on the Server card, and records what build actually launched.

`World save (5/5) done. Total time [612ms]` is the 1.0 save line, stage 5 being the one where it is actually on disk. There is a pre-1.0 single stage line too. The matching FAILED line raises the failed save notice.

`ZNet.LoadOldWorld done` means a pre-1.0 world was loaded and the next save converts it. See [World file formats](World-file-formats).

`Session "..." with join code ABC123` is where the crossplay invite code comes from. Nothing looks it up.

`Got connection SteamID 76561198…` and the PlayFab socket line are connections. `Got character ZDOID from Bjorn : 12345:6` is a spawn, and the same line ending in `0:0` is a death, so it is read as one. Departures come from three different lines depending on how the client left.

## Lines worth recognising

`Game server connected` means startup finished.

`Valheim version: 0.220.5 (network version 39)` is the version banner. Players on a different network version cannot join.

`World save (5/5) done. Total time [612ms]` is a save landing on disk. The matching `FAILED` line is a save that did not.

`ZNet.LoadOldWorld done` means a pre-1.0 world was loaded and the next save converts it. See [World file formats](World-file-formats).

`Got connection SteamID 76561198…` is someone connecting.

`Got character ZDOID from Bjorn : 12345:6` is a character spawning in. The same line ending in `0:0` is a death.

`Closing socket 3` is someone leaving.

## A worked example

A player says they cannot join and get "incompatible version".

Open Log, click `Error`, then clear it and search for `version`. The banner line says `Valheim version: 0.220.5 (network version 39)`. Their client is on a different one.

Either Steam has an update your server has not taken, which the condition bar would be telling you about, or their game updated and yours has not. See [Server updates and the launch guard](Server-updates-and-the-launch-guard).

## Questions people ask

**Where do I find the log file to attach to an issue?** `Logs folder` in the toolbar. The app log is `ApplicationLogs_<date>.txt`, the server log is the newest `ServerLogs-*.txt`. Or filter, search and press `copy`.

**Can I change how much is logged?** Not from the app. The filtering of Unity noise is fixed.

**The console line is greyed out.** The server is not running, or RCON is off, or the mod that answers RCON is missing. Check the Network card on the Dashboard.

**The log stopped updating.** Scroll to the bottom, or click the `↓ N new` pill. It stops following when you scroll up on purpose.

**Does an adopted server log anything?** No. BakaLoader can only read the output of a process it started itself. See [Running the server](Running-the-server).
