# Teamwork

The tracker lets media buyers team up and share sites, domains, spend imports and blacklists. Team leads see the analytics for the whole team's traffic, help members with their flows and set up their filter campaigns. Everyone still keeps their own account, their own flows and their own statistics.

<a id="join"></a>
## How do I join a team?

Ask your team lead for the join link. Log into the tracker with your own username and password, open the link and click "Join now". That's it, you're on the team: there is no approval to wait for.

> [!WARNING]
> **Important!** From the moment you join, team leads can see all your clicks and leads. Traffic you ran before joining or after leaving stays yours alone. Flows and filter campaigns are different: team leads have full access to them, visit log included, even if you created them long before you joined.

You can only be in one team at a time. If you open another team's link and join it, you leave your current team automatically.

To leave, open "My team" and click "Leave the team". If you don't see that section, ask a team lead to remove you from the member list. Your flows, sites, domains and statistics leave with you, while the team's sites, domains and blacklists are no longer available to you. If the team has its own [site storage](#sites), the files of your sites won't move out of it, so you'll need to upload them again. The clicks and leads you brought in while on the team stay in its statistics.

<a id="create"></a>
## Creating a team

Open the "Team" section, think up a name and click "Create". You become the team lead and go straight to the settings. If there is no such section in your menu, teams on your tracker are created by the administrator: send them the list of members and say who will be the team lead.

Now invite your people. Copy the join link from the team page and send it to everyone you want on board. There is no limit on the number of members. If the link falls into the wrong hands, click "Reset join link": the old one stops working, and everyone who has already joined stays on the team.

![Team page: description, join link and members](img/team-main.png)

It's worth getting the team settings in order right away:

- **Name** - every member sees it on the team page.
- **Description** - your team's home page. Use it for the house rules, contacts of managers and finance people, and links to important internal resources.
- **Teamleads** - the people who run the team. There can be several. They all have equal rights, and any team lead can strip another of the role, so pick people you trust.
- **Show everyone the main page with description of the team** - without this checkbox, only team leads see the "My team" section. Members lose the button for leaving the team along with it.
- **Show everyone the list of team members** - members see each other's names, emails and contacts.
- **Share the team statistics to all members** - everyone sees the clicks, leads and analytics of everyone else. Handy for training teams that go over case studies and mistakes together.
- **Enable the shared team filter blacklists** - members can edit the team's blacklists, not just use them.

![Team settings: team leads, description and access switches](img/team-settings.png)

In a team you create yourself, everything is on except shared statistics. If the administrator created the team, check the boxes: they all start out cleared.

A team lead can't simply leave the team: another team lead has to take the role away from them first.

> [!WARNING]
> **Important!** The "Remove team" button permanently deletes the team's sites with all their files, the team's domains and the storage settings. The team's blacklists and spend imports become unavailable too. Members keep their own flows, clicks and leads.

<a id="access"></a>
## Who sees what?

A team lead works with every section of the "Team" block in the menu. What members can use depends on the section and on your settings:

| Section | Team lead | Member |
|---|---|---|
| My team | Description, members, settings | Description and member list, if they are open |
| Leads, Statistics, Analytics, Clicks | The whole team's traffic | Only when statistics are shared |
| Flows | Flows of all members | Own flows in the personal section |
| Domains | Parking and setup | Choosing a team domain in own flows |
| Sites | Upload and setup | Choosing team sites in own flows |
| Spend | Import for the whole team | Own imports in the personal section |
| Cloak | Campaigns of all members | Own campaigns in the personal section |
| Traffic filters | Creating and editing lists | Choosing lists, and editing when access is shared |

<a id="stats"></a>
## Statistics and analytics

How much traffic the team is running, whose approval rate has slipped and whose setup is carrying the ROI: it's all there in four sections, "Leads", "Statistics", "Analytics" and "Clicks". They work just like your personal ones, only with the whole team's traffic in them.

The filters get an extra "User" field, so you can look at one person's numbers. Statistics and analytics can also be grouped by user, which puts the entire team in a single table. The shortcut is the statistics button next to a name in the member list.

![Team statistics by member with spend and ROI](img/team-stats.png)

Team statistics only include the traffic a member received while on the team. It stays there even after they leave.

[Statistics documentation](stats.md)

<a id="flows"></a>
## Members' flows

"Team - Flows" brings together every flow of every member. A team lead can adjust the settings, clone a winning flow or delete one that's no longer needed, without asking anyone for their password or talking them through the buttons over the phone.

![Team members' flows with the user filter](img/team-flows.png)

To create a flow for a member, first select them in the search field and click "Find". The button for adding a flow appears after that. The new flow belongs to the member you selected. If they leave the team, their flows leave with them.

[Flows documentation](flows.md)

<a id="domains"></a>
## Team domains

Park a domain once and the whole team can use it. This is the team leads' job, and it's done in "Team - Domains": they add domains one by one or as a list, check them, set up notifications and bind them to the flows of any member.

Members don't have to park anything: team domains simply show up in the domain list in the flow settings. They won't appear in the personal "Domains" section, which is only for a member's own domains.

[Domains documentation](domain.md)

<a id="sites"></a>
## Site storage

One storage for the whole team saves you the hassle of a separate server for each member. Set it up in "Team - Sites" with the "Settings" button, the same way as a personal one, except that the team has its own setup command there.

If you want to share your personal storage with the team, copy its settings. Be sure to fill in the "Control key" field: if it's empty in your personal settings, use the key shown there as a gray hint.

For every site they upload, a team lead chooses who gets access:

- **Public** - anyone on the team can use the site. Great when everybody is running the same offer with the same landing pages.
- **For one member** - a personal landing page, pre-landing page or white site that your tech person has prepared for someone in particular.
- **Hidden** - only team leads see the site. Good for drafts that aren't ready to be shown yet.

![Team sites: public, members' and hidden](img/team-sites.png)

Members choose the sites available to them in ways and trafficback and see their statistics, but can't change them. They still upload their own sites in the personal "Sites" section, and the files go to the team server.

> [!WARNING]
> **Important!** An active team storage replaces the members' personal storages. Files are not moved: old sites have to be uploaded again, and members' own domains have to be pointed at the team server. The personal storage settings are kept and start working again if the member leaves the team.

> [!NOTE]
> All the team's sites sit in one shared folder and are not isolated from each other, so don't keep passwords or other sensitive data in them.

[Sites documentation](sites.md)

<a id="spend"></a>
## Spend import

Ad accounts are often shared, while only the team lead has access to the finances. In that case, set up the spend import once in "Team - Spend", and the tracker will spread the cost across the matching clicks of all members by itself. You get automatic import, manual upload and a request log here.

For the [spend to find its clicks](spend.md#matching), the whole team has to pass the campaign, ad set or ad ID in the tags in the same way. Agree on this before anyone launches.

> [!NOTE]
> Members' personal imports keep working. Don't connect the same ad account in both the personal section and the team one.

[Spend documentation](spend.md)

<a id="campaigns"></a>
## Filter campaigns

"Team - Cloak" gives a team lead the filter campaigns of all members. You can change the settings, copy a campaign or download the [filter file](code.md#download), and then work out who was turned away and why: the [visit log](visits.md#log) and [statistics by site and by date](visits.md#stats) are right there.

![Team members' filter campaigns](img/team-campaigns.png)

A new campaign is created the same way as a flow: first select a member and click "Find", then add the campaign.

[Campaigns documentation](start.md)

<a id="blacklist"></a>
## Blacklists

One member catches a pesky bot, and everyone is protected. The team's shared blacklists live in "Team - Traffic filters", and any member can choose them in their own campaigns.

Lists with the "Default" checkbox switch on by themselves: in campaigns with no filters selected, and in flows and ways with filtering enabled (header lists don't work there). If a campaign already has its own lists selected, add the team ones to it manually.

Team leads can edit the lists, and so can all members when access is shared.

[Blacklists documentation](blacklist.md)

<a id="modules"></a>
## Add-on modules

With the [AI assistant](aibot.md#dialogs) add-on module, the team lead can talk the whole team's business over with it, though your tracker may not have this module. If the administrator has installed add-on modules on the tracker, their sections appear in the "Team" block too:

- **[Facebook](fbpix.md#team), [TikTok](ttpix.md#team) and [BIGO](bgpix.md#team) pixels** - shared pixels for the whole team.
- **[Postbacks 2.0](p2b.md#team)** - advanced outgoing postbacks.
- **[Facebook Moderation](fbmod.md#team)** - hiding and deleting comments under the posts of your pages.
- **[Telegram bot](tgbot.md#team)** - team statistics and lead notifications right in Telegram.
- **TOP** - a shared TOP account where all members create bots and campaigns for Telegram channels and groups.

<a id="api"></a>
## API and the shared postback

The team has a postback of its own that accepts leads for the flows of all members. Enter it once in your affiliate network account, and there's no need to set up a postback for each person. You'll find the address in the "Flows" section under the "Postbacks" button. The tail of the address starts with the letter `x`. Keep in mind that this postback won't accept leads for clicks a member made before joining the team.

Almost everything a team lead does in the tracker can be automated through the API: getting statistics, leads and clicks, uploading spend, managing flows, sites, domains, campaigns, blacklists and the team itself. You'll need a team lead's token for this.

[API documentation](../../references/api.md)

<a id="right"></a>
## Teamwork at its best

**AlterCPA Lite and AlterCPA Cloud: each does what it does best**

[AlterCPA Lite](https://www.altercpa.pro/en/lite) is great at handling traffic. But a team also has offers, advertisers, leads and payouts, and for those we recommend [AlterCPA Cloud](https://www.altercpa.pro/en/cloud) - your very own affiliate network in the cloud. The server, installation and updates are on us. Here's what your team gets when the two work together:

1. **All offers in one place.** Advertisers and affiliate networks are connected to the platform once, and the team gets ready-made offers with landing pages. Nobody needs to be given access to your affiliate network accounts.
2. **Money in order.** Payouts are set in the offer, and each employee can have a rate of their own. Earnings are calculated automatically, and everyone has their own balance.
3. **Traffic under control.** Flows, split tests, filters and spend live in AlterCPA Lite, and lead statuses come back to it by postback.

Connecting them is easy: there's an add-on module for that, [Offio](offio.md), which your tracker may not have. It brings the platform's offers right into AlterCPA Lite, where they're added to a flow in two clicks, and users automatically get their own accounts on the platform. All the administrator has to do, just once, is enable the module and enter the platform's domain and its administrator's API key.

For large teams there's [AlterCPA Pro](https://www.altercpa.pro/en/pro) - the same platform, but on your own server and with no limits on clicks and leads. Offio connects to it in exactly the same way.

[Try AlterCPA Cloud](https://www.altercpa.pro/en/cloud)
