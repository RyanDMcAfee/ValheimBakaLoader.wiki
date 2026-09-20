# World modifiers

The five difficulty dials Valheim offers when you create a world, and from 1.2.1 the five on and off switches beside them: combat, death penalty, resources, raids, portals, no build cost, player based raids, passive enemies, no map and fire hazards. BakaLoader puts them all in the app, explains every option in plain words before you pick it, and writes your choices onto the world at every start.

They are saved per world, not per server. Two profiles pointed at the same world share the same modifiers. A change applies the next time that server starts, not while it is running.

![The world modifier dials on the Settings screen](images/settings-modifiers.png)

## How to use them

On the [Settings](Settings-(World)) screen, click the **World Modifiers** heading to open the block. Five dropdowns, plus a Max Players box that is not a modifier (see below).

Three things are on screen for every dial.

**The label says what the option does.** Not "Hard" on its own, but "Hard, enemies hit harder". You can read the row and know what you picked.

**The line under the dial describes the option you have selected right now.** It changes as you change the dial, so you never have to guess whether the setting you just chose is the one you meant.

**The `?` beside the dial's name opens the full list.** Put the pointer on it and a panel opens with the whole category: what the dial controls, every option it offers, what each option does, and the game settings each one applies in small type underneath. That last line is the honest version, the actual keys and numbers handed to the game.

![The Death Penalty panel, with the selected option highlighted](images/modifiers-panel-death.png)

The panel marks the option you currently have selected, so you can see where you sit in the range without closing it.

Pick your options, press `Save Config`, then restart the server. Saving while the server runs writes the file and leaves the live world alone, because the server was handed its modifiers on the command line when it launched. The next restart is what reads the file, and since 1.0.8 that is a restart of any kind: the `Restart` button, the scheduled one, the empty server one and the relaunch after a crash all read the profile again before they launch. A difficulty saved in the evening is in force after the nightly restart, with nobody having to stop and start anything.

### If the dials on screen belong to another world

`Save Config` writes the dials only when they belong to the world being saved, which is what stops one world's difficulty being stamped onto another. When they do not, the save says so:

> World difficulty was not saved for this world. Reopen Settings and save again.

The rest of the save still goes through, so the server settings are written and the difficulty is not. Reopen [Settings](Settings-(World)), let the dials load for the world named in the **World** box, check them, and save again. Before 1.0.8 this was skipped in silence under a success toast, so a difficulty you had just set looked saved and was not.

### The same dials when you found a new realm

The "Found a new realm" dialog, the one that adds a server, carries the same five dials, the same lines and the same `?` panels, so a realm can be born on the settings you want rather than set to Normal and changed afterwards. It carries the dials only. The five switches below are on the Settings screen, and a realm founded over a world that already has some keeps them.

![The Found a new realm dialog with a modifier panel open](images/forge-modifiers.png)

## The five switches (new in 1.2.1)

Under the dials are five on and off switches, named after the key each one sets so you can recognise the one you set in the game client or from the console:

| Switch | What it does when it is on | The key it writes |
|---|---|---|
| No build cost | Every building piece can be put up without the materials it asks for. Crafting is not part of it: making things at a workbench or a forge is held by a separate key this switch does not set, so crafting still costs what it costs. Anything you place that the game counts as an item or a feast goes with crafting rather than with building. | `nobuildcost` |
| Player based raids | A raid is normally picked from how far the world has got. With this on the game only sends one at a player it is a possible event for, so everybody meets the raids their own progress has unlocked instead of the world's. | `playerevents` |
| Passive enemies | Creatures do not go after a player on their own: they do not sense one, nothing landing near them puts them on alert, and they leave what players have built alone. Hit one and it turns on you the way it always did. | `passivemobs` |
| No map | The map is switched off for everyone on the server: no minimap in the corner and no full map to open, so people find their way by landmarks. | `nomap` |
| Fire hazards | Fires throw cinders anywhere in the world rather than only in the Ashlands, so a fire can spread where it normally could not. A blow that is mostly fire damage also leaves the burnt drop it would leave in the Ashlands. | `fire` |

They behave exactly like the dials. They are saved with the world rather than with the server, they ride along with `Save Config`, an unsaved one is marked and raises the notice at the foot of the hall, and the `Restart pending` row counts one as a change. The note under them says the last part: "switches are saved with the world, the same way the dials are, and go in the next time the server starts".

Each one has a `?` beside its name, the same shared panel the dials use, holding the full sentence and the key it writes.

Before 1.2.1 there was nowhere in the window to set one of these, and that mattered more than a missing control usually does. BakaLoader clears the world's whole starting key list at every start, so a switch set in the game client was wiped at the first BakaLoader start, and nothing in the app could put it back. That is issue 15. The only way through it on 1.2.0 was to type `-setkey nobuildcost` into **Additional Launch Args**.

### Keys no switch stands for

The game has more starting keys than these five, and the console can set any of them. A key your world carries that no dial and no switch stands for, `carryweightrate 150` for instance, is kept exactly as it is, still goes onto the command line at every start, and is named on the card:

> also carried for this world: carryweightrate 150

Saving the switches never touches it. That line is there so you can see that for yourself rather than having to trust it.

## A world that already had its own settings (new in 1.2.1)

A world made in the game client, or set from the console, carries its own starting keys and knows nothing about BakaLoader. The first time BakaLoader meets such a world it reads those keys off the world itself, before the server starts, and fills the dials and the switches in from them. It also happens the first time you look at that world on the Settings screen, which is why the dials and switches are already filled in before you have started anything.

That happens whether or not anybody is at the keyboard, which is the point: an autostart, a crash relaunch and a scheduled restart have nobody to answer a dialog. So the start is never held up and nothing is asked. You are told once, on the World modifiers card, in a notice that blocks nothing. If BakaLoader closes before you open that card, the notice is not kept; the settings are still there, you simply find the dials and switches already filled in.

> **This world already had its own settings**
>
> Testbed was set up somewhere other than BakaLoader, so its own settings were read off the world and filled in here before the server started. Nothing was cleared.
>
> dials: Combat: Hard, enemies hit harder · Death penalty: Casual, keep your equipped gear
> switches on: No build cost · No map
> also carried: carryweightrate 150

Press **Got it** and it does not come back.

A few things worth knowing about it:

- It happens once per world, on the first meeting only. After that the dials and switches on the card are the record, and they are what every start writes.
- A world with no starting keys imports nothing and says nothing.
- A header BakaLoader cannot read imports nothing, writes the reason to the log, and the start goes ahead exactly as it did before.
- Reading is all it does. The world file is opened for reading only, with sharing on, and only its header is read, so this works while the server is up and never writes a byte to a world.
- A brand new realm founded over an existing world goes through the same import before the dialog's own choices land on top.
- Later on, if the world's own keys and the ones saved here disagree, one line goes into the [Log](Log-(Saga)) with both lists on it. No dialog, and nothing is written from it. The check reads a world's header at most once a minute, and it says nothing at all while the profile is holding a preset rather than individual dials, because a preset cannot be spelled out as keys from this side.

## Combat

Sets how much damage you deal and take, and how often you run into higher leveled enemies.

| Option | What it does | What the game is set to |
|---|---|---|
| Very easy, enemies are weakest | You deal 25 percent more damage, enemies deal half their normal damage, and enemies are 10 percent smaller and slower outside dungeons. | `playerdamage 125, enemydamage 50, enemyspeedsize 90` |
| Easy, enemies are weaker | You deal 10 percent more damage, enemies deal 75 percent of their normal damage, and enemies are 5 percent smaller and slower outside dungeons. | `playerdamage 110, enemydamage 75, enemyspeedsize 95` |
| Normal, the intended balance | Combat plays exactly as the game ships it, with no damage, size or enemy level changes applied. | `no keys set` |
| Hard, enemies hit harder | You deal 15 percent less damage, enemies deal 50 percent more, enemies are 10 percent bigger and faster outside dungeons, and enemies are 20 percent more likely to spawn with stars. | `playerdamage 85, enemydamage 150, enemyspeedsize 110, enemyleveluprate 120` |
| Very hard, punishing combat | You deal 30 percent less damage, enemies deal double damage, enemies are 20 percent bigger and faster outside dungeons, and enemies are 40 percent more likely to spawn with stars. | `playerdamage 70, enemydamage 200, enemyspeedsize 120, enemyleveluprate 140` |

The size and speed change is outside dungeons only. That is the game's own rule, not a BakaLoader one.

## Death penalty

Sets what happens to your items and your skills when you die.

This is the dial worth reading twice, because two of its options destroy items and the old labels did not say so.

**Hard deletes everything you were not wearing.** Equipped gear still drops into a tombstone you can recover. The rest of your inventory is deleted for good and never reaches the tombstone. Skill loss is 1.5 times the normal amount.

**Hardcore deletes every item you were carrying, equipped or not, and resets all of your skills to zero.** Your character itself is not deleted. The label used to read permadeath, which is not what the setting does, and that wording is gone.

| Option | What it does | What the game is set to |
|---|---|---|
| Casual, keep your equipped gear | You do not drop equipped gear, so only the items you were not wearing go into a tombstone you can recover, and skill loss is cut to 15 percent of the normal amount. | `deathkeepequip, skillreductionrate 15` |
| Very easy, smallest skill loss | You drop all items, equipped gear included, into a tombstone you can recover, and skill loss is cut to 15 percent of the normal amount. | `skillreductionrate 15` |
| Easy, half the skill loss | You drop all items into a tombstone you can recover, and skill loss is half the normal amount. | `skillreductionrate 50` |
| Normal, standard tombstone and skills | You drop all items into a tombstone you can recover, and skills are reduced by the standard amount. | `no keys set` |
| Hard, unequipped items are deleted | Equipped items are dropped into a tombstone you can recover, everything else in your inventory is deleted for good and never reaches the tombstone, and skill loss is 1.5 times the normal amount. | `deathdeleteunequipped, skillreductionrate 150` |
| Hardcore, items and skills lost | Every item you were carrying, equipped or not, is deleted permanently and all of your skills reset to zero, but your character itself is not deleted. | `deathdeleteitems, deathskillsreset` |

## Resources

Sets how much material you get from gathering and from enemy drops, shown in the game as a multiplier.

| Option | What it does | What the game is set to |
|---|---|---|
| Much less, x 0.5 drops | Gathering and enemy drops give half the usual amount of materials. | `resourcerate 50` |
| Less, x 0.75 drops | Gathering and enemy drops give three quarters of the usual amount of materials. | `resourcerate 75` |
| Normal, standard drop rates | Materials drop at the amounts the game was balanced around. | `no keys set` |
| More, x 1.5 drops | Gathering and enemy drops give 1.5 times the usual amount of materials. | `resourcerate 150` |
| Much more, x 2 drops | Gathering and enemy drops give double the usual amount of materials. | `resourcerate 200` |
| Most, x 3 drops | Gathering and enemy drops give three times the usual amount of materials, the highest setting the game offers. | `resourcerate 300` |

## Raids

Sets how often enemies come to raid your base, called Raid Rate in the game.

| Option | What it does | What the game is set to |
|---|---|---|
| None, timed raids turned off | The timed raid check never runs, so the usual random raids on your base stop happening. | `eventrate 0` |
| Much less, raids are rare | Raids have to wait twice as long before they can trigger and are half as likely on each check. | `eventrate 200` |
| Less, fewer raids | Raids have to wait 50 percent longer before they can trigger and are about a third less likely on each check. | `eventrate 150` |
| Normal, standard raid pace | Raids arrive at the pace the game was balanced around. | `no keys set` |
| More, frequent raids | Raids can trigger after 60 percent of the usual wait and are about 1.7 times as likely on each check. | `eventrate 60` |
| Much more, constant raids | Raids can trigger after 30 percent of the usual wait and are more than three times as likely on each check. | `eventrate 30` |

The number runs the other way from what you might expect. `eventrate` is a percentage of the usual wait between raids, so a smaller number means they come round sooner. `eventrate 0` is the exception: it is not the fastest setting, it stops the timed raid check running at all.

## Portals

Changes how portals work, from carrying anything through them to having none at all.

| Option | What it does | What the game is set to |
|---|---|---|
| Portal items, carry anything through | Allows you to bring all items with you through portals, ore and metal bars included, which skips much of the hauling the world is built around. | `teleportall` |
| Normal, standard portal rules | Portals work as usual, so ore and metal bars still cannot be carried through them. | `no keys set` |
| No boss portals, blocked during bosses | You will not be able to use portals or exit boss dungeons while a boss is active. | `nobossportals` |
| No portals, walk everywhere | You will not be able to use portals to teleport yourself across the world, so every trip is made on foot or by boat. | `noportals` |

## Max Players is in the same block, but it is not a modifier

**Max Players** sits with the dials because that is where people look for it. It is not one of Valheim's world modifiers. It defaults to 10, the game's own cap, and setting it higher installs a small bundled plugin that raises the cap. It belongs to the server, not to the world. See [Settings](Settings-(World)) and [The bundled plugins](Bundled-plugins).

The note under the whole block covers both: "modifiers saved per world · max players above 10 installs a small bundled server plugin · applies the next time the server starts".

## How it works

### A modifier is a key stored in the world

None of this is a live setting the server holds in memory. Valheim keeps a list of starting global keys inside the world itself, and a world modifier is one of those keys. `deathdeleteunequipped` is a key. `resourcerate 150` is a key with a value. The launch flags on the command line are what write that list.

That is why the dials belong to the world rather than to the server profile, and why nothing you change reaches a server that is already running.

### What BakaLoader puts on the command line

At every start, in this order:

1. `-resetmodifiers`, always, whether or not you have set anything.
2. Either `-preset <name>`, or one `-modifier <key> <value>` per dial you have moved off Normal. A preset wins and the two are never combined.
3. One `-setkey <key>` per key saved on the world: each switch that is on, and every key no control stands for. A key that carries a value goes on as one quoted argument, `-setkey "carryweightrate 150"`, because the game takes the whole of the next argument and splits it itself.
4. Your **Additional Launch Args**, verbatim, last of all.

The order is not cosmetic. The game reads `-resetmodifiers`, `-preset`, `-modifier` and `-setkey` in one pass over the command line, in the order they appear on it. A reset sitting after the other flags would wipe exactly what they had just set, and the world would come up vanilla.

The reset goes out even when every dial reads Normal, and that is the case that needs it most. An all Normal profile is a request for a world with no modifiers on it, and only the reset can deliver that.

### Why the reset is there

Before this, BakaLoader wrote the settings you had switched on and nothing else. Turning a dial back down wrote nothing for that dial, so the key the old setting had put in the world stayed in the world.

The clearest case was Death penalty. Set it to Hard, and `deathdeleteunequipped` went into the world. Set it back to Normal afterwards, and nothing removed that key. The dial on screen read Normal, the game still deleted everyone's unequipped inventory when they died, and there was nothing on screen to explain it.

Sending `-resetmodifiers` first empties the world's starting key list, and the flags after it write the whole intended set back. The world now matches what the app shows at every start, in both directions.

### What the reset does not touch

`-resetmodifiers` reaches the world's server option starting keys only. World progression, the defeated boss keys, is out of its range. Resetting the modifiers at every start never rolls back a boss you have already killed.

### Changes made with the in game console

The note under the dials is the one to remember:

> BakaLoader clears the world's whole starting key list at every start and then puts back exactly what is stored here: these dials, the five switches, and any other key the world was carrying. A world made in the game client is read once, the first time BakaLoader starts it, so what it already had is brought in rather than wiped. A change made from the in-game console after that is not stored here, so it does not survive a restart.

If you set a modifier live with a console command, it holds for that session and is gone at the next start, because the start writes the app's settings over it. Change the dial or the switch and restart if you want it to stick. The same note is on the Settings screen, at the foot of every `?` panel, and in the "Found a new realm" dialog.

### A hand typed -resetmodifiers is dropped

Put `-resetmodifiers` in **Additional Launch Args** and BakaLoader takes it back out, with the reason written to the log:

> BakaLoader already resets and writes back the world modifiers at every start, so a second reset would wipe the settings it had just applied

Additional launch arguments are appended last, after the modifier flags. A second reset down there would land after the flags that had just written your settings and clear them, and the world would come up with no modifiers on it at all. It is refused for the same reason the app's own reset has to come first.

## Questions people ask

**I changed a dial and nothing changed in game.** The server reads its settings when it starts. Press `Save Config`, then restart. Any restart does it, the scheduled and empty server ones included, so you can also just let the next one come round.

**It said the world difficulty was not saved for this world.** The dials on screen belonged to another world, or to no world yet, so writing them would have stamped the wrong difficulty onto the world you were saving. Reopen Settings, check the dials, and save again. Everything else in that save went through.

**I set a modifier with the in game console and it went away.** It did, at the next start. BakaLoader clears the leftover keys and writes your dials and switches every time the server comes up. Set the dial or the switch instead.

**I turned No build cost on in the game and BakaLoader wiped it.** That was issue 15 and it is fixed in 1.2.1: the switch is on the Settings screen now, and a world BakaLoader has never started before has its own keys read off it and filled in rather than cleared. On 1.2.0 the way through was to type `-setkey nobuildcost` into **Additional Launch Args** on the Settings screen, under DIRECTORIES, and press `Save Config`.

**What happens to a key that is not one of the five switches?** It is kept, it still goes onto the command line at every start, and the card names it under "also carried for this world".

**Does the reset wipe my boss progress?** No. It reaches the server option keys only. Bosses you have defeated are a different kind of key and are left alone.

**Two of my servers use the same world. Do they share the dials?** Yes. The choices belong to the world, so whichever server starts last is the one that wrote them.

**Where are the choices saved?** In `userprefs.json`, in the `worlds` array, one entry per world. See [Settings reference](Settings-reference).

**Can I still use a preset?** Yes. If a preset is set it wins, and BakaLoader sends either the preset or the individual dials, never both at once.

**Why show the keys at all?** Because the labels are a summary and the keys are what actually happens. If you want to check a claim against the game's own wiki, or against a mod that touches the same keys, the panel gives you the exact names and numbers to search for.
