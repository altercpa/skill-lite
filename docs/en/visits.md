# Visit log and statistics

A visitor got the dummy site when they should have seen the target one? The tracker logs how the check of every visit ended and what exactly the filter didn't like. Three screens of the "Cloaker" section deal with this:

- **Visits log** - single visits: who came, what they were shown and why.
- **Statistics by sites** - how many visits of each campaign made it to the target site and what stopped the rest.
- **Statistics by dates** - the same thing day by day: you can see when the dummy site started showing up more often.

A team lead has the same screens for the traffic of the whole team, only without clearing the log: read more about [who sees what in a team](team.md#access).

<a id="log"></a>
## Finding a visit in the log

Open the visit log. The latest visits are at the top, 50 per page. Each row has the campaign, the date, the type, the country flag, the IP address, a phone or computer icon, the browser with the operating system in the "User-Agent" column and the "Info" button.

The type column says "Target site" or gives a short name of the reason why the dummy site was shown. Hover over it to read the reason in full.

![The visit log: filters by campaign, type and country and eight visits - the target site and different reasons for the dummy one](img/visits-log.png)

To find the visit you need, use the filters above the table: campaign, result (all target, all dummy or one particular reason) and country. Or simply click the campaign, type, flag, IP address or browser in any row, and the log will be filtered by that value. The chosen IP address, browser or blacklist is shown as a button with a cross: click it to remove the filter. Whatever you pick in the drop-down lists only takes effect after you click "Find".

The "Info" button opens everything known about the visit:

- the full result of the check,
- the blacklist that was triggered: click it to pick out all the visits caught by that list,
- all IP addresses of the visit, each of them opens whois,
- the headers that were checked,
- the whole User-Agent string.

![The details of a visit: the result, the Smart Net blacklist, the country, the User-Agent, the IP address and the headers](img/visits-info.png)

The log can be cleared. After a confirmation, the "Flush" button deletes only the records that match the current filter.

> [!WARNING]
> **Important!** If no filter is chosen, the whole log is deleted. Picked a campaign in the list but didn't click "Find"? The filter isn't on yet, so everything goes too. The deleted visits also disappear from the statistics.

<a id="reasons"></a>
## Why was the dummy site shown?

First, look at the [work mode](start.md#modes) of the campaign. When it's paused, everyone gets the dummy site, and there won't be a single line about it in the log. And in the "Training: always show dummy site" mode the log shows the real result of the check, but the visitor still sees the dummy site, even if the row says "Target site".

In the automated mode the filter runs the checks one by one and stops at the first one the visit fails. That's the one that goes into the log. So once you've fixed one reason, the same kind of visit may be stopped by another one that the check never got to before.

The [IP white list](start.md#lists) comes before all the checks: an address from it gets the target site right away, and the log says "Target site", with "Site shown successfully" as the full text. Everyone else goes through the checks, and here is what you may find in the log. The rows follow the order of the checks, and a reason that several of them record stands where it first comes up.

| In the log | In full | Where to look |
|---|---|---|
| Bot | Bot or site preview | A search crawler, a link preview, a visit with no recognizable address or a visitor that isn't a browser |
| Path | Request to invalid path or domain | The browser asked for the site icon or another service file |
| Trash | First trash visits | Someone was looking for service files such as `robots.txt` or `.env`. Or the "Trash visits" setting fired: only visits that passed all the filters use up its counter, and the schedule is checked after it |
| Header | One of request headers blacklisted | The visit came without a User-Agent, or [header rules](blacklist.md#rules), black or white, were triggered. These rules are checked after the IP blacklists |
| Device | Traffic from wrong device | The "Traffic", "Operating systems (OS)" and "Browsers" [settings](start.md#extra) |
| Protocol | Traffic via wrong protocol | The "IP version" setting |
| Language | Wrong visitor language | "Forbidden languages list", "Check language" and "Supported languages list" |
| Geo | Request from blocked country | ["Countries"](start.md#main) or ["Exclude countries"](start.md#extra) |
| Ad ID | No AD click ID | The "Check ad click ID" setting is on, but the address has no click ID: `fbclid`, `gclid` and the like |
| URL | URL blacklisted | Both [word lists](start.md#lists): "Block traffic if URL contains" and "Pass traffic if URL contains" |
| IP, IP net, IPv6 | IP address blacklisted, IP network blacklisted, IPv6 address blacklisted | The visit details show which [blacklist](blacklist.md) was triggered |
| Timetable | Visit outside the campaign timetable | The days, hours and time zone in the [campaign timetable](start.md#schedule) |

Checking your own campaign and getting the dummy site? Find your visit by its IP address and compare it with the table. For example, with the ad click check on, anyone without a click ID gets the dummy site, and that includes you. How to test properly is described in the section on [checking the filter](code.md#test).

If the blacklists are stopping everyone in a row, look in the details to see which address got onto a list. It may be your front server or Cloudflare. In that case, turn on the "Check only the main IP" [setting](start.md#extra).

<a id="stats"></a>
## Statistics by sites and by dates

When there are a lot of visits, it's easier not to go through them one at a time. On the statistics by sites screen each row is a campaign, on the statistics by dates screen it's a day. The columns are the same: total visits, how many of them and what percentage went to the target site, how many and what percentage to the dummy site, and then a column for each reason. The columns have icons instead of names: hover over one and its name pops up.

The last seven days are shown by default. You can set your own period or quickly switch to a week or a month. The statistics by dates also let you choose a single campaign, and the statistics by sites show today or yesterday at the click of a button.

See which column has gathered the most rejections and look that reason up in the [table above](#reasons).

![Statistics by dates for a week: total visits, the target and dummy sites with percentages and a column for each reason](img/visits-stats.png)

<a id="missing"></a>
## Why isn't the visit in the log?

- The campaign [was paused or disabled](start.md#modes): in these modes visits are neither checked nor logged.
- The "Visit log" [setting of the campaign](start.md#extra) is set to log only target visits, only dummy visits or nothing at all.
- The [filter file](code.md#test) got no response from the tracker.
- The visit has only just happened: new visits take a moment to appear on these screens.
- The log was cleared.
- The record has expired: old visits are deleted automatically, and the administrator sets how long they are kept.

Both kinds of statistics are counted from the log, so whatever isn't in it isn't in them either. The counters in the [campaign list](start.md#campaigns) are kept separately: they grow in any mode (a visit to a paused campaign counts as dummy, to a disabled one as target) and don't go down when the log is cleared. Visits from a [flow with a campaign connected](filter.md#campaign) are the other way round: they are in the log but don't touch these counters. That's why the numbers in the campaign list and in the statistics may differ.
