# Statistics and analytics

The tracker's statistics live on three screens: detailed lead data in the "Leads" section, summary click statistics in the "Statistics" section, and the same statistics in depth in the "Analytics" section. Individual visits, one by one, are in the [click log](#log).

> [!WARNING]
> **Important!** Dates are not the only way to look at your statistics! Just pick the criterion you need in the first drop-down list of the filters. On a mobile device, open the filter settings with the button first. You'll get the full set of tags you can group the statistics by.

<a id="leads"></a>
## Lead statistics

Every lead that arrives by [postback](postback.md) ends up in the "Leads" section. Open it, and you'll see all the leads in the tracker: newest first, 50 per page, with no limit on the period.

![The "Leads" section: search by dates and status, and the eight newest leads of two flows with statuses from "New" to "Trash", prices, domains and tags](img/stats-leads.png)

The table shows the date, flow, way, site, status, country, price, the five UTM tags, domain and SubID right away. The gear button, "Column settings", lets you add the real status, IP address, goal, cost, customer, name, phone, email and comment. The tracker remembers your choice.

- **Date** - when the lead reached the tracker. It doesn't change when the status does.
- **Status** - "New", "Hold", "Approve", "Cancel" or "Trash". The "Real status" column holds the status text exactly as it came to us.
- **Price** - the payout for the lead, shown whatever the status. **Cost** - the order amount, not what you paid for the lead. An amount sent without a currency is taken as USD.
- **Customer** - the value passed along with the lead or taken from its click.

> [!WARNING]
> **Important!** The `hold` status in our tracker **is not a pending status**. It's a delayed confirmation: leads that have been approved but not paid for yet. It counts towards the approval rate and EPC. Don't use it for leads that are still waiting for a decision.

<a id="leadfind"></a>
### How to find a lead

Set the start and end dates in the top bar, add a status if you like, and click "Find". On a phone these fields are tucked away under the "Filter" button.

Need to search by something else? Click the funnel button to open the advanced search: flow, country, site, goal, domain, SubID, UTM tags, customer, IP, lead ID, click ID, device, OS, browser and filtering result. The site and goal fields only appear if you have sites and active goals. The number on the funnel shows how many conditions are on right now.

The tags have an "empty value" checkbox: tick it to find the leads that don't have that tag.

You can also do without the form: click a flow, way, site, goal, country, IP, status or tag right in the table, and the list is filtered by that value. For a way it's the only option, since the advanced search has no such field.

<a id="leadcard"></a>
### Lead card

Click the `[i]` button in the lead's row. The card holds everything known about the lead:

- Lead ID, date, flow, way, site and goal.
- Statuses, price and cost with their currencies.
- Click ID, UID, ad click ID, domain and tags.
- Contacts and any additional fields passed when the lead was created.
- IP address and country, User-Agent and the browser and operating system worked out from it. Click the IP to open whois in a new tab.

At the bottom of the card is the change history: when it happened, which status replaced which, and at what price and cost. A record appears when the status, price or cost changes. If none of them ever has, the history is empty.

![A lead card: flow, way, click ID, site, IP and country, goal, status, price and cost, tags, contacts, device and the status history from "New" through "Hold" to "Approve"](img/stats-lead-card.png)

To take your leads with you, use the "Excel" button. The file gets every lead that matches the current search, not just the page you have open. It also gets all their data except the way, the UID and the additional fields, no matter which columns you've chosen on the screen.

<a id="clicks"></a>
## Click statistics

The summary of your visits and leads lives in the "Statistics" section. In the first list, choose what to group the report by:

- **Time**: Date and Hour.
- **Source**: [Flow](flows.md), [Way](split.md#ways) and [Site](sites.md).
- **[Traffic filtering result](filter.md#log)**: Filter.
- **Geography**: Country and IP-address.
- **Visitor**: Device, OS and Browser.
- **[Tags](tags.md#tags)**: Domain, SubID, UTM Source, UTM Campaign, UTM Content, UTM Term, UTM Medium and Customer.

The team sections and the "All" mode also have the "User" grouping.

Then set the period and click "Show". The report opens on the last 7 days, today included, and there are buttons for a quick choice: "Today", "Yesterday", "Week" (the same 7 days) and "Month".

As long as the currency list says "— $ —", lead currencies are ignored altogether and the amounts are simply added up as they are. Choose a currency, and all amounts are converted to it. The choice lasts until the end of your session.

The funnel button opens the advanced filters: flow, country, site, domain, SubID, UTM tags, customer, IP, device, OS, browser and filtering result. You can't filter by goal or way here. This is also where you change the time zone: normally it's the one from your [profile](profile.md), and if you choose another, the days and hours are recalculated.

![A week by date: the line "The graph is hidden, press here to show", clicks, uniques, CR, EPC, approval rate, leads by status, amounts and the total row](img/stats-report.png)

Dates run from newest to oldest, hours start from midnight, and everything else goes by name. When there are two rows or more, a row with totals appears. The lead counts in a row (the total and each status) are links: click one to see those very leads in the "Leads" section.

> [!WARNING]
> **Important!** Clicks aren't kept forever: they're deleted after a year, unless the tracker's administrator has set a different period. The leads stay, so a report for an old period will have no visits and no spend, and its CR, EPC and ROI will be zero. If you need the history, [download the report to Excel](#graph) in advance.

If you can see more than just your own traffic, there's a "My" / "All" switch. The team screens are covered in the article on [teamwork](team.md#stats).

<a id="columns"></a>
### Report columns

What you see right away is clicks, uniques, CR, EPC, approval among valid leads, all leads, the five statuses and the three earnings amounts. Everything else, including spend, goals and events, is ticked under the "Settings" gear button. The tracker remembers your choice.

Valid leads are all leads except trash.

| Column | What it shows |
|---|---|
| Total clicks, Unique clicks | Visits and the unique ones among them |
| Unique rate | Unique clicks as a percentage of all clicks |
| Jumps to next, Percent of jumps | Jumps to the second step (landing page) and their percentage of unique clicks |
| CR, CRt | Conversion of unique clicks into valid leads and into all leads |
| EPC | Earnings per unique click |
| EPL | Earnings per lead in hold or approve |
| EPLv, EPLt | Earnings per valid lead and per any lead |
| Approve among valid, among all | Hold and approve as a share of valid leads and of all leads |
| Total leads, Valid leads, by status | Number of leads |
| Total earnings, Amount in hold, Paid amount | Total earnings are hold plus paid |
| Total cost, Cost in hold, Paid cost | The same for order amounts |
| Mean cost (three columns) | Order amount per lead: for hold and approve together, for hold and for approve |
| CPC | Spend per unique click |
| CPL, CPLv, CPLa | What any lead, a valid lead and an approved lead costs you |
| Spend, Profit, ROI | Money spent, profit and the percentage on top of the spend: red below zero, green above |

Spend comes from the [click price](flows.md#tags) received with the visit or [via the API](../../references/api-adv.md#spend), and from [spend import](spend.md).

<a id="graph"></a>
### Graph, sorting and Excel

The graph is hidden by default. To open it, click the line "The graph is hidden, press here to show" above the table. Use the checkboxes above the columns to choose what to draw, and click "On the graph" to hide it again. The tracker remembers all of this.

![A report on three ways with the graph open: bars for uniques, all leads and total earnings, the column checkboxes below them and "On the graph"](img/stats-graph.png)

Click a column header to sort by it. Hold Shift to add a second column.

The download icon saves the report to Excel: with the current period and filters, and only with the columns shown on the screen, goal columns included.

<a id="anal"></a>
## Traffic analytics

The "Analytics" section is another way to look at click statistics. It arranges them in a hierarchy and lets you drill down into it.

Drag the tags in the row above the table into the order you need (on a phone this row is tucked away under the "Source" button) and click "Show". You'll get a hierarchical report built in that order. Click the plus sign in a row to open the next level. If a filter is set for one of the tags, that tag is skipped in the hierarchy.

![Analytics: the row of tags above the table, two flows opened down to countries and Excel icons at the end of the rows](img/stats-anal.png)

The period, quick buttons, currency, funnel with the time zone, column settings, goals and events all work as they do in "Statistics". There's no graph here, though. Clicking a header sorts every level at once, and Shift adds another column.

Excel works here too: the icon at the top downloads the report, and the icon at the end of a row downloads the next level of that particular row.

<a id="goals"></a>
## Goals and events

Goals let you split leads further into groups, up to five of them, each with its own columns. Set them up with the "Goal" button in "Leads" or the target icon in "Statistics" and "Analytics". And to count what visitors do without creating leads, use [events](event.md#setup): their "Event settings" icon is in the same "Statistics" and "Analytics".

[Learn more about goals](goal.md)

<a id="log"></a>
## Click log

Recent visits recorded by the tracker are kept one by one in the "Clicks" log: newest first, 50 per page. By default it shows the clicks of the last 15 days. The period is set by the tracker's administrator. For older ones, turn to the "Statistics" and "Analytics" reports.

![The click log: eight visits with date, ID, flow, way, site, country, filtering result and tags, two of them turned away as a bot and by geo](img/stats-click.png)

The table shows the date, click ID (use it to find the leads it produced), flow, way, site, filtering result, country, the five UTM tags, domain and SubID right away. The gear button lets you add the marks of a unique click and of a jump to the second step (landing page), the IP address, the price (if it was received with the visit or via the API) and the customer.

Search by dates and filtering result. The funnel button opens the advanced search: flow, country, site, domain, SubID, UTM tags, customer, IP, click ID, device, OS and browser.

The `[i]` button opens the click details, including the ad click ID, the User-Agent and the browser and operating system worked out from it.

The "Excel" button downloads every click that matches the current search, with all the data except the way, no matter which columns you've chosen on the screen.

Visits checked by the filter of your campaigns are recorded separately, in the [visit log](visits.md#log).
