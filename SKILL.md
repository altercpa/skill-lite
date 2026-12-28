---
name: altercpa-lite-api
description: AlterCPA Lite tracker - the full API reference plus the user guide. Use whenever calling the tracker API or writing code against it, and whenever explaining how the tracker works (flows and ways, split tests, macros, domain parking, site storage and site preparation, postbacks and pixels, goals and events, statistics and ad spend, teams, filtering/cloaking, blacklists). Triggers on any mention of the tracker API functions, postbacks, flows, domains, filter campaigns, visit log, click registration, tracker settings, team management and join key, the site file manager, API and postback logs, API token by login and password, API key reset, ad-spend connectors (Facebook, TikTok, VK and others), and the add-on modules fbpix (Facebook Conversions API), ttpix (TikTok Events API), bgpix (BIGO Ads), gclid (Google offline conversions), p2b (Postback 2.0, HTTP and Telegram), fbmod (Facebook comment moderation), the Telegram bot, Offio offers, the AI assistant and the inclusive design interface.
---

# AlterCPA Lite: API and user guide

Two jobs: make correct API calls, and explain how the tracker behaves.

- **Writing a call**: find the function in the [index](#function-index), then read the page's introduction and the function's section in the reference file. Names, allowed values, defaults and the error codes of the function are there, not here; the codes common to all functions are in `references/api.md`. Do not guess a parameter.
- **Explaining the tracker**: pick a page in [User guide](#user-guide).

The reference files are long: do not read a whole one, but do not read a function's section alone either. Rules for the whole page stand outside it, so read the page's introduction (everything above the first function section) and its `## Good to know`, wherever that stands, then the section of the function. A function is a section `## <function> - <title>`, and `grep -n '^## ' references/api-flows.md` lists the sections with their line numbers.

In all files `https://domain.com` stands for the address of the user's tracker and `{token}` for the user's token. Ask for both if you do not have them.

## The rules in short

The full rules are in `references/api.md`: how to send a request, the response, the table of common error codes, workspaces, value formats.

- **Address**: `https://domain.com/api/{app}/{function}.json?id={token}`.
- **Token**: user ID and API key joined by a hyphen, `123-abdce`, from the `/profile` page of the tracker or from `profile/login`. It goes in the address of every request, in `id`; only `profile/login` and `profile/recover` take none. It gives full access to the account: never put it into client-side code, and do not print it back needlessly.
- **Parameters**: GET, or POST with a form body or a JSON body (`Content-Type: application/json`); files go as `multipart/form-data`. Keep `id` and `scope` in the address; the other parameters go in the address or the body, and the body wins.
- **Workspace**: `scope=user` (default), `scope=gang` for team leads, `scope=admin` for administrators. A mistyped value causes no error: the function works with your own data. With `gang`, `user` narrows the call to one member; with `admin`, `user` picks a user and `gang` a team. Not every function has them: see its section. The team's statistics and expenses have their own addresses in `gangs`, with no `scope`.
- **Result**: `status` is `ok` or `error`, the code is in `error`, and the HTTP status follows the code. Always check `status`: the visit check and the Click API answer 200 even on failure. Some functions return data without `status`, or a file.
- **Outside `/api`**: `/fltr/…` (visit check, `references/api-filter.md`), `/postbacks/{key}` (postback, `references/api-tracker.md`), `/track-…` (click registration by the client script, `references/api-click.md`). They take no token and have their own request rules.

Easy to mix up:

- **Two things are called filtering.** A flow's own filtering is a few switches inside a flow or way (`docs/en/filter.md`, functions `flows/*`). A *filter campaign* is a separate product with its own file and statistics (`docs/en/start.md`, functions `filter/*` and `/fltr/`). Blacklists serve both.
- **Two postbacks.** Incoming ones tell the tracker about a lead: send them to `/postbacks/{key}`. The postback key in the address is not the API key (`tracker/status` returns it) and only lets you send postbacks, so the link may be given to an affiliate network. `tracker/postback` does the same with the API token and is not recommended: whoever gets that link gets the whole account. Outgoing postbacks tell an ad network about a lead (flow settings, `docs/en/tags.md`; the `p2b` module).
- **`gangs` holds two sets**: team versions of the tracker functions (`stats`, `leads`, `postback` and others), and management of the caller's own team (page `api-team`).
- **Add-on modules** `fbpix`, `ttpix`, `bgpix`, `gclid`, `p2b` (pages `api-fbpix`, `api-ttpix`, `api-bgpix`, `api-gclid`, `api-p2b`) may be absent on a tracker: the call then returns `func`. In them the record ID is `pb` or `doc`; `id` is always the token. The other modules of the [User guide](#user-guide) (Facebook moderation, the Telegram bot, Offio, inclusive design, the AI assistant) have no API in this skill: do not guess one.
- **Your own account** is the `profile` section, page `api-profile`: `profile/login` issues the API token for a login and password; name, contacts, API key reset.

## Reference files

| File | KB | What is inside |
|---|---|---|
| `references/api.md` | 13 | **API interface.** The filter and tracker API lets your code check visits, manage traffic and get statistics. |
| `references/api-tracker.md` | 15 | **Postbacks API.** Integration functions connect third-party services and pass conversion data. |
| `references/api-flows.md` | 49 | **Flows and ways API.** The flow functions let you create flows and their ways, change their settings and get the files to run them on your server. |
| `references/api-sites.md` | 17 | **Sites API.** The site storage functions let you upload sites, edit and download them, and work with single files. |
| `references/api-domains.md` | 23 | **Domains API.** The domain functions let you park domains in the tracker, check their status, attach them to flows and place confirmation files on them. |
| `references/api-click.md` | 20 | **Click API.** Click API registers a visitor's click and tells the client file what to show. |
| `references/api-stats.md` | 36 | **Traffic statistics API.** Statistics functions give access to reports on leads and clicks: the leads list, lead details, click statistics and the click list. |
| `references/api-adv.md` | 33 | **Ad spend import API.** Ad spend import functions set the click price for your traffic and manage integrations that download ad spend from ad networks and analytics systems. |
| `references/api-logs.md` | 9 | **Logs API.** The log functions show which API requests the tracker received and which postbacks it sent. |
| `references/api-campaigns.md` | 21 | **Filter campaigns API.** Filter campaign functions create and set up campaigns, return their data and provide a ready-made filtering file for a site. |
| `references/api-filter.md` | 23 | **Visit check API.** Filtering functions let you check visits to your sites as fast as possible. |
| `references/api-blacklist.md` | 40 | **Blacklists API.** Blacklist functions let you create your own lists of IP addresses, subnets and headers, fill them and attach them to traffic filtering. |
| `references/api-fbpix.md` | 23 | **Facebook pixel API.** Facebook pixel functions control how events about your leads are sent to Facebook. |
| `references/api-ttpix.md` | 23 | **TikTok pixel API.** TikTok pixel functions control how events about your leads are sent to TikTok. |
| `references/api-bgpix.md` | 22 | **BIGO pixel API.** BIGO pixel functions control how events about your leads are sent to BIGO Ads. |
| `references/api-gclid.md` | 22 | **Google conversions API.** The Google conversions API manages offline conversion exports that Google Ads downloads from a link as a CSV file. |
| `references/api-p2b.md` | 28 | **Postbacks 2.0 API.** The Postbacks 2.0 API manages the rules by which the tracker sends an HTTP request or a Telegram message when a lead changes. |
| `references/api-profile.md` | 11 | **Profile API.** Profile functions let you get your API token and manage your account data. |
| `references/api-team.md` | 14 | **Team API.** The team functions let you create an affiliate team, join one, and manage its members and settings. |
| `references/api-settings.md` | 11 | **Settings API.** Settings functions cover the state of your account and the tracker settings: site storage, domain notifications, goals and events. |

## Function index

`GET/POST` means either works. A function is called as `/api/<function>.json`; a name that starts with `/` is a full path.

### Postbacks API: `references/api-tracker.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `/postbacks/{key}` | GET/POST | Postback | The main function for working with the tracker: it creates a new lead or changes the status and other data of an existing one by the click ID or flow code you send. |
| `tracker/postback`, `gangs/postback` | GET/POST | Postback by token | Works just like Postback and takes the same parameters, but requires an API token instead of the postback key. |
| `tracker/templates` | GET/POST | Postback templates | Returns the list of integration templates for affiliate networks: the offer link and ready-made postback strings. |
| `tracker/networks` | GET/POST | Traffic sources | Returns the list of templates for ad networks: tags, click price and outgoing postbacks. |

### Flows and ways API: `references/api-flows.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `flows/list` | GET/POST | Flow list | Returns a list of flows with their settings and metrics, newest first. |
| `flows/get` | GET/POST | Get a flow | Returns all settings of a flow and the list of its ways. |
| `flows/file` | GET/POST | Client file | Returns the client file of the flow, `index.php`. |
| `flows/bundle` | GET/POST | Flow archive | Downloads a ZIP archive with everything the flow needs to run on your server. |
| `flows/caps` | GET/POST | Way caps | Returns the state of the caps of every way of a flow: how many leads it has received in the current period and whether it can accept new ones. |
| `flows/create` | GET/POST | Create a flow | Creates a new flow with one way. |
| `flows/clone` | GET/POST | Clone a flow | Creates a new flow with the same settings and ways as an existing one, but without its accumulated conversion rate, EPC, approval rate and earnings. |
| `flows/change` | GET/POST | Change a flow | Changes the settings of a flow. |
| `flows/remove` | GET/POST | Delete a flow | Deletes a flow together with all its ways. |
| `flows/add` | GET/POST | Add a way | Adds a new way to a flow. |
| `flows/copy` | GET/POST | Copy a way | Creates a copy of a way with all its settings, but without its accumulated conversion rate, EPC, approval rate and earnings. |
| `flows/edit` | GET/POST | Edit a way | Changes the settings of a way. |
| `flows/del` | GET/POST | Delete a way | Deletes a way from a flow. |

### Sites API: `references/api-sites.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `sites/list` | GET/POST | Site list | Returns the list of sites uploaded to the storage. |
| `sites/add` | GET/POST | Upload a site | Creates a new site in the storage. |
| `sites/edit` | GET/POST | Edit a site | Changes the name, type and access of a site, and can also update its files. |
| `sites/del` | GET/POST | Delete a site | Deletes a site together with all its files in the storage. |
| `sites/download` | GET/POST | Download a site | Downloads a ZIP archive with all the site files. |
| `sites/manager` | GET/POST | Site files | Works with individual files and folders of a site: lists a folder and downloads, saves and deletes files. |

### Domains API: `references/api-domains.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `domains/list` | GET/POST | Domain list | Returns the list of parked domains with their statuses, registration dates and attached flows. |
| `domains/add` | GET/POST | Add a domain | Adds a new domain to the tracker. |
| `domains/check` | GET/POST | Check a domain | Checks whether the domain is connected to the tracker and returns its updated data. |
| `domains/del` | GET/POST | Delete a domain | Deletes a domain from the tracker together with all its confirmation files. |
| `domains/glue` | GET/POST | Attach a domain to a flow | Attaches a flow to the main page of a domain. |
| `domains/files` | GET/POST | List confirmation files | Returns all confirmation files of a domain with their contents. |
| `domains/confirm` | GET/POST | Create a confirmation file | Creates a confirmation file at the root of a domain. |
| `domains/change` | GET/POST | Change a confirmation file | Changes the name and contents of an existing confirmation file. |
| `domains/remove` | GET/POST | Delete a confirmation file | Deletes one confirmation file. |
| `domains/dns` | GET/POST | DNS records for a domain | Returns the parking IP addresses and the DNS records to create for a domain at your registrar or in Cloudflare. |

### Click API: `references/api-click.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `/track-tds/{flow}` | POST | Register a click by flow code | Registers a click in the flow with the character code `{flow}`. |
| `/track-dom/{domain}` | POST | Register a click by domain | Registers a click in the flow that the domain `{domain}` is linked to. |
| `/track-pxl/{flow}` | POST | Register a lead by pixel | Creates or changes a lead for the click saved in the visitor's cookies. |
| `/track-thx/{flow}` | POST | Register an approved lead by pixel | Works like Register a lead by pixel and takes the same parameters, but by default creates a lead in the `approve` status. |

### Traffic statistics API: `references/api-stats.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `tracker/leads`, `gangs/leads` | GET/POST | Leads list | Returns the list of leads as an array in the `leads` field. |
| `tracker/lead`, `gangs/lead` | GET/POST | Lead details | Returns the data of a single lead by its numeric ID, along with its change history: how the status, price and order amount of the lead changed. |
| `tracker/stats`, `gangs/stats` | GET/POST | Click statistics | Collects overall statistics on clicks and leads for the selected period, grouped by the criterion you choose and broken down by goal. |
| `tracker/clicks`, `gangs/clicks` | GET/POST | Click list | Returns the list of clicks as an array in the `data` field. |

### Ad spend import API: `references/api-adv.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `tracker/spend`, `gangs/spend` | GET/POST | Ad spend import | The function sets the click price for the traffic that matches your conditions. |
| `adv/types` | GET/POST | Connector types | The function returns the list of ad networks and analytics systems that the ad spend import works with. |
| `adv/tags` | GET/POST | Tags for matching ad spend | The function returns the list of click tags that can hold the ad, ad set or campaign ID. |
| `adv/list` | GET/POST | Integration list | The function returns the list of integrations with the time of the last and the next check. |
| `adv/form` | GET/POST | Integration form | The function returns all settings of an integration together with the descriptions of the fields and the choices. |
| `adv/add` | GET/POST | Create an integration | The function creates an integration with the chosen ad network. |
| `adv/edit` | GET/POST | Edit an integration | The function changes the settings of an integration and turns it on and off. |
| `adv/update` | GET/POST | Run an unscheduled check | The function schedules the next check for the current moment. |
| `adv/del` | GET/POST | Delete an integration | The function deletes an integration together with its request log. |
| `adv/log` | GET/POST | Integration request log | The function returns the log of requests to ad networks, newest first. |

### Logs API: `references/api-logs.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `logs/requests` | GET/POST | API request log | The function returns the log of API requests, including the postbacks that the tracker received. |
| `logs/postbacks` | GET/POST | Outgoing postbacks log | The function returns the log of postbacks that the tracker sent on lead events, together with the replies of the recipients. |

### Filter campaigns API: `references/api-campaigns.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `filter/set` | GET/POST | Campaign setup | Changes the parameters of a filter campaign or creates a new one. |
| `filter/clone` | GET/POST | Copy a campaign | Creates a new filter campaign with all the settings of an existing one. |
| `filter/list` | GET/POST | Campaign list | Returns the list of campaigns created in the traffic filtering section. |
| `filter/get` | GET/POST | Get a campaign | Returns the data of a filter campaign. |
| `filter/del` | GET/POST | Delete a campaign | Deletes a filter campaign together with its visit log. |
| `filter/make` | GET/POST | Download the filtering file | Downloads a ready-made file for a filter campaign. |

### Visit check API: `references/api-filter.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `/fltr/{user}-{key}-{id}` | POST | Check a visit | Checks a visit and tells you which site to show the visitor. |
| `filter/block` | GET/POST | Block IP address or header | Adds data to the selected blacklist. |
| `filter/postback` | GET/POST | Send postback to mini-tracker | Updates the built-in mini-tracker: increases the counters of new, approved and cancelled leads and adds to the earnings. |
| `filter/log` | GET/POST | Visit log | Returns the visit log of filter campaigns page by page in the `data` field, newest visits first. |
| `filter/stats` | GET/POST | Visit statistics | Returns statistics on checked visits for the chosen period, by day or by campaign: how many visits were shown the target site, how many the dummy site and why. |
| `filter/clear` | GET/POST | Clear the visit log | Deletes the visit log records that match the conditions you pass. |

### Blacklists API: `references/api-blacklist.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `blacklist/avail` | GET/POST | Available lists | Returns the active lists you can attach to a filter campaign: system lists, personal lists of the campaign owner and lists of the owner's team. |
| `blacklist/list` | GET/POST | List of blacklists | Returns blacklists with their settings. |
| `blacklist/show` | GET/POST | List entries | Returns the entries of one list page by page. |
| `blacklist/add` | GET/POST | Create a list | Creates an empty blacklist. |
| `blacklist/edit` | GET/POST | Edit a list | Changes the settings of a list. |
| `blacklist/del` | GET/POST | Delete a list | Deletes a list with all its entries. |
| `blacklist/block` | GET/POST | Add an entry | Adds one entry to a blacklist. |
| `blacklist/remove` | GET/POST | Remove an entry | Removes one entry from a list by its ID. |
| `blacklist/change` | GET/POST | Change an entry | Changes one entry of a list by its ID. |
| `blacklist/clean` | GET/POST | Clear a list | Deletes all entries of a list but keeps the list and its settings. |
| `blacklist/import` | POST | Import entries | Adds entries from a CSV file to a list. |
| `blacklist/export` | GET/POST | Export entries | Downloads all entries of a list as a CSV file. |

### Facebook pixel API: `references/api-fbpix.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `fbpix/list` | GET/POST | Pixel list | Returns the list of pixels ordered by Facebook Pixel ID. |
| `fbpix/show` | GET/POST | Get a pixel | Returns all settings of one pixel, including the goals and the access token. |
| `fbpix/add` | GET/POST | Create a pixel | Creates a pixel and enables it right away. |
| `fbpix/edit` | GET/POST | Edit a pixel | Changes the settings of a pixel, pauses it and enables it again. |
| `fbpix/clone` | GET/POST | Clone a pixel | Creates a new pixel with the settings of an existing one. |
| `fbpix/del` | GET/POST | Delete a pixel | Deletes a pixel. |
| `fbpix/events` | GET/POST | Facebook event list | Returns the events you can use in the `new`, `hold` and `approve` fields. |
| `fbpix/tags` | GET/POST | Tag list | Returns the tags and other lead fields that a pixel can use to find its leads. |
| `fbpix/goals` | GET/POST | Goal list | Returns the enabled goals for the `goal` field: numbers and names for a user, codes such as `=reg` and names for a team. |

### TikTok pixel API: `references/api-ttpix.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `ttpix/list` | GET/POST | Pixel list | Returns the list of pixels ordered by TikTok Pixel ID. |
| `ttpix/show` | GET/POST | Get a pixel | Returns all settings of one pixel, including the goals and the access token. |
| `ttpix/add` | GET/POST | Create a pixel | Creates a pixel and enables it right away. |
| `ttpix/edit` | GET/POST | Edit a pixel | Changes the settings of a pixel, pauses it and enables it again. |
| `ttpix/clone` | GET/POST | Clone a pixel | Creates a new pixel with the settings of an existing one. |
| `ttpix/del` | GET/POST | Delete a pixel | Deletes a pixel. |
| `ttpix/events` | GET/POST | TikTok event list | Returns the events you can use in the `new`, `hold` and `approve` fields. |
| `ttpix/tags` | GET/POST | Tag list | Returns the tags and other lead fields that a pixel can use to find its leads. |
| `ttpix/goals` | GET/POST | Goal list | Returns the enabled goals for the `goal` field: numbers and names for a user, codes such as `=reg` and names for a team. |

### BIGO pixel API: `references/api-bgpix.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `bgpix/list` | GET/POST | Pixel list | Returns the list of pixels ordered by BIGO Pixel ID. |
| `bgpix/show` | GET/POST | Get a pixel | Returns all settings of one pixel, including the goals. |
| `bgpix/add` | GET/POST | Create a pixel | Creates a pixel and enables it right away. |
| `bgpix/edit` | GET/POST | Edit a pixel | Changes the settings of a pixel, pauses it and enables it again. |
| `bgpix/clone` | GET/POST | Clone a pixel | Creates a new pixel with the settings of an existing one. |
| `bgpix/del` | GET/POST | Delete a pixel | Deletes a pixel. |
| `bgpix/events` | GET/POST | BIGO event list | Returns the events you can use in the `new`, `hold` and `approve` fields. |
| `bgpix/tags` | GET/POST | Tag list | Returns the tags and other lead fields that a pixel can use to find its leads. |
| `bgpix/goals` | GET/POST | Goal list | Returns the enabled goals for the `goal` field: numbers and names for a user, codes such as `=reg` and names for a team. |

### Google conversions API: `references/api-gclid.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `gclid/list` | GET/POST | Export list | Returns the list of exports with their links. |
| `gclid/show` | GET/POST | Get an export | Returns all settings of one export. |
| `gclid/add` | GET/POST | Create an export | Creates a new export and returns it with the file link. |
| `gclid/edit` | GET/POST | Edit an export | Changes the export settings. |
| `gclid/clone` | GET/POST | Clone an export | Creates a copy of an export with all its settings, including the mode, login and password. |
| `gclid/del` | GET/POST | Delete an export | Deletes an export. |
| `gclid/tags` | GET/POST | Fields with gclid | Returns the lead fields that can contain the Google Click ID. |
| `gclid/domains` | GET/POST | Link domains | Returns the domains that can be used for the file link: the system domain, the user's parked domains and the team's domains. |
| `gclid/flows` | GET/POST | Flows | Returns the user's flows sorted by name. |
| `gclid/geo` | GET/POST | Country codes | Returns the countries with names in your interface language. |
| `gclid/goals` | GET/POST | Goals | Returns the user's enabled goals. |

### Postbacks 2.0 API: `references/api-p2b.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `p2b/list` | GET/POST | Postback list | Returns the list of postbacks sorted by name. |
| `p2b/show` | GET/POST | Get a postback | Returns all settings of one postback. |
| `p2b/add` | GET/POST | Create a postback | Creates a new postback and enables it right away. |
| `p2b/edit` | GET/POST | Edit a postback | Changes the postback settings, pauses it or enables it again. |
| `p2b/clone` | GET/POST | Clone a postback | Creates a copy of a postback with all its settings. |
| `p2b/del` | GET/POST | Delete a postback | Deletes a postback together with its deliveries still waiting in the queue. |
| `p2b/events` | GET/POST | Events | Returns the list of events with names in your interface language. |
| `p2b/tags` | GET/POST | Tags | Returns the lead fields that a postback can use to select leads. |
| `p2b/goals` | GET/POST | Goals | Returns the enabled goals for the `goal` parameter: numbers and names for a user, codes such as `=reg` and names for a team. |
| `p2b/formats` | GET/POST | Body formats | Returns the names of the formats you can send the request body in. |
| `p2b/types` | GET/POST | Delivery types | Returns the delivery types: `0` - HTTP request, `1` - Telegram message. |

### Profile API: `references/api-profile.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `profile/login` | POST | Token by email and password | Issues the API token for the email and password of an account. |
| `profile/info` | GET/POST | Profile data | Returns the data of your profile: name, email, contacts, team and settings. |
| `profile/edit` | GET/POST | Edit profile | Changes the data of your profile. |
| `profile/reset` | GET/POST | New API key | Creates a new API key and returns the complete token. |
| `profile/recover` | GET/POST | Password recovery | Sends a link that signs you in without a password to the account email. |

### Team API: `references/api-team.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `gangs/info` | GET/POST | Get the team | Returns the card of your team. |
| `gangs/make` | GET/POST | Create a team | Creates a new team and makes you its main team lead. |
| `gangs/join` | GET/POST | Join a team | Adds you to a team by its ID and join key. |
| `gangs/leave` | GET/POST | Leave the team | Removes you from the team. |
| `gangs/edit` | GET/POST | Change the settings | Changes the team settings. |
| `gangs/kick` | GET/POST | Remove a member | Removes a member from the team. |
| `gangs/reset` | GET/POST | New join key | Creates a new join key. |
| `gangs/del` | GET/POST | Delete the team | Deletes your team. |

### Settings API: `references/api-settings.md`

| Function | Method | Heading | What it does |
|---|---|---|---|
| `tracker/status` | GET/POST | Account status | Returns the state of your account in the tracker and the postback key. |
| `tracker/config` | GET/POST | Tracker settings | Returns the tracker settings: site storage, domain notifications, goals and events. |
| `tracker/reconf` | GET/POST | Change settings | Changes the tracker settings. |

## User guide

How the tracker behaves: what a setting does, why traffic went where it did. Open the one or two pages that fit; some are long, so list their sections with `grep -n '^## '` first. They describe the web interface; pictures are only in the repository, not in the release zip. When a page and a reference disagree on a parameter or an error code, the reference wins.

**Tracker**

| Page | Read it when the question is about |
|---|---|
| `docs/en/flows.md` | Flow setup overview: creating, cloning or deleting a flow, the flow list, flow link versus downloaded file or bundle, binding a domain, affiliate network integration, tags and cost per click, hidden data. |
| `docs/en/split.md` | Ways of a flow: adding and pausing, second step (prelanding and landing, {next}/{local}/{direct}), way filters (countries, device, words in the URL), priority and probability, lead caps and schedule, multi-armed bandit, rotation, copying a way. |
| `docs/en/method.md` | Which working method a way or trafficback uses: 302/301/meta/JS redirects, iframe, curl, local file, stored site, error or blank page; methods of filter campaigns (include file, WordPress). |
| `docs/en/macros.md` | Replacement macros of flows ({click}, {geo}, {next}, {local}, encrypted tags, {hide1}), where they are replaced, conditional blocks ({if-...}, {not-...}); passing the click ID and tags to the affiliate network, encrypted tags in statistics, hidden data uses (headline split test, optional button, pixel per flow). |
| `docs/en/domain.md` | Parking own domains: DNS A/AAAA records, Cloudflare modes, status and SSL, where to park, gluing a domain to a flow's main page, domain verification files, bulk actions, expiry and status alerts, automatic removal of broken domains, team domains. |
| `docs/en/postback.md` | Incoming server-side postbacks (network to tracker): integration templates, query parameters, custom status mapping, meaning of hold, leads by flow ID without click ID, error log. |
| `docs/en/team.md` | Teamwork: joining or creating a team, what a team lead and a member may see and do, team statistics, flows, domains, site storage, spend import, filter campaigns, blacklists, add-on modules, team postback and API; the tracker with AlterCPA Cloud through Offio. |
| `docs/en/sites.md` | Site storage: the tracker's, the team's or your own, installing it, changing keys, uploading and updating a site, downloading one by link, site types, the site list. |
| `docs/en/prepare.md` | Preparing a site archive: {click} in order forms, {next} links on a prelanding, the white page, macros and PHP, paths and the base tag, file manager and editor, edits by the AI assistant, a test order, white screen or 403 after upload. |
| `docs/en/tricks.md` | Beyond one storage: a network of satellite storages and their syncing, a front server (reverse proxy), PrivateFlare, hiding or moving the main storage, their troubleshooting. |
| `docs/en/server.md` | Choosing a VPS: server size by daily clicks, supported OS, hosting provider pros and cons (Inferno, Hetzner, BulletProof, Timeweb). |
| `docs/en/filter.md` | Filtering inside a flow or way: bot, blacklist, country, language, ad click ID checks, trafficback for blocked visits, attaching a filter campaign to a flow, cookies and storing clicks, which filter fired. |
| `docs/en/tags.md` | Outgoing postbacks to ad networks on lead events: source templates, UTM/SubID/data tags and which reach statistics, event types, macros, Facebook events, POST/JSON format, outgoing log. |
| `docs/en/pixel.md` | Client-side pixel tracking instead of postbacks: click ID cookie, img or JSON pixel URL, lead versus success pixel, status/goal/price parameters, cheating risk. |
| `docs/en/stats.md` | Reading reports: lead table, click statistics by date/flow/way/geo/device/tags, metric definitions (CR, EPC, EPL, approve, ROI, CPL), hierarchical analytics, clicks log, filters and Excel export. |
| `docs/en/spend.md` | Getting ad costs into statistics: four methods (automatic import, cpc in the link, manual, API), how spend finds its clicks by a tag, the request log, per-network setup (Facebook, Dolphin, TikTok, BIGO, VK and others). |
| `docs/en/goal.md` | Up to five goals (registration versus deposit, RevShare): goal code in postbacks, per-goal columns, uid and status=approve rules for new leads versus goal changes. |
| `docs/en/event.md` | Small custom events on your own site without a lead (page view, scroll, click, time spent): the five event slots, sending one by request or image with the click ID, duplicates, event conversion and bounce rates in statistics. |

**Filter campaigns**

| Page | Read it when the question is about |
|---|---|
| `docs/en/start.md` | Creating a filter campaign (not a flow's built-in filter): work modes, countries, target and dummy sites, device/OS/browser/IP/language checks, schedule, words in the URL, IP white list, blacklist sets, the campaign list and its postbacks. |
| `docs/en/code.md` | The campaign's file: downloading it and where to put it, how the target and dummy sites show (redirects, iframe, curl, PHP include, WordPress, blank), {geo} files, when to download it again, testing the filter. |
| `docs/en/visits.md` | Why a visitor of a filter campaign got the dummy site: the visit log, visit statistics by site and by date, why a visit is missing from the log. |
| `docs/en/tracker.md` | Counting success in filter campaigns: mini-tracker counters and metrics, its uid/status/payout postbacks (no duplicate handling), and where the full Tracker is for lead data and statistics. |
| `docs/en/blacklist.md` | The blacklists themselves (not filter switches): system versus personal lists, types, active versus default flags, subnet sizes, regex header rules, loading a list from a link, team sharing, CSV import/export. |

**Add-on modules** (a tracker may not have them)

| Page | Read it when the question is about |
|---|---|
| `docs/en/fbpix.md` | Facebook conversions from the tracker server: which pixel gets a lead (by the traffic domain, or a tag in the ad link), adding a pixel, which statuses send events, checks, team pixels, getting the pixel ID and token. |
| `docs/en/ttpix.md` | TikTok conversions from the tracker server: which pixel gets a lead (by the traffic domain, or a tag in the ad link), adding a pixel, which statuses send events, checks, team pixels, getting the pixel ID and token. |
| `docs/en/bgpix.md` | BIGO conversions from the tracker server: which pixel gets a lead (by the traffic domain, or a tag), `bbg` in the ad link, adding a pixel, events, checks, team pixels, getting the pixel ID, a test event. |
| `docs/en/gclid.md` | Offline conversions for Google Ads: the export file and its lead selection, setup and production mode, connecting it in Google Ads, uploading again, missing conversions. |
| `docs/en/p2b.md` | Rule postbacks apart from flow postbacks: when a rule fires, HTTP postback, authorisation before sending, own Telegram bot, checks, team rules. |
| `docs/en/fbmod.md` | Comment moderation on Facebook pages: the Meta app and user token, adding an account, the webhook, hide, delete or block, checks and logs, token expiry, team accounts. No API. |
| `docs/en/tgbot.md` | The Telegram bot of the tracker: connecting a chat, lead messages, digests, alerts, tracker mail, commands, team bot, silent bot. |
| `docs/en/offio.md` | Offers of the partner platform: access, finding an offer, connecting it to a flow by link or as a site, flows on the platform. |
| `docs/en/lighter.md` | Inclusive design, the second interface at `/app/`: turning it on and off, its names (campaign, stream, landing) and where each section of the classic menu went. |
| `docs/en/aibot.md` | The AI assistant chat: what to ask, changes by card, trust levels, action journal and undo, files, dialogs, settings, what it sees. |

**Account**

| Page | Read it when the question is about |
|---|---|
| `docs/en/profile.md` | The user's own account in the web interface: personal details, password, the API token and its reissue, two-factor authentication, signing in and lockout, password recovery. |
| `docs/en/settings.md` | The tracker settings in one place: goals and events, table columns and graph, currency and report time zone, site storage, PrivateFlare, domain notifications. |

## OpenAPI specs

OpenAPI 3.1, one file per API section, generated from the reference: paths, methods, parameters with their types, top-level response fields, an example and the error codes of each function. Use them for tooling. They leave out nested fields, the value lists and the codes common to all functions; the reference is the authority.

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
| `spec/openapi-gclid.json` | `/api/gclid/*` (11) |
| `spec/openapi-logs.json` | `/api/logs/*` (2) |
| `spec/openapi-p2b.json` | `/api/p2b/*` (11) |
| `spec/openapi-profile.json` | `/api/profile/*` (5) |
| `spec/openapi-sites.json` | `/api/sites/*` (6) |
| `spec/openapi-tracker.json` | `/api/tracker/*` (11), `/postbacks/{key}` |
| `spec/openapi-ttpix.json` | `/api/ttpix/*` (9) |
