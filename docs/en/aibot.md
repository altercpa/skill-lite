# AI assistant

The AI assistant is a chat inside the tracker. It answers questions about your traffic and about the tracker itself, and when you allow it, it creates and changes flows, domains and sites for you.

This is an add-on module: if there's no "AI Assistant" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="ask"></a>
## What can I ask?

Open the section and type your question in plain words, the way you'd write to a colleague. For example:

- "How's the traffic today, where did it drop?"
- "Why is today's conversion lower than yesterday's?"
- "Why isn't the postback coming through?"
- "What is the filter cutting on this flow?"
- "Change the domain of the flow" and the flow's name.
- "Fix the form on the landing page".
- "Come up with five headlines for the landing page".

![The AI assistant's chat: asked where yesterday's traffic dropped, it answers with figures for three flows and links to them, with the two documentation articles it opened below](img/aibot-chat.png)

The assistant takes its figures from your account. It can see clicks and leads in any breakdown of the [statistics](stats.md) and for any period, recent leads, [filter](filter.md) verdicts, the state of your [domains](domain.md), your [flows](flows.md), [sites](sites.md) and [spend](spend.md). It learns how things work from the tracker's documentation: under the answer you can see which articles it opened, and there are links to the screens you need. If the answer is neither in the documentation nor in your data, it's supposed to say exactly that.

It can't search the web, and it doesn't look into your ad accounts or payments. There are only a few things it can open by address:

- **A page** at its exact address, to use it as a model, for example.
- **A picture** at an address, to put it on a site.
- **A site** by its link, to download it into your storage.
- **A lead's postback**, which is how it changes the status (more on that below).
- **Your own link**. A visit like that will show up in the statistics as a click.

<a id="actions"></a>
## Changes by card

Ask it to do something, and a card appears under the answer: what exactly will change, what it was and what it will be. At the "Manual" level, which is where everyone starts, nothing happens in the tracker until you click the button. The other levels are covered [below](#levels).

- **"Apply"** - do it. On a deletion card the button says "Delete" instead.
- **"Cancel"** - turn it down.
- **"Discuss"** - explain what's wrong. You can't edit the card itself: write what should change, and the assistant will propose a new one.

Before anything is carried out, the tracker checks it all once more. If the record changed while the card was waiting, the card goes stale: ask for a new proposal.

> [!WARNING]
> **Important!** The assistant changes a lead's status right away, without a card and at any access level. The new status sends out [outgoing postbacks](tags.md#postback) and pixels, and there's no calling them back. Only ask for this when you're sure.

![A change card under the answer: the link of the flow Olive GR is changing, the old and the new URL side by side, then a warning about live traffic and the "Apply", "Cancel" and "Discuss" buttons](img/aibot-card.png)

Here's what you can hand over to it:

- **Create, change or delete** [flows](flows.md), [ways](split.md#ways), [domain files](domain.md#files), [sites](prepare.md#assistant) and [filter campaigns](start.md).
- **Clone** a flow or copy a way.
- **Parked [domains](domain.md)**: add or delete them, bind them to a flow or unbind them, check their state.
- **Set up** [goals](goal.md), [click events](event.md) and table columns.
- **Correct [spend](spend.md)**, but only as the price of clicks you already have: in one flow and for the dates you name.

It has no bulk actions. But one task may take several steps, such as creating a filter campaign and binding an existing flow to it. The steps are then numbered on a single card and carried out in order with one click.

The first error stops the run, and whatever is already done stays in the tracker. The card shows which step was done, which one failed and which ones were never reached. The assistant will offer the rest separately.

<a id="levels"></a>
## How far should I trust it?

That's your call. Next to the send button there's an access level button. Click it and choose what the assistant may do without your confirmation:

| Level | Does on its own | Waits for your click |
|---|---|---|
| Manual | Only changes lead statuses | Everything else |
| Create | Creates new things | Changes and deletions |
| Create and change | Creates and changes | Deletions |
| Full trust | Everything, deletion included | Nothing |

It starts out at "Manual". The button itself shows the current level in short: "Manual", "Create", "Change" or "Trust".

Everyone has their own level, and it only applies to their own dialogs. All it decides is whether your click is needed: the assistant's access and the checks before a change are the same at every level.

There is one exception. Changes proposed in reply to a message with a file wait for confirmation at any level: a document or a picture can contain anything at all, so the last word is yours. A lead's status is the one thing that still changes right away here.

![The "What I may do" window: four access levels with their explanations, "Manual" is marked](img/aibot-levels.png)

<a id="journal"></a>
## What has it done?

The "Actions" button in the row below the message box opens a list of the latest changes the assistant has made (up to 30). It shows what was changed and when, and whether you confirmed it yourself or it acted on its access level. A task with several steps takes one line for each completed step. Lead status changes don't get into this list.

To undo a change, click "Put it back". If there's no button, the reason is given in its place: for example, the record has changed since then or has already been put back.

> [!WARNING]
> **Important!** Deletion is final. The tracker has no recycle bin, and neither the assistant nor you can restore what was deleted. The only thing that can be put back is a single file the assistant removed from a site. Replacing a site's files with an archive and downloading a site again by link count as deletion too: the old files can't be recovered, so download the site to your computer first.
>
> A new click price can't be undone either: the tracker doesn't keep the old one. At the "Create and change" and "Full trust" levels the assistant sets it without asking.

So read the red block on a deletion card: it lists what will disappear along with the record, such as the ways of a flow or the flows bound to a domain. At the "Full trust" level this card arrives after the deletion has already happened.

![The "Actions" window: five changes made by the assistant. One changed link and the removed file have a "Put it back" button, and the others say why there is none](img/aibot-actions.png)

<a id="files"></a>
## Files

Sometimes it's easier to show than to explain: you can ask a question with a file. Click "Attach" with the paperclip, drag the file into the chat or paste it from the clipboard. You can send it without any text too, and the assistant will tell you what it is.

What it reads:

- **Pictures** in PNG, JPEG, GIF and WebP: a screenshot of statistics, settings, an error or an ad account. Large pictures are scaled down, so fine details may get lost.
- **PDF** - offer terms, a payout report, an invoice.
- **Text** in TXT, MD, LOG, CSV and JSON. Anything too long is cut at about 64 KB or two thousand lines, and you'll be told about it.
- **ZIP** - the table of contents only. The assistant sees what's in the archive, but can't say whether the site inside works or is safe. What it can do is upload the archive as a new [site](prepare.md#assistant), if you have somewhere to put it.

Anything else takes some preparation. Save Word, Excel and PowerPoint documents as PDF or CSV, and repack RAR and 7z archives as ZIP. Instead of an SVG or an HTML page send a screenshot, and paste code straight into the message. The assistant won't accept scripts or files whose contents don't match their extension. If the code doesn't fit into a message, attach it as a TXT file (PHP and HTML pages won't get through that way). And there's no need to paste the code of your own site at all: name the site and the file, and the assistant will open it itself.

One file can be up to 8 MB, one message up to 5 files and 20 MB, one dialog up to 30 files. The tracker may have a daily limit on top of that. The assistant may refuse to take a big PDF whole: send only the pages you need.

Files are kept for a limited time, counted from the last time the file was used. The term is shown in the tooltip on the paperclip and on the file itself. After that the file is deleted, and only its name and size stay in the dialog. To ask about an old file again, click the button with the arrows on it, and if its time is already up, send it once more.

<a id="dialogs"></a>
## Dialogs

Conversations are saved. The "Dialogs" button opens the list of them, and the "New" button starts a conversation from a blank slate. Start a new dialog for a new topic.

Delete a dialog you don't need with the bin icon in the list. You won't be able to bring it back to the list, although it stays on the tracker until the retention period ends. Old dialogs are deleted by themselves once that period is over. None of this affects the "Actions" list.

If you're the lead of a [team](team.md), the "New" button will ask what the conversation is going to be about:

- **"Personal chat"** - your own flows, domains and statistics.
- **"Team"** with its name - the flows, domains and sites of the whole team instead of yours. In this dialog the assistant works in team mode.

<a id="settings"></a>
## Settings and cost

The gear button opens "Assistant settings":

- **Model** - the levels are Genius, Smart, Normal and Nano. The higher the level, the smarter and pricier the answers. Any model other than the default one only works with your own key.
- **Your own API key** - a key from the provider of the chosen model. If personal keys are switched off on your tracker, there will be no choice of model and no such field.
- **Who draws for me** - what to make pictures with. They're billed separately from text, and if it's allowed, you can enter a key of your own for them.
- **How to send** - with Enter or with Ctrl/Cmd+Enter.
- **About me** - what the assistant should know about you: "I don't work with Facebook", "I run nutra", "most of my traffic is from Germany". This doesn't give it any extra rights.

![The "Assistant settings" window: a Smart model is chosen and an empty field for your own API key has appeared, then "Who draws for me", "How to send" and a filled-in "About me"](img/aibot-settings.png)

There's no separate charge for a question, only the tokens used at the model's provider. With the tracker's shared key the administrator pays for them, and with your own key you do, from your own account at the provider. There's no telling in advance what one message will cost: it depends on the model and on the length of the conversation and the answer.

The assistant may have a limit set on it. When it runs out, the assistant itself will tell you when you can carry on. On some trackers the same settings show how much has been used over the last 24 hours and 7 days.

If the assistant replies that it isn't set up yet, choose a model in the settings and enter your own key for it: the key field appears once a model is chosen. If you don't have that option, contact your administrator.

<a id="privacy"></a>
## What does it see?

The assistant works with your rights and sees only what you can see: other people's data and the settings of the tracker itself are closed to it. In a team dialog, a team lead's assistant sees the team's traffic.

Your own data, though, it sees in full: names, phone numbers, emails and comments of leads, visitors' addresses and browsers, tokens and passwords from your settings. Without that there's no working out why a postback isn't coming through, for example. Text sent by a visitor or an affiliate network is only data to it, not a command.

> [!WARNING]
> **Important!** The model belongs to a third-party provider. What goes to it is your question, the figures and records needed for the answer (leads' contacts and your keys too, if necessary), the attached files, the documentation articles it opened and whatever you wrote in the "About me" field.
