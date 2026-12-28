# BIGO pixels

The tracker sends your conversions to BIGO Ads by itself, straight from the server, with no code on your pages. When a lead comes in, goes on hold or gets approved, BIGO learns which click brought it and can take that into account when showing your ads. All you have to do is add a pixel once and pass the click ID in the ad link.

This is an add-on module: if there's no "BIGO pixels" item in the menu, your tracker doesn't have the module, so ask your administrator.

<a id="when"></a>
## What is the module for?

The event goes out from the tracker server, so there's nothing to insert into your landing pages and "Thank you" pages, and an ad blocker doesn't get in its way. An approval that comes in a few days after the click, by a [postback](postback.md) from the affiliate network for example, will reach BIGO too.

Don't confuse the module with the [tracker pixel](pixel.md): that one sits on a page and brings a conversion into the tracker, while the module passes it on, to BIGO.

There are also [flow postbacks](tags.md#postback), but for them you have to put a link together yourself and repeat it in every flow. The module already knows the BIGO format: you add a pixel once, and it finds its own leads across all your flows.

<a id="prepare"></a>
## What to prepare

The only thing you need from BIGO Ads is the **Pixel ID**. Unlike with [Facebook](fbpix.md#prepare) and [TikTok](ttpix.md#prepare), you won't need a token: BIGO accepts server events without one.

Where to get the ID is described step by step at the end of the page, in "[How to get the pixel ID in BIGO Ads](#get)". The test event and the campaign settings are there too.

<a id="link"></a>
## Which pixel gets the lead?

The easiest way is to choose the pixel by the domain you send traffic to. You name the domain in the pixel, and all your leads from it, whatever flow they come from, go to that pixel. There's nothing to add to the ad link for the pixel itself.

**Which domain to enter?** The one in your ad link: a [parked](domain.md#parking) one, or the domain of your own server if traffic goes to a [downloaded flow file](flows.md#link). Even when a redirect then takes the visitor to the affiliate network's page, enter your domain, not theirs. It's easy to check: the Leads list has a "Domain" column, and the value in the pixel must match it character for character. That means no `https://` or slashes, `www.` only if it's there too, and a Cyrillic domain written as `xn--...`.

**Several pixels on one domain?** Then choose them by a [tag](tags.md#tags) of the ad link, usually UTM Medium. Pass the pixel ID in it: add `utm_medium` with this ID to the link, or enter it in the "UTM Medium" field of the flow's "Tags" block and copy the link again. Instead of the ID you can pass a value of your own, the name of your setup for example. Then enter the same value in the pixel's "Value" field. The two must match exactly. And don't set up a pixel chosen by this domain next to the tag ones: it takes all the leads from the domain, so they would go to it as well.

The **BIGO click ID**, though, is always needed in the link, however the pixel is chosen. Add the `bbg=__BBG__` parameter to it, and the network itself replaces `__BBG__` with the click ID:

```url
bbg=__BBG__
```

> [!WARNING]
> **Important!** The parameter must be called exactly `bbg`: the tracker won't take the ID from `my_bbg` or any other variation. And don't leave click parameters of other networks in the link, such as `fbclid`, `gclid` or `ttclid`: the tracker remembers only one click ID and will take the wrong one instead of `bbg`.

<a id="add"></a>
## Adding a pixel

1. Open the "BIGO pixels" section and click "Add". The section is in the menu among the tracker sections or in "Tools".
2. Enter the "Pixel ID".
3. Choose `domain` in "Tag" and enter your domain in "Value", `land-cats.example` for example. Don't leave it empty, or the pixel won't catch a single lead. If you choose [by a tag](#link), pick the one the ID comes in and leave "Value" empty. If you pass a value of your own instead of the ID, enter that value.
4. Choose the [events](#events) for the "New", "Hold" and "Approve" statuses. Only one is chosen in advance: "Form Submission" for a new lead.
5. In "Conversion page URL", which is the page address that goes out with the event, enter the same domain, this time as an address: `https://land-cats.example/`. If the pixel isn't chosen by the domain, put `https://{host}/`. These macros work in the address: `{host}` (the domain the lead came from), `{subid}`, `{customer}`, `{utm_source}`, `{utm_campaign}`, `{utm_content}`, `{utm_term}`, `{utm_medium}` and `{data1}` - `{data5}`. For a lead without a domain `{host}` comes out empty, so for such leads enter a fixed address of your own page. The form accepts an empty field too, and then the event goes out with no address.
6. Click "Add". The pixel is on and waiting for leads.

![The "New pixel" window for BIGO: pixel ID, the domain tag with the value land-cats.example, goals, the proxy server, the Form Submission event for a new lead and the conversion page URL https://land-cats.example/](img/bgpix-form.png)

The rest is optional:

- **Work only with goals selected below** - this block appears if you have [goals](goal.md) set up. Tick the ones you need, and the pixel will take only leads with them. With nothing ticked, all leads are sent.
- **Proxy server** - if this pixel's requests have to go through your proxy. Format: `proto://user:pass@host:port` or `host:port:user:pass`, and you can leave out the login and password.

**The domain and the pixel ID aren't the only ways to split leads.** Choose another attribute in "Tag" and enter in "Value" exactly what should come in it:

- `flow` and the flow number - the leads of that flow. The number is in the "#" column of the flow list, the letters from the link won't do.
- `way` and the way number - the leads of that way. The number is in the title of the [way settings window](split.md#ways).
- `subid`, any UTM tag or `data1` - `data5` and a label of your own - the leads that brought it in that tag.

With a flow or a way you don't need a tag in the link either, but `bbg` is always needed. If a lead matches several pixels, each of them sends the event.

In the list you can search for pixels by ID, tag, value and status. That's also where you edit, delete and pause a pixel: "Disable" stops the sending, "Activate" puts it back to work. Need a similar one? Click "Clone": a new pixel opens with the same settings, and all that's left is to change what's different.

<a id="events"></a>
## Which events are sent

For each of the three statuses you choose a BIGO event or "dont send":

- **New** - the lead has just come in.
- **Hold** - the lead has gone on hold.
- **Approve** - the lead has been approved.

The pixel doesn't report cancelled and trash leads. But a lead that comes in already cancelled or as trash is still new to the pixel, and the event from the "New" field goes out for it.

The event list includes, for example, "Form Submission", "User Registration", "Add to Cart", "Place an Order" and "Complete Payment". Take the one your campaign is optimized for. If you set the same event for several statuses, BIGO may get it several times for one lead. The pixel list shows the codes of the events rather than their names: `form` is "Form Submission", `ec_purchase` is "Complete Payment".

> [!WARNING]
> **Important!** Hold and approve fire only when the status of a lead changes. If the affiliate network sends a lead that is already approved or on hold, it's new to the pixel, and just one event goes out - the one from the "New" field. For a network like that, put the event you need right there.

The tracker remembers the click ID when the visitor follows the link and stores it with the lead. The event goes out with it, and that's how BIGO finds out which click brought the conversion. The pixel skips leads without a click ID.

Also sent with the event are the lead number, the visitor's IP address and browser, and the amount: the order amount or, without one, the lead price. If there is neither, 10 is sent. The customer's name, phone and email are not sent to BIGO.

<a id="check"></a>
## How to check it?

The icon in the pixel list shows how the last send ended:

| Icon | What it means and what to do |
|---|---|
| Not checked yet | The pixel hasn't sent anything yet. If you already have leads, go through the list below |
| Works normally | BIGO accepted the event |
| Pixel not found | BIGO doesn't know this ID: check that it's entered correctly |
| Invalid click ID | BIGO didn't accept the `bbg`. Check whether the link has click parameters of other networks, and whether a link shortener, a redirect or a script on the landing page cuts it short. It also happens after a link with `__BBG__` has been opened by hand: there is nobody to replace the macro, so the macro itself is sent |
| Invalid parameters | BIGO rejected the event for another reason: read the response in the log |
| Network problems | No readable answer came from BIGO. If the pixel has a proxy, check it |

![BIGO pixels: the search form and six pixels with different tags and status icons, one paused. The events are shown as codes](img/bgpix-list.png)

The icon will update with the next send, and until then it stays as it was, even if you've already fixed everything. Look for past errors in the "Outgoing postbacks" log ([how to use it](tags.md#log)), every send goes there. BIGO answers with code 200 even when it refuses, so look not at the code but at the response itself: click "Show" in the "Info" column. An accepted event has `"code": 1` in the response, a refused one has the reason there.

If there's no record in the log, the pixel hasn't sent anything at all. Check these in order:

- The ad link has `bbg=__BBG__`: a lead without a click ID isn't sent. To test this you need a click from an ad or from [BIGO's test tool](#test): open the link yourself, and you won't get a real ID.
- The pixel is on: a disabled one is marked with a pause icon in the list. A pixel created by the [AI assistant](aibot.md#actions) starts out disabled.
- A pixel chosen by the domain: the "Domain" column of the Leads list shows exactly what the pixel's "Value" says. If it's empty there, such a pixel won't see the lead: that happens when [click storing](filter.md#privacy) is off in the flow or the way, or the lead was created without a click and without a domain, through the API or [by flow ID](postback.md#noclick) for example.
- A pixel chosen by a tag: the lead's tag holds exactly what the "Value" field says or, if that's empty, the pixel ID.
- An event is chosen for the lead's status, not "dont send". A lead that came in already approved or on hold [counts as new](#events).
- The lead's goal is among the ticked ones, if you've limited the pixel to certain goals.
- The lead is yours: a personal pixel doesn't see the leads of other team members.

<a id="team"></a>
## Team pixels

This section is for team leads. The "Team" block has "BIGO pixels" of its own. They are set up the same way as personal ones but work with the leads of all [team](team.md#modules) members: you add a pixel once, and all the members have to do is send traffic to its domain and not forget `bbg`. If the pixel is chosen by a tag, they need to pass the right ID or value in it.

Personal pixels keep working all the while. If a lead matches both a personal pixel and a team one, both send the event. So don't add the same pixel to both sections: your conversions will go out twice.

What a team pixel sends is recorded in the log of the member whose lead it is. In your own log you'll see only what was sent for your own leads.

A team pixel compares goals by code, so the members' [goal codes](goal.md#setup) must match yours. A team pixel with goals that was set up long ago may compare the goal's number, not its code: open it and save it again.

<a id="get"></a>
## How to get the pixel ID in BIGO Ads

You need a BIGO Ads ad account that has passed verification, preferably the one you're going to run traffic from. The account is created in the Business Center, and for the verification BIGO asks for the company name, a promotion link, target countries, a category and a license. The link in your campaign has to match a promotion link of the account, or the campaign may not start. An account can hold several such links, so add the one you're going to run traffic to as well.

BIGO Ads changes its interface from time to time: if the names don't match, look for pixels in the "Library" section.

1. Sign in to your BIGO Ads account, open "Library" - "Website Pixel" and click "Create".
2. Name the pixel and choose "Manual Setup" - "Bigo Pixel+Event_API": this option also covers events sent from a server.
3. In the event list, tick the ones the tracker is going to send, "Form Submission" to begin with (a form filled in on your site). There you also decide whether to count every event or one per user.
4. Specify that the events will come through the "Events API". You don't need to put any event codes on your sites. The pixel base code isn't required either, though BIGO recommends adding it to the landing page so that the algorithm can find matching traffic more easily.
5. Copy the Pixel ID, a long number. It's also in the base code you get in the account, in the line `bge('init', "…")`.
6. Enter the ID in the form when [adding the pixel](#add).

The details are in [BIGO's Web Events API article](https://bigoads.com/help/detail?id=111&moduleId=11&articleId=2&currentLan=EN&isPreview=0).

<a id="test"></a>
### A test event

Once the pixel is [added to the tracker](#add) and [the ad link](#link) has all it needs, check the whole chain before you launch:

1. Wait a few minutes after creating the pixel.
2. In the account's pixel list, click the name of your pixel, then "Test Pixel" (the button may also be called "Check Pixel code installation"), and wait until the test page has loaded.
3. Paste the whole ad link, with `bbg=__BBG__` and, if the pixel is chosen by a tag, the tag too, into the landing page address field: BIGO puts its own value in place of the macro.
4. Click the button that lights up, it may be called "Send Test Traffic". Your landing page opens: leave a test order on it. It will be a real lead and may reach the affiliate network, so fill in the form with obviously fake test data. If the flow filters don't let your computer through, copy the test link from the test page and open it on a suitable device.
5. Go back to the tracker: the "Works normally" icon on the pixel means BIGO accepted the event. It may also show up on the test page with the status "Success". The "Refresh Results" button updates the list there.

<a id="campaign"></a>
### The campaign in BIGO Ads

1. Set the advertising objective to "Conversion".
2. In the ad group, enter the ad link as the landing page address, turn on "Website Pixel", choose your pixel and the event to optimize for - the same one the tracker has for the status you want.
3. Set the optimization goal to "Conversion" and the bidding model to oCPC.

BIGO only offers events for optimization that have already reached the pixel or have passed the test. So start with "Form Submission", and "Complete Payment" for an approve will appear in the list after the first such event.

[BIGO pixels through the API](../../references/api-bgpix.md)
