# Telegram bot

The bot sends lead notifications, statistics digests and alerts about vanished traffic to Telegram. You can also ask it for your statistics and latest leads yourself, without opening the tracker.

This is an add-on module: if there's no "Telegram bot" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="connect"></a>
## How do I connect a chat?

1. Open the "Telegram bot" section and click "Connect a dialog".
2. Choose where the bot should write: "Private chat" if the messages are for your eyes only, or "Group" if everyone in a shared chat should see them.
3. Click "Open", or copy the link and open it in Telegram. For a group, Telegram will ask which of your groups to add the bot to.

![The window for connecting a dialog: links for a private chat and for a group](img/tgbot-connect.png)

If everything worked, the bot writes to the chat (in a group the text is a bit shorter):

```
Done. This chat is now connected to Name and will receive the notifications you switched on in the panel.
```

The link works once and lives for 15 minutes. Didn't make it in time? Click "Connect a dialog" again. A group can only be connected by its creator or an administrator. If someone else opens the link, it burns out and you'll need a new one.

You can have several chats, and the same messages go to all of them. Tying one chat to two accounts, though, won't work.

Now check the connection with the "Send a test" button: the connected chats will get the message "This is a test message from your panel. The connection works."

To get rid of a chat you no longer need, use the "Disconnect" button in the list of dialogs. You can also disconnect it from the chat itself: send the bot `/stop`.

![The list of dialogs: a private chat, a group and a chat no longer connected, with the test and connect buttons above](img/tgbot-page.png)

Right after the first connection, the bot reports leads in all statuses and for all goals, and the [tracker's mail](#mail) goes to Telegram instead of your mailbox. Go through the settings on the same page and keep what you need.

![The setting tiles of the bot, each showing what is chosen now](img/tgbot-settings.png)

<a id="leads"></a>
## Lead notifications

A lead comes in or changes its status, and the bot tells you about it in a separate message. Which statuses it writes about is up to you. Open the "Leads" setting and tick the ones you want: new, hold, approve, cancel, trash. They are ticked separately for each [goal](goal.md).

![The lead settings: the message view and a table of statuses by goal](img/tgbot-leads.png)

A lead whose goal isn't in the table follows the "No goal" row. If you create a new goal when the bot is already connected, tick the statuses for it too: they won't turn on by themselves.

A regular message looks like this:

```
✅ Lead approved #id1234
🔀 Flow: Cream PL
🇵🇱 Geo: PL
💰 Payout: 15.00 USD
🕒 26.12.2026 14:05 → 26.12.2026 16:40
```

The first time is when the lead came in, the second is when its status changed. A lead that has just arrived has only one. If the lead has a goal, the bot names it too, and for cancelled and trashed leads the payout is crossed out.

A message like this, with every field on its own line, is the "Full" view. If it takes up too much room, choose "Compact" in the "Message view" field: the lead will fit into a few short lines.

When leads pour in by the dozen, the bot doesn't flood the chat. It rolls them into a single message like "📥 +15 leads" with the total approved payout.

Need notifications only for a certain traffic [tag](tags.md#tags), or through a bot of your own? [Postbacks 2.0](p2b.md#telegram) can do that.

[Domain monitoring](domain.md#monitor) alerts come through this same bot too. The ["Mail"](#mail) setting applies to them as well, and the domains page explains exactly how.

<a id="digest"></a>
## Digests

A digest is statistics that arrive by themselves on a schedule. There are three, each is set up separately, and all of them are off at first:

| Digest | What's in it |
|---|---|
| "Morning" | The whole of yesterday compared with the day before |
| "Evening" | Today so far, with no comparison |
| "Weekly" | Last week, Monday through Sunday, compared with the week before it |

Tick "Send this digest" and choose the time, plus the day for the weekly one. The hour follows the time zone in your [profile](profile.md).

Then tick what to show: "Totals", "By goal", "By flow". With nothing ticked, you get just the totals. In the breakdown by flow, the bot shows the five flows with the most leads and says how many more didn't make the cut.

![The settings window of the morning digest: the time is 09:00, "Totals" and "By flow" are ticked](img/tgbot-digest.png)

Two more settings, "Columns" and "Localization", apply both to the digests and to the bot's replies:

- **Columns to show** - which [statistics](stats.md#columns) figures to send. This choice has nothing to do with the columns on your tracker screen. If you tick nothing, you get a compact set. For the breakdown by goal, tick the [goal](goal.md#stats) figures here.
- **Bot language and Display currency** - the bot can't see which currency you're viewing the tracker in, so choose one here. An empty language means the same one as in the tracker.

<a id="alerts"></a>
## Alerts and quiet hours

Alerts let you find out about a problem before you get around to checking the statistics. There are two, and both are off at first.

**No leads for** a given number of hours, six by default:

```
⚠️ No leads for 6h — last one at 14:20 (Europe/Moscow)
```

The bot tells you about a quiet spell just once, and starts watching again with the next lead. If you've never had a single lead, the alert comes at the very first check after you turn it on.

**Clicks below** the threshold is the "Traffic drop" setting. Once a day, at the hour you choose, the bot estimates from yesterday how many clicks you should have had by that time, and compares that with what you've actually got. The threshold is a percentage of the expected number, 50% by default:

```
⚠️ Clicks today (by 12:00): 170 — 60% below the usual pace (expected ≈ 425)
```

![The settings window of the traffic alert: a 50% threshold, checked at 12:00](img/tgbot-traffic.png)

The bot spreads yesterday's clicks evenly over the day. If most of your traffic comes in the evening, move the check to a later hour or lower the threshold, otherwise you'll get false alarms.

**Quiet hours** protect your sleep: set "Quiet from" and "Quiet until", and lead messages will wait until that period is over. Digests, alerts and the tracker's mail won't wait.

<a id="mail"></a>
## Tracker mail in Telegram

The bot can bring the emails the tracker sends you right into the chat. Choose where they should go in the "Mail" setting: "By e-mail", "In Telegram" or "Both ways".

> [!WARNING]
> **Important!** "In Telegram" is selected at first: once a chat is connected, emails stop coming to your mailbox, including the one for [password recovery](profile.md#recover). Lose access to Telegram and you're left with nothing to fall back on. So choose "Both ways" or "By e-mail".
>
> If a group is connected to your account, stick to "By e-mail" only, otherwise all its members will see your password recovery emails.

An email with an attached file reaches your mailbox even if "In Telegram" is selected, and its text lands in the chat.

<a id="commands"></a>
## Bot commands

| Command | What it does |
|---|---|
| `/menu` | The main menu: "📊 Statistics", "📋 Leads", "⚙ Settings" |
| `/stats` | Statistics for today. `/stats yesterday` is for yesterday, `/stats week` for 7 days, `/stats month` for 30 days |
| `/settings` | The bot's settings |
| `/help` | The list of commands |
| `/stop` | Disconnect this chat. The bot asks you to confirm |

No need to learn the commands by heart: the buttons under the statistics switch the period and show the breakdown by flow and goal. The "📋 Leads" section holds your latest leads, ten per page.

A lot can be set up right from the chat. There you can:

- turn off all notifications or just the leads,
- change the message view, tick statuses and goals,
- choose where emails go,
- turn digests on and change their hour with the "➖" and "➕" buttons.

For quiet hours, alerts, columns, language, currency and the contents of digests, you'll have to go to the tracker.

Don't want the settings changed from Telegram? Clear the "Let people in the chat change settings" checkbox in the "Chat control" setting. Statistics and leads will keep working.

> [!WARNING]
> **Important!** In a connected group, any member can request the statistics and leads. Only its administrators can change the settings and disconnect the chat. The bot doesn't respond to ordinary conversation in the group.

<a id="team"></a>
## The bot for a team

A [team lead](team.md) has one more "Telegram bot" page, in the "Team" block. The notifications, digests and alerts there cover the whole team's traffic, while the chats and settings are separate from the personal ones. So that you can tell whose lead it is, the message gets an "Affiliate" line.

![The bot of a team: two connected groups and the setting tiles](img/tgbot-team.png)

One more thing: a team has no breakdown by goal, and the time of digests, alerts and quiet hours follows the time zone of one of the team leads.

Remember that one chat can only be tied to one account. If your private chat with the bot is already connected to your own account, create a group for the team.

To find out what else modules give a team lead, see [the teamwork page](team.md#modules).

<a id="trouble"></a>
## If messages don't arrive

Start with the "Send a test" button. If it's inactive, either no chat is connected or the "Send me messages" checkbox in the "Messages" setting is cleared.

- **Silence in every chat** - check "Send me messages". Without this checkbox the bot keeps quiet, though the chats stay connected.
- **No lead messages** - check that "Notify about leads" is on, that the right status is ticked for the right goal, and that quiet hours aren't in effect right now.
- **A digest didn't come** - make sure it's on and that the hour you set has already come.
- **One chat went silent** - look at its row in the list of dialogs. If it's gray, marked "Blocked", "Kicked", "Chat gone" or "Removed", the chat is no longer connected: unblock the bot or bring it back to the group, then connect it again. The button in such a row only clears the record from the list. If the row looks normal, hover over the icon in the "State" column: it says either "Delivering" or how many messages didn't get through. That number is shared by all chats, so a failure in one shows up on every one of them.
- **"This link has expired"** - click "Connect a dialog" and get a new one.
- **"This chat is already connected to another account"** - send `/stop` in it and connect it again with a fresh link.
- **The bot is not configured, not ready or temporarily unavailable** - only the tracker's administrator can fix this.
