# Discord (Herald)

**Where it is from 1.2.17:** Discord is a section at the foot of the Settings screen, folded until you open it with the arrow beside its heading. Anything that points at it, like the setup wizard or a condition bar button, opens it for you and makes it glow for a moment.


One post in a Discord channel for each realm you share, and each one edits itself as its server changes. Not a stream of messages. One post per realm, kept fresh.

![The Discord screen](images/screen-discord.png)

## One card, about the realm on screen

The Discord screen is one card, and everything on it belongs to the realm you have open. Its heading says `Discord ·` and the realm's name, and the pill at the top of the screen says "editing" and the same name. Switch realms in the sidebar and the card shows the other realm's settings.

From top to bottom:

- **Post (realm) to Discord**: this realm's switch.
- **Posting through the "(name)" webhook**, with `Change`: which webhook the post goes through. A realm with none yet says **Not set up yet**, with `Set up`.
- **Show in the post**: ticks for the join address, the password and the mod list code.
- **Also send messages when**: ticks for the server starting, stopping or updating, the server crashing, and players joining or leaving. Tick one and its own boxes roll open right under it: where it goes, and for crashes a role to ping.

Nothing on this screen pops in or out. Whatever a tick opens rolls down under it and the rows below slide down with it; unticking rolls it back up. With animation effects turned off in Windows (Settings, Accessibility, Visual effects) it fades instead.
- **Preview**: the post as Discord shows it, with `Publish now` and `Remove post` under it, and `Appearance…` beside them.

Every heading, and the role box, has a small `?` beside it. Point at it, or move to it with Tab, and it says in a sentence or two what that part does.

How it works: each realm keeps a post of its own, with its own webhook, name and picture, so two servers running at once never fight over one post. Before 1.2.17 there was also a switch and a webhook for the whole app on this screen, and a realm with no webhook of its own posted through the app's. Both are gone; see [After updating](#after-updating) for what happened to yours.

## Setting up a realm

Press `Set up` (or `Change`, once the realm has a webhook). The setup takes four steps.

![The Discord setup wizard](images/discord-wizard-1.png)

**Welcome** explains what the post carries and what you need: a Discord server where you can manage webhooks, or a friendly admin who can.

**Webhook** is where the realm's webhook is chosen. When another realm already has one, the first choice is **Use the same channel as (that realm)**: pick it and this realm posts beside the other one, with nothing to paste. Otherwise pick **Paste a webhook link** and follow the steps shown: Server Settings, Integrations, Webhooks, New Webhook, name it, pick a channel, Copy Webhook URL. Paste it and BakaLoader knocks on it to check it answers; the line under the box goes from "checking…" to the webhook's name or the error. To post inside a thread or a forum post instead of the channel itself, tick **Post in a thread instead** and paste the thread's ID.

![The webhook step](images/discord-wizard-2.png)

**Tidings** is where you choose the extras: join address, password, event posts. The one Event posts switch here turns all three kinds on or off; leave it as it opened and a mix you ticked on the card stays as it is.

![The tidings step](images/discord-wizard-3.png)

**Publish** summarises what you picked, starting with the realm it is for, and places that realm's first post.

![The publish step](images/discord-wizard-4.png)

How it works: the webhook, the thread and the webhook's name are saved on the realm. **Use the same channel as** copies the other realm's link and thread into this one; the two realms then make two posts in the same channel, one each, and changing one realm's webhook later leaves the other alone. A webhook can tell BakaLoader its own name but not the channel's, which is why the card names the webhook. A thread ID comes from Discord's Developer Mode (User Settings, Advanced): right-click the thread, Copy Thread ID.

## The realm's switch

**Post (realm) to Discord** turns this realm's post on or off. Off means nothing is sent for this realm, event messages included; its post, if it has one, is left as it was.

How it works: a new realm, or a duplicate of one, starts with its switch off and no post of its own, even when it is made from a realm that shares, so making a realm never posts anything by surprise. It keeps the webhook and ticks of the realm it was made from, so turning it on posts where you would expect.

## Show in the post

The post always carries the server name as its title (or the realm's own title, see Appearance), Status, Players online, World, Mods, Last mod update and Next restart. The colour follows the state: green for running, orange for starting or stopping, grey for offline. The ticks add more.

**How to join (address)** puts the realm's public address in the post so friends can copy it straight from Discord. If you set a [custom domain](Dashboard-(Hearth)), the name is used instead of the raw address.

**Password (trusted channels only)** puts the realm's password in the post. Everyone who can read that channel can read it. Private channels only.

**Mod list code** puts the code your players paste into their mod manager to get the same mods. Tick it and the choice and the box roll open under it. Pick **Thunderstore** or **Gale**, and paste the code: in r2modman or the Thunderstore app, export your profile as a code; in Gale, use its share code (six characters) or the sync id (22 characters, the same id the Mods screen follows a Gale profile by). Click out of the box or press Enter. The line under it says what the post will show, for example "The post carries it as a Thunderstore code field, for this realm only." Untick it and the code comes out of the post.

How it works: the post disables mentions entirely, so nothing in a server, world or player name can ping your channel. The mod code is saved in the realm's profile, because each realm can run a different set of mods, and shows as one field straight after Mods, in a code box so it copies in one go. A new realm starts with no code. The check is light: a Thunderstore code has to be letters, digits and dashes, and a Gale code the six character code or the 22 character sync id. Anything else gets "That does not look like a mod profile code; paste it exactly as your mod manager shows it." and is not saved. BakaLoader never asks Thunderstore or Gale whether a code is real, and event messages do not carry it.

## Also send messages when

These are separate one-off messages, not edits of the post. Each is a tick:

- **the server starts, stops or updates**: also a start held back, a server update that failed, a pre-1.0 world loaded, the armed cheat-mark sweep, and mods updated.
- **the server crashes**, and whether it is coming back on its own. Its boxes also hold a **ping role id**.
- **players join or leave**.

**Mods updated** is one message per update run, from Update all, from one mod's Update, or from a restart's auto update, whenever the run moved at least one mod. It lists each mod with the version it left and the one it is on now. A long run lists twenty and says how many more.

How it works: a message goes out only while the realm's switch and that kind's tick are on, and BakaLoader reads both at the moment it sends, so a tick taken off a second ago is already honoured. A realm made after the update starts with all three off.

### Pinging a role on a crash

Put a role's ID in **ping role id** and a crash message pings that role, so somebody comes to look. Discord cannot list a server's roles to a webhook, so the ID is pasted: turn on Developer Mode in Discord (User Settings, Advanced), then Server Settings, Roles, right-click the role, Copy Role ID. Pasting the mention form, `<@&123...>`, works too.

How it works: the ping goes in the message itself, the only place Discord pings from, and the message tells Discord that this one role is the only mention it may act on, so nothing else in it can ping anybody and @everyone never fires. A box holding something that is not a role ID is refused when you leave it: "That is not a role ID, so the event posts were not saved. In Discord, right-click the role under Server Settings, Roles, and choose Copy Role ID."

### Where each kind goes

Tick a kind and two boxes roll open right under it: a webhook and a thread ID. Leave both blank and it goes where the post goes. Paste another webhook to send that kind to another channel, or a thread ID to put it in a thread. Untick it and the boxes roll away, but what you typed is kept, so ticking it again brings it back.

How it works: the boxes save when you click out of them, like every box on this screen. They belong to the realm on screen, so each realm can send its crashes somewhere different.

Example: the status post and the server news stay in `#valheim-status`. Crashes go to `#admins` and ping the `Server Admin` role. Joins and leaves go to `#valheim-activity`, so they do not bury the status post. Make a webhook in `#admins` and one in `#valheim-activity`, tick all three kinds on the card, and paste the two webhooks in the boxes that open under crashes and under players, with the role ID under crashes too.

How it works: a kind with a webhook of its own and a blank thread posts in that channel itself, never into the realm's thread, because a thread belongs to one channel. When the server news goes to a thread of its own, the status post gets a **Server news** line at the bottom that links that thread. The dialog saves when you close it, by its button, Escape or a click outside it.

## Forum channels

A forum channel suits the Herald well: each realm becomes one forum post, its first message is the live status, and the replies under it are the realm's server news.

1. In Discord, make a forum channel, for example `#realms`.
2. Make a webhook in it and copy its URL.
3. Run the setup on the realm, paste the URL, and leave **Post in a thread instead** unticked.
4. Tick **the server starts, stops or updates** and leave the boxes under it blank.
5. Press `Publish now`. A forum post named after the realm appears, with the status post as its first message.

How it works: Discord refuses a webhook post into a forum channel unless it names a thread (error code 220001). When BakaLoader gets that answer for a status post, it sends the post again with the realm's name as the name of a new forum post, and keeps the forum post's ID with the realm. Every edit and the delete name that forum post. Server news with a blank row goes into it as replies.

Crashes and joins and leaves do not go into the forum post on their own, because they are often meant for other people. Point them at another channel, or give them a thread ID, in the boxes under their ticks. If Discord refuses one of them for having no thread, the card says so in a line under that kind, "Discord refused the last one: that webhook is a forum channel and no thread was named. Put a thread ID in the thread box above this line.", and the Saga says it too. The line goes when that kind's next message gets through, or when you change where it goes.

If the status post is made again, because its name or picture changed or somebody deleted it in Discord, it opens a new forum post. The old one stays with its replies until you delete it.

## Appearance

`Appearance…` opens a dialog with how the realm's posts are signed and headed. Every box starts blank, and blank is a sensible choice for each of them.

**Display name** is the name the realm's posts appear under. Blank uses the name you gave the webhook in Discord. Discord turns down a name longer than 80 characters or one with the words Discord or Clyde in it, so BakaLoader does too: "Discord refuses that name; keep it to 80 characters at most and leave out the words Discord and Clyde."

**Avatar image URL** is the picture beside that name. It has to be a public https image link, because Discord fetches it itself: a link ending in .png, .jpg, .jpeg, .gif or .webp, or any link on raw.githubusercontent.com, cdn.discordapp.com or i.imgur.com. Blank uses the BakaLoader logo. A link that does not fit gets "That is not a picture link Discord can show; use a public https link to a png, jpg, gif or webp image." and is not saved or sent.

**Title** heads the realm's status post. Blank uses the server name.

**Status line** is one line of your own at the top of the status post, under the title. "Ashlands opens Friday at eight" is the idea. Blank means no line.

**Link to the BakaLoader page** is the one setting here for the whole app: a small BakaLoader line at the top of each post that opens the project page. It is on to start with.

The line at the bottom of the dialog tells you what the post will carry, for example "The post carries the name Ravenhold Herald · your picture · the server name as its title · a link to the BakaLoader page."

How it works: the name and the picture sign the realm's status post and its event messages. Discord fixes a post's name and picture when the post is made and will not change them in an edit, so when you change either one BakaLoader takes the realm's status post down and puts it up again, signed the new way; if the old post cannot be taken down it keeps editing it rather than leave two posts in the channel. The picture link is checked only for its shape, and a link that got into the settings file some other way is never sent; the logo goes in its place. The dialog saves when you close it, however you close it.

## The post

`Publish now` creates the realm's post, or refreshes it at once if it already exists. It turns the realm's switch on first, because a press of Publish means you want the post. A realm with no webhook yet opens the setup instead.

`Remove post` deletes the realm's post from Discord. Your settings stay, so you can publish again whenever. In a forum channel it deletes the status message and the forum post stays, with the server news in it; the toast says so.

The line under **Preview** says whether the realm has a post placed.

### Preview

**Preview** shows the realm's post the way Discord draws it: the name and an avatar, the colour bar, the title and status line, every field and the footer. Below it are three sample event messages, one of each kind, each saying whether it is sent and where.

How it works: the preview asks BakaLoader for the exact post a `Publish now` would send at that moment, built by the same code, and sends nothing. It is drawn again after every change on the card, when you switch realms and after a publish. The avatar is the first letter of the name, so the preview never loads anything from the internet.

## How the editing works

BakaLoader creates each realm's post once and remembers its message id in that realm's profile. Every change after that is an edit of that same message.

Edits are throttled per realm: at most one edit of a realm's post every 10 seconds, and changes that land together are gathered for 2 seconds first, so a wave of joins is one edit rather than six. A change to one realm edits that realm's post only. A change that shows on every post (the BakaLoader line, the custom domain, or your public address moving) edits every realm that shares.

If Discord answers that it is being asked too often (a 429), BakaLoader waits as long as Discord asks, up to half a minute, and tries once more. If an edit comes back as not found, because someone deleted the post or the webhook moved channels, BakaLoader forgets the id and creates a fresh post on the next update.

## Renaming, deleting and removing a realm

A rename keeps the realm's post: the same message goes on being edited under the new name.

Deleting or removing a realm takes its post down from Discord first. If Discord cannot be reached the realm is deleted all the same, the Saga says the post could not be taken down, and you can delete the message in Discord by hand.

Archiving a realm leaves its post where it is.

## After updating

**From 1.2.16.** Nothing in your channels changes, and it happens once:

- A realm that posted through the app-wide webhook gets that webhook copied into its own settings, with the app-wide thread, so it posts in the same place as before.
- The name and picture you had set for the whole app are copied into every realm, so every post stays signed as it was.
- If the app-wide **Share on Discord** switch was off, every realm's own switch is turned off instead, so nothing starts posting.

The app-wide settings are kept in the file, unused, so going back to 1.2.16 finds them where they were.

**From 1.2.15 or older.** The one post you had goes to the realm it was describing (the realm whose server was running, or the realm on screen when none was), with everything it was made with, and that realm's switch is on. Every other realm starts with its switch off. Then the 1.2.16 step above runs.

## Errors you can see

"That does not look like a Discord webhook URL. It should start with https://discord.com/api/webhooks/"

"Discord says that webhook does not exist. It may have been deleted, so create a new one and paste the fresh URL."

"Discord answered 429. Try again in a moment." comes from checking a webhook while Discord is limiting requests.

"No server snapshot is available yet." means BakaLoader has not seen the server yet, so there is nothing to post.

"That realm is gone, so nothing was sent to Discord." means the realm was deleted between your press and the send.

"The realm this was set for is gone, so it was not saved." is the same for a change typed on a realm that was deleted before it was saved.

"That is not a Discord webhook link, so the event posts were not saved. Paste the whole link Discord gives you, or leave the box blank for this realm's webhook." comes from a webhook box under one of the ticks in **Also send messages when**.

## What is sent, and to whom

Only to the webhooks you pasted. Nothing about your server goes anywhere else because of this feature. Turning a realm's switch off stops that realm's posts and edits; it does not delete a post that is already there. Use `Remove post` for that.

## A worked example

You run a main server and a test server, and you want them in the same channel.

Make a channel, `#valheim-status`, and a webhook in it: Server Settings, Integrations, Webhooks, New Webhook, pick the channel, Copy Webhook URL.

In BakaLoader, open the main realm, open Discord, press `Set up`, choose **Paste a webhook link** and paste the URL. The line names the webhook. Press Next, tick the join address and leave the password off, turn on Event posts, then `Publish the post`.

Switch to the test realm in the sidebar. The card says **Not set up yet**. Press `Set up`: the first choice is **Use the same channel as** the main realm. Keep it, Next, Next, `Publish the post`.

The channel now has two posts, one per realm. Somebody joins the main server, and within a couple of seconds its post says 1 in Players online. The test post does not move. To move the test realm to a channel of its own later, press `Change` on it and paste another webhook; the main realm is not touched.

## Questions people ask

**Will it spam my channel?** Not the status posts. Each is one message per realm, edited in place. Event messages are separate and are off unless you tick them. Joins and leaves are the chatty kind, and they can go to a channel of their own.

**Can I have several servers post to one channel?** Yes. Set the second one up with **Use the same channel as** the first. Each keeps its own post in that channel.

**Can each server have its own channel?** Yes. Give each realm its own webhook in the setup.

**Where did the switch for the whole app go?** It left in 1.2.17. Each realm's own switch is the only one; if yours was off, the update turned every realm off for you.

**The post stopped updating.** The webhook was deleted or the realm's switch is off. Press `Publish now` and read the toast.

**Can I change what the post looks like?** Partly, under `Appearance…`: the name, the picture, the title and the status line are the realm's, and the BakaLoader line is the app's. The fields are fixed; the choices are the ticks under **Show in the post**.

**Does the password field show my password to Discord?** Only if you tick it, and only to whoever can read that channel.
