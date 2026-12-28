# Facebook pixels

The tracker sends your conversions to Facebook by itself, straight from the server, with no code on your pages. When a lead comes in, goes on hold or gets approved, the pixel receives the event you've chosen for that.

This is an add-on module: if there's no "Facebook pixels" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="when"></a>
## What is the module for?

An ordinary pixel fires in the visitor's browser, where an ad blocker can cut it out. And by the time the approval comes in, the visitor is usually long gone. The module sends the event from the server, and the browser has no part in it.

Don't confuse the module with the [tracker pixel](pixel.md): that one sits on a page and brings a conversion into the tracker, while the module passes it on, to Facebook.

You can also manage without the module and send events with a [flow postback](tags.md#postback) to a [link for Facebook events](tags.md#facebook). But you'd have to put such a link together by hand and enter it in the flow. With the module you add a pixel once, and it finds its own leads across all your flows.

> [!WARNING]
> **Important!** Only one thing should send each conversion to a given pixel. If you set up both a postback and the module, it will go out twice. The same goes for Meta Pixel code on your pages: if it reports the same event to this pixel, `Lead` on a "Thank you" page for example, Facebook won't recognize the repeat and will count the conversion twice. Remove that event from the page code or choose "dont send" for it in the module. The module doesn't send page views (`PageView`), so their code can stay.

<a id="prepare"></a>
## What to prepare

For each pixel you need two things from Facebook: the **Pixel ID** (it's a number) and the **pixel API token**. Where to get them is described step by step at the end of the page, in "[How to get the ID and token in Facebook](#get)".

<a id="link"></a>
## Which pixel gets the lead?

The easiest way is to choose the pixel by the domain you send traffic to. You name the domain in the pixel, and all your leads from it, whatever flow they come from, go to that pixel. There's nothing to add to the ad link.

**Which domain to enter?** The one in your ad link: a [parked](domain.md#parking) one, or the domain of your own server if traffic goes to a [downloaded flow file](flows.md#link). Even when a redirect then takes the visitor to the affiliate network's page, enter your domain, not theirs. It's easy to check: the Leads list has a "Domain" column, and the value in the pixel must match it character for character. That means no `https://` or slashes, `www.` only if it's there too, and a Cyrillic domain written as `xn--...`.

**Several pixels on one domain?** Then choose them by a [tag](tags.md#tags) of the ad link, usually UTM Medium. Pass the pixel ID in it: add `utm_medium=1234567890` to the link, or enter the ID in the "UTM Medium" field of the flow's "Tags" block and copy the link again. Instead of the ID you can pass a value of your own, `diet1` for example. Then enter the same value in the pixel's "Value" field. The two must match exactly. And don't set up a pixel chosen by this domain next to the tag ones: it takes all the leads from the domain, so they would go to it as well.

> [!TIP]
> **Lifehack.** With tags, one flow can work with any number of pixels: give each ad campaign its own ID in the tag, and every lead goes to its own pixel.

<a id="add"></a>
## Adding a pixel

1. Open the "Facebook pixels" section and click "Add".
2. Enter the "Pixel ID".
3. Choose `domain` in "Tag" and enter your domain in "Value", `land-cats.example` for example. Don't leave it empty, or the pixel won't catch a single lead. If you choose [by a tag](#link), pick the one the ID comes in and leave "Value" empty. If you pass a value of your own instead of the ID, enter that value.
4. Paste the pixel API token into the "Token" field.
5. Choose the [events](#events) for the "New", "Hold" and "Approve" statuses. Only one is chosen in advance: `Lead` for a new lead.
6. Fill in the "Domain" field: this is the address of the page where the event happened. Enter the same domain, this time as an address: `https://land-cats.example/`. If the pixel isn't chosen by the domain, put `https://{host}/`: the [macro](../../references/api-fbpix.md#macros) will fill in the domain the lead came from. If your leads have no domain (typically those created through the API without it), the macro has nothing to put in, so enter a fixed address of your own page then. The form accepts an empty field too, but Facebook requires this address for every website event, and those are exactly what the module sends.
7. Click "Add". The pixel is on and waiting for leads.

![The "New pixel" window for Facebook: pixel ID, the domain tag with the value land-cats.example, goals, a masked token, the Lead and Purchase events, the domain https://land-cats.example/ and the checkboxes under it](img/fbpix-add.png)

The rest is optional:

- **Work only with goals selected below** - this block appears if you have [goals](goal.md) set up. Tick the ones you need, and the pixel will take only leads with them. This way you can, for example, send registrations and deposits to different pixels. With nothing ticked, all leads are sent.
- **Proxy server** - if this pixel's requests have to go through your proxy. Format: `proto://user:pass@host:port` or `host:port:user:pass`, and you can leave out the login and password.
- **Send hashed lead data** - on by default: the name, email and phone go along with the event. They are never sent in the clear, only as hashes.
- **Generate click ID if none present in lead** - so that leads without a click ID are sent too. What that does and doesn't give you is explained [below](#events).

**The domain and the pixel ID aren't the only ways to split leads.** Choose another attribute in "Tag" and enter in "Value" exactly what should come in it:

- `flow` and the flow number - the leads of that flow. The number is in the "#" column of the flow list, the letters from the link won't do.
- `way` and the way number - the leads of that way. The number is in the title of the [way settings window](split.md#ways).
- `subid`, any UTM tag or `data1` - `data5` and a label of your own - the leads that brought it in that tag.

With a flow or a way there's nothing to add to the link either. If a lead matches several pixels, each of them sends the event.

In the list you can search for pixels by ID, tag, value and status. That's also where you edit, delete and pause a pixel: "Disable" stops the sending, "Activate" puts it back to work. Need a similar one? Click "Clone": a new pixel opens with the same settings, and all that's left is to change the domain, the ID and the token.

![Facebook pixels: the search form and six pixels with different tags and values, one paused, with icons for lead data, click ID generation, proxy and status](img/fbpix-list.png)

<a id="events"></a>
## Which events are sent

For each of the three statuses you choose one of the 17 standard Facebook events or "dont send":

- **New** - the lead has just come in. The usual choice here is `Lead`.
- **Hold** - the lead has gone on hold.
- **Approve** - the lead has been approved.

The pixel doesn't report cancelled and trash leads. But a lead that comes in already cancelled or as trash is still new to the pixel, and the event from the "New" field goes out for it.

> [!WARNING]
> **Important!** Hold and approve fire only when the status of a lead changes. If the affiliate network sends a lead that is already approved or on hold, it's new to the pixel, and just one event goes out - the one from the "New" field. For a network like that, put the event you need right there.

The `Purchase`, `StartTrial` and `Subscribe` events also carry an amount: the lead price or, if there is none, 10.

What helps tie a conversion to a Facebook ad is the click ID, such as `fbclid`: it comes in the link along with the visitor, and the tracker remembers it. The visitor's IP address and browser are sent with the event too.

> [!WARNING]
> **Important!** The pixel skips leads without a click ID. With "Generate click ID if none present in lead" ticked, they are sent too, but the tracker makes the ID up, and Facebook won't find an ad click by it. It will tie such a conversion to an ad only if it recognizes the person by the rest of the data: email, phone, IP address and browser. If your traffic comes from Facebook ads, first find out why `fbclid` doesn't reach the tracker.

<a id="check"></a>
## How to check it?

The icon in the pixel list shows how the last send ended:

- **Not checked yet** - the pixel hasn't sent anything yet.
- **Works normally** - Facebook accepted the event.
- **Invalid parameters** - Facebook rejected the request. Check the pixel ID and read the response in the log.
- **Incorrect access token** - create a new token and paste it into the pixel settings.
- **Network problems** - no readable answer came from Facebook. If the pixel has a proxy, check it.

The icon will update with the next send, so look for past errors in the "Outgoing postbacks" log ([how to use it](tags.md#log)). Every send goes there: the address of the record ends with the pixel ID and `/events`, and inside are the data sent and Facebook's response.

![The window of a record from the outgoing postbacks log: the address with the pixel ID and /events, the token and the data of a Purchase event that were sent, and the response of Facebook](img/fbpix-log.png)

If there's no record in the log, the pixel hasn't sent anything at all. Check these in order:

- The pixel is on: a disabled one is marked with a pause icon in the list.
- A pixel chosen by the domain: the "Domain" column of the Leads list shows exactly what the pixel's "Value" says. If it's empty there, such a pixel won't see the lead: that happens when [click storing](filter.md#privacy) is off in the flow or the way, or the lead was created without a click and without a domain, through the API or [by flow ID](postback.md#noclick) for example.
- A pixel chosen by a tag: the lead's tag holds exactly what the "Value" field says or, if that's empty, the pixel ID.
- An event is chosen for the lead's status, not "dont send". A lead that came in already approved or on hold [counts as new](#events).
- The lead's goal is among the ticked ones, if you've limited the pixel to certain goals.
- The lead has a click ID, or generating one is turned on.
- The lead is yours: a personal pixel doesn't see the leads of other team members.

What reached Facebook itself shows in Meta Events Manager: the "Overview" tab of your pixel lists the event names and their counts, and "View details" next to an event shows the breakdown. The numbers don't appear at once, it can take half an hour or more. The "Test events" tab won't help: it needs a test code in the request, and the module doesn't send one.

<a id="team"></a>
## Team pixels

This section is for team leads. The "Team" block has "Facebook pixels" of its own. They are set up the same way as personal ones but work with the leads of all [team](team.md#modules) members: you add a pixel once, and all the members have to do is send traffic to its domain. If the pixel is chosen by a tag, they need to pass the right ID or value in it.

Personal pixels keep working all the while. If a lead matches both a personal pixel and a team one, both send the event. So don't add the same pixel to both sections: your conversions will go out twice.

What a team pixel sends is recorded in the log of the member whose lead it is. In your own log you'll see only what was sent for your own leads.

A team pixel compares goals by code, so the members' [goal codes](goal.md#setup) must match yours. A team pixel with goals that was set up long ago may compare the goal's number, not its code: open it and save it again.

<a id="get"></a>
## How to get the ID and token in Facebook

Both come from Meta Events Manager. You need a Meta [business portfolio](https://www.facebook.com/business/help/1710077379203657) (formerly Business Manager) that holds the pixel, and rights in it: full access or the ["Apps and integrations"](https://www.facebook.com/business/help/442345745885606) permission (formerly the developer role). Meta changes its interface from time to time: if a button isn't where you expect it, look for it by name.

1. Log in at business.facebook.com with your Facebook profile. If you have no portfolio yet, open the menu below "Home" in the top left and click "Create a business portfolio". Enter a name for it, your first and last name and your business email, click "Create" and confirm the address through the email from Meta.
2. If you have no pixel yet, [create one](https://www.facebook.com/business/help/314143995668266) (this takes full access to the portfolio). Open "Settings" → your portfolio → "Data Sources" → "Datasets & Pixels" → "+Add", enter a name, select any applicable categories and click "Create". You don't need to put any code on your site for the module.
3. Open Meta Events Manager (`facebook.com/events_manager2`), go to "Data sources" (or "Datasets") on the left and pick your pixel. Meta now calls it a dataset.
4. Copy the ID next to its name, it's on the "Settings" tab too. That is your **Pixel ID**.
5. On the "Settings" tab find the "Conversions API" section and click "Generate access token" under "Set up manually". Then follow the prompts in the pop-up.
6. Copy the token right away and keep it. If you lose it, create a new one.
7. On the "Overview" tab click "Manage Integrations", then "Manage" next to Conversions API in the window that opens. Meta creates the app and the system user itself. No App Review and no permission requests are needed.
8. Enter the ID and the token in the form when [adding the pixel](#add).

> [!NOTE]
> **No link for the token?** Then you don't have developer rights. Ask the owner of the portfolio for them ("Apps and integrations" or full access), or let them create the token and pass it to you.

[Facebook pixels through the API](../../references/api-fbpix.md)
