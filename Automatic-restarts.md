# Automatic restarts

Three things can restart the server without you: it emptied, the clock came round, or it crashed.
All three are switches on the [Settings](Settings-(World)) screen, and all three go through the
[launch guard](Server-updates-and-the-launch-guard) the same way a restart you pressed does.

None of them can run while a Valheim server update is rewriting the install. They are refused with
the same sentence every other start gets: "An update is running for this install. Wait for it to
finish." See [Updating the server](Updating-the-server).

## Restart when empty

Turn on Empty-Server Restart and set a delay, 5 minutes by default. When the last player leaves, a timer starts. When it fires, BakaLoader checks the server is still running and still empty, asks the launch guard, and restarts with no countdown because there is nobody to warn.

An empty server is also checked for pending mod updates, which is a separate thing from this switch. See below.

## Restart on a schedule

Turn on Scheduled Restart and set an interval in hours, 6 by default.

The timer is deliberately set to fire early: it works out how long the countdown needs and starts the countdown that much before the mark, so the restart happens on the hour rather than starting its warnings then.

## Relaunch after a crash

A crash is a non zero exit that was not the result of a stop you asked for. If Restart on Crash is on, BakaLoader waits the crash delay, 10 seconds by default, and starts the server again through the launch guard.

Either way the condition bar says what happened: "The server process stopped on its own. BakaLoader is relaunching it." or "The server process stopped on its own. It stays down until you start it."

## When the guard holds one

An automatic restart still has to answer the launch guard's question, and there is nobody at the
keyboard to answer it. So the question goes into the [condition bar](The-condition-bar) and the
restart is held.

It is not dropped. The question is asked again later, and the gap follows whatever triggered it: a
scheduled restart waits its own interval, an empty server restart waits its own delay, a crash
relaunch waits its own delay. Every one of them is floored at ten minutes, so a server crashing in
a loop cannot turn into a stream of prompts.

## Restarts and mod updates

One switch drives both halves of this: `Update mods at scheduled restarts`, in the Upkeep card on the
[Dashboard](Dashboard-(Hearth)). It is app wide, not per realm.

A scheduled restart carries pending mod updates with it when that switch is on, and the countdown says
so: each warning gains " (2 mod updates pending)".

The empty server check is the other half, and it is separate from the Empty-Server Restart switch. It
starts watching whenever the last player leaves, whether or not that restart rule is on. Ten minutes
later, and every ten minutes after that while the server stays empty, BakaLoader looks for mod updates.
If there are any it restarts and applies them in the gap while the process is down. With
`Update mods at scheduled restarts` off, the count comes back as zero and nothing happens. That is the only mod update path that is safe by
construction, because nothing touches a plugin file while the server has it open. See
[Mods](Mods).

## Questions people ask

**My server restarts on its own and I did not set that up.** Check Advanced on the Settings screen
for Scheduled Restart and Empty-Server Restart. Both are off on a new profile.

**Nobody got warned before a scheduled restart.** The warnings go through RCON. With RCON off there
is no announcement at all, and the restart just happens. Check the Network card on the
[Dashboard](Dashboard-(Hearth)) for whether RCON is bound.

**It restarted while people were online even though it was set to restart when empty.** That is the
scheduled restart, not the empty one. They are separate switches.

**A crash loop keeps restarting it.** Turn off Restart on Crash and read the [Log](Log-(Saga)). A
mod is the usual cause.
