# Help and documentation

AlterCPA Lite is a server-based traffic arbitrage tracker. We provide you with tools to work with traffic and local sites: flows and smart split testing, domain parking and site storage, visit filtering and [cloaking](start.md), lead and click statistics, spend tracking and teamwork. Tracking is supported both through server postbacks and through client pixels.

Anything you want to automate can be connected through the [API](api.md). And the add-on modules bring conversions for ad networks, [Telegram notifications](tgbot.md), [offers](offio.md), [a second interface](lighter.md) and even [an AI assistant](aibot.md) - if your tracker lacks any of these, ask your administrator.

**Short manual summary**

1. **Create** your first [flow](flows.md) or [split test](split.md).
2. Park [domains](domain.md) to work with your traffic.
3. Take the **client file** or the **flow link** and [start your traffic](flows.md#link).
4. Analyze [statistics](stats.md), keep track of your [spend](spend.md) and calculate your profit.

[Video: AlterCPA Red: quick overview](https://www.youtube.com/watch?v=adIDufMBxWY)

<a id="manual"></a>
## Manual

- **[Tracking](flows.md)** - Flows and split tests, postbacks and pixels, traffic filtering, processing methods and teamwork.
    - [Flows](flows.md)
    - [Split tests](split.md)
    - [Postbacks and integration](postback.md)
    - [Tracking via pixels](pixel.md)
    - [Traffic filtering](filter.md)
    - [Processing methods](method.md)
    - [Macros](macros.md)
    - [Teamwork](team.md)
- **[Domains and sites](domain.md)** - Domain parking, the local site storage and choosing a server.
    - [Domain parking](domain.md)
    - [Site storage](sites.md)
    - [Preparing a site](prepare.md)
    - [Storage tricks](tricks.md)
    - [Choosing a server](server.md)
- **[Statistics](stats.md)** - Leads and statistics, spend, goals and events, tags and outgoing postbacks.
    - [Leads and statistics](stats.md)
    - [Spend analytics](spend.md)
    - [Setting up goals](goal.md)
    - [Setting up events](event.md)
    - [Tags and postbacks](tags.md)
- **[Cloaking](start.md)** - Filter campaigns and the filter file on your site, the visit log, blacklists and the mini-tracker.
    - [Campaign setup](start.md)
    - [Filter file](code.md)
    - [Cloaking statistics](visits.md)
    - [Blacklists](blacklist.md)
    - [Mini-tracker](tracker.md)
- **[Add-on modules](fbpix.md)** - These are add-on modules your tracker may not have.
    - [Facebook pixels](fbpix.md)
    - [TikTok pixels](ttpix.md)
    - [BIGO pixels](bgpix.md)
    - [Google conversions](gclid.md)
    - [Postbacks 2.0](p2b.md)
    - [Facebook Moderation](fbmod.md)
    - [Telegram bot](tgbot.md)
    - [Offio offers](offio.md)
    - [Inclusive design](lighter.md)
    - [AI assistant](aibot.md)
- **[Settings](profile.md)** - Profile, password and sign-in, and the tracker settings: goals and events, table columns, the site storage, PrivateFlare and domain notifications.
    - [Profile and sign-in](profile.md)
    - [Tracker settings](settings.md)

<a id="api"></a>
## API

- **[API interface](api.md)** - The first request, the token, the request and response format, errors and workspaces: the rules shared by all functions.
- **[Tracking and flows](api-tracker.md)** - Postbacks, flows and ways, the site storage, domains and click registration.
    - [Postbacks](api-tracker.md)
    - [Flows and ways](api-flows.md)
    - [Sites](api-sites.md)
    - [Domains](api-domains.md)
    - [Click API](api-click.md)
- **[Statistics](api-stats.md)** - Leads, clicks and their statistics, ad spend import, the logs of API requests and postbacks.
    - [Traffic statistics](api-stats.md)
    - [Ad spend import](api-adv.md)
    - [Logs](api-logs.md)
- **[Traffic filters](api-campaigns.md)** - Filter campaigns and the filter file, visit checks with their log, blacklists.
    - [Filter campaigns](api-campaigns.md)
    - [Visit checks](api-filter.md)
    - [Blacklists](api-blacklist.md)
- **[Add-on modules](api-fbpix.md)** - This is the API of your add-on modules.
    - [Facebook pixels](api-fbpix.md)
    - [TikTok pixels](api-ttpix.md)
    - [BIGO pixels](api-bgpix.md)
    - [Google conversions](api-gclid.md)
    - [Postbacks 2.0](api-p2b.md)
- **[System](api-profile.md)** - The profile and the API token, the team and its members, tracker settings.
    - [Profile](api-profile.md)
    - [Team](api-team.md)
    - [Settings](api-settings.md)
