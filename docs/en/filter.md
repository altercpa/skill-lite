# Traffic filtering

The tracker has built-in traffic filtering tools. They let you block bots and spammers using various AlterCPA Lite blacklists. There are two options: connect a filter campaign to the flow, or tick a few simple boxes right in the flow. Whoever gets screened out sees the trafficback instead of your target site.

<a id="setup"></a>
## Setting up filtering

Open a flow in the "Flows" section and find the "Cloak and filters" block. There's no separate save button: every change on the flow page is saved by itself.

Which one to choose?

- **[Simple filters](#manual)** - screen out bots, blacklisted addresses, foreign countries and languages, and visits without an ad ID. It all takes a minute to set up, right in the flow.
- **[Filter campaign](#campaign)** - for when you need devices, operating systems, browsers, a schedule, your own set of blacklists or an IP white list. One campaign can be connected to several flows and set up in one place.

<a id="campaign"></a>
## Connecting a campaign

[Create a filter campaign](start.md), then choose it in the flow in the "Connect to traffic filter" field. You can only choose a campaign of your own, and the field itself shows up once you have at least one. The checkboxes of the simple filters and the list of allowed countries disappear at once: from now on the campaign calls all the shots.

![Filtering settings of a flow with a campaign connected: no checkboxes and no country list, a white site chosen](img/filter-campaign.png)

The flow takes from the campaign everything to do with the check itself: countries and languages, devices, operating systems, browsers, IP version, the ad click check, words in the link, the schedule, the discarding of trash visits, the blacklists and the white list. The target site, the dummy site and their working methods, however, are ignored: instead of the target site the visitor goes down the ways of the flow, and instead of the dummy site - to the [trafficback](#trafficback).

The campaign's work mode counts too:

| Campaign mode | What happens in the flow |
|---|---|
| Automated | The filter works by the campaign's settings |
| Paused | All traffic goes to the trafficback |
| Disabled | The filter lets everyone through |
| Training (both modes) | The filter works as in the automated mode |

The data on visit checks is saved in the [visit log](visits.md#log) of the campaign itself, according to its log settings. In the paused and disabled modes nothing is written to it. The visit counters in the campaign list don't grow from the flow's traffic, so count it by the [tracker's statistics](stats.md#clicks).

<a id="manual"></a>
## Simple filters in the flow

Say you're sending traffic to Greece and Cyprus. Choose both countries in the "Countries allowed" field and tick what you need in "Active filters":

- **Bots** - blocking by the well-known browser headers used by various bots, spy services and search crawlers included.
- **Black lists** - the visitor's primary IP address is checked against smart blacklists: the [system ones](blacklist.md#filter), as well as your personal and team ones. Only active lists with the "Default" box ticked come into play.
- **Country** - visits from outside the allowed countries are blocked. The country is determined by the IP address.
- **Language** - visits whose browser has none of the languages of the allowed countries are blocked.
- **Ad ID** - visits without a click ID of the popular ad networks, such as Google, Facebook or Bing, are blocked. The link parameters that qualify are listed under the `{adid}` macro in the [list of macros](macros.md#macros).

> [!WARNING]
> **Important!** The "Country" and "Language" boxes only work when at least one country is chosen. With an empty list they won't stop anyone.

The checks run one by one: bots, country, language, ad ID, blacklists. Whatever a visitor trips over first is what goes into the statistics.

![Simple filters of a flow: all five ticked, Greece and Cyprus allowed, below them the white site, cookies and click storing](img/filter-manual.png)

<a id="trafficback"></a>
## Where the screened-out end up

If a visit is blocked by the simple filters or by a filter campaign, the user is shown the trafficback. It's the counterpart of the dummy site in a filter campaign. Those who didn't fit any of the [ways](#ways) end up there too. The following settings are available:

- **White site.** One of the sites kept [in your storage](sites.md): the list holds sites of the "White" [type](sites.md#types) and sites with no type. If a site is chosen, the link and the working method are ignored.
- **White page URL.** The URL or file path shown when a visit is blocked. If neither a link nor a site is given, the user is shown a random HTTP error. [Macros](macros.md#macros) work in this link too.
- **Working method.** One of the options for displaying the trafficback, described in detail on the [working methods](method.md#available) page.

<a id="privacy"></a>
## Headers, cookies and storing clicks

Two more settings of the block decide what the tracker leaves in the visitor's browser and what it writes down for itself.

**Additional headers and cookie.** By default the tracker sends everything it needs to do its job.

> [!NOTE]
> Legend has it that the headers and cookies the tracker sends can affect the quality of filtering. To be absolutely sure your ad campaign doesn't get banned, you can switch on the "Don't send additional headers and cookies to all visitors" mode. The downsides: it also turns off the counting of unique clicks and breaks the way rotation. In most cases that's not critical. You can also stop headers from being sent for the trafficback only.

What exactly you lose without cookies: every click counts as unique, the visitor doesn't stick to a way, and the [pixel](pixel.md#works) doesn't fire. If you choose "Don't send additional headers and cookies on white page only", everything works as usual for those who passed the filter.

**Storing clicks.** You can store all clicks in the [visit log](stats.md#log), store none, or leave out only the clicks to the white site.

- **Without the white site clicks**, the screened-out visitors show up neither in the statistics nor in the click log. There's no finding out there who didn't get through and why.
- **Without any clicks at all** there are no traffic statistics, no count of jumps to the second step and no events. Instead of a real ID, `{click}` gets a service code: a lead for such a visit appears only if the affiliate network sends its own lead number or a `subid` in the postback, and the click data won't be attached to it. The [second step](split.md#step2) still opens.

Every way has a box of its own, "Don't store clicks for this way in the log". It beats the flow setting: a [way](split.md#ways) with the box ticked writes no clicks, whatever is chosen here.

<a id="ways"></a>
## Filters in ways

First the visitor is checked by the filters of the flow, the simple ones or those of the campaign. Whoever passes them gets a way picked, and every way has extra filters of its own: countries, devices, bots, words in the link. A way that doesn't fit is simply skipped. If none fits, the visitor is sent to the trafficback. All the settings are described in the "[Who gets to see the way](split.md#wayfilters)" section.

<a id="log"></a>
## What exactly fired

Whenever one of the filters fires, the tracker remembers which kind it was. You can view this data in the "Statistics" section with the "Filter" criterion selected.

| In the statistics | What happened |
|---|---|
| Valid visit | The visitor passed the filters and went down a way |
| Ban: bot | The bot check fired |
| Ban: blacklist | The IP address turned up in the blacklists |
| Ban: country | The country isn't one of the allowed ones |
| Ban: language | The browser has no language of the allowed countries |
| Ban: ad click ID | The link has no click ID of an ad network |
| Ban: filters | The filter campaign didn't let the visitor in. Look for the details in its [visit log](visits.md#log) |
| Ban: trafficback | No way fit |

In the "Clicks" log the same reasons have shorter labels: "Bot", "BL", "Geo", "Lang", "Ad ID", "Filter" and "Trafback". And to break down only the screened-out visitors by country or tags, choose "Invalid visit" in the "Filtering result" field of the [statistics](stats.md#clicks).

![Statistics by filter: valid visits and the ban reasons with their click counts](img/filter-stats.png)

> [!TIP]
> **Example.** Opened your own link and got the white site? Nothing's broken: with the "Ad ID" box ticked, a direct visit is screened out because the link has no click ID, and with the "Country" box, so is a visit from a country that isn't on the list. The [click log](stats.md#log) will show what fired, provided the clicks to the white site are stored in it.
