# Discord (Herald)

One post in a Discord channel for each realm you share, and each one edits itself as its server changes. Not a stream of messages. One post per realm, kept fresh.

![The Discord screen](images/screen-discord.png)

## Two parts: the app and the realm on screen

The Discord screen has two halves, and it helps to know which is which.

**Discord sharing**, on the left, is the whole app's. It holds the master switch, the app-wide webhook and thread, and how every post is signed (the name, the picture and the BakaLoader line).

**This realm**, beside it, is the realm you have open. It holds that realm's own switch, its own webhook and thread if it needs them, what its post carries, and its title and status line. The pill at the top of the screen says "editing" and the realm's name, so you always know whose post you are changing. Switch realms in the sidebar and this half shows the other realm's settings.

`Publish now` and `Remove post`, under **The post**, act on the realm on screen and on no other.

How it works: each realm keeps a post of its own, so two servers running at once no longer fight over one post. Before 1.2.16 there was one post for the whole app, and it described whichever realm happened to be running.

## The setup wizard

`Setup wizard` sets up the realm on screen in four steps and is the easiest way in.

![The Discord setup wizard](images/discord-wizard-1.png)

**Welcome** explains what the post carries and what you need: a Discord server where you can manage webhooks, or a friendly admin who can.

**Webhook** has the steps for making one: Server Settings, Integrations, Webhooks, New Webhook, name it, pick a channel, Copy Webhook URL. Paste it in the field and BakaLoader knocks on it to check it answers. The status line goes from "paste the URL · the Herald will knock on it to make sure it answers" to "checking…" to either the webhook's name or the error. There is a Thread ID field here too, optional.

![The webhook step](images/discord-wizard-2.png)

**Tidings** is where you choose the extras: join address, password, event posts. The one Event posts switch here turns all three kinds on or off for the realm; leave it as it opened and a mix you set on the card stays as it is.

![The tidings step](images/discord-wizard-3.png)

**Publish** summarises what you picked, starting with the realm it is for, and places that realm's first post.

![The publish step](images/discord-wizard-4.png)

How it works: the first webhook you set up becomes the app-wide webhook, so the next realm you turn on needs nothing but its switch. Run the wizard again on another realm with the same webhook and that realm simply uses the app-wide one. Paste a different webhook and it becomes that realm's own, with its own thread. The wizard turns the master switch and the realm's switch on.

## Discord sharing (the whole app)

**Share on Discord, for every realm** is the master switch. Off means nothing is ever sent from any realm, whatever else is set. That includes event posts.

**App-wide webhook URL** is the one you copied from Discord. It has to look like `https://discord.com/api/webhooks/<numbers>/<token>`. Every realm posts through it unless the realm has a webhook of its own.

**App-wide thread ID** is optional. Set it and the posts that go through the app-wide webhook land inside that thread or forum post instead of the channel itself. To get one, turn on Developer Mode under App Settings, Advanced, then right click the thread and Copy Thread ID. Blank posts in the channel.

## This realm

**Share this realm on Discord** turns this realm's post on or off. Off means nothing is sent for this realm; its post, if it has one, is left as it was. The master switch still has the last word: with it off, no realm posts.

**Webhook URL for this realm** is blank to start with, and blank means the app-wide webhook. Paste a different webhook to put this realm's post in another channel, for example a test server in its own channel so players who only play the main server are not bothered by it. It is checked the same way as the app-wide one. The line under it says "Posts through the app-wide webhook." while it is blank, or "No webhook yet. Paste one here, or set the app-wide one." when there is no webhook at all.

**Thread ID for this realm** is optional. Blank means the app-wide thread while the realm uses the app-wide webhook, and the channel itself when the realm has a webhook of its own.

**Title** and **Status line** head this realm's post; see the Herald's look below.

How it works: these are saved in the realm's own profile. Two realms on the same webhook make two posts in the same channel, one each, so a second realm in the same channel takes one switch. A new realm, or a duplicate of one, starts with its switch off and with no post of its own, even when it is made from a realm that shares, so making a realm never posts anything by surprise. It keeps the webhook, thread and share switches of the realm it was made from, so turning it on posts where you would expect.

## The Herald's look

The name, the picture and the BakaLoader line are in **How the post looks** under the app-wide webhook, and they sign every post from every realm. The title and the status line are in **This realm**, because each post has its own. Every box starts blank, and blank is a sensible choice for each of them.

**Display name** is the name the posts appear under in the channel. Blank uses the name you gave the webhook in Discord. Discord turns down a name longer than 80 characters or one with the words Discord or Clyde in it, so BakaLoader does too, with "Discord refuses that name; keep it to 80 characters at most and leave out the words Discord and Clyde."

**Avatar image URL** is the picture beside that name. It has to be a public image link that starts with https, because Discord fetches it itself: a link ending in .png, .jpg, .jpeg, .gif or .webp, or any link on raw.githubusercontent.com, cdn.discordapp.com or i.imgur.com. Blank uses the BakaLoader logo. A link that does not fit gets "That is not a picture link Discord can show; use a public https link to a png, jpg, gif or webp image." and is not saved or sent.

**Title** is the heading of this realm's status post. Blank uses the server name.

**Status line** is one line of your own at the top of this realm's status post, under the title and above the fields. "Ashlands opens Friday at eight" is the idea. Blank means no line.

**Link to the BakaLoader page** is on to start with. It puts a small BakaLoader line with the logo at the top of each post, and clicking it opens the project page on GitHub. Turn it off and the line goes.

Type in a box, then click out of it or press Enter. The line under the switch tells you what the post will carry, for example "The post carries the name Ravenhold Herald · your picture · the server name as its title · a link to the BakaLoader page." With Discord sharing switched off it says nothing is posted until sharing is on, and with only this realm switched off it says nothing is posted for this realm until its switch is on; what you typed is kept for then.

How it works: the name, the picture and the BakaLoader line go on every status post and every event post, so the channel reads as one voice. The title and the status line are each realm's own; an event post keeps the title that says what happened. Discord fixes a post's name and picture when the post is made and will not change them in an edit, so when you change either one BakaLoader takes each realm's status post down and puts it up again, signed the new way. If an old post cannot be taken down, BakaLoader keeps editing it rather than leave two posts in the channel. The picture link is checked here only for its shape, and nothing asks the address whether it answers. A link that got into the settings file some other way is still never sent; the logo goes in its place. The logo itself is a small copy in the BakaLoader repository on GitHub, which is where Discord fetches it from.

## What the post carries

Always: the server name as the title (or the realm's own title, see the Herald's look above), Status, Players online, World, Mods, Last mod update and Next restart. The colour follows the state, green for running, orange for starting or stopping, grey for offline.

The two optional fields have their own switches, and they are the realm's, so a test realm can share its address while the main one does not.

**Join address (IP:port)** puts the realm's public address in the post so friends can copy it straight from Discord. If you set a [custom domain](Dashboard-(Hearth)), the name is used instead of the raw address.

**Server password** puts the realm's password in the post. Everyone who can read that channel can read it. The warning under the switch says so, and it means it. Private channels only.

The post also disables mentions entirely, so nothing in a server name, a world name or a player name can ping your channel.

## Event posts

Event posts are separate one off messages, not edits of the status post. Each realm sends its own, in three kinds, and each kind has its own switch on the realm's card:

- **Server news**: the server started or stopped, a start was held back, a server update finished or failed, a pre-1.0 world was loaded, the armed cheat-mark sweep ran, and mods were updated.
- **Crashes**: the server crashed, and whether it is coming back on its own.
- **Vikings joining and leaving** (Players joining and leaving in plain wording).

Under each switch there is a webhook box and a thread box. Leave both blank and that kind goes where the realm's status post goes. Paste a webhook and that kind goes to that channel instead; paste a thread ID and it goes into that thread.

How it works: a kind with a webhook of its own and a blank thread posts in that channel itself, never into the realm's thread, because a thread belongs to one channel. A kind with a blank webhook and a blank thread uses the realm's thread, or the app-wide thread when the realm is on the app-wide webhook. An event post goes out only when the master switch is on, the realm's own switch is on and that kind's switch is on, and BakaLoader reads all three at the moment it sends, so a switch turned off a second ago is already honoured. A realm made after the update starts with all three off.

**Mods updated** is one post per update run, from Update all, from one mod's Update, or from a restart's auto update, whenever the run moved at least one mod. It lists each mod with the version it left and the version it is on now, so players know what to update before they join. A run that moved nothing sends nothing. A long run lists twenty mods and says how many more.

### Pinging a role on a crash

The Crashes kind has a third box: **role ID to ping**. Fill it in and a crash post pings that role, so somebody comes to look. To get the ID, turn on Developer Mode in Discord (User Settings, Advanced), then Server Settings, Roles, right-click the role, Copy Role ID. Pasting the role's mention form, `<@&123...>`, works too.

How it works: the ping goes in the message itself, the only place Discord pings from, and the post tells Discord that this one role is the only mention it may act on. Nothing else in the post, a server name or a player name included, can ping anybody, and @everyone never fires. Only the crash post carries the ping. A box holding something that is not a role ID is refused when you leave it: "That is not a role ID, so the event posts were not saved. In Discord, right-click the role under Server Settings, Roles, and choose Copy Role ID."

### Routing example

A busy server, three places. The status post and the server news stay in `#valheim-status`. Crashes go to `#admins` and ping the `Server Admin` role. Joins and leaves go to `#valheim-activity`, so they do not bury the status post.

Make a webhook in `#admins` and one in `#valheim-activity`. On the realm's card turn on all three kinds, paste the `#admins` webhook under Crashes with the role ID beside it, paste the `#valheim-activity` webhook under Vikings joining and leaving, and leave Server news blank.

When Server news goes to a thread of its own, the status post gets a **Server news** line at the bottom that links that thread, so a player reading the status finds the history in one tap. There is no such line when the news goes into the same thread as the status post, because it is right there below it.

## Forum channels

A forum channel suits the Herald well: each realm becomes one forum post, its first message is the live status, and the replies under it are the realm's server news.

To set it up:

1. In Discord, make a forum channel, for example `#realms`.
2. Server Settings, Integrations, Webhooks, New Webhook, pick the forum channel, Copy Webhook URL.
3. Paste it as the app-wide webhook, or as the realm's own webhook, and leave the thread boxes blank.
4. Turn on Server news on the realm's card and leave its webhook and thread boxes blank.
5. Press `Publish now`. A forum post named after the realm appears in the forum, with the status post as its first message.

Do the same for each realm and each gets a forum post of its own in the same forum.

How it works: Discord refuses a webhook post into a forum channel unless it names a thread, and answers with error code 220001. When BakaLoader gets that answer for a status post, it sends the post again with the realm's name as the name of a new forum post, and keeps the forum post's ID with the realm. Every edit and the delete name that forum post, so the same first message goes on being edited. Server news with blank boxes goes into that forum post as replies. A hand-made thread ID still works in any box, in a forum or in a text channel, and a realm with a thread ID of its own never opens a forum post. In a text channel nothing of this happens.

Crashes and joins and leaves do not go into the forum post on their own, because they are often meant for other people. Point them at another channel, or paste a thread ID for them. A crash or player post sent to a forum webhook with no thread is refused by Discord, and the Saga says so: "Discord refused the Crash post of ...: its webhook is a forum channel and no thread was named."

If the post is made again, because its name or picture changed or somebody deleted it in Discord, it opens a new forum post. The old one stays in the forum with its replies until you delete it.

## The mod profile code

If your players use a mod manager, the post can carry the code that sets them up with the same mods as the server. Under the password switch there is a box called **Mod profile code** and two choices under it, **Thunderstore code** and **Gale code**. In r2modman or the Thunderstore app, export your profile as a code and paste what it gives you. In Gale, use its share code (the six character one) or the sync id (the 22 character one, the same id the Mods screen follows a Gale profile by). Pick the manager the code came from, then click out of the box or press Enter. The line under it tells you what the post will show, for example "The post carries it as a Thunderstore code field, for this realm only." Players paste it into their own manager and get the same mods.

How it works: the code belongs to the realm you have open, not to the whole app, because each realm can run a different set of mods. Switch realms and the box shows that realm's code, or nothing. It is saved in that realm's profile, and that realm's post shows it as one field straight after Mods, in a code box so it copies in one go. The field is named for the manager you picked. Every realm has its own post, so another realm's server running changes nothing here. With Discord sharing switched off the line says the code is saved and there is no post to carry it, and with this realm's own switch off it says the same about this realm. A new realm starts with no code, even when it is made from one that has one, because it may not run the same mods. An empty box means no field at all, and switching the manager or clearing the box edits the post on the next refresh like any other change. The check is light: a Thunderstore code has to be letters, digits and dashes, and a Gale code has to be the six character code or the 22 character sync id, which can have dashes and underscores anywhere in it, the way the manager shows it. Anything else gets "That does not look like a mod profile code; paste it exactly as your mod manager shows it." and is not saved. BakaLoader never asks Thunderstore or Gale whether a code is real, and the code goes nowhere but your Discord post. Event posts do not carry it.

## The post

`Publish now` creates the realm's post, or refreshes it immediately if it already exists. It turns the master switch and the realm's switch on first, because a press of Publish means you want the post.

`Remove post` deletes the realm's post from Discord. Your settings stay, so you can publish again whenever. In a forum channel it deletes the status message and the forum post stays, with the server news in it; the toast says so, and you can delete the forum post in Discord by hand. The next publish opens a new forum post.

The line under **The post** says whether the realm on screen has a post placed.

### Preview

Under the buttons, **Preview** shows the realm's post the way Discord draws it: the name and an avatar, the colour bar, the title and status line, every field and the footer. Below it are three sample event posts, one of each kind (a start for Server news, a crash with its role ping, a viking joining), each with a line saying whether it is sent and where: into a thread, into the channel, or off.

How it works: the preview asks BakaLoader for the exact post a `Publish now` of that realm would send at that moment, built by the same code, and sends nothing. It is drawn again after every change you make in the hall, when you switch realms and after a publish. The avatar is the first letter of the name rather than the picture, so the preview never loads anything from the internet. Discord's relative times ("in 2 hours") show as the date and time they stand for.

## How the editing works

BakaLoader creates each realm's post once and remembers its message id in that realm's profile. Every change after that is an edit of that same message.

Edits are throttled per realm. At most one edit of a realm's post every 10 seconds, and near simultaneous changes are gathered for 2 seconds before an edit goes out, so a wave of joins is one edit rather than six. Two realms are throttled separately, so a busy realm never holds back a quiet one's edit.

A change to one realm (its players, its mods, its status, its settings) edits that realm's post only. A change that shows on every post (the master switch, the app-wide webhook or thread, the name, the picture, the BakaLoader line, the custom domain, or your public address moving) edits every realm that shares.

If Discord answers that it is being asked too often (a 429, which several realms on one webhook can run into together), BakaLoader waits as long as Discord asks, up to half a minute, and tries once more. If that is refused too, the Saga says so and the next change tries again.

If an edit comes back as not found, because someone deleted the post or the webhook moved channels, BakaLoader forgets the id and creates a fresh post on the next update.

## Renaming, deleting and removing a realm

A rename keeps the realm's post: the same message goes on being edited under the new name.

Deleting or removing a realm takes its post down from Discord first. If Discord cannot be reached the realm is deleted all the same, the Saga says the post could not be taken down, and you can delete the message in Discord by hand.

Archiving a realm leaves its post where it is. An archived realm has no server running, and the edits that go to every realm pass it by until it is back.

## After updating from 1.2.15 or older

Nothing in your channel changes. The one post you had goes to the realm it was describing (the realm whose server was running, or the realm on screen when none was), together with the webhook, thread, share switches, title and status line it was made with, and that realm's switch is on. The same post goes on being edited. Every other realm starts with its switch off and the app-wide webhook, so nothing new is posted until you turn a realm on. This happens once.

The old **Event posts** switch goes the same way. If it was on, that realm gets all three kinds switched on with blank boxes, so its event posts keep going to the same webhook and thread as before. If it was off, all three start off. Other realms start with all three off, like their own switch.

## Errors you can see

"Paste the webhook URL first."

"That does not look like a Discord webhook URL. It should start with https://discord.com/api/webhooks/"

"Discord says that webhook does not exist. It may have been deleted, so create a new one and paste the fresh URL."

"Discord answered 429. Try again in a moment." comes from checking a webhook while Discord is limiting requests.

"No server snapshot is available yet." means BakaLoader has not seen the server yet, so there is nothing to post.

"That realm is gone, so nothing was sent to Discord." means the realm was deleted between your press and the send.

"The realm this was set for is gone, so it was not saved." is the same for a change typed on a realm that was deleted before it was saved.

"That is not a Discord webhook link, so the event posts were not saved. Paste the whole link Discord gives you, or leave the box blank for this realm's webhook." comes from a webhook box under one of the event post kinds.

"That is not a role ID, so the event posts were not saved. In Discord, right-click the role under Server Settings, Roles, and choose Copy Role ID." comes from the crash role box.

## What is sent, and to whom

Only to the webhooks you pasted. Nothing about your server goes anywhere else because of this feature.

Turning the master switch off stops every post and every edit from every realm. Turning one realm's switch off stops that realm's. Neither deletes a post that is already there. Use `Remove post` for that.

## A worked example

You run a main server and a test server, and you want each in its own channel.

Make two channels, `#valheim-status` and `#valheim-test`, and a webhook in each: Server Settings, Integrations, Webhooks, New Webhook, pick the channel, Copy Webhook URL.

In BakaLoader, open the main realm, open Discord, press `Setup wizard`, paste the `#valheim-status` URL. The status line names the webhook. Press Next. Turn on Join address, leave Server password off, turn on Event posts. Next, then `Publish the post`. That webhook is now the app-wide one.

Switch to the test realm in the sidebar. The Discord screen now says it is editing the test realm, with its switch off. Paste the `#valheim-test` URL into **Webhook URL for this realm**, turn on **Share this realm on Discord**, and press `Publish now`.

Each channel now has one post. Somebody joins the main server, and within a couple of seconds its post says 1 in Players online. The test post does not move.

## Questions people ask

**Will it spam my channel?** Not the status posts. Each is one message per realm, edited in place. Event posts are separate messages and are off unless you turn them on. Joins and leaves are the chatty kind, and they can go to a channel of their own.

**Can I have several servers post to one channel?** Yes. Leave each realm's webhook blank so they all use the app-wide one, and turn each realm on. Each keeps its own post in that channel.

**Can each server have its own channel?** Yes. Give a realm a webhook of its own under **This realm**.

**Can I turn the Herald off for one server and not another?** Yes. That is the realm's own switch. The master switch turns all of them off at once.

**The post stopped updating.** The webhook was deleted, the realm's switch is off, or the master switch is off. Press `Publish now` and read the status line.

**Can I change what the post looks like?** Partly. The name and picture it is signed with and the BakaLoader line are set for the whole app, and each realm's title and status line are its own. The fields themselves are fixed, and the only choices there are the join address, the password, the mod profile code and event posts.

**Does the password field show my password to Discord?** Only if you turn that switch on, and only to whoever can read that channel. Discord itself receives it either way as part of the message body.
