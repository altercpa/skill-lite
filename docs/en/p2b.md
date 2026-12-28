# Postbacks 2.0

Set up a postback once, and it works for all your flows at the same time: it sends leads anywhere you like, be it your own server or Telegram. You can pick out only the traffic you want, pass the data in the form the receiver expects, and even go through its authorization first.

This is an add-on module: if there's no "Postbacks 2.0" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="compare"></a>
## How are they different from flow postbacks?

A [flow postback](tags.md#postback) is a link in the settings of a single flow. Create a new flow, and you have to set it up all over again. Postbacks 2.0 live separately from flows and can do more:

- They fire on the leads of all your flows, or only on the part you pick out by [tag](tags.md#tags) and [goal](goal.md).
- They send POST data in the format you need, JSON included, and with headers of your own.
- They get an authorization token before sending.
- They write to Telegram.

The two kinds of postbacks don't get in each other's way, but they don't know about each other either. Enter the same address both in a flow and here, and the receiver gets everything twice.

<a id="when"></a>
## When does a postback fire?

Postbacks are set up in the "Postbacks 2.0" section. For each one you decide which events, leads and goals it fires on.

**Events.** Tick "New", "Hold", "Approve", "Cancel" and "Trash" in any combination, or "Global" alone:

- "Global" fires when a lead is created and on any change to it.
- "New" fires when a lead appears, in whatever status, or returns to the "New" status.
- The others fire when a lead moves to that status. If a lead is created approved right away, for example, "Approve" won't fire, only "New" and "Global" will.

With no event ticked at all, the postback will never fire.

If both "Hold" and "Approve" are ticked, a lead that goes through both stages is sent twice. The `{status}` macro won't always tell these two sends apart. An asynchronous postback takes the lead's status at the moment of sending, and if the lead was approved before the queue got to the hold, `approve` arrives both times. When the receiver needs to know which event fired, create a separate postback for each one with its own value in the address, such as `event=hold` and `event=approve`, or clear the "Send postback asynchronously (recommended)" checkbox.

**Tag and value.** Until you choose a tag, the postback takes all leads. To pick out some of them, choose a tag: UTM, domain, customer, SubID, a data field, flow or [way](split.md#ways). In the "Value" field, enter:

- Exact text - only leads with exactly this in the tag will match.
- `*` - all leads with anything at all in the tag will match.
- Nothing - only leads with an empty tag will match.

A flow and a way take their numeric ID, not the letters from the link. To find it out, click the flow or the way in the table of the "Leads" section: `f=127` or `w=45` will appear in the page address.

> [!WARNING]
> **Common error!** Choosing a tag and forgetting about the value. An empty field doesn't mean "any": such a postback fires only on leads whose tag isn't filled in. For any value, enter an asterisk.

**Goals.** If you have [goals](goal.md) set up, the postback window gets the "Work only with goals selected below" checkboxes. Tick the ones you need, and the postback is sent only for leads with those goals. The "No goal" checkbox brings in leads without a goal. Tick nothing, and any lead will do.

![Postbacks 2.0: the search form and three postbacks, by the UTM Source tag, by a flow (paused) and to Telegram. The table shows ticks for the events and icons for authorization, proxy, asynchronous sending and logging turned off](img/p2b-list.png)

<a id="http"></a>
## A postback to your address

Click "Postback", think of a name, enter the address and tick the events. You can put [postback macros](tags.md#macros) into the address, the POST data and the headers, for example `https://example.com/postback?click={subid}&status={status}&sum={price}`.

While the "POST data" field is empty, the tracker makes an ordinary GET request. Fill it in, and a POST goes out. Choose the format the receiver understands:

- **Normal** - everything in one line, `key=value&foo=bar`.
- **Fields** - a key and a value separated by a space, one pair per line. That's handier when there are many of them. There are two ways to send them: form-urlencoded and multipart.
- **JSON** - you write ready-made JSON, and the tracker adds the Content-type header itself.

If the receiver expects special headers, list them one per line, for example `X-Api-Key: 123-abdce`.

![The "New postback" window: the UTM Source tag with the value fb, the Approve event, goals, an address at example.com with macros, JSON POST data and a header of your own](img/p2b-http.png)

What else is worth knowing:

- The address must start with `http://` or `https://` and contain no spaces or non-Latin letters, otherwise the request won't go out at all. The tracker encodes macro values itself, so they're fine.
- The tracker waits for a response for 5 seconds at most and doesn't follow redirects, so enter the final address.
- With the "Send postback asynchronously (recommended)" checkbox, the postback is queued and goes out within about a minute, but in return a slow receiver doesn't hold up the processing of the lead. The lead's data is then taken at the moment of sending, not of the event. Don't clear the checkbox without a good reason.
- Fill in "Proxy server" only if the request has to go through your own proxy: `proto://user:pass@host:port` or `host:port:user:pass`.

Once created, a postback can be paused, edited, deleted or cloned right in the list. A clone is a quick way to make the same postback for another tag or another address.

<a id="auth"></a>
## Authorization before sending

Some CRMs accept data only with a token, and you first have to get it with a login and password. Tick "Perform an authorization request before sending the postback", and the fields for this first request will open.

1. Enter the authorization address and the sign-in details: in the address itself, in the POST data or in the headers, whatever the receiver requires.
2. In "Field in JSON-answer", enter the path to the token, separated by dots. For example, if the token is in the `token` field inside the `data` object, that's `data.token`. If you leave the field empty, the whole response is taken as the token.
3. Put the `{token}` macro where the receiver expects the token: in the address, the data or a header of the postback itself, for example `Authorization: Bearer {token}`.
4. In the "TTL (minutes)" field, set how long the tracker may use one token before asking for a new one. It starts out at 60, but it's better to go slightly below the lifetime the receiver gives you. If the tokens work only once, enter zero: the tracker will get a new one before every send.

If the token couldn't be obtained, the postback isn't sent.

After you change the authorization settings, the tracker keeps using the old token until its TTL runs out. To avoid the wait, clone the postback and delete the original: the copy will get a new token.

![Authorization in the postback window: an Authorization header with the token macro, the authorization checkbox ticked, the sign-in address, login and password in the POST data, the path data.token and a TTL of 60 minutes](img/p2b-auth.png)

<a id="telegram"></a>
## Telegram notifications

The "Telegram" button creates a postback that sends a message from your own bot instead of a request to a site.

1. Create a bot with [@BotFather](https://t.me/BotFather) and get its token.
2. If you want the messages in a private chat, write to the bot first. If you want them in a group or a channel, add the bot there. In a channel it has to be an administrator.
3. Find out the numeric chat ID. For groups and channels it starts with a minus.
4. Enter the name, the token, the chat ID and the message text, and tick the events.

Macros work in the text, for example `Lead {id}: {status}, flow {flowname}, {geo}`. You can format it with Markdown: `*bold*` and `_italic_`. The tracker sees to it that macro values don't break the markup, but keep an eye on your own asterisks and underscores: with an unpaired one, Telegram won't accept the message.

Tags, goals, the proxy and asynchronous sending work just as in an ordinary postback. If lead notifications are all you need and you don't feel like running a bot of your own, take a look at the [Telegram bot](tgbot.md#leads) module: the bot there is ready to go.

![The Telegram postback window: the New and Approve events, the bot token, a chat ID starting with a minus and a message text with macros](img/p2b-telegram.png)

<a id="check"></a>
## How to check it?

Leave a test order through your own link: a postback with the "New" or "Global" event should fire on it. Everything sent, Telegram included, is recorded in the "Outgoing postbacks" log: it shows what went out, with what code and what the server answered. How to use it is explained in the [Postbacks log](tags.md#log) section.

If there's no record in the log, check in this order:

- whether the postback is paused and whether at least one event is ticked,
- whether the lead itself has appeared in the "Leads" section: no lead, no postback,
- whether the lead matches the tag, the value and the goal,
- whether an asynchronous postback is still waiting in the queue: give it a minute or two,
- whether the address starts with `http://` or `https://` and has no spaces or non-Latin letters in it,
- whether the checkbox that turns off logging is ticked for the postback.

The authorization request is recorded as a separate line right before the postback itself. While the token is valid, there's no repeated request and no such line. If there's an authorization line but no postback after it, check the login, the password and "Field in JSON-answer".

<a id="team"></a>
## Team postbacks

A team lead can set up postbacks for the whole team at once: that's what the "Postbacks 2.0" section in the "Team" menu block is for. They're set up just like personal ones, but fire on the leads of all members.

Personal postbacks keep working alongside the team ones. Don't create the same postback in both places: you'll get it twice for your own leads.

**Goals.** The team postback window shows your own [goals](goal.md#setup), and it's the goal's code that is compared with the lead, so the members' codes must match yours. A team postback with goals that was set up long ago may compare the goal's number, not its code: open it and save it again.

**Log.** What's sent goes into the log of the member the lead belongs to. In their own log, a team lead sees only what was sent for their own leads.

The other team sections of add-on modules are listed on the [teamwork](team.md#modules) page.

[Postbacks 2.0 through the API](../../references/api-p2b.md)
