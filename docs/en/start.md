# Campaign setup

**Section summary**

1. Go to "My campaigns", click **"Add"** and give the campaign a name.
2. Choose the countries you expect visits from.
3. Enter the file names or full URLs of your target site and dummy site.
4. Choose the working method: redirect, file include, iframe, CURL request, WordPress.
5. Click **"Save and download file"** and put the file on your hosting.

<a id="site"></a>
## How do I add a campaign?

Start your work by adding a campaign. A "campaign" is your set of traffic filtering settings: who gets into the target site and who is shown the dummy site. All campaigns live in the "My campaigns" section of the "Cloaker" menu.

Click "Add" and fill in the form that opens: the name (you can't skip that one), the countries, the target site and the dummy site. For each of the two sites, choose a [working method](method.md#campaign) and enter an address or a file. Click "Add" again, and the settings of the new campaign open up. Check them, click "Save and download file" and [put the file you get](code.md#upload) on your hosting.

![The add window of a campaign: the name, two countries, a redirect by a link to the target site and to the dummy site](img/start-add.png)

If your plan limits the number of campaigns, the list tells you how many more you can add. Once the limit is used up, you won't be able to add a new campaign.

<a id="settings"></a>
## Settings screen

You can set up additional campaign options that may not match our vision of perfectly simple filtering. From top to bottom, the settings screen has the [name](#main), the [work mode](#modes), the [countries](#main), the target site and the dummy site, the [additional settings](#extra), the save buttons, your API URL and the [postbacks](#postbacks).

There are two save buttons:

- **"Save and download file"** - saves the settings and hands you the filter file. There's another button like this under the block with the sites.
- **"Save settings"** - saves the settings and takes you back to the campaign list.

> [!WARNING]
> **Important!** If you change the working method of the dummy site or the target site, you need to [download the new filter file](code.md#download) again! If you change other settings, such as links or filters, there's no need to download a new file.

**"Your API URL for this campaign"** comes in handy if you want to check visits from a script of your own. The [Visit check API](../../references/api-filter.md#check) section explains how it's done.

<a id="main"></a>
### Name, countries and sites

- **Name** - whatever you like to call the campaign. The field is required, but it isn't compared with the incoming traffic and has no effect on filtering. The [campaign list](#campaigns) is sorted and searched by name, and the same name shows up in the [visit log and statistics](visits.md) and in the settings of the [flow you connect the campaign to](filter.md#campaign). The [API](../../references/api-campaigns.md) can find a campaign by name too.
- **Countries** - you can limit the list of countries whose visits get to the target site. If no country is chosen, or the chosen ones include "Whole World" or the unknown country, traffic comes in regardless of its geography. We strongly recommend setting a limited list of countries to screen out visits from bots sitting on remote servers.
- **Target and dummy sites** - what the visitors who passed the check will see, and what everyone else will see. Choose a [working method](method.md#campaign) for each. The list of methods is marked "Black" for the target site and "White" for the dummy site. The field below it takes the URL or, when you work with a file, the "Path" to it. For WordPress and the blank page that field says "None": there's nothing to enter. [More about the target and dummy sites](code.md#targets).

![Campaign settings: the name, the work mode "Automated: filter is enabled", the countries, the target and dummy sites and the "Save and download file" button](img/start-edit.png)

<a id="modes"></a>
### Work mode

The mode decides whether filtering is on. Use "Automated" for real work and "Training" for testing.

| Mode | What the visitor sees | What gets into the log |
|---|---|---|
| Automated: filter is enabled | Whatever the filter decides | The filter's decision |
| Paused: always show dummy site | The dummy site | Nothing |
| Disabled: always show target site | The target site | Nothing |
| Training: always show dummy site | The dummy site | The filter's real decision |
| Training: always show target site | The target site | The filter's real decision |

In a paused or disabled campaign no checks are run at all. In training, traffic goes through all the checks, but the visitor gets the page named in the mode. The counters in the [campaign list](#campaigns) grow in every mode: by the filter's decision, as dummy visits when paused, as target visits when disabled.

<a id="extra"></a>
### Additional settings: who gets screened out?

![Additional settings: trash visits, the log of all visits, mobile traffic only, three boxes ticked and two supported languages](img/start-extra.png)

**Devices and addresses**

- **Traffic** - you can limit the devices: "Any traffic", "Mobile only", "Desktop only", "Mobile: only iOS" or "Mobile: except iOS".
- **Operating systems (OS)** and **Browsers** - if nothing is chosen, any recognized one will do. If there is a list, only what's on it gets through. Unrecognized systems and browsers, bots and anything that doesn't look like a browser won't get through in any case.
- **IP version** - any, IPv4 only or IPv6 only. Useful for setting up an IPv6 honeypot.
- **Check only the main IP** - without this checkbox, every address the request passed through is checked against the blacklists and the white list. With it, only the address of the visitor is (behind a front server or Cloudflare it's taken from their headers), and the filter won't accidentally block your front server or Cloudflare.

**Languages and countries**

- **Check language** - the filter checks the language header of the visitor against the languages of the allowed countries. It weeds out most of the intruders. If both "Countries" and "Supported languages list" are empty, there's nothing to check against, and the checkbox won't stop anyone.
- **Supported languages list** - you can set your own list of languages that let visitors into the site. By default it's built from the list of countries. Your own list only works with the "Check language" box ticked.
- **Forbidden languages list** - visitors with these languages always get the dummy site, whether the language check is ticked or not.
- **Exclude countries** - instead of the countries that are allowed to see the site, you can list the ones that aren't. This only works while the "Countries" field is empty, and the language is then checked against your list of supported languages alone, so fill it in yourself.

**Ads and tests**

- **Check ad click ID** - the filter checks that the request carries an ad click ID of one of the popular networks. It checks that the parameters are there, not that they're correct. Examples: `fbclid`, `gclid`, `gbraid`, `wbraid`, `msclkid`, `ttclid`, `yclid`, `twclid`, `adclid` and others.
- **Trash visits** - this many visits that passed all the other filters still get the dummy site. The number in the field goes down with each of them, and visits screened out by those filters don't use it up. The [schedule](#schedule) is checked after this, so visits outside it count here too. Useful when testing a filter.
- **Visit log** - what to record: "Log all visits", "Log only target visits", "Log only dummy visits" or "Do not log visits". Keep in mind that the [visit statistics](visits.md#stats) are built from the log: what isn't in it won't be in them either.

<a id="schedule"></a>
### Schedule

To show the target site only at certain times, tick the "Weekdays", set the start and end time in the "Timetable" field and choose the "Timezone". The quick links "all", "none", "Mo-Fr" and "Sa-Su" make picking the days easier. The default time zone is the server's, so check that it's the one you're counting on. A window across midnight, say from 22:00 to 06:00, works too.

Outside the schedule visitors see the dummy site, and the [log](visits.md#reasons) gives "Timetable" as the reason.

![The campaign schedule: Monday to Friday, from 22:00 to 06:00, the Europe/Berlin time zone](img/start-schedule.png)

> [!WARNING]
> **Important!** If you untick every day of the week, nobody will get to the target site.

<a id="lists"></a>
### Words in the URL and the white list

Visits can also be screened out by the link itself:

- **Block traffic if URL contains** - a blacklist of words. If at least one line of it is found, the traffic is blocked and goes to the dummy site.
- **Pass traffic if URL contains** - a white list of words. If the address has none of the lines of this list, the traffic is blocked.

Words go one per line and are looked for in the whole address - protocol, domain, path and parameters - in any letter case. If you write several words on a line separated by commas, the address must contain all of them at once.

And to let yourself and your people in without any checks, there's the **IP white list**: requests from the addresses on it aren't checked. Enter one address per line: a single IPv4 or IPv6 (`12.34.56.78`) or a subnet with a numeric mask (`12.34.56.0/24`). Keep in mind that a single IPv6 address opens the door to its whole /64 network. This list is checked before everything else, so even a bot will get through on it, and the visit will be logged as a target one.

<a id="filter"></a>
### Filter sets

Better leave the "Filters set" field empty: traffic is then checked by the default blacklists, the ones marked green, and for most cases that's the best option. Tick even one set and you replace them all with your own choice. Your own lists and the team's can be chosen here too.

[Learn more about blacklists](blacklist.md)

<a id="campaigns"></a>
## What does the campaign list show?

"My campaigns" is also a summary. For every campaign you see the ID, name, countries, all visits, target and dummy visits, leads, approvals, cancellations, money and these figures:

- **CR** - how many leads there are per target visit.
- **EPC** - how much money one target visit brings.
- **Approve** - the share of approved leads.

The icon next to the name tells you the mode: a green check mark means the filter is on, a yellow pause means the campaign is paused, a red stop means it's disabled, and gray icons mean training.

Searching by name and country helps you find the campaign you need. Clicking the number of target or dummy visits opens the [log](visits.md#log) with the filter already set, and the button with a chart opens the whole log of the campaign. The other buttons in the row do the following:

- **Copy** - asks for a new name and creates a campaign with all the settings, sites and methods included. The counters start from zero.
- **Download** - gives you the [filter file](code.md#download) with the saved settings.
- **Settings** - opens the campaign settings.
- **Delete** - erases the campaign once you confirm.

> [!WARNING]
> **Important!** The campaign's visit log is deleted along with it, and the file left on your hosting stops working. If the campaign is [connected to a flow](filter.md#campaign), disconnect it there first: otherwise all visitors of the flow will go to the trafficback.

![The campaign list: a disabled, an enabled, a paused and a training campaign with counters of visits, leads and money and the buttons of each row](img/start-list.png)

Are you a team lead? The members' campaigns are at your disposal too, see the [Teamwork](team.md#campaigns) section for details.

<a id="postbacks"></a>
## Campaign postbacks

To see leads and money in the list, not just visits, connect the mini-tracker. The ready-made links are at the bottom of the campaign settings, in the "Postbacks" block. Enter them wherever your leads come from, for example, in the settings of your affiliate network:

- **New leads**.
- **Lead approved**.
- **Lead approved with amount** - the affiliate network has to put the payout amount in place of `{payout}`.
- **Lead cancelled**.

They count leads, approvals, cancellations and money, and CR and EPC are worked out from those. Take only one of the two approval links, or every approval will be counted twice. There are no statistics on individual leads here. Read more in the section [about the mini-tracker](tracker.md#postback).

> [!WARNING]
> **Important!** These links contain your [API key](profile.md#token). Paste them into postback settings only and don't show them to anyone.
