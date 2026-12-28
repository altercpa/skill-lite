# Facebook Moderation

The module hides or deletes the comments under the posts and ads of your Facebook pages as soon as they appear. It can block the author on the spot, too. While you sleep, the module deals with those who write under your ad that it's all a scam and the capsules gave their aunt a tail.

This is an add-on module: if there's no "Facebook Moderation" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="how"></a>
## What does the module do?

You give the tracker access to your pages once, and from then on it all happens by itself:

1. Someone writes a comment on your page.
2. Meta tells the tracker about it.
3. The tracker does what is [set in the account](#actions): hides the comment, deletes it, hides it and blocks the author, or just records it.
4. The result shows up in the "Comments" log.

Replies to other people's comments get moderated too, and so do comments under ads. This only works on Facebook pages, the module leaves Instagram alone.

> [!WARNING]
> **Important!** There's no word filter and no white list: the module treats every new comment the same way, from "how much is it?" to a photo of somebody else's cat. The page's own replies under its posts get caught too, and with "Delete all" they're gone for good. Whatever was written before you connected stays as it was.

<a id="token"></a>
## The app and the token in Meta

The tracker talks to Facebook through a Meta app of your own. There's nothing to program: an app is just an entry in the developer dashboard, in whose name access to pages is granted and comment notifications are sent.

The whole setup is four jobs: create an app and get a token, [add an account](#add) to the tracker, [connect the webhook](#webhook) and [check](#check) that it all works. The first takes the longest, but you only create the app once. Have these ready:

- a Facebook account with full access to the pages you need or the right to moderate them,
- an app icon and a privacy policy page of your own, without them the app can't be published.

Meta's buttons go by their English names here. The developer dashboard changes from time to time, so if a button is called something slightly different, go by the meaning.

1. **Become a developer.** Log in to Facebook and [register as a developer](https://developers.facebook.com/docs/development/register/): accept the terms, confirm your phone and e-mail, choose an occupation.
2. **Create an app.** Open `developers.facebook.com/apps/creation/`, enter a name and a contact e-mail and click "Next". Among the use cases choose "Other" and click "Next" again, then pick the app type "Business" and click "Next" once more. You can leave the business portfolio out. Finally, click "Create app".
3. **Get a token.** Open Graph API Explorer at `developers.facebook.com/tools/explorer/`. In the "Meta App" field choose your app, and in the "User or Page" field a user token. Add these to "Permissions" (it's handy to copy them from the module's screen):
    - `pages_show_list` - get the list of your pages,
    - `pages_read_engagement` - read the comments under posts,
    - `pages_read_user_content` - read the comments of outsiders,
    - `pages_manage_engagement` - hide, delete and block,
    - `pages_manage_metadata` - subscribe the pages to comment notifications,
    - `business_management` - only if the pages sit in a business portfolio (Business Manager).

    Click the button that gets the token and, in the login window, tick the pages you want moderated.

4. **Extend the token.** Paste it into Access Token Debugger at `developers.facebook.com/tools/debug/accesstoken/` and click "Debug". Under the "Access Token Info" table click "Extend Access Token" and copy the new token. That's the one that goes into the tracker.

An extended token lives for [about 60 days](https://developers.facebook.com/docs/facebook-login/guides/access-tokens/get-long-lived/). Plan on that, even if the "Expires" line says "Never": Meta doesn't promise that extending a token again and again makes it permanent.

> [!WARNING]
> **Important!** It has to be a user token. With a page token or an app token the module won't find a single page.

The module takes every page the token opens, though no more than the first 200. There's no way in the tracker to pick just some of them or to set each one up separately. If you don't want the module to touch a page, don't tick it in the login window. Once a page has made it into the module, it can only be removed together with the account.

<a id="add"></a>
## Adding an account

An account in the module is one token and all the pages it opens.

1. Open the "Facebook Moderation" section and click "Add".
2. Think up a "Label" and paste the extended token into the "User Access Token" field.
3. In the "Comment action" field switch from "Hide all" to "Pause" to begin with. You'll pick the real [action](#actions) after [the check](#check).
4. If more pages are going to appear, tick "Auto-refresh pages once a day". The box starts unticked.
5. Click "Add".

![The "New account" window: the label, a masked User Access Token, the comment action "Pause", the unticked "Auto-refresh pages once a day" box, a note and the "Add" button](img/fbmod-account.png)

The tracker will check the token, load the pages and subscribe them to comment notifications by itself. But if the token is no good or a page is already taken, it won't say a word about it, so look at the account's row right away:

- **Token status** - you want "Active". "Invalid" means the token is no good. "Unchecked" means the check didn't go through: click the magnifying glass button ("Recheck token"), and if that doesn't help, make sure the owner of the token is listed in the Meta app as an administrator or a developer.
- **Pages** - how many pages were found. If it's zero, the token lacks permissions, the pages weren't ticked in the login window, it isn't a user token at all or another tracker account already has all the pages.
- **Subscribed** - how many pages are connected to the notifications. Red means none, yellow means not all of them.

![Facebook Moderation: the masked Callback URL and Verify Token, the list of token permissions, the buttons and six accounts: active ones, one about to expire, one with an invalid token and a paused one. The "Subscribed" column has a yellow number and a red zero](img/fbmod-main.png)

**New pages.** Got another page? Click "Refresh pages", the button with circular arrows. The auto-refresh does the same once a day while the token is active. If the page doesn't turn up, the token may have no access to it: issue a new one, tick the page in the login window and [replace the token in the account](#expiry).

**Taken pages.** A page belongs to the tracker account that added it first, and it won't get into any other. You'll only see a warning about it if you click "Refresh pages".

<a id="webhook"></a>
## The webhook in the Meta app

Now tell Meta where to send the comment notifications. An address like that is what's called a webhook.

1. On the module's screen click "Settings", choose the "Webhook domain" and save. The tracker's system domain will do, and so will one of your own that you've [parked](domain.md#parking), as long as its [status](domain.md#statuses) is "OK + SSL".
2. In the "Webhook setup in the Meta App" block copy the "Callback URL" and the "Verify Token". The values are hidden, but the copy button takes them whole.
3. In your app's dashboard open the "Webhooks" section. If there isn't one, add the Webhooks product to the app first. Choose the "Page" object, paste both values and save: Meta checks the address right away.
4. In the same place subscribe to the `feed` field, that's the one [the comments come through](https://developers.facebook.com/docs/graph-api/webhooks/getting-started/webhooks-for-pages/).
5. Publish the app, that is, switch it to [the "Live" mode](https://developers.facebook.com/docs/development/build-and-test/app-modes/). First fill in the icon, the category, the privacy policy URL and the data deletion URL or instructions in its basic settings. Then click "Publish" - "Go live". Instead of these buttons there may be a "Development" / "Live" switch at the top of the page.

> [!WARNING]
> **Important!** Until the app is published, the comments of outsiders don't reach the tracker - only yours and those of other people with a role on the app.

A few more things worth knowing about the webhook:

- **A certificate is a must.** The "Callback URL" always starts with `https://`, and Meta won't work with it unless the domain has a certificate. A self-signed one won't do either. The tracker won't warn you about a domain without a certificate.
- **A second account.** All the module accounts in your tracker account share one address and one verification code, so there's no need to set up the webhook again.
- **Another Facebook profile.** For it to issue a token through the same app, add it to that app in the "Roles" section as an administrator or a developer. The owner of the profile has to [register as a developer](#token) and accept the invitation.
- **Personal account and team.** Their addresses differ, so give each of them an app of its own to keep them from getting in each other's way.
- **A new domain.** If you've removed or changed the domain, Meta will keep knocking at the old address. Copy the new "Callback URL" and paste it into the app. The "Verify Token" stays the same.

<a id="actions"></a>
## What to do with the comments?

| Action | What happens to a new comment |
|---|---|
| Hide all | Hidden from outsiders together with the replies under it, but [the author and their friends still see it](https://www.facebook.com/help/297845860255949) |
| Delete all | Erased for good |
| Hide and block author | Hidden, and the author is blocked on the page |
| Pause | Nothing: the comment is only recorded with the "Visible" status |

"Hide all" is usually enough: the author sees their comment right where they left it and doesn't rush to write another, while your buyers see nothing. A hidden comment can only be brought back on Facebook itself.

Blocking has a catch: the "Error" status may mean that the comment was hidden but the author couldn't be blocked.

The action is set for the whole account. Change it, and new comments on all the pages of the account follow the new rule at once.

Don't confuse the "Pause" action with the pause button in the account's row:

- **The "Pause" action** - comments come in and show up in the log, but nobody touches them.
- **The "Pause account" button** - the account is switched off altogether. What Meta sends for it shows up only in "Requests", and its token isn't checked automatically. Comments that arrive in the meantime stay unprocessed, even after you click "Resume account".

> [!WARNING]
> **Important!** Keep each page in one account only. If a page is in two accounts of yours, it moves to whichever refreshed its pages last but keeps the action of the first one. Good luck working out who is deleting your comments after that.

<a id="check"></a>
## How to check it?

1. Make sure the account is set to the "Pause" action.
2. Write a comment under a post of your page from the profile the app was created with. It gets through even if the app isn't published yet.
3. On the module's screen click "Requests". There should be a row with the "Comment" type and the code 200.
4. Go back and click "Comments". Your comment should be there with the "Visible" status.
5. Choose the real action in the account and write a new comment: one that's already recorded isn't processed again. Go by the status in the log, not by Facebook: you'll still see your own hidden comment there.

So far you've only tested yourself. Once the app is published, make sure outsiders' comments show up in "Requests" too.

**The "Comments" log** shows what became of each comment: the time, the page, the author with a link to their profile, the first 80 characters of the text and the status - "Visible", "Hidden", "Deleted", "Hidden + author blocked" or "Error". You can filter the records by account, page and status. The log doesn't say what caused an error, and the tracker won't take on such a comment a second time.

![The "Comments" log: filters by account, page and status and six comments with all five statuses](img/fbmod-comments.png)

**The "Requests" log** shows everything Meta has sent. Besides comments there are reactions, posts and other events, and that's normal: the "Type" column tells you what exactly arrived. A code stands next to it:

| Code | What it means |
|---|---|
| 200 | All accepted |
| 404 | "Page not found": the module has no such page |
| 403 | "Foreign page": another tracker account added it |
| 400 | "Empty request": something with no content arrived |

The "Show" button opens what was sent in full.

![The "Requests" log: filters by page and error and eight requests of the types "Comment", "Reaction" and "Multiple events", with the codes 200, 404 and 403 and a "Show" button](img/fbmod-requests.png)

Both logs are kept for 14 days. If you delete an account, its records in "Comments" go with it.

<a id="trouble"></a>
## If comments aren't being hidden

- **"Requests" is empty.** The notifications aren't reaching the tracker. Check these in order:
    - whether the page is subscribed: look at the "Subscribed" column and, if it isn't, click "Refresh pages",
    - whether the address passed the check in Meta and matches the one now on the module's screen,
    - whether your own domain has the "OK + SSL" status,
    - whether the app is subscribed to the `feed` field,
    - whether this is the app the token was issued through,
    - whether the app is published.
- **Your own comments arrive, other people's don't.** The app isn't published. If it is, see in the Meta dashboard whether it asks for App Review for these permissions.
- **It's in "Requests" but not in "Comments".** There are three reasons:
    - going by the "Type" column, it isn't a new comment but a reaction, a post or an edit, so there's nothing to moderate,
    - the account is paused,
    - the code is 404 or 403: your tracker account doesn't have this page.
- **The "Visible" status.** The account is set to the "Pause" action.
- **The "Error" status.** Most often the token or the permissions are to blame. Issue a new token with all the permissions, [replace the old one](#expiry) and click "Refresh pages". The comment that failed you'll have to hide by hand.

> [!WARNING]
> **Important!** Moved to a new Meta app? "Subscribed" will stay green, but the new app will receive nothing. Delete the account and add it again. Its comment log will be lost along the way.

<a id="expiry"></a>
## When the token runs out

You can see when a token expires in the "Expires" column, and three days before the end the date changes colour. Once an hour the tracker checks the tokens of the accounts that are switched on, and the magnifying glass button checks one right now.

To replace a token:

1. Get a new one and extend it, that's [steps 3 and 4](#token).
2. Click the edit button in the account's row, paste the token and save.
3. Click "Refresh pages". Without this the pages keep their old access keys.

The "Invalid" status doesn't switch the module off: it keeps trying with the old page keys. Just don't count on it.

So that you don't learn of a dead token from a fresh batch of hate under your ad, set up notifications in Telegram. The bot here belongs to the module alone, the tracker's [Telegram bot](tgbot.md) has nothing to do with it.

1. Create a bot in [@BotFather](https://t.me/BotFather) and copy its token.
2. Write to your bot first, or it won't be able to answer you. If you want the notifications in a channel, add the bot there as an administrator.
3. Find out the Chat ID, from [@userinfobot](https://t.me/userinfobot) for example. A channel's starts with `-100`.
4. On the module's screen click "Notifications", fill in "Bot Token" and "Chat ID" and click "Send test". This saves the settings too.

If the tracker's server can't reach Telegram, set the "Proxy server". To switch the notifications off, clear both "Bot Token" and "Chat ID": with only one of the two filled in, the settings won't be saved.

The bot writes when the hourly check notices that a token has broken or started working again, and in the last three days before it expires it reminds you daily. If you're the first to spot the new status, after clicking the magnifying glass button or saving the account, there will be no message about it. The bot keeps quiet about the comments themselves: otherwise you'd have turned it off by lunchtime.

<a id="team"></a>
## Team moderation

This section is for team leads. The "Team" block has a "Facebook Moderation" of its own: with its own accounts, logs, webhook address, domains and bot. Everything is set up just as in the personal section, only give the team a Meta app of its own.

The team moderates the pages of the accounts added here, not in the members' personal tracker accounts. A page a member has already connected won't go to the team until they delete their account in the module. After that, click "Refresh pages" on the team's account.

The other team sections of the modules are listed on the [teamwork](team.md#modules) page.
