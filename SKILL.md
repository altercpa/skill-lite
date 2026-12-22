---
name: altercpa-lite-api
description: AlterCPA Lite tracker - the full API reference plus the user guide. Use whenever calling the tracker API, building integrations or writing code against it, and whenever explaining how the tracker works (flows and ways, split tests, domain parking, postbacks and pixels, goals and events, leads and statistics, teams, site storage, visit filtering/cloaking, blacklists, spend analytics). Triggers on any mention of the tracker's API functions, postbacks, flows, domains, filter campaigns, visit log, statistics, IP/network/header blacklists, click registration, lead details, tracker settings, team management (create, join, members, join key), the site file manager, API request and postback logs, profile, API token by login and password, API key reset, ad-spend connectors (Facebook, TikTok, VK and others), and the add-on modules fbpix (Facebook Conversions API), ttpix (TikTok Events API), bgpix (BIGO Ads Web Events API), gclid (Google offline conversions) and p2b (Postback 2.0, HTTP and Telegram).
---

# AlterCPA Lite: API and user guide

Two jobs: make correct API calls, and explain how the tracker behaves.

- **Writing a call**: find the function in the [index](#function-index), then read its section in the reference file. Names, allowed values, defaults and error codes are there, not here. Do not guess a parameter.
- **Explaining the tracker**: pick a page in [User guide](#user-guide).

The reference files are long. Read one section, not the file: `grep -n '^## ' references/api-flows.md` lists the headings with their line numbers, and the index below names the heading of each function.

In all files `https://domain.com` stands for the address of the user's tracker and `{token}` for the user's token. Ask for both if you do not have them.

## The rules in short

The full rules are in `references/api.md`: signature, response formats, the table of error codes, workspaces.

- **Address**: `https://domain.com/api/{app}/{function}.json?id={token}`.
- **Token**: user ID and API key joined by a hyphen, `123-abdce`, from the `/profile` page of the tracker or from `profile/login`. It goes in the address (`id`) or in a form body (`authid`). With a JSON body it must be in the address. It gives full access to the account: never put it into client-side code, and do not print it back needlessly.
- **Parameters**: query string, form body or JSON body with `Content-Type: application/json`; the body wins. `scope` is read from the address only.
- **Workspace**: `scope=user` (default), `scope=gang` for team leads, `scope=admin` for administrators. An unknown value silently means `user`. With `gang` or `admin`, `user` usually narrows the call to one person; with `admin`, `gang` picks a team. The section of the function tells where it differs.
- **Result**: `status` is `ok` or `error`, the code is in `error`, and the HTTP status follows the code. Always check `status`: the visit check and the Click API answer 200 even on failure.
- **Outside `/api`**: `/fltr/…` (visit check, `references/api-filter.md`), `/postbacks/{key}` (postback by key, `references/api-tracker.md`), `/track-…` (click registration by the client script, `references/api-click.md`). They have their own request rules.

Easy to mix up:

- **Two things are called filtering.** A flow's own filtering is a few switches inside a flow or way (`docs/en/filter.md`, functions `flows/*`). A *filter campaign* is a separate product with its own domain, file and statistics (`docs/en/start.md`, functions `filter/*` and `/fltr/`). Blacklists serve both.
- **Two postbacks.** Incoming ones tell the tracker about a lead (`tracker/postback`). Outgoing ones tell an ad network (flow settings, `docs/en/tags.md`; the `p2b` module).
- **`gangs` holds two sets**: team versions of the tracker functions (`stats`, `leads`, `postback` and others), and management of the caller's own team (page `api-team`).
- **Add-on modules** `fbpix`, `ttpix`, `bgpix`, `gclid`, `p2b` (pages `api-fbpix`, `api-ttpix`, `api-bgpix`, `api-gclid`, `api-p2b`) may be absent on a tracker: the call then returns `func`. In them the record ID is `pb` or `doc`; `id` is always the token.
- **Your own account** is the `profile` section, page `api-profile`: `profile/login` issues the API token for a login and password; name, contacts, API key reset.

## Reference files

| File | KB | What is inside |
|---|---|---|
| `references/api.md` | 13 | **API interface.** The filter and tracker API lets your code check visits, manage traffic and get statistics. |
| `references/api-filter.md` | 56 | **Filtering API.** Filtering functions quickly check visits to your sites and decide whether to show the visitor the target site or the dummy site. |
| `references/api-tracker.md` | 31 | **Tracker integration API.** Integration functions connect the tracker to third-party services: they take in conversions and expenses and hand out reference lists and settings. |
| `references/api-stats.md` | 38 | **Tracker statistics API.** These functions fetch leads, clicks and summary statistics from the tracker. |
| `references/api-blacklist.md` | 57 | **Blacklists API.** The blacklists API lets you manage what the traffic filter blocks: IPv4 addresses, IPv4 networks, IPv6 networks and request-header rules. |
| `references/api-click.md` | 22 | **Click API.** Click API is the low-level tracker interface that registers a click and tells the client file what to show to the visitor. |
| `references/api-sites.md` | 23 | **Site storage API.** The site storage API lets you upload sites to your storage, edit and delete them, download them as an archive and work with their files. |
| `references/api-domains.md` | 31 | **Domains API.** The domains API parks your domains in the tracker: you list, add and delete them, check their status, attach them to flows and find out which DNS records a domain needs. |
| `references/api-flows.md` | 54 | **Flows and ways API.** The flows API lets your code get, create, change and delete flows and their ways. |
| `references/api-adv.md` | 32 | **Ad spend import API.** The ad spend import API manages integrations that pull expense statistics from ad networks on a schedule. |
| `references/api-logs.md` | 11 | **Logs API.** The logs API gives read access to two tracker logs: the log of incoming API requests and the log of outgoing postbacks. |
| `references/api-team.md` | 17 | **Team API.** The team API lets you create an affiliate team, join one, and manage its members and settings. |
| `references/api-profile.md` | 13 | **Profile API.** The profile API lets your code get a token by email and password, read and change the profile, issue a new API key and recover a password. |
| `references/api-fbpix.md` | 19 | **Facebook pixel API.** The Facebook pixel API manages the rules by which the tracker sends conversion events about your leads to Facebook. |
| `references/api-ttpix.md` | 19 | **TikTok pixel API.** The TikTok pixel API manages the rules by which the tracker sends conversion events about your leads to TikTok. |
| `references/api-bgpix.md` | 19 | **BIGO pixel API.** The BIGO pixel API manages the rules by which the tracker sends conversion events about your leads to BIGO Ads. |
| `references/api-gclid.md` | 21 | **Google conversions API.** The Google conversions API manages offline conversion exports that Google Ads fetches by link as a CSV file. |
| `references/api-p2b.md` | 23 | **Postbacks 2.0 API.** The Postbacks 2.0 API manages the rules by which the tracker sends an HTTP request or a Telegram message when something happens to a lead. |

## Function index

`GET/POST` means either works. A function is called as `/api/<function>.json`; a name that starts with `/` is a full path.

### Filtering API: `references/api-filter.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `/fltr/{user}-{key}-{id}` | POST | Check the visit | Replace `{user}` and `{key}` with the API ID and key from your profile, and `{id}` with the ID of your filter campaign. |
| `filter/set` | GET/POST | Campaign setup | Changes the settings of a filter campaign or creates a new one. |
| `filter/clone` | GET/POST | Copy campaign | Creates a new filter campaign with the settings of an existing one: the mode, countries, target and dummy sites, blacklists, schedule and the other parameters of Campaign setup. |
| `filter/list` | GET/POST | Campaigns list | Returns filter campaigns. |
| `filter/get` | GET/POST | Get campaign info | Returns the data of a filter campaign. |
| `filter/del` | GET/POST | Delete campaign | Deletes a filter campaign together with its visit log. |
| `filter/make` | GET/POST | Download filtering file | Returns a ready-made `index.php` file for the filter campaign's site. |
| `filter/block` | GET/POST | Block IP address or header | Adds one entry to a blacklist: an IP address, a network or a header rule. |
| `filter/postback` | GET/POST | Send postback to mini-tracker | Sends a lead to the built-in mini-tracker: increases the lead counter of the given status (new, approved or rejected) and, for an approved lead, the earnings. |
| `filter/log` | GET/POST | Visit log | Returns one page of the filter campaigns' visit log, newest visits first. |
| `filter/stats` | GET/POST | Visit statistics | Returns statistics of checked visits for a period, by day or by campaign: how many visits in total, how many got the target site (`black`) and how many the dummy site (`white`), and how the block reasons split. |
| `filter/clear` | GET/POST | Clear the visit log | Deletes the visit log records that match the filters. |

### Tracker integration API: `references/api-tracker.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `/postbacks/{key}`, `tracker/postback`, `gangs/postback` | GET/POST | Postback | Creates a new lead or updates an existing one. |
| `tracker/spend`, `gangs/spend` | GET/POST | Spend import | Sets the click price for the traffic that matches your conditions. |
| `tracker/templates` | GET/POST | Postback templates | Returns the list of postback templates: presets for affiliate networks. |
| `tracker/networks` | GET/POST | Traffic sources | Returns the list of traffic sources, that is, ad networks. |
| `tracker/status` | GET/POST | Account status | Shows the state of your tracker account and your postback key. |
| `tracker/config` | GET/POST | Tracker settings | Returns the tracker settings: site storage, domain notifications, goals and events. |
| `tracker/reconf` | GET/POST | Change settings | Changes the tracker settings that Tracker settings returns. |

### Tracker statistics API: `references/api-stats.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `tracker/leads`, `gangs/leads` | GET/POST | Leads list | Returns leads in the `leads` field. |
| `tracker/lead`, `gangs/lead` | GET/POST | Lead details | Returns the full card of one lead by its ID, with the history of changes: how its status, price and check amount changed. |
| `tracker/stats`, `gangs/stats` | GET/POST | Click statistics | Returns a summary of clicks and leads for a period, grouped by the field you choose and broken down by goals. |
| `tracker/clicks`, `gangs/clicks` | GET/POST | Click list | Returns clicks: every visit that reached a flow, with or without a lead. |

### Blacklists API: `references/api-blacklist.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `blacklist/avail` | GET/POST | Available lists | Returns the lists that the owner of a filter campaign can attach to it. |
| `blacklist/list` | GET/POST | List of blacklists | Returns the blacklists of the current workspace with their settings: active lists first, each group sorted by name. |
| `blacklist/show` | GET/POST | List entries | Returns the entries of one list, page by page, with search and filters. |
| `blacklist/add` | POST | Create a list | Creates an empty list with the given name and kind in the current workspace. |
| `blacklist/edit` | POST | Edit a list | Changes the settings of a list. |
| `blacklist/del` | POST | Delete a list | Deletes a list with all its entries; this cannot be undone. |
| `blacklist/block` | POST | Add an entry | Adds one entry to a list. |
| `blacklist/remove` | POST | Remove an entry | Removes one entry. |
| `blacklist/change` | POST | Change an entry | Changes one entry: only the fields you pass change, the rest keep their values. |
| `blacklist/clean` | POST | Clean a list | Removes all entries of a list; this cannot be undone. |
| `blacklist/import` | POST | Import entries | Merges the entries of a CSV file into a list. |
| `blacklist/export` | GET/POST | Export entries | Downloads all entries of a list as a CSV file. |

### Click API: `references/api-click.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `/track-tds/{flow}` | POST | Register a click by flow code | Registers a click by the flow code `{flow}`: the `code` field in the flows API and the last part of the flow link. |
| `/track-dom/{domain}` | POST | Register a click by domain | Works like `track-tds`, but takes the domain `{domain}` instead of the flow code and uses the flow this domain is linked to. |
| `/track-pxl/{flow}`, `/track-thx/{flow}` | POST | Register a lead by pixel | These functions serve the pixels from Tracking via pixels. |

### Site storage API: `references/api-sites.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `sites/list` | GET/POST | Site list | Returns the sites of the chosen workspace. |
| `sites/add` | GET/POST | Upload a site | Creates a site in the storage. |
| `sites/edit` | GET/POST | Edit a site | Changes the name, type and visibility marker of a site and can replace its files. |
| `sites/del` | GET/POST | Delete a site | Deletes the site record and its folder on the storage with all files. |
| `sites/download` | GET/POST | Download a site | Returns a ZIP archive with all the site's files. |
| `sites/manager` | GET/POST | Site files | A file manager for the site: lists folders, returns and saves files, creates and deletes files and folders. |

### Domains API: `references/api-domains.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `domains/list` | GET/POST | Domains list | Returns the domains of the request's workspace, with filters and pages. |
| `domains/add` | GET/POST | Add a domain | Adds one domain. |
| `domains/check` | GET/POST | Check a domain | Checks a domain right away and returns its fresh data. |
| `domains/del` | GET/POST | Delete a domain | Deletes a domain together with all its confirmation files. |
| `domains/glue` | GET/POST | Attach a domain to a flow | Attaches a domain to a flow, so that the domain's main page opens that flow, or detaches it. |
| `domains/files` | GET/POST | List confirmation files | Returns all the confirmation files of a domain with their content. |
| `domains/confirm` | GET/POST | Create a confirmation file | Creates a confirmation file at the root of a domain. |
| `domains/change` | GET/POST | Change a confirmation file | Renames a confirmation file, replaces its content, or both. |
| `domains/remove` | GET/POST | Remove a confirmation file | Deletes one confirmation file; the domain and its other files stay. |
| `domains/dns` | GET/POST | DNS records for a domain | Returns the parking IP addresses and the DNS records to create at your registrar so that a domain points to the tracker. |

### Flows and ways API: `references/api-flows.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `flows/list` | GET/POST | Flow list | Returns the list of flows page by page, newest first. |
| `flows/get` | GET/POST | Get flow | Returns a flow with all its settings and all its ways. |
| `flows/file` | GET/POST | Client file | Creates the flow's client file `index.php` for you to put on your own server. |
| `flows/bundle` | GET/POST | Flow archive | Builds a ZIP archive with everything the flow needs on your own server. |
| `flows/caps` | GET/POST | Way caps | Returns the cap state of every way of a flow: how many leads each way has in the current period and whether it can still take traffic. |
| `flows/create` | GET/POST | Create flow | Creates a flow with one way. |
| `flows/clone` | GET/POST | Clone flow | Creates a copy of a flow with all its ways and settings. |
| `flows/change` | GET/POST | Change flow | Changes the settings of a flow. |
| `flows/remove` | GET/POST | Delete flow | Deletes a flow with all its ways. |
| `flows/add` | GET/POST | Add way | Adds a way to an existing flow. |
| `flows/copy` | GET/POST | Copy way | Copies a way with all its settings into the same flow or another flow of the same owner. |
| `flows/edit` | GET/POST | Edit way | Changes the settings of a way. |
| `flows/del` | GET/POST | Delete way | Deletes a way from its flow; the click and lead statistics of the way stay in the reports. |

### Ad spend import API: `references/api-adv.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `adv/types` | GET/POST | Connector types | Returns the connectors the tracker imports expenses through: the type code and the name. |
| `adv/tags` | GET/POST | Spend matching tags | Returns the click fields that can hold the ad ID. |
| `adv/list` | GET/POST | Integrations list | Returns the integrations of the workspace, filtered and paginated. |
| `adv/form` | GET/POST | Integration form | Returns in one call everything needed for the edit form of an integration: the saved fields, the connector settings and the reference lists for the drop-downs. |
| `adv/add` | GET/POST | Create integration | Creates an integration with just a connector type and a name. |
| `adv/edit` | GET/POST | Edit integration | Changes any part of an integration: the common fields, `status` included, and the connector settings. |
| `adv/update` | GET/POST | Run integration now | Moves the next check of the integration to now. |
| `adv/del` | GET/POST | Delete integration | Deletes the integration together with its records in the request log. |
| `adv/log` | GET/POST | Integration request log | Returns the log of requests that connectors sent to the ad networks: use it to find out why an integration does not work. |

### Logs API: `references/api-logs.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `logs/requests` | GET/POST | API requests log | Returns the log of incoming API requests to any application and function, not only postbacks. |
| `logs/postbacks` | GET/POST | Outgoing postbacks log | Returns the log of outgoing postbacks: requests the tracker sent to external addresses when a lead was created or its status changed. |

### Team API: `references/api-team.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `gangs/info` | GET/POST | Get the team | Returns the card of your team. |
| `gangs/make` | GET/POST | Create a team | Creates a team. |
| `gangs/join` | GET/POST | Join a team | Adds you to a team by its ID and join key. |
| `gangs/leave` | GET/POST | Leave the team | Takes you out of the team. |
| `gangs/edit` | GET/POST | Change the settings | Changes the team settings; team leads only. |
| `gangs/kick` | GET/POST | Remove a member | Removes a member from the team; team leads only. |
| `gangs/reset` | GET/POST | New join key | Issues a new join key; team leads only. |
| `gangs/del` | GET/POST | Delete the team | Deletes the team; any team lead can do it. |

### Profile API: `references/api-profile.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `profile/login` | POST | Token by email and password | Issues the API token for the email and password of an account: returns the user ID and API key that make it up. |
| `profile/info` | GET/POST | Profile data | Returns the profile of the token owner: name, email, account marks, contacts, team and time zones. |
| `profile/edit` | GET/POST | Edit profile | Changes only the fields you pass and leaves the others as they are. |
| `profile/reset` | GET/POST | New API key | Issues a new API key for the token owner. |
| `profile/recover` | GET/POST | Password recovery | Sends the account email a message with a link that signs in without a password. |

### Facebook pixel API: `references/api-fbpix.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `fbpix/list` | GET/POST | Pixel list | Returns the pixels of the workspace, ordered by Facebook Pixel ID ascending. |
| `fbpix/show` | GET/POST | Get a pixel | Returns the full record of one pixel. |
| `fbpix/add` | GET/POST | Create a pixel | Creates a pixel in the workspace. |
| `fbpix/edit` | GET/POST | Edit a pixel | Changes only the fields you pass. |
| `fbpix/clone` | GET/POST | Clone a pixel | Creates a copy of a pixel in the same workspace under a new name. |
| `fbpix/del` | GET/POST | Delete a pixel | Deletes a pixel. |
| `fbpix/events` | GET/POST | Facebook events | Returns the event names that `new`, `hold` and `approve` accept. |
| `fbpix/tags` | GET/POST | Tags | Returns the lead fields you can pass in `sub`. |
| `fbpix/goals` | GET/POST | Goals | Returns the numbers and names of your goals for the `goal` parameter. |

### TikTok pixel API: `references/api-ttpix.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `ttpix/list` | GET/POST | Pixel list | Returns the pixels of the workspace, ordered by TikTok pixel code ascending. |
| `ttpix/show` | GET/POST | Get a pixel | Returns the full record of one pixel. |
| `ttpix/add` | GET/POST | Create a pixel | Creates a pixel in the workspace. |
| `ttpix/edit` | GET/POST | Edit a pixel | Changes only the fields you pass. |
| `ttpix/clone` | GET/POST | Clone a pixel | Creates a copy of a pixel in the same workspace under a new name. |
| `ttpix/del` | GET/POST | Delete a pixel | Deletes a pixel. |
| `ttpix/events` | GET/POST | TikTok events | Returns the event names that `new`, `hold` and `approve` accept. |
| `ttpix/tags` | GET/POST | Tags | Returns the lead fields you can pass in `sub`. |
| `ttpix/goals` | GET/POST | Goals | Returns the numbers and names of your goals for the `goal` parameter. |

### BIGO pixel API: `references/api-bgpix.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `bgpix/list` | GET/POST | Pixel list | Returns the pixels of the workspace, ordered by BIGO Pixel ID ascending. |
| `bgpix/show` | GET/POST | Get a pixel | Returns the full record of one pixel. |
| `bgpix/add` | GET/POST | Create a pixel | Creates a pixel in the workspace. |
| `bgpix/edit` | GET/POST | Edit a pixel | Changes only the fields you pass. |
| `bgpix/clone` | GET/POST | Clone a pixel | Creates a copy of a pixel in the same workspace under a new name. |
| `bgpix/del` | GET/POST | Delete a pixel | Deletes a pixel. |
| `bgpix/events` | GET/POST | BIGO events | Returns the events that `new`, `hold` and `approve` accept: the code and the BIGO name of each. |
| `bgpix/tags` | GET/POST | Tags | Returns the lead fields you can pass in `sub`. |
| `bgpix/goals` | GET/POST | Goals | Returns the numbers and names of your goals for the `goal` parameter. |

### Google conversions API: `references/api-gclid.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `gclid/list` | GET/POST | Export list | Returns the exports of the selected owner, newest first. |
| `gclid/show` | GET/POST | Get an export | Returns all settings of one export. |
| `gclid/add` | GET/POST | Create an export | Creates an export. |
| `gclid/edit` | GET/POST | Edit an export | Changes only the fields you pass, and without any returns the export as it is. |
| `gclid/clone` | GET/POST | Clone an export | Creates a copy of an export with all its settings, including `mode`, `login` and `pass`. |
| `gclid/del` | GET/POST | Delete an export | Deletes an export. |
| `gclid/tags` | GET/POST | Fields with gclid | Returns the codes for the `item` parameter: the lead fields that can hold the Google Click ID. |
| `gclid/domains` | GET/POST | Link domains | Returns the domains for the `domain` parameter. |
| `gclid/offers` | GET/POST | Offers | Offers play no part in selecting leads, so the function always returns an empty list. |
| `gclid/flows` | GET/POST | Flows | Returns the owner's flows for the `flows` parameter. |
| `gclid/geo` | GET/POST | Country codes | Returns the country codes for the `geo` parameter: about 250 pairs of code and name. |
| `gclid/goals` | GET/POST | Goals | Returns the owner's enabled goals. |

### Postbacks 2.0 API: `references/api-p2b.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `p2b/list` | GET/POST | Postback list | Returns the postbacks of the selected owner, sorted by name. |
| `p2b/show` | GET/POST | Get a postback | Returns all settings of one postback. |
| `p2b/add` | GET/POST | Create a postback | Creates a postback, enabled at once. |
| `p2b/edit` | GET/POST | Edit a postback | Changes only the fields you pass, and without any returns the postback as it is. |
| `p2b/clone` | GET/POST | Clone a postback | Creates a copy of a postback with all its settings. |
| `p2b/del` | GET/POST | Delete a postback | Deletes a postback together with its sends waiting in the queue. |
| `p2b/events` | GET/POST | Events | Returns the six postback events. |
| `p2b/tags` | GET/POST | Tags | Returns the codes of the lead fields you can set in `filter`. |
| `p2b/goals` | GET/POST | Goals | Returns the owner's enabled goals for the `goal` parameter. |
| `p2b/formats` | GET/POST | Body formats | Returns the body formats for `format` and `aformat`. |
| `p2b/types` | GET/POST | Send types | Returns the types for the `type` field: `0` - HTTP postback, `1` - Telegram. |

## User guide

How the tracker behaves: what a setting does, why traffic went where it did. Pages are short: open the one or two that fit. They describe the web interface; pictures are only in the repository, not in the release zip. When a page and a reference disagree on a parameter or an error code, the reference wins.

**Tracker**

| Page | Read it when the question is about |
|---|---|
| `docs/en/flows.md` | Flow setup overview: creating or cloning a flow, per-way settings (geo, probability, device, pause), next step, link versus local file, URL macros such as {click}. |
| `docs/en/split.md` | Choosing between ways: probabilities, lead caps per period and status, work schedule and time zone, multi-armed bandit optimization, best-option share, new way on every visit. |
| `docs/en/method.md` | Which working method a way or trafficback uses: 302/301/meta/JS redirects, iframe, curl, local file, stored site, error or blank page, replacement macros ({next}, {local}). |
| `docs/en/domain.md` | Parking own domains: DNS A/AAAA records, Cloudflare modes, status and SSL, where to park, gluing a domain to a flow's main page, expiry alerts. |
| `docs/en/postback.md` | Incoming server-side postbacks (network to tracker): integration templates, query parameters, custom status mapping, meaning of hold, leads by flow ID without click ID, error log. |
| `docs/en/team.md` | Arbitration teams: joining or creating one, leader access to members' clicks, leads, flows and spend, data before joining or after leaving, shared blacklists, storage, API. |
| `docs/en/sites.md` | Own site storage: installing it, uploading ZIP sites, white screen or 403 after upload, adding {click} and {next} to pages, mirroring a site, changing keys. |
| `docs/en/server.md` | Choosing a VPS: server size by daily clicks, supported OS, hosting provider pros and cons (Inferno, Hetzner, BulletProof, Timeweb). |
| `docs/en/filter.md` | Filtering inside a flow or way: bot, blacklist, country, language, ad click ID checks, trafficback for blocked visits, attaching a filter campaign to a flow. |
| `docs/en/tags.md` | Outgoing postbacks to ad networks on lead events: source templates, UTM/SubID/data tags and which reach statistics, event types, macros, Facebook events, POST/JSON format, outgoing log. |
| `docs/en/pixel.md` | Client-side pixel tracking instead of postbacks: click ID cookie, img or JSON pixel URL, lead versus success pixel, status/goal/price parameters, cheating risk. |
| `docs/en/stats.md` | Reading reports: lead table, click statistics by date/flow/way/geo/device/tags, metric definitions (CR, EPC, EPL, approve, ROI, CPL), hierarchical analytics, clicks log, filters and Excel export. |
| `docs/en/spend.md` | Getting ad costs into statistics: four import methods (auto loaders, cpc in link, manual, API), UTM tag needed to match spend, per-network tips (Facebook, Dolphin). |
| `docs/en/goal.md` | Up to five goals (registration versus deposit, RevShare): goal code in postbacks, per-goal columns, uid and status=approve rules for new leads versus goal changes. |
| `docs/en/event.md` | Small custom events on your own site without a lead (page view, scroll, click, time spent): the five event slots, sending one by request or image with the click ID, duplicates, event conversion and bounce rates in statistics. |

**Filter campaigns**

| Page | Read it when the question is about |
|---|---|
| `docs/en/start.md` | Creating a filter campaign (not a flow's built-in filter): domain, work modes, countries, target and dummy sites, IP/OS/browser/language checks, when to re-download the file. |
| `docs/en/code.md` | The campaign's file: what target and dummy sites mean, how each shows (redirects, iframe, curl, PHP include, WordPress, blank), {geo} target files, re-download after method change. |
| `docs/en/tracker.md` | Counting success in filter campaigns: mini-tracker counters and metrics, its uid/status/payout postbacks (no duplicate handling), and what the full Tracker menu section offers. |
| `docs/en/blacklist.md` | The blacklists themselves (not filter switches): system versus personal lists, types, active versus default flags, subnet sizes, regex header rules, team sharing, CSV import/export. |

## OpenAPI specs

OpenAPI 3.1, one file per API section, generated from the reference: paths, methods, parameters, top-level response fields, an example and the error codes. Use them for tooling. They leave out types the reference does not state and nested fields; the reference is the authority.

| File | Paths |
|---|---|
| `spec/openapi-adv.json` | `/api/adv/*` (9) |
| `spec/openapi-bgpix.json` | `/api/bgpix/*` (9) |
| `spec/openapi-blacklist.json` | `/api/blacklist/*` (12) |
| `spec/openapi-click.json` | `/track-tds/{flow}`, `/track-dom/{domain}`, `/track-pxl/{flow}`, `/track-thx/{flow}` |
| `spec/openapi-domains.json` | `/api/domains/*` (10) |
| `spec/openapi-fbpix.json` | `/api/fbpix/*` (9) |
| `spec/openapi-filter.json` | `/api/filter/*` (11), `/fltr/{user}-{key}-{id}` |
| `spec/openapi-flows.json` | `/api/flows/*` (13) |
| `spec/openapi-gangs.json` | `/api/gangs/*` (14) |
| `spec/openapi-gclid.json` | `/api/gclid/*` (12) |
| `spec/openapi-logs.json` | `/api/logs/*` (2) |
| `spec/openapi-p2b.json` | `/api/p2b/*` (11) |
| `spec/openapi-profile.json` | `/api/profile/*` (5) |
| `spec/openapi-sites.json` | `/api/sites/*` (6) |
| `spec/openapi-tracker.json` | `/api/tracker/*` (11), `/postbacks/{key}` |
| `spec/openapi-ttpix.json` | `/api/ttpix/*` (9) |
