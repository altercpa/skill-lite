# Split testing

Flows let you run smart split tests and build smartlinks. What to show can be optimized with the multi-armed bandit algorithm. Split testing is built into every flow.

[Video: AlterCPA Lite: smart split testing](https://www.youtube.com/watch?v=-NE4qJsGwc4)

You need all this when there are several options and no telling in advance which one will earn more: two landing pages, three prelandings, a separate offer for every geo. You hang everything on one link, the tracker deals the options out to visitors, and you watch the figures and keep the best. A smartlink is that same single link, where everyone gets what suits their country and device.

<a id="ways"></a>
## Multiple ways

A way is one version of what the visitor will see: a site from the storage or a link with its own working method. A flow can have as many ways as you like, there's no limit. The first way is always created automatically when you add a flow. Some trackers use different names for all this: instead of flows with ways in them, they have campaigns with flows in them. It's exactly the same thing, just under a slightly different name.

To add an option, open the flow in the "Flows" section and click "Create new way" below the list of ways. If instead of a list you see the fields of one single way, the flow is in [simplified mode](flows.md#create): click "Switch to split testing mode", the way you've set up isn't going anywhere.

In the window that opens, fill in:

- **Name** - so that you can recognize the option later in the list and in the statistics. The first way has the same name as the flow, and in a flow that came from simplified mode it's "Default".
- **Site** - a [site from the storage](sites.md). One site can be used in any number of ways, including several ways of the same flow.
- **URL** and **Working method** - if no site is chosen: a link or a file path and one of the [available methods](method.md#available). Ways of one flow can use different links and methods at the same time.

Everything else is set up in the way window: click the way's name or the button with the gears, change what you need and save.

![The list of six ways of a flow: priority, site or link, second step, probability, filter icons, the cap with the leads counted, CR, EPC, approval, cash and buttons. One way is paused, and below the list are the algorithm, the traffic to the best option and the rotation](img/split-ways.png)

You can see the settings as icons right in the list, so there's no need to open the window just to check. An option you're tired of doesn't have to be deleted: the "Pause the way" button takes it out of rotation, while its settings and figures stay put. To bring it back, use the "Start the way" button.

When a visitor arrives, the tracker picks a way like this:

1. It drops the ways that are paused, don't pass the [filters](#wayfilters) or are closed by a [cap or schedule](#caps).
2. Of the rest, it takes only those with the highest [priority](#priority).
3. Among these, it draws lots for the visitor by [probability](#priority) and [algorithm](#algorithms).

The filters of the flow itself are checked even earlier, see [Filters in ways](filter.md#ways). If no way fits, the visitor goes to the [trafficback](filter.md#trafficback).

Two more settings in the way window:

- **Hidden data** - a field filled in here replaces the [same field of the flow](flows.md#hidden) for the visitors of this way.
- **Don't store clicks for this way in the log** - this box beats the [flow](filter.md#privacy) setting: whatever is chosen there, visits to this way aren't recorded.

> [!WARNING]
> **Important!** Saving on the log comes at a price. These visits are missing from the click statistics too, so the way gets no CR, EPC or approval rate, and optimization by them has nothing to go on. [Events](event.md) aren't recorded for such visits. A lead sent by postback will get through only if a SubID or the lead's number in the affiliate network (`uid`) comes along with the click ID, and the visit's geo, device and tags won't show up in it by themselves.

<a id="step2"></a>
## Second step

A prelanding-landing combo doesn't need two flows: it's one way with two steps. Set the prelanding as the main site or link of the way, and the landing page further down in the settings window: **Next step site** or **Next step URL** with a **Working method** of its own. The list of sites for the second step differs from the first one, it all comes down to the [site type](sites.md#types). If the storage has no suitable sites, the window won't offer a choice of site at all.

Don't forget to get the second step link on the prelanding, using the `{next}` macro in the way link or in the site code:

```html
<a href="{next}">Order now</a>
```

The tracker does the rest: whoever saw the prelanding gets the landing page of the same way. The way's filters, caps and schedule aren't checked again on the second step, even if the way has managed to close in the meantime. The filters of the flow itself, however, are checked again. The other [macros](macros.md#macros) and [conditional blocks](macros.md#blocks) are at your service too.

There are actually three macros with a link to the landing page, and each takes its own road there. When in doubt, take `{next}`: it's the safest bet.

- `{next}` - **the full link through the tracker**: the flow's domain, its code, the click ID and the visit's tags. It works from anywhere: from a site in the storage, from someone else's hosting, from the way link. The tracker counts the jump in the [statistics](stats.md) and shows the landing page with the chosen method. But the visitor ends up on the flow's domain, even if the prelanding lived on your hosting. And only the tracker itself fills the macro in: it won't appear in the code of a page on someone else's hosting that the visitor was redirected to, so pass `{next}` there as a parameter of the way link.
- `{local}` - **the same jump without changing the domain**. It's the path of the current visit plus the tail `?next=...`: `/?next=...` at the root of a domain, `/<flow code>?next=...` on a flow link, `/promo/go.php?next=...` for a client file in the `promo` folder. In the way link itself and inside `{direct}`, `{local}` is just the tail `?next=...`. The tracking is the same, and the visitor stays on the domain they came to. Take it when that matters: with the flow link, a site from the storage, a [downloaded file](method.md#local) or a [bundle](flows.md#link).
- `{direct}` - **a direct link past the tracker**: whatever you've put into "Next step URL", with the macros already filled in. No extra redirect and no flow domain along the way. Take it when the landing page is on someone else's site and you want to get there without middlemen.

> [!WARNING]
> **Watch your step**
>
> - In the code of a page, write `{local}` on its own, with nothing in front: both `page.php{local}` and `/{local}` make a broken link.
> - `{local}` doesn't work where the page's `base` tag points to another site: on a page shown with the [Show the URL contents (curl)](method.md#curl) method from someone else's site, and on a site from the storage that the client file takes by link because the site's files aren't next to it. The link goes off to that other address instead of the landing page. After a redirect to another site `{local}` is useless too: the tail gets stuck onto someone else's address.
> - The tracker doesn't see `{direct}`. The jump won't be in the statistics, the flow's filters won't run again, and the working method of the second step won't apply. The click ID from the network template won't be added by itself either: put `{click}` into the next step URL by hand.
> - `{direct}` is empty if the second step is a site from the storage. And a local file will open past the script, with bare macros instead of data: for files, there's `{local}`.

<a id="wayfilters"></a>
## Who gets to see the way

A typical smartlink: a flow for all countries, landing pages for particular geos and a fallback for everyone else.

1. In the way with the Italian landing page, choose Italy in the **Countries** field, and in the one with the Spanish page, choose Spain.
2. In the fallback way, choose Italy and Spain in the **Exclude countries** field. Everybody else will see it.

You can also skip listing the exceptions and simply give the fallback way a [lower priority](#priority).

What else keeps visitors away from a particular way:

- **Traffic** - devices: any traffic, mobile only, desktop only, mobile on iOS only or mobile except iOS.
- **URL white list** and **URL black list** - keywords in the address the visitor came to, one per line. With a white list, the way is open only if at least one of the words is found in the address, and with a black list, it closes. Letter case doesn't matter.
- **Active filters**:
    - **Bots** - the way is hidden from those the tracker has recognized as bots.
    - **Black lists** - and from those who are on the filtering [blacklists](blacklist.md).
    - **Language** - only visitors whose browser language matches the countries in the **Countries** field of this way get through. If no countries are chosen, the box screens out nobody.
    - **Ad ID** - only those who came with an [ad click ID](macros.md#macros) in the link get through.

![The settings window of a way: name, URL and working method, active filters, two chosen countries, excluded countries, priority, probability, traffic, the URL white and black lists and the box about not storing clicks](img/split-way.png)

All these are filters of a single way. If a rule is the same for all of them, set it in the flow itself and leave the way settings empty: [traffic filtering](filter.md#setup).

<a id="priority"></a>
## Priority and probability

Priority decides who's the star here and who's the understudy. Probability is how to split traffic between equals.

**Priority** has seven levels, from "Very high" to "Very low", with "Normal" as the default. It's a strict queue: a way one level down gets a visitor only when no way above can take them - the filters don't match, it's outside working hours, the cap is used up or everything is paused.

For example, the main offer has "Normal" priority and a cap of 50 leads a day, and the backup one has "Low". While the main one is open, all traffic goes to it. Once the cap is used up, it goes to the backup. When a new day starts, new visitors get the main one again. But anyone already [assigned](#algorithms) to the backup stays with it as long as that way is open.

**Probability** is the chance of showing the way, in percent, from 1 to 100. It works only within its own priority level and only among the ways that fit this visitor:

- Not set anywhere - traffic is split evenly.
- Adds up to less than 100% - the ways without a probability share the remainder, and if there are none, the set chances are stretched proportionally to a hundred.
- Adds up to 100% or more - the ways without a probability get nothing, and anything over a hundred is squeezed down proportionally.

<a id="caps"></a>
## Caps and limits

Your call center takes only 50 leads a day? Open the way settings, choose the "Since midnight" cap and the "Valid leads only" status, and enter 50 as the limit. Once it's reached, the way closes and visitors move on: to other ways or to the [trafficback](filter.md#trafficback).

- **Cap** - the period over which leads are counted.
    - **Cap disabled** - the number of leads isn't limited.
    - **24 hours** - we count leads for the 24 hours up to now.
    - **Since midnight** - we count leads for the current calendar day.
    - **Week** - we count leads for the 7 days up to now (not from midnight).
    - **Month** - we count leads for the 30 days up to now.
    - **Year** - we count leads for the 365 days up to now.
    - **Any time** - we count all leads over the whole life of the way.
    - **Working hours** - we count only leads from the working period that started last, or from midnight if no hours are set.
- **Status** - only leads in the chosen statuses are counted.
    - **Any leads** - the status doesn't matter.
    - **Valid leads only** - the "New", "Hold", "Approve" and "Cancel" statuses.
    - **Awaiting leads** - only the "New" status.
    - **Approved leads** - only the "Approve" status.
    - **Approved and hold** - the "Hold" and "Approve" statuses.
    - **Any except cancelled** - the "New", "Hold" and "Approve" statuses.
- **Goal** - this field is there if you've set up [goals](goal.md). With a dash all leads are counted, with "No" only leads without a goal, with a goal's name only leads with that goal.
- **Limit** - how many leads of the chosen status the way may get over the chosen period. A cap that's switched on with an empty or zero limit closes the way completely, so don't forget to enter a number.

The list of ways shows how many leads have come in so far: green means there's still room, red means the limit is used up.

The limit doesn't guarantee perfect accuracy in the number of leads. If a visitor went down the way and left a lead a few minutes later, a new visitor may turn up in those few minutes, land on the same way and send a new lead too. Besides, the lead counter is refreshed once a minute.

![The cap and the schedule in the window of a way: the "Since midnight" cap, valid leads only, the goal, a limit of 50, working days, a night shift from 20:00 to 04:00 and the time zone](img/split-caps.png)

<a id="schedule"></a>
### Schedule

A way gets its own working schedule to match, say, the hours of your call center: outside the shift, visitors will pass it by.

- **Weekdays** - the days on which the way is active. All of them are ticked by default, and if you untick every last one, the way will never open.
- **Timetable** - when the way starts and stops being active, hours and minutes separately.
- **Timezone** - replaces the system time zone when working out the timetable and the weekdays. The same zone is used by the "Since midnight" cap (the day starts and ends at midnight in this zone) and the "Working hours" cap (the working hours are read in this zone).

When weekdays are combined with a timetable, what counts is the start of the working period. For example, if you've chosen Friday from 23:00 to 02:00, the way will switch on at 23:00 on Friday and run until 02:00 on Saturday.

<a id="algorithms"></a>
## Optimization algorithms

With traffic split evenly, there's a chance of losing a lot of visits on options that don't work. To avoid this unpleasantness, you can switch on a smart distribution algorithm that uses the multi-armed bandit method. To do so, choose a special algorithm instead of "Uniform distribution" in the flow settings, right below the list of ways.

There are several optimization algorithms to choose from:

- **Priority of conversion** - looks at the ratio of valid leads to unique clicks.
- **Priority of conversion and approve** - looks at the ratio of approved leads and leads on hold to unique clicks.
- **Priority of EPC** - looks at the ratio of earnings from approved leads and leads on hold to unique clicks.
- **Priority of approve** - looks at the ratio of approved leads and leads on hold to valid leads.
- **Priority of profit** - looks at the total earnings of the way over all time.
- **Priority of conversion by geo** - works out the conversion priority separately for each geo.
- **Priority of EPC by geo** - works out the EPC priority separately for each geo.

The figures, except for total earnings, are calculated over the last three days (72 hours) and updated every ten minutes when there's traffic.

Note that the multi-armed bandit algorithm only gives some ways more traffic, it doesn't move all the traffic to them - it gets smeared across all the ways with the given priority. You can set aside part of the traffic and always send it down the best way only. To do this, use the "**Traffic to best option**" setting with the percentage of traffic that will always go to the best option. The optimal value is 50% of traffic.

The third setting below the list of ways is **Rotation**. By default, the chosen option sticks to the visitor: if they come back within a day of their last visit, they'll see the same thing, as long as that way is open. You can also widen the reach of your options by choosing "Show a new option at every visit". This is especially handy for smartlinks in the dating vertical. The tracker will show the same visitor what they haven't seen yet: first the ways with the highest priority, then those a level down, and once they've seen it all, a new round begins. The new option is still drawn by probability with the algorithm taken into account, while "Traffic to best option" and the stupid distribution from the next paragraph don't apply.

The tracker recognizes a returning visitor by a cookie, so both sticking and rotation depend on the [cookie setting in the flow](filter.md#privacy).

There's a special way of dealing out clicks with no optimization at all: stupid uniform distribution. It sends clicks to each of the available ways in turn, ignoring their probabilities, and gives every way an almost perfectly equal number of clicks. It will only work properly in split tests with no extra filters in the ways. Even this approach can sometimes give one of the ways slightly more clicks.

<a id="copy"></a>
## Copying a way to another flow

An option has really taken off and you need it in the flow next door? Don't type it all in again: click the "Copy" button in the way's row.

- **Name** - leave it empty for the copy to keep the old one.
- **Copy this way to selected flow** - any flow of the same owner. The current one is chosen to begin with, so the same button is handy for making a duplicate and testing a single change on it.
- **Switch to the selected flow** - go there after copying or stay where you are.

The copy gets the settings of the original: links and sites of both steps, filters, priority, probability, caps, schedule and hidden data. Its figures and cap counter start from zero.

<a id="analysis"></a>
## Success analysis

The list of ways shows right away how each of them is doing. Conversion, EPC and approval rate are calculated over the last three days (72 hours). Earnings are added up over all time. The figures are recalculated every 10 minutes when there's traffic.

![The statistics of one flow by way for a week: a chart of unique visits, CR and EPC, and a table with the clicks, unique visits, conversion, approval, leads by status and cash of each way](img/split-stats.png)

These figures are enough for a first idea of which option in the test works better. For a deeper analysis, though, we recommend comparing data over a period of your choice and checking the number of leads and clicks for each way.

1. Go to the "Flows" section and find the flow you need.
2. Click the flow's "Statistics" button.
3. In the first filter drop-down, choose grouping by "Way".
4. Set a convenient date range and compare how well each option does on all the available figures.

You can also use the [advanced filters](stats.md#clicks) to view statistics for particular geos, devices and tags.
