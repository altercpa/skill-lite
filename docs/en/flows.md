# Flows and traffic

Flows are the backbone of the tracker. All our traffic goes through them: a flow decides what the visitor gets to see and keeps score of how that turned out. There's no limit on the number of flows, unless your tariff plan sets one. The amount of traffic is limited only by the power of your main server.

<a id="create"></a>
## Creating a flow

You don't have to set up much to get your first working link:

1. Open the "Flows" section and click "Create new flow" above the table.
2. Name the flow: the name is what you'll search the list by.
3. Say where the traffic should go: choose a [site from the storage](sites.md) or enter a link and pick a [working method](method.md#available) for it. The "Site" field shows up when there's a suitable site in the storage.
4. Click "Create new flow" in the window. You'll land on the flow settings page.
5. Copy the address from the "Your flow URL" field and start sending traffic.

![The new flow window: the name Meow-meow, the "Site" field, the URL, the working method and the simplified mode box](img/flows-add.png)

Just getting started and don't need split tests yet? Tick "Simplified flow setup mode" in the creation window. Such a flow has just one way, and you change its site, link and method right on the flow page, with no extra settings. Once you feel like testing, click "Switch to split testing mode": everything you've set up is kept. There's no button to go back.

> [!NOTE]
> There's no "Save" button on the flow page: every change is saved by itself as soon as you've changed a field and left it. The flow link field tells you how it went: green means saved, red means something went wrong.

<a id="list"></a>
## The flow list

The "Flows" section shows how every flow is doing:

- **CR, EPC and %** - conversion rate, earnings per click and approval rate for the last three days. Hold counts as approval.
- **Cash** - everything the flow has earned over its whole lifetime.
- **Code** - the flow's character code. It's part of the link and is needed for the [API](../../references/api.md), and it can't be changed.
- **URL** - the flow link, domain included. The buttons in the same row open it in a new window or copy it to the clipboard.

To find the flow you need, search by name or code. The row also has buttons for the flow's statistics and settings, plus two more that are worth knowing about in advance:

- **Clone** - found a winning setup and want the same one for another geo? Enter a new name: the clone gets all the settings and ways, but its figures start from zero.
- **Delete** - removes the flow along with its ways, with no way to get it back. The statistics don't disappear from the database, though.

The "Postbacks" button above the table shows your personal addresses for receiving [postbacks](postback.md) from affiliate networks. If you're in a team, the team addresses are there too: they accept the clicks of the whole team.

![The flow list: the code, CR, EPC, approval, cash and link of every flow, with the action buttons in each row](img/flows-list.png)

<a id="ways"></a>
## Ways in the flow

A flow consists of one or more ways. A way is what the visitor ends up seeing: a site from the storage or a link with its own working method, plus a [second step](split.md#step2) for a prelanding-landing combo. The first way appears by itself when the flow is created. Add more with the "Create new way" button below the table of ways: to compare landing pages, to send different geos their separate ways or to keep a fallback. How to set them up, filter them, limit them with caps and rotate them by algorithms is covered on the split testing page.

> [!NOTE]
> Came over from another tracker, where everything looks familiar but goes by a different name? Some trackers call a flow a campaign, and a way - a flow. And their sites go by the name of offers. Same stuff, just different signs on the door. If our names are really more than you can bear, switch to [inclusive design](lighter.md): there a flow is honestly called a campaign, a way a stream and a site a landing. It's an add-on module, so your tracker may not have it.

[Learn more about ways and split tests](split.md#ways)

<a id="link"></a>
## Link and local file

There are two options for using a flow. Both run on the same mechanism and give the same result, so take whichever suits you.

- **By link** - take the flow link and send traffic to it. The link is served by the central server or your [site storage](sites.md), so there's nothing to set up on your side.
- **As a local file** - click "Download file" on the flow page, put the `index.php` you get on your own server or ordinary PHP hosting, and send traffic to your own address. The tracker takes care of visit analytics, the file on your server takes care of loading and showing the content. Very handy for spreading responsibility across different servers. Also, the [Open local file](method.md#local) method works only this way, with a downloaded file: by link it's a no-go, both from the central server and from a site storage.

The file remembers the trafficback as it was at the moment of download: if the tracker suddenly stops answering, that's what the visitor will see. If it's a site from a storage on the same server as the tracker, take the bundle instead (more on it below), otherwise the site will go down together with the tracker. Changed your white site or trafficback link? Download the file again.

> [!TIP]
> **Ready-made bundle: all I own, I carry with me**
>
> Want the sites from the storage to open from your server too? Click "Download bundle". You'll get a ZIP archive with the client file and all the sites of the flow: those of the ways, the second steps and the trafficback. Unpack the whole thing into a folder on your hosting. The trafficback site, or failing that one of the way sites, goes to the root, and the others to folders of their own.
>
> Using a [second step](split.md#step2)? Link from the prelanding to the landing page with the `{local}` macro, not `{next}`: `{next}` will take the visitor off to the flow's domain, while `{local}` keeps them on your hosting. It doesn't matter where the prelanding sits, in the root of the bundle or in a folder of its own. Just write the macro on its own, with nothing in front: both `page.php{local}` and `/{local}` break the link.
>
> **Pros**:
>
> - For working with Google, the bundle is exactly what we recommend: it's the most stable and reliable option.
> - All the files are in one place.
> - Any hosting with PHP 7 or newer and the cURL extension will do.
>
> **Con**: the sites in the archive are copies. Fixed something in the storage? You'll have to download the whole bundle again. Same goes for new sites: picking one in the flow won't magically slip it into a bundle you've already downloaded - the space-time continuum, blast it, won't let us play with time. Until you download it again, the file will pull the new site from the storage by link, and `{local}` won't work on a site fetched that way. As for way links, filters and other settings, it asks the tracker for those on every visit anyway, so there's nothing to download for them - apart from the fallback trafficback mentioned above.

![The top of the flow settings: the flow URL, the buttons to download the file and the bundle, a way with a site from the storage and a domain that is chosen but not glued yet](img/flows-link.png)

<a id="domains"></a>
## Domains and binding

When working by link, we don't recommend using the system domain - it may end up on the blacklists of ad networks. Be sure to [park domains of your own](domain.md), then pick the one you want in the "Domain" field on the flow page: the link changes right away.

A domain can also be [bound to the flow](domain.md#glue) with the button in the "Glue to flow" field. The flow then opens on the domain's main page, with no extra characters in the path.

[Learn more about domain parking](domain.md)

<a id="filtering"></a>
## Traffic filtering

In the "Cloak and filters" block, tick whom to screen out: bots, [blacklisted](blacklist.md#use) addresses, foreign countries and languages (for these, list your own in the "Countries allowed" field, otherwise nobody counts as foreign), visits without an ad ID. Set the trafficback there too - the site or link where unwanted visits will go (in the tracker these are the "White site" and "White page URL" fields). Already have a [filter campaign](start.md) set up? Then skip the checkboxes and just choose it in the "Connect to traffic filter" field.

[Learn more about traffic filters](filter.md#setup)

<a id="integration"></a>
## Integration with affiliate networks

The tracker's number one job is to get notified about successful actions in target networks. For that, you need to pass the click ID to the affiliate network and [set up a postback](postback.md) that it will use to send this ID back.

1. In the "Integration" block, choose your network in the "Network template" field.
2. Tick "Automatically add click ID macro to the way links". It's about links only: sites from the storage and local files get the click ID through the [code of the site itself](prepare.md#click). If there's a sample form field for the chosen network, the tracker shows it right here.
3. Copy the postback or postbacks from the fields below and set them up in the affiliate network.

Your network isn't on the list? Leave "Use manual settings", put the `{click}` macro into the way link yourself and take the "Postback example".

If your network doesn't support proper postbacks, you can turn on tracking [with pixels](pixel.md). To do this, tick "Allow tracking via pixels" and copy the code from the "Pixel example" field into your network.

![The "Integration" block: the chosen network template, both boxes ticked, the global postback, the pixel example and the sample form field](img/flows-network.png)

[Learn more about incoming postbacks](postback.md)

<a id="tags"></a>
## Postbacks and tags

To figure out later which campaign and which creative bring in the money, tag your traffic. Whatever you enter in the "Tags" block, the tracker adds to the flow link by itself: put your ad network's macros there and copy the link again. You don't even have to fill it in by hand - the "Setup traffic source" button will do it [from a template](tags.md#auto).

[These seven tags](tags.md#tags) make it into the [statistics](stats.md#clicks):

- **SubID** - the `subid` parameter.
- **UTM Source** - the `utm_source` parameter.
- **UTM Campaign** - the `utm_campaign` parameter.
- **UTM Content** - the `utm_content` parameter.
- **UTM Term** - the `utm_term` parameter.
- **UTM Medium** - the `utm_medium` parameter.
- **Customer** - the `customer` parameter. It has no field of its own, so add it to the link by hand.

The statistics also have the domain the visit came to. Other tags play no part in building them. There's no point putting some `sub1` or `s2` into the link, we won't count them. That's what `data1` - `data5` (or `d1` - `d5` for short) are for: stuff any data of your own in there, they have their own fields in the "Tags" block. They don't go into the statistics either, but they come in handy in postbacks.

For the tracker to count your [spend](spend.md#link), give it the cost per click: put the ad network's macro into the "Cost per click macros" field and choose the currency in the "Currency" field. In the link these are the `cpc` and `cur` parameters, and for dollars `cur` isn't needed.

In postbacks, for optimizing mobile apps or ad networks, for example, you can also use the ad click ID from the `fbclid`, `gclid`, `adclid`, `clid`, `adid` and [other](macros.md#macros) parameters. You won't find it in the statistics either.

And in the "Postbacks" block you set up the feedback: the tracker itself reports leads to the outside world, to an ad network, for example. There's a global postback for any change of a lead and separate ones for a new lead, hold, approve, cancel and trash. [When each of them fires](tags.md#postback).

![The "Tags", "Postbacks" and "Hidden data" blocks: Facebook macros in the tags, the cost per click in euros, a new lead postback and one hidden value](img/flows-tags.png)

[Learn more about outgoing postbacks](tags.md#postback)

<a id="hidden"></a>
## Hidden data

Sometimes a site or a link needs to get something the visitor has no business seeing in the address bar: analytics system IDs or links to showcase pages. Put it into the "Hidden data" block, which has six fields, and insert it wherever you like with the `{hide1}` - `{hide6}` macros. These values don't show up in the flow link.

You can set the values both in the flow and in a way. Whatever is entered in the flow applies to all ways and to the trafficback. A [way](split.md#ways) has the same fields of its own: a value set in the way replaces the flow's one, while an empty way field leaves what the flow says. So you write an analytics ID once in the flow, and everything special goes into the ways.

These macros are filled in wherever all the others are: in a way or trafficback link, on a page fetched by a content request, on a site from the storage, in a local file and in a downloaded bundle. Just bear in mind that with a redirect link, the value ends up in the address bar of the target site. And write the values as plain text: the tracker cuts out HTML tags when saving.

With these fields one and the same site behaves differently in different ways: it changes the headline and the pictures, shows or hides a button, plugs in a pixel of its own. Ready-made tricks with code are gathered on the macros page.

[What to hide in hidden data](macros.md#hidden)

<a id="macros"></a>
## Macros in the link

You can write macros in way and trafficback links: at the moment of the visit, the tracker swaps them for real values. For example, `https://example.com/land?sub={click}&country={geo}` will pass along the click ID and the visitor's country. All the macros, conditional blocks and tricks with them are gathered on a separate page.

[Full list of macros](macros.md#macros)
