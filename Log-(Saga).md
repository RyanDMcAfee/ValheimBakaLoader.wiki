# Log (Saga)

**Where it is from 1.2.17:** the Log is a section at the foot of the Dashboard, folded until you open it with the arrow beside its heading. BakaLoader remembers whether you left it open.


The live server log, newest line at the top, with the noise filtered out, a search box and a console line you can type into. When something goes wrong this is the first place to look.

![The Log screen](images/screen-log.png)

## The filter pills

`All`, `Info`, `Warn`, `Error`, `Net`. Click one to show only that level. Click `All` to go back.

![The log filtered to network lines](images/log-filtered.png)

## Search

Type in the search box to keep only lines containing what you typed. It works with a level filter, so `Error` plus `world` shows error lines mentioning the world.

## With two realms running

The Saga shows the realm on screen. Each line BakaLoader writes says which realm it was written for, a start, a stop, a sweep, a mod install or an update, and a line from another realm waits hidden until you switch to that realm, where the lines the Saga has held all along are in place, in order, with the switch divider still marking where you turned. Lines from before the page opened, or older than the Saga keeps, are fetched again and land just under the divider rather than where they first happened. The Saga keeps about twelve hundred lines, and when it is full the line that goes is the oldest one of whichever realm has the most, so a realm that is starting up and printing thousands of lines in the background cannot push the realm you are reading off the end. Lines that belong to no realm, like a language download or a change to the text size, show on every realm. The filter pills and the search box work the same on top of that, and the Dashboard's recent log card follows the same rule. Nothing is written into the lines themselves, so what you copy is still the log exactly as it happened.

## Following the log

From 1.3.0 the newest line is at the top, right under the console line, and each line that arrives goes in above the one before. The log follows the newest line by default, so what just happened is always the first thing you see, with no scrolling.

Scroll down to read older lines and the log pauses. The line you are reading stays exactly where it is while new lines go in above it, and a `↑ 12 new lines, back to the top` chip floats over the top of the log counting what arrived while you were reading. Click it and the log glides back to the top and follows again, however far down you were and however fast the server is writing; from the far end of the log the glide takes about a second and a half. Scrolling back up to the top yourself does the same. A turn of the wheel or a click on the log during the glide hands it back to you where it is.

`Pause`, at the end of the row beside `copy`, pauses on purpose. It holds the log still even at the top, which is handy when a server is printing faster than you can read. While the log is paused, by the button or by a scroll, the button reads `Live` and is lit. Press `Live` to go back to the newest line and follow it. Pressing `Pause` while the log is still gliding back stops it right there.

Opening the Log, or coming back to the Dashboard with the Log open, always starts at the newest line, following.

How it holds still: just before a line goes in at the top, BakaLoader notes where the first line on screen stands, and once that frame's lines are in it scrolls down by exactly as far as that line moved, before the frame is drawn. That is one measurement a frame however many lines arrive, so it holds through a modded server's boot that prints thousands of lines.

`copy` puts the visible lines on the clipboard, in the order you see them, newest first. Visible, so a filter and a search narrow what you copy, which is what you want when you are pasting into an issue.

## Time stamps

From 1.3.0 every line carries the date as well as the time it was written, like `2026-10-24 14:03:12`, so a log you copy still says which day it is from, and a server that runs past midnight reads plainly. A line whose day BakaLoader does not have shows its time alone, never a guessed date. BakaLoader's own notes in the log, like `> save` or a profile switch, are stamped by the same clock the moment they are written, date and time, so the column of stamps stays one width. The recent log card on the Dashboard keeps showing the time only, since it is short.

## The console line

At the top, under the filter pills, `ᛒ›` with a text field. Type a command and press Enter to send it to the server over RCON. The newest line is at the top, so what the server answers lands right under where you typed it. Until 1.3.0 the console line was at the bottom.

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

From 1.3.0 a crash reads as one. A line naming an exception, the stack frames under it (the indented `at ...` lines), and lines with `Unhandled`, `FATAL` or `[Error` are errors, so the `Error` pill shows a crash in full rather than its first line alone. Lines with `[Warning` are warnings.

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

**The log stopped updating.** It is paused: you scrolled down, or pressed `Pause`. Click the `↑ N new lines, back to the top` chip or `Live`, or scroll back to the top, and it follows again.

**Why is the newest line at the top now?** From 1.3.0 the Log reads the other way up, so the line that just happened is the first thing you see and what a command answers lands right under the console line. The oldest lines are at the bottom, and that is the end the Saga trims when it is full.

**Does an adopted server log anything?** No. BakaLoader can only read the output of a process it started itself. See [Running the server](Running-the-server).
