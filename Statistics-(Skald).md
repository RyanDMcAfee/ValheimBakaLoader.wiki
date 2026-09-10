# Statistics (Skald)

How long the server has been up, how many times it has started, who plays the most and who dies the most. All counted on this machine, and none of it leaves.

![The Statistics screen](images/screen-statistics.png)

## The tiles

**Uptime** is the total the server has been running, with an `alight 4h 32m` pill when it is up right now.

**Starts** counts server starts, with an amber pill counting crashes if there have been any.

**Players** counts unique people and total visits.

**Deaths** is the total.

**Mod history** counts updates and installs.

## The tables

The player table lists everyone with their playtime, sessions, deaths and when they were last seen. The Playtime and Deaths columns on the [Players](Players-(Vikings)) screen come from here.

**Recent events** is a feed of joins, leaves, deaths, starts, stops and crashes.

**Mod history** is a feed of every mod update and install BakaLoader made, with the versions.

Before anything has happened, the tables say "No players recorded yet. Playtime, sessions and deaths are counted from the moment the first player joins.", "No history yet." and "No mod changes yet."

![Statistics with nothing recorded](images/empty-statistics.png)

The same screen on a real server that has only ever been started and stopped:

![Statistics on a real server with no players yet](images/real-statistics-empty.png)

## What is actually counted

Each of these is one line in a journal file, stamped with the time and the server profile it belongs to:

a server start, a stop, a crash, a player joining, a player leaving, a death, a failed world save, an automatic start that was held back, a pre-update world snapshot, a mod update and a mod install.

A player entry also carries their key, their name and their character name. A mod entry carries the mod and the versions it went from and to.

Everything on the screen is worked out from that list.

## Where it is kept

One file: `%USERPROFILE%\AppData\LocalLow\BakaLoader\ValheimBakaLoader\analytics.json`.

It is JSON with short keys, because it accumulates for months. It prunes itself: anything older than 180 days is dropped, and the total is capped at 20,000 entries with the oldest going first.

## Nothing leaves the machine

This file is never uploaded. There is no code path that sends it anywhere. The only thing that reads it is the app itself, to draw this screen and to fill the Playtime and Deaths columns on the roster.

The separate anonymous heartbeat is a different thing entirely, sends three fields, and has nothing to do with this journal. See [Privacy and network](Privacy-and-network).

## Resetting it

There is no reset button in the app. To clear the history, close BakaLoader and delete `analytics.json`, or edit it and empty the `events` array. It is recreated on the next event.

Close the app first. Deleting it while BakaLoader is running means the next write puts it straight back.

## How the roster uses it

The Playtime and Deaths columns on the Players screen are read from this journal, not from the game. They are pulled on a leash: once when the screen opens, and at most every 20 seconds while it is open. The roster itself refreshes twice a second, and that fast poll never becomes a journal read.

So a dash in Playtime means this journal has nothing for that player yet, which is normal for someone who joined before you started using BakaLoader.

## A worked example

You want to know whether the nightly restart is actually happening.

Open Statistics. Starts says 57 and crashes says 2. The Recent events feed shows a stop and a start about four and a half hours ago, and another pair before that.

If the restarts were failing, you would see a start with no matching stop, or a crash entry instead. Cross check with the [Log](Log-(Saga)).

## Questions people ask

**Is this sent anywhere?** No. It is a local file and nothing reads it but the app.

**Why does a player have no playtime?** The journal only knows about sessions BakaLoader watched. Anything before that, or any session on an adopted server where BakaLoader could not read the log, is not counted.

**Can I export it?** Take the file. It is plain JSON.

**Does it count time when the server was down?** Uptime counts the server running, not the app running.

**Do deaths include deaths to fall damage and drowning?** It counts what the server logs as a death, which is any death.
