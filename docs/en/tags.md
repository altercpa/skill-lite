# Outgoing postbacks

You can send postback requests to third-party services when leads change. This comes in handy for integrating with ad networks and optimizing your ads. Postbacks are set up inside the flow.

This page is all about what the tracker sends out. How to receive responses from affiliate networks is covered on the [incoming postbacks](postback.md) page.

<a id="auto"></a>
## Setup by template

You don't have to fill in all the tags and postbacks yourself.

1. Open the page of the [flow](flows.md) and click "Setup traffic source" in the "Tags" block.
2. Choose your source - Facebook, VK, BigoAds, LuckyAds, RichAds, AdsKeeper, MyBid or Push House, for example. The full set of templates depends on your tracker. Sometimes we'll ask you for a couple of parameters, and each source has its own:
    - **Token** - needed for sending optimization postbacks. You can usually find it in your ad network account or pull it out of a sample postback.
    - **Domain** - in some cases the postback domain changes along with the token. Take it from the sample postback, and enter just the domain, not a link.
    - **Pixel** or **ID** - the number of your pixel or campaign that the optimization runs on.
3. Click "Save". The tags and postbacks will be filled in automatically, and the flow will be saved right away.
4. Copy the new flow link and send your traffic to it.

![The "Setup traffic source" window: the Facebook S2S source with the "Pixel" and "Token" fields filled in and the "Save" button](img/tags-source.png)

> [!WARNING]
> **Important!** A template doesn't add to your settings, it replaces them entirely: all the tags, custom data, the cost per click with its currency, all six postbacks and the flow's [hidden data](flows.md#hidden) settings. Whatever the template lacks ends up empty, and the currency goes back to USD. Postbacks you wrote by hand will be gone, so save a copy of them first.

If wiping it all is exactly what you're after, choose "Reset all source settings". It's also what's selected when you open the window, so clicking "Save" without choosing a source will wipe everything too.

The "Network template" field higher up on the same page is a different thing: it sets up the connection with an affiliate network, read about it in the section on [integration with affiliate networks](flows.md#integration).

<a id="tags"></a>
## Tags

In the "Tags" block on the flow page you say what the traffic should bring along. Every field you fill in is added to the flow link as a parameter of its own, and the ad network's macros, in curly or square brackets, stay in it as they are: the network itself will swap them for values. That's why the fields usually hold the macros of your network. Changed the tags? The flow saves itself, but copy the link again.

The [statistics](stats.md#clicks) collect:

- The **SubID** tag and its `subid` parameter.
- The **UTM Source** tag and its `utm_source` parameter.
- The **UTM Campaign** tag and its `utm_campaign` parameter.
- The **UTM Content** tag and its `utm_content` parameter.
- The **UTM Term** tag and its `utm_term` parameter.
- The **UTM Medium** tag and its `utm_medium` parameter.
- The **Customer** tag and its `customer` parameter. The flow page has no field for it, so you add the parameter to the flow link by hand.

The statistics are built only from these seven tags and the domain. Other parameters and tags play no part in them. There's no point in using some `sub1` or `s2`, we won't count them. That's what `data1` - `data5` are for, more on them just below.

![The "Tags" and "Postbacks" blocks of the flow page: the ad network macros in the tags and the click cost, postback addresses in "New lead" and "Lead was approved"](img/tags-fields.png)

The cost per click is passed in the `cpc` parameter (the "Cost per click macros" field), and its currency in `cur` (the "Currency" field). The tracker uses them to count your [spend](spend.md). The default currency is USD, and for dollars `cur` isn't added to the link.

There are also extra parameters that aren't used in the statistics but can be used in postbacks, for optimizing mobile apps or ad networks, for example:

- The ad click ID from the parameters: `fbclid`, `gclid`, `gbraid`, `wbraid`, `adclid`, `adsclid`, `rb_clickid`, `clid`, `ttclid`, `ttlid`, `twclid`, `msclkid`, `yclid`, `bbg`, `external_id`, `adid`, `unique_id`, `uid`. If several of them arrive, the tracker takes the first non-empty one in the order of this list.
- Custom data 1 from the `data1` or `d1` parameter.
- Custom data 2 from the `data2` or `d2` parameter.
- Custom data 3 from the `data3` or `d3` parameter.
- Custom data 4 from the `data4` or `d4` parameter.
- Custom data 5 from the `data5` or `d5` parameter.

<a id="postback"></a>
## Events

The "Postbacks" block on the flow page has six fields. Enter the address in the one you need, and the flow will save itself:

- **Global postback**: fires every time anything at all changes in a lead, including its creation and a change of any parameter. It works alongside the other postbacks and doesn't replace them.
- **New lead**: fires the moment a lead is created, whatever status and goal it was created with, and also when a lead goes back to the "new" status.
- **Lead moved to hold**, **Lead was approved**, **Lead was cancelled**, **Lead marked as trash**: fire only when the lead's status changes to the one in question, not when a lead is created in that status.

If both the global postback and the event postback are filled in, both will go out - as two separate requests.

Besides flow postbacks, there are rule-based postbacks and lead notifications in Telegram: these are the add-on modules [Postbacks 2.0](p2b.md) and [Telegram bot](tgbot.md), and your tracker may not have them.

<a id="request"></a>
### How the request is sent

A postback is sent as soon as the event happens, and exactly once. There are no retries: if the other side didn't answer, the request won't turn up there later on its own.

- There are 3 seconds to connect and 5 seconds for the whole request. A slow receiver won't make it.
- Redirects aren't followed: you'll see a 301 or 302 code in the [log](#log). Enter the final address right away.
- The User-Agent is that of the lead's own browser (or some ordinary one if there's none), and `Accept-Language` matches the lead's country.
- Macro values are URL-encoded.
- An unknown macro stays in the request just as you typed it, so check for typos. The exception is `{meta:xxx}`: if the lead has no such field, nothing is put in its place.

<a id="macros"></a>
## Macros

Data gets into a postback through macros in curly braces. These are the macros of postbacks specifically. The ones that work in page content and way links are described on the [macros](macros.md#macros) page.

- `{id}` - numeric ID of the lead.
- `{flow}` - character code of the flow.
- `{fid}` - numeric ID of the flow.
- `{flowname}` - name of the flow.
- `{way}` - numeric ID of the [way](split.md#ways).
- `{wayname}` - name of the way.
- `{url}` - the link set in the flow.
- `{site}` - numeric ID of the site.
- `{sitename}` - name of the site.
- `{siteurl}` - address of the site.
- `{click}` - click ID.
- `{uid}` - unique ID of the lead.
- `{time}` - the time the lead came in, as a Unix Timestamp.
- `{now}` - the current time as a Unix Timestamp.
- `{utm_source}` - the UTM Source tag.
- `{utm_campaign}` - the UTM Campaign tag.
- `{utm_content}` - the UTM Content tag.
- `{utm_term}` - the UTM Term tag.
- `{utm_medium}` - the UTM Medium tag.
- `{domain}` - the domain.
- `{subid}` - the SubID tag.
- `{customer}` - the Customer tag.
- `{adid}`, `{fbclid}`, `{gclid}`, `{adclid}`, `{clid}` - the click ID in the ad network. Any other name from the [list of IDs](#tags) works too and gives the very same value. Except `{uid}`: that's always the ID of the lead.
- `{data1}` - custom data field 1.
- `{data2}` - custom data field 2.
- `{data3}` - custom data field 3.
- `{data4}` - custom data field 4.
- `{data5}` - custom data field 5.
- `{status}` - standard lead status (`new`, `hold`, `approve`, `cancel`, `trash`). An asynchronous postback from [Postbacks 2.0](p2b.md#when) gets the status at the moment of sending, not of the event.
- `{custom}` - the original text status of the lead.
- `{goal}` - code of the [goal](goal.md).
- `{name}` - the customer's name.
- `{phone}` - the customer's phone number.
- `{email}` - the customer's email.
- `{comment}` - the comment on the order.
- `{geo}` - ISO code of the lead's country.
- `{ip}` - IP address of the lead.
- `{ua}` - User Agent.
- `{price}` - the lead price.
- `{currency}` - currency code of the lead price, in lowercase. If the price came without a currency, it's `usd`.
- `{cost}` - the spend on the lead.
- `{costcur}` - the currency of the spend, which may differ from the currency of the price.
- `{meta:xxx}` - the value of the [custom field](postback.md#customer) named `xxx`.

If the lead has no way or site, you'll get `0` instead of its number, and the name and address will be empty.

<a id="facebook"></a>
## Facebook events

The easiest way to send events is the [Facebook pixels](fbpix.md) add-on module, and for TikTok, BIGO and Google there are [TikTok pixels](ttpix.md), [BIGO pixels](bgpix.md) and [Google conversions](gclid.md). Your tracker may not have these modules. Without the module, a server-side Facebook pixel goes into the "New lead" postback and can look like this:

```url
https://graph.facebook.com/v25.0/PIXEL/events|POST|access_token=TOKEN&data=[{"action_source":"website","event_name":"Lead","event_time":{now},"user_data":{"external_id":"{id}","client_ip_address":"{ip}","client_user_agent":"{ua}","fbc":"fb.1.{now}.{adid}","fbp":"fb.1.{now}.{id}"}}]
```

Put your own data into this link in place of these words:

- `PIXEL` - the ID of your pixel, for example `1234567890`.
- `TOKEN` - your token, for example `EAABabcde`.
- `Lead` - the name of the event you need to send.

The pixel ID and the token are a must, changing the event is up to you.

If the visit came without a click ID, `{adid}` will be empty and `fbc` will be incomplete.

<a id="send"></a>
## Sending leads

You can set up sending leads from the tracker to an affiliate network. Keep in mind that sending them this way is neither guaranteed nor trackable. We don't recommend using this method in your work.

The proper way to set up lead sending is the [Postbacks 2.0](p2b.md) module: for example, you can send all leads with a certain UTM Term to a certain network. It's an add-on module, and your tracker may not have it.

Either way, the lead has to get into the tracker first. Create a "Thank you" page that will request the [standard postback](postback.md) and pass along the [data the user entered](postback.md#customer) in the form on the site. To send the lead with a flow postback, fill in the "New lead" postback and put into it all the lead data you collect on the "Thank you" page. For example, this postback will send a lead to a network running on AlterCPA:

```url
https://domain.com/api/wm/push.json?id=TOKEN&offer=1&flow=2&name={name}&phone={phone}&ip={ip}&country={geo}&sub1={click}
```

This format may not suit you if the target network accepts only POST requests. To make those, follow the instructions below.

<a id="post"></a>
## POST and JSON

By default, postbacks are sent as GET requests. If you're in dire need, you can split a postback into a link and the POST part of the request. To do this, put the `|POST|` macro in the middle of the link: before it goes the link (the GET part of the request), after it goes the data. For example:

```url
https://track.er/postback?code=abc|POST|click={click}&name={name}
```

The data is sent in the classic URL Encoded format, this method doesn't support sending JSON.

If for some reason you need to send the request in JSON format specifically, use the `|JSON|` macro instead of `|POST|`, on the same principles. For example:

```url
https://track.er/postback|JSON|{"foo":"bar","click":"{click}"}
```

This macro will split the link into the link itself and the JSON part and send the request with the `Content-type: application/json` header.

Bear in mind that macro values are URL-encoded everywhere: in the address, in the POST part and inside the JSON. So a space in the customer's name will arrive in the JSON as `%20`.

> [!WARNING]
> **Important!** Please note that this feature was made just for the hell of it, and we don't think you're seriously going to use it in your work. You're not, are you? Right? Oops.
>
> Better use [Postbacks 2.0](p2b.md).

<a id="log"></a>
## Postbacks log

All the postbacks the tracker sends via the links in the flow are kept in the "Outgoing postbacks" subsection of the "Logs" section. If your tracker has a collapsed menu, look for it inside the tracker's item. This is the place to go when a postback "never arrived".

You can filter the entries by dates, flow, click, lead, site and event. You can also pick an event by clicking its name in the table. Here's what you can find out about the postbacks:

- **Time the postback was sent** - you can search for postbacks by the range of dates they were sent on.
- **Postback event** - shows which field the postback was taken from: "Global", "New", "Hold", "Approve", "Cancel" or "Trash".
- **Flow**, **click**, **lead** and **site** - the IDs from the lead the postback was sent for. You can filter postbacks by a specific ID.
- **Type** - how the postback was sent: classic GET, or POST in the standard format or JSON.
- **URL** - the link the request was sent to. Don't copy this link for checking, it contains special characters. Click "Show" and copy the link from there.
- **Response code** - 200 is a good code, zero means no response, and everything else depends on the target site.

![The "Outgoing postbacks" log: the filters and seven requests of all six events, the types GET, POST and JSON, response codes 200, 302 and 0](img/tags-log.png)

To see the details of a request, click "Show" in the "Info" column:

- **URL** - the full link the request was made to.
- **POST** - the data in the POST block that was sent to the server. It's always shown as JSON, because it looks pretty that way. In reality the data still goes out as urlencoded, unless the JSON format is specified.
- **Server response** - the data the server sent back in response to the request, without the headers. If the server responds in JSON, the data is reformatted to look nice.

![The request window of the log: the URL, the POST data and the server response as JSON](img/tags-log-info.png)

You can also get the same log [through the API](../../references/api-logs.md).
