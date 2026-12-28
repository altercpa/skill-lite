# TikTok pixels

The tracker sends your conversions to TikTok by itself, straight from the server, with no code on your pages. When a lead comes in, goes on hold or gets approved, TikTok receives an event and can take it into account when optimizing your ads.

This is an add-on module: if there's no "TikTok pixels" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="when"></a>
## What is the module for?

The event goes out from the tracker server, so there's nothing to insert into your sites, and neither an ad blocker nor a closed tab gets in its way. An approval that comes in a few days after the click will reach TikTok too.

Don't confuse the module with the [tracker pixel](pixel.md): that one sits on a page and brings a conversion into the tracker, while the module passes it on, to TikTok.

There are also [flow postbacks](tags.md#postback), but for them you have to put a link together yourself and repeat it in every flow. With the module you add a pixel once, and it finds its own leads across all your flows.

<a id="prepare"></a>
## What to prepare

For each pixel you need two things from TikTok: the **Pixel ID** and the **pixel API token**, that is, an Events API access token. Where to get them is described step by step at the end of the page, in "[How to get the ID and token in TikTok](#get)".

If requests to TikTok have to go through a proxy, have that ready too.

<a id="link"></a>
## Which pixel gets the lead?

The easiest way is to choose the pixel by the domain you send traffic to. You name the domain in the pixel, and all your leads from it, whatever flow they come from, go to that pixel. There's nothing to add to the ad link.

**Which domain to enter?** The one in your ad link: a [parked](domain.md#parking) one, or the domain of your own server if traffic goes to a [downloaded flow file](flows.md#link). Even when a redirect then takes the visitor to the affiliate network's page, enter your domain, not theirs. It's easy to check: the Leads list has a "Domain" column, and the value in the pixel must match it character for character. That means no `https://` or slashes, `www.` only if it's there too, and a Cyrillic domain written as `xn--...`.

**Several pixels on one domain?** Then choose them by a [tag](tags.md#tags) of the ad link, usually UTM Medium. Pass the pixel ID in it:

```url
utm_medium=PIXEL_ID
```

Add this parameter to the link in your ad, or enter the ID in the "UTM Medium" field of the flow's "Tags" block and copy the link again. If your `utm_medium` is already taken by an ad network macro, use another tag.

Instead of the ID you can pass a value of your own, the name of your setup for example. Then enter the same value in the pixel's "Value" field. The two must match exactly. And don't set up a pixel chosen by this domain next to the tag ones: it takes all the leads from the domain, so they would go to it as well.

<a id="add"></a>
## Adding a pixel

1. Open the "TikTok pixels" section and click "Add".
2. Enter the "Pixel ID".
3. Choose `domain` in "Tag" and enter your domain in "Value", `land-cats.example` for example. Don't leave it empty, or the pixel won't catch a single lead. If you choose [by a tag](#link), pick the one the ID comes in and leave "Value" empty. If you pass a value of your own instead of the ID, enter that value.
4. Paste the pixel API token into the "Token" field.
5. Choose the [events](#events) for the "New", "Hold" and "Approve" statuses. Only one is chosen in advance: `Lead` for a new lead.
6. In "Conversion page URL", which is the address of the page where the event happened, enter the same domain, this time as an address: `https://land-cats.example/`. If the pixel isn't chosen by the domain, you can usually leave the field empty: the tracker sends `https://lead_domain/` itself. Enter an address of your own if you need a different one, macros work in it. It's also worth filling in the field for such a pixel if your leads have no domain (typically those created through the API without it): with an empty field the event goes out with no address, while TikTok requires one for website events. Then enter a fixed address of your own page without the `{host}` macro: it will go with all the leads of this pixel.
7. Click "Add". The pixel is on and waiting for leads.

![The "New pixel" window for TikTok: pixel ID, the domain tag with the value land-cats.example, goals, a masked token, the Lead and Purchase events and the conversion page URL https://land-cats.example/](img/ttpix-form.png)

These macros work in the page address: `{host}` (the domain the lead came from), `{subid}`, `{customer}`, `{utm_source}`, `{utm_campaign}`, `{utm_content}`, `{utm_term}`, `{utm_medium}` and `{data1}` - `{data5}`.

The rest is optional:

- **Work only with goals selected below** - this block appears if you have [goals](goal.md) set up. Tick the ones you need, and the pixel will take only leads with them. With nothing ticked, all leads are sent.
- **Proxy server** - if this pixel's requests have to go through your proxy. Format: `proto://user:pass@host:port` or `host:port:user:pass`, and you can leave out the login and password.

**The domain and the pixel ID aren't the only ways to split leads.** Choose another attribute in "Tag" and enter in "Value" exactly what should come in it:

- `flow` and the flow number - the leads of that flow. The number is in the "#" column of the flow list, the letters from the link won't do.
- `way` and the way number - the leads of that way. The number is in the title of the [way settings window](split.md#ways).
- `subid`, any UTM tag or `data1` - `data5` and a label of your own - the leads that brought it in that tag.

With a flow or a way there's nothing to add to the link either. If a lead matches several pixels, each of them sends the event.

In the list you can search for pixels by ID, tag, value and status. That's also where you edit, delete and pause a pixel: "Disable" stops the sending, "Activate" puts it back to work. Need a similar one? Click "Clone": a new pixel opens with the same settings, and all that's left is to change what's different.

![TikTok pixels: the search form and six pixels with different tags and values, one paused, with proxy and status icons](img/ttpix-list.png)

<a id="events"></a>
## Which events are sent

For each of the three statuses you choose one of the 23 TikTok events or "dont send":

| Lead status | Pixel field | Initially |
|---|---|---|
| A new lead has come in | New | `Lead` |
| Gone on hold | Hold | not sent |
| Approved | Approve | not sent |

The pixel doesn't report cancelled and trash leads. But a lead that comes in already cancelled or as trash is still new to the pixel, and the event from the "New" field goes out for it. If you want to optimize your ads for purchases rather than for orders placed, set the `Purchase` event for approve.

> [!WARNING]
> **Important!** Hold and approve fire only when the status of a lead changes. If the affiliate network sends a lead that is already approved or on hold, it's new to the pixel, and just one event goes out - the one from the "New" field. For a network like that, put the event you need right there.

`CompletePayment`, `SubmitForm`, `PlaceAnOrder` and `ClickButton` in the list are old names. Instead of the first two, use `Purchase` and `Lead`.

These go along with the event:

- **Lead number** as the event ID. If a TikTok browser pixel sends the same event with the same number, the conversion won't be counted twice.
- **Amount** - the order amount or, without one, the lead price. If there is neither, 10 is sent. The default currency is USD.
- **Conversion page address** - the one from the pixel or, if the field is empty, `https://lead_domain/` when the lead has a domain.
- **Click ID** `ttclid`. TikTok adds it to the link by itself, and the tracker remembers it. Leads without it are sent too.
- **Visitor data** - the IP address, the browser, an external ID (the hashed lead number), and also the lead's phone and email, these two only in hashed form.

TikTok uses `ttclid` and the visitor data to try to tie the event to a person and an ad, but it doesn't always succeed. Check in TikTok Ads Manager that the conversions are credited to your ads.

<a id="check"></a>
## How to check it?

Wait for a lead or place a test order through your ad link. Bear in mind that TikTok will take the test lead for a real one. The icon in the pixel list shows how the last send ended:

| Icon | What it means and what to do |
|---|---|
| Not checked yet | The pixel hasn't sent anything yet |
| Works normally | TikTok accepted the event |
| Incorrect access token | The token is wrong, has expired or has no rights to this pixel, for example it comes from another ad account. Check the pixel ID and, if it's right, create a new token in the pixel's account and enter it in the pixel |
| Invalid parameters | TikTok rejected the event because of the data or parameters of the request, or for another reason: read the response in the log |
| Network problems | No readable answer came from TikTok. If the pixel has a proxy, check it |

The icon will update with the next send, so look for past errors in the "Outgoing postbacks" log ([how to use it](tags.md#log)). Every send goes there, as a separate row with an address at business-api.tiktok.com.

> [!WARNING]
> **Important!** The surest sign of whether the event was accepted is the server response: click "Show". An accepted event has `code` equal to `0`. A refused one has another number there, with the reason in `message`. The response code of a refusal is usually 400 or 401.

If there's no record in the log, the pixel hasn't sent anything at all. Check these in order:

- The pixel is on: a disabled one is marked with a pause icon in the list.
- A pixel chosen by the domain: the "Domain" column of the Leads list shows exactly what the pixel's "Value" says. If it's empty there, such a pixel won't see the lead: that happens when [click storing](filter.md#privacy) is off in the flow or the way, or the lead was created without a click and without a domain, through the API or [by flow ID](postback.md#noclick) for example.
- A pixel chosen by a tag: the lead's tag holds exactly what the "Value" field says or, if that's empty, the pixel ID.
- An event is chosen for the lead's status, not "dont send". A lead that came in already approved or on hold [counts as new](#events).
- The lead's goal is among the ticked ones, if you've limited the pixel to certain goals.
- The lead is yours: a personal pixel doesn't see the leads of other team members.

<a id="team"></a>
## Team pixels

This section is for team leads. The "Team" block has "TikTok pixels" of its own. They are set up the same way as personal ones but work with the leads of all [team](team.md#modules) members: you add a pixel once, and all the members have to do is send traffic to its domain. If the pixel is chosen by a tag, they need to pass the right ID or value in it.

Personal pixels keep working all the while. If a lead matches both a personal pixel and a team one, both send the event.

What a team pixel sends is recorded in the log of the member whose lead it is. In your own log you'll see only what was sent for your own leads.

A team pixel compares goals by code, so the members' [goal codes](goal.md#setup) must match yours. A team pixel with goals that was set up long ago may compare the goal's number, not its code: open it and save it again.

<a id="get"></a>
## How to get the ID and token in TikTok

Both come from TikTok Events Manager. You need a TikTok Ads Manager ad account and the "Admin" or "Operator" role in it: without such a role you can't create a token. TikTok changes its interface from time to time: if a button isn't where you expect it, look for it by name.

1. Log in to TikTok Ads Manager, open "Tools" and choose "Events" (the item may also be called "Events Manager"). This is TikTok Events Manager, and you can also find it in the app switcher menu in the top left corner.
2. If you have no pixel yet, click "Connect data source", choose "Web", enter the address of your website and pick "Manual Setup", then **Events API only**: there's no code to put on your pages. If they will have the TikTok browser pixel too, take **TikTok Pixel + Events API**. Name the pixel and create it. The module doesn't need you to set up events in the wizard.
3. Open "Data sources" on the left and find your pixel. Under its name is the **Pixel ID**, a string of Latin letters and digits. Copy it: that is your **Pixel ID**.
4. Click the pixel name and open "Settings".
5. In the Events API section click "Generate Access Token". The token appears at once. You don't need to register a developer app for this.
6. Copy the token and keep it. It is the key to your pixel: don't publish it or send it to outsiders.
7. Enter the ID and the token in the form when [adding the pixel](#add).

> [!NOTE]
> **Can't create a token?** Then you don't have the role for it. Ask the account administrator for it, or let them create the token and pass it to you.

> [!WARNING]
> **Important!** A token from Events Manager works only for the pixels of the same ad account. If the pixel and the token come from different accounts, TikTok won't accept the event, and the list will show "Incorrect access token".

You can see whether the events arrived in TikTok itself too: on the "Overview" tab of your pixel, "Connection Method" shows "Server", or "Server & Browser" if a browser pixel works as well. The data doesn't appear at once. The "Test events" tab won't help: it needs a test code in the request, and the module doesn't send one. To see what TikTok replied to the tracker, look [in the log](#check).

TikTok has its own [help article](https://ads.tiktok.com/help/article/get-started-pixel?lang=en) on connecting a pixel.

[TikTok pixels through the API](../../references/api-ttpix.md)
