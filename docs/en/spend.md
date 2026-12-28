# Spend analytics

The tracker lets you keep track of your ad spend and analyze the ROI of your ad campaigns. The cost of a click can come in the link, be uploaded via the API or be imported straight from third-party analytics services.

<a id="methods"></a>
## Working methods

There are four ways to get your spend into the tracker:

- [Automatic import](#auto) connects to ad networks and analytics systems and pulls the spend data on a schedule through their API.
- [Passing it in the link](#link) is handy for teaser networks that can put the cost of a click right into the link they send the visitor to.
- [Manual import](#manual) comes in useful for testing the ROI calculation itself or for networks where importing the spend is not possible at all.
- [Working via the API](#api) is an automated version of the manual import: use it to upload data from other services, for example, with postback requests.

You can use all these methods at the same time for different sources. Just be sure to set up the [flow links](flows.md#tags) themselves.

[Show examples](#example)

> [!WARNING]
> **Extremely important!** Spend import will not work all by itself, it needs the links to be set up in a special way. In one of the [UTM tags, in SubID or in the "Customer" tag](tags.md#tags) you must send the ID of the creative, ad or ad set that you will later import the statistics by. Otherwise we simply won't be able to match your clicks with the imported spend.

<a id="matching"></a>
## How spend finds its clicks

The ad network knows how much you spent on an ad, an ad set or a campaign, and the tracker knows your clicks. What ties them together is the ID you pass in a tag of the link:

1. The tracker gets the amount spent for each ID from the network.
2. It finds the clicks of the same period that have this ID in the chosen tag.
3. It splits the amount equally between them.

For example, the network counted 10 dollars for an ad, and the tracker has 100 clicks for it over the same period - each one gets a price of 10 cents.

- Every check writes the price anew, so it keeps up with both the growing spend and the new clicks.
- If there are no clicks with this ID, the spend goes nowhere.
- A personal import sets the price only in your own clicks, a team import - in the clicks of the whole team.
- Some networks report the spend day by day, and then the price is calculated for each day separately. In all other cases the amount for the whole period is spread over all of its clicks.
- The currency is saved along with the price, and the reports convert everything automatically.

See your spend, profit and ROI in [statistics and analytics](stats.md#columns).

<a id="auto"></a>
## Automatic import

Services for automatic import are connected in the "Spend" section, and for the whole team - in the "Team - Spend" section. To add a new import, enter a name, choose a service from the drop-down list and click "Add": the settings will open. You can connect as many services as you like.

![The "Import cost per click" page: the form that adds an import, the "Request log" and "Manual import" buttons, four imports, three active and one disabled, with the last and the next check](img/spend-list.png)

The table shows when each import was last checked and when it will be checked again. A click on the status turns it on and off. Deleting removes the import along with its request log, while the prices already written to the clicks stay where they are.

All imports share some common settings, the same for every service:

- **Spend import is enabled** - activates the import schedule. In a new import this box is not ticked.
- **Name** - makes the import easier to find.
- **Access settings** - the URL, API keys, logins and passwords the import needs to work, different for each service.
- **Check** - the schedule: "Each hour", "Once 3 hours", "Twice a day", "3 times per day", "Once a day" or "Once 3 days". The general recommendation is to check three times a day.
- **Period** - the time the data is fetched for: "Today", "Yesterday", "Today and yesterday", "3 days" or "1 week". The best choice is "Today and yesterday".
- **Add price to unique clicks only** and **Add price to target (valid) clicks only** - the whole amount is split only between such clicks. Valid clicks are the ones that passed the [filter](filter.md).
- **UTM Source** - only clicks with this `utm_source` get the price, even if another source happens to have the same ID. Handy for keeping traffic sources apart.
- **UTM tag** - where you send the ID: `utm_content`, `utm_term`, `utm_medium`, `utm_campaign`, `utm_source`, `domain`, `subid`, `flow`, `way` or `customer` (the "Customer" tag).
- **Contains** - not every network has it: which ID exactly is in this tag. Your choice must match what you have in the link.

> [!WARNING]
> **Important!** If you pass the ID in `utm_source`, leave the "UTM Source" field empty: otherwise its value will replace the ID.

![The settings of an FB: Facebook import: enabled, the API key, checked three times a day for today and yesterday, UTM Source facebook, the utm_content tag with the ad ID, the proxy fields](img/spend-form.png)

As a rule, all imports are set up in the same way:

1. Create an import for the ad network you need.
2. Enter the API key of this network.
3. Choose to check three times a day, for yesterday and today.
4. Enter the `utm_source` tag you use for the traffic from this source.
5. Choose `utm_content` as the main tag and send the ID of your creative in it.

These general recommendations work for most networks. Don't forget to enable the import and save the settings. Checks run on a schedule, not at the moment you save: the first one starts within ten minutes after you enable a new import, and the time of the following ones may drift a little. There is no "check right now" button on the screen.

A team lead only needs to set up [the import once for the whole team](team.md#spend). Just don't connect the same ad account in both the personal section and the team one.

<a id="log"></a>
### Request log

Spend not showing up? Click the "Request log" button on the spend page. You can filter the entries by import (the "Ad network" filter) and by status: "Success" or "Error". Each page has 50 rows: the import, the time, the status, the server's response code and how long the request took. The button in the row opens the request itself and the "Server response".

> [!WARNING]
> **Don't take the status at its word.** "Error" only means that nothing at all came back. A refusal from the ad network, because of a wrong token, for example, is recorded as "Done" ("Success" in the filter), so look at the code and the text of the response.

![The request log of the imports: the filters and seven requests, six with response codes 200 and 400 and one with no response](img/spend-log.png)

![The window of a request to Facebook: the URL, the GET parameters and the server response refusing a wrong token](img/spend-reply.png)

The request may contain your access token, so don't show the log to strangers. And if the network responds as it should but there are still no prices, check that the right ID really arrives in the chosen tag: you can see it in the [click log](stats.md#log).

<a id="link"></a>
## Passing it in the link

When you work with teaser networks, you can pass the cost of a click right in the query string. There are two parameters for this:

- `cpc` - the cost of a click in the currency of your choice, with up to 6 decimal places.
- `cur` - the currency of the cost, `usd` by default.

You don't have to add them by hand: fill in the "Cost per click macros" and "Currency" fields in the flow settings, and the tracker will add both parameters to the [flow link](flows.md#tags) by itself. Dollars don't need `cur`, so it won't be in the link.

We recommend this approach when you work with [redirects](method.md#http302). In other cases the visitor may accidentally refresh the page and so add one more price tag to the click.

<a id="manual"></a>
## Manual import

You can enter the spend for a period by hand. To do this, click the "Manual import" button in the "Spend" section and fill in the form.

![The manual import form: a total spend of 250 USD for December 14-20 on the flow Mixer IT, both boxes about unique and valid clicks ticked](img/spend-manual.png)

Enter the spend in one of these ways:

- **Total spend** - the amount you spent on all the clicks. It is spread evenly, the same for every click.
- **Cost per click** - the same amount for each click.
- **Null the price for selected clicks** - comes in handy for wiping out wrong price tags.

Fill in just one of them: the null checkbox overrides both amounts, and the cost per click overrides the total spend.

- **Currency** - USD by default, but you can enter prices in any currency, they will be converted automatically when you view the statistics.

Set the criteria for the clicks that get the price. You need at least one of them: a date, a flow, a country or a tag. The checkboxes for valid and unique clicks don't count as criteria, they only narrow the selection.

- **Date from** and **Date to** - the range of dates the price is set for, both days included.
- **Flow** and **Country** the clicks came from. The team form has no choice of flow.
- **UTM tags**, **domain** and **SubID** - the tags you can use to filter the clicks and add data for specific ads and campaigns.
- **Add price to target (valid) clicks only** - when you use traffic filters, the price is written to the clicks that were not sent to the [trafficback](filter.md#trafficback).
- **Add price to unique clicks only** - repeat visits don't get a price tag.

Both boxes are ticked here by default: untick them if the price should go to all clicks.

> [!WARNING]
> **Check the conditions!** The new price replaces the old one on every matching click, and this can't be undone.

The form reports an error if there is no price, no condition at all, or not a single click was found for the total spend. With a cost per click, though, it reports success even if there were no matching clicks.

<a id="api"></a>
## Working via the API

The API works in the same way as the manual import. You can upload the total spend or the cost per click and filter by dates, flows, ways and tags. The full documentation is in the [API](../../references/api-adv.md#spend) section.

Automatic imports can be managed via the API too, where they are called integrations. And only the API lets you [run an unscheduled check](../../references/api-adv.md#update).

[API documentation](../../references/api-adv.md#spend)

<a id="example"></a>
## Setup recommendations

Here we have collected recommendations for connecting various ad sources. For Facebook, use [Dolphin Cloud](#dolphincl), [Dolphin](#dolphin), [FBtool](#fbtool) or the [direct import](#facebook).

<a id="adpartner"></a>
### AdPartner

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with AdPartner, enter your API key. Pass the ad campaign ID in the tag, using the macro the network has for it. The spend comes in hryvnias.

<a id="directadvert"></a>
### DirectAdvert

- **Working method**: passing the cost of a click in the link.
- **Link tail**: `&cpc={CLICK_PRICE}`

Your link will look something like this:

```url
https://track.altercpa.one/face?utm_source=directadvert&utm_medium={SRC_ID}&utm_content={AD_ID}&cpc={CLICK_PRICE}
```

<a id="dolphincl"></a>
### Facebook via Dolphin Cloud

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with Dolphin Cloud, enter the token in the "API key" field. You can get the token on the [https://cloud.dolphin.tech/app/fb/settings](https://cloud.dolphin.tech/app/fb/settings) page, in the "Authorization token for integrations" field. The "Contains" field is set to the campaign by default, you can choose the ad set or the ad instead. The currency is chosen here too.

To import the statistics, use `utm_content`, which should look like this:

- **Import by campaign ID**: `utm_content={{campaign.id}}`
- **Import by ad set ID**: `utm_content={{adset.id}}`
- **Import by ad ID**: `utm_content={{ad.id}}`

<a id="dolphin"></a>
### Facebook via server-based Dolphin

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with Dolphin, enter the URL where it is installed, in the `http://site.com/` format, and put the token in the "API key" field. To get the token, follow the **[official instructions](https://documenter.getpostman.com/view/15402503/TzJrBJdk)**. Don't use the administrator's token, it won't let you import the statistics of other users. Each Dolphin user has to add an import of their own. The "Contains" field is set to the campaign by default, you can choose the ad set or the ad instead. The currency is chosen here too.

To import the statistics, use `utm_content`, which should look like this:

- **Import by campaign ID**: `utm_content={{campaign.id}}`
- **Import by ad set ID**: `utm_content={{adset.id}}`
- **Import by ad ID**: `utm_content={{ad.id}}`

<a id="fbtool"></a>
### Facebook via FBtool

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with FBtool, enter your API key. You can list the IDs of the accounts you want the statistics for, separated by commas. If no accounts are listed, the statistics are imported for all of them. The "Status" field selects the campaigns: all, active, paused or disapproved. The "Contains" field is set to the ad by default, you can choose the ad set or the campaign instead.

To import the statistics, use `utm_content`, which should look like this:

- **Import by campaign ID**: `utm_content={{campaign.id}}`
- **Import by ad set ID**: `utm_content={{adset.id}}`
- **Import by ad ID**: `utm_content={{ad.id}}`

<a id="facebook"></a>
### Facebook directly

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with Facebook directly, enter your API token in the "API key" field. Register on developers.facebook.com and create an app of the Other - Business type. Once it is created, go to Marketing API, tick all the boxes in the Tools section and click Get Token. We recommend using a proxy for the import: an address like `socks5://1.2.3.4:56` goes in the "Proxy for requests" field, and `user:pass` in the "Proxy authorization" field.

The spend is imported for all the ad accounts available to the token, there is no list of accounts here. The "Contains" field is set to the ad by default, you can choose the ad set or the campaign instead.

To import the statistics, use `utm_content`, which should look like this:

- **Import by campaign ID**: `utm_content={{campaign.id}}`
- **Import by ad set ID**: `utm_content={{adset.id}}`
- **Import by ad ID**: `utm_content={{ad.id}}`

<a id="mgid"></a>
### MGid

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with MGid, enter your login (email) and password. In the "UTM tag" field, choose the tag you pass the ad campaign ID in. The spend comes in the currency of your wallet.

<a id="mixadvert"></a>
### MixAdvert

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with MixAdvert, enter your login and the token from the API section (in the "API key" field). The "Contains" field is set to the campaign by default, you can choose the teaser instead.

<a id="tiktok"></a>
### TikTok

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with TikTok, get a Long-term Access Token in TikTok For Business and enter it in the "API key" field. List the advertiser IDs in the "Advertiser IDs" field, separated by commas: this field is required. The proxy is set up in the same way as for [Facebook directly](#facebook).

The "Contains" field is set to the ad by default, you can choose the ad group or the campaign instead. Send the network's macro for this ID in the tag.

<a id="bigo"></a>
### BIGO Ads

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

Ask your BIGO Ads manager for access to the Marketing API: you will get a Client ID, a Secret and a Refresh Token. The Client ID goes in the "API key" field, the Secret in the "API secret" field, and the Refresh Token in the field of the same name. If you leave it empty the next time you save, the old token isn't going anywhere.

The "Contains" field is set to the ad by default, you can choose the ad set or the campaign instead. Send the network's macro for this ID in the tag.

<a id="luckyads"></a>
### LuckyAds

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with LuckyAds, enter the token from the API section in the "API key" field. The "Contains" field is set to the campaign by default, you can choose the ad group (called "adset" in the list) or the ad instead. The currency is chosen here too. Send the network's macro for this ID in the tag.

<a id="vk"></a>
### VK Ads

- **Working method**: automatic import.
- **Recommended check period**: yesterday and today.
- **Recommended check frequency**: three times a day.

To integrate with VK, enter the client ID in the "Login" field and the secret key in the "API secret" field. The "Contains" field is set to the banner by default, you can choose the group or the campaign instead. Send the network's macro for this ID in the tag. The spend comes in rubles, and the days are counted in Moscow time.

> [!WARNING]
> **Careful with the checkbox** "Automatically remove outdated tokens on request". When VK says the token limit is used up, the tracker deletes this client's tokens. Other services on the same keys will be left without theirs. And without the checkbox, once the limit is used up, the import gets nothing until it frees up.
