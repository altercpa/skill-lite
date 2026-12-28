# Mini-tracker

Every [filter campaign](start.md) can count the clicks and leads that have passed through it. It's the simplest of counters: it doesn't follow changes in leads or store their data, it only counts how many there were. If you need the leads themselves and detailed statistics, head for the [full tracker](#full).

<a id="mini"></a>
## What does the mini-tracker count?

The numbers are right in the campaign list: open the "Cloaker" section (in the collapsed menu it's called "My campaigns"). Most columns have icons instead of names, and the name pops up when you hover over one:

- **Clicks** - all visits processed by the filter: target and dummy together.
- **Target** - the number of target visits, used in the calculations below.
- **Dummy** - the number of junk visits rejected by the filter.
- **Leads arrived** - the total number of leads or actions on the target site.
- **Leads approved** - the number of approved leads or successful actions.
- **Leads cancelled** - the number of cancelled leads or failed actions.
- **Money earned** - the total earnings on approved leads.
- **CR** - conversion rate: the ratio of all leads to target visits.
- **EPC** - earnings per click: the ratio of earnings to target visits.
- **Approve** - the ratio of approved leads to all leads.

![The campaign list with the counters: clicks, target and dummy visits, leads, approvals, cancellations, earnings, CR, EPC and the approval rate](img/start-list.png)

The numbers in the "Clicks", "Target" and "Dummy" columns open the [visit log](visits.md) of the campaign: all visits, only the target ones or only the dummy ones.

Everything is counted over the whole life of the campaign, with no breakdown by date. A copy of a campaign starts from zero. Postbacks of the full tracker add nothing to these columns: the mini-tracker has [its own](#postback). Visits from [flows with a campaign connected](filter.md#campaign) aren't counted here either, although they do get into the log.

<a id="postback"></a>
## Connecting an affiliate network

To connect the mini-tracker to an affiliate network, you need to set up postbacks for a new lead, an approved lead and a cancelled lead.

1. Open the "Cloaker" section and click "Settings" (the button with a pencil) next to your filter campaign.
2. Scroll down to the "Postbacks" block, it's almost at the very bottom.
3. Copy the ready-made addresses and paste each one into the matching status on the affiliate network's side.

There are four addresses:

- **New leads** - for the new lead status.
- **Lead approved** - for an approval without an amount, so the earnings don't grow.
- **Lead approved with amount** - also for an approval: replace `{payout}` with your affiliate network's macro for the amount.
- **Lead cancelled** - for cancelled leads.

Use only one of the two approval addresses, otherwise every approval is counted twice. At the very least, set up the new lead and the approval with an amount. The new lead must always be sent, along with its approval or cancellation: it's the only thing that raises the number of leads, and without it the CR and the approval rate will be wrong.

![The "Postbacks" block of the campaign settings: four ready addresses](img/tracker-postbacks.png)

The address looks like this:

```url
https://.../api/filter/postback.json?id=...&uid=4567&status=new
```

The postback function has three parameters:

- `uid` - the ID of your filter campaign.
- `status` - the lead status (`new`, `approve`, `cancel`). The other status names the postback understands are listed in the [API description](../../references/api-filter.md#postback).
- `payout` - the amount for the lead (only counted for the `approve` status). A negative amount reduces the earnings, but the approval is still counted.

The address also has an `id` in it: that's your [API token](profile.md#token). You can't use such an address to top up someone else's campaign: the token must belong to its owner. If you change the token, replace the addresses with new ones.

> [!WARNING]
> **Important!** The token gives access to your account, and the affiliate network will see all of it. Only paste these addresses where you trust the other side, and don't show them to anyone else. Don't want to hand over the token? Use the [full tracker](#full): [its postbacks](postback.md) carry a separate key instead of the token.

> [!WARNING]
> **Very important!** These postbacks can't handle duplicates or incorrect submissions. Every time a postback is called, it increases the counter of leads in the chosen status. Only add postbacks to those statuses on the affiliate network's side that won't be sent more than once.

<a id="full"></a>
## Full tracker

You can use the full AlterCPA Lite tracker right inside our traffic filtering service, with lead data and summary statistics. Its main sections are in the main menu, or under "Tracker" in the collapsed menu. Start with [flows](flows.md), and see the numbers on the [Leads and statistics](stats.md) page.
