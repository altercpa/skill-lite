# Flows and ways API

The flows API lets your code get, create, change and delete flows and their ways. It also gives you the client file and the archive of a flow, so that the flow can run from your own server. The token, request format, errors and workspaces are described in [API interface](api.md).

A **flow** is the link your traffic goes through. A **way** is one of its destinations: a link or a site from the storage, with its own working method, filters, caps and schedule. See [Working with flows](../docs/en/flows.md#ways), [Split testing](../docs/en/split.md) and [Traffic processing methods](../docs/en/method.md) for how they work.

The functions work in three [workspaces](api.md#scope), chosen by the `scope` parameter in the request URL:

- User workspace: your own flows.
- Team workspace, with a team lead's token: the flows of all team members. The `user` parameter narrows a call to one member and sets the owner of a new flow.
- Administrator workspace: the flows of any user. The `user` and `gang` parameters narrow the flow list, and `user` sets the owner of a new flow.

A single flow is identified by its code or ID alone, a way by its ID.

When you delete a flow or a way, the click and lead statistics collected for it are **not deleted**, so your financial reports stay intact.

Names, links and tags are saved without HTML tags, and quotation marks are stored as the codes `&#34;` and `&#39;`.

Flow statistics come from the [Tracker statistics API](api-stats.md). The filter campaigns a flow can be linked to are managed with the [Filtering API](api-filter.md), the sites of ways with the [Site storage API](api-sites.md), and flow domains with the [Domains API](api-domains.md).

<a id="list"></a>
## Flow list

**User URL**: `https://domain.com/api/flows/list.json?id={token}`

**Team URL**: `https://domain.com/api/flows/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/list.json?id={token}&scope=admin`

Returns the list of flows page by page, newest first. The list can be filtered. In the administrator workspace without the `user` and `gang` filters, you get every flow on the server.

Request parameters:

| Field | Description |
| --- | --- |
| `flow` | Flow character code: return only this flow. |
| `fid` | Numeric flow ID: return only this flow. |
| `uid` | The same as `fid`. |
| `user` | Filter by owner. In the team workspace, a member of your team; any other user gives the `scope` error. In the administrator workspace, any user. Ignored in the user workspace. |
| `gang` | Filter by team. Administrator workspace only. |
| `domain` | Numeric ID of a [parked domain](api-domains.md): only the flows that use this domain. |
| `search` | Words to look for in the flow name. |
| `page` | Page number, from 1. Default: 1. |
| `show` | Flows per page. Zero or a negative number means 100. Default: 100. |
| `short` | `1` - only the main fields of a flow, see below. Default: the full format. |

Filters combine. For example, if you pass both `flow` and `fid`, a flow is returned only if it matches both.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `total` | Number of flows that match the filters. |
| `page` | Current page. |
| `show` | Page size. |
| `data` | Flows: an object keyed by numeric flow ID. If nothing is found, an empty list `[]`. Item fields are described below. |

Error codes:

- `scope` - the workspace is not available to you, or in the team workspace `user` is not a member of your team.
- `unpaid` - no active subscription. Happens only on servers with paid plans, in the user and team workspaces.

Fields of a `data` item in the full format:

| Field | Description |
| --- | --- |
| `id` | Numeric flow ID. |
| `user` | Owner ID. |
| `gang` | ID of the owner's team, `0` if the owner is not in a team. |
| `name` | Flow name. |
| `domain` | ID of the parked domain in the flow link, `0` for the default domain. |
| `code` | Flow character code: 16 hexadecimal characters. Never changes. |
| `url` | Flow link for traffic: the domain, the code and the flow tags as query parameters. If a domain is glued to the flow, the link has no code. |
| `algo` | Optimization algorithm, `0` to `8`, see [Change flow](#change). |
| `direct` | Percentage of traffic that always goes to the best way, `0` to `100`. |
| `rotor` | Rotation: `0` - the visitor keeps the same way, `1` - a new way on every visit. |
| `template` | Network template ID, `0` - manual settings. |
| `nostore` | Click storing mode: `0`, `1` or `2`, see [Change flow](#change). |
| `simple` | Simplified mode: one way without extra settings (true/false). |
| `autourl` | The click ID is added to the way links automatically (true/false). Works only with a network template, that is, when `template` is not `0`. |
| `nocookie` | Extra headers and cookies mode: `0`, `1` or `2`, see [Change flow](#change). |
| `pixel` | Tracking via [pixels](../docs/en/pixel.md) is allowed (true/false). |
| `filter` | Flow filtering settings, an object, see below. |
| `tags` | Flow tags, an object, see below. |
| `stats` | Flow statistics, an object, see below. |
| `postback` | Flow outgoing postbacks, an object, see below. |

Fields of the `filter` object, the flow's [traffic filtering](../docs/en/filter.md) settings:

| Field | Description |
| --- | --- |
| `filter` | ID of the filter campaign linked to the flow. `0` - the manual settings below apply. Campaigns are managed with the [Filtering API](api-filter.md). |
| `bots` | Bot filtering is on (true/false). |
| `filters` | Filtering by blacklists is on (true/false). |
| `geo` | Filtering by country is on (true/false). |
| `lang` | Filtering by browser language is on (true/false). |
| `adid` | Visits without an ad click ID are filtered out (true/false). |
| `geos` | Array of country codes for the country and language filters, two lower-case letters each. |
| `url` | Trafficback link, `false` if not set. |
| `site` | ID of the storage site used as the trafficback, `0` if not set. |
| `spath` | Path of that site in the storage, `false` if not set. |
| `method` | Working method of the trafficback link, see [Create flow](#create). |

Fields of the `tags` object:

| Field | Description |
| --- | --- |
| `source` | UTM Source tag, `false` if not set. |
| `campaign` | UTM Campaign tag, `false` if not set. |
| `content` | UTM Content tag, `false` if not set. |
| `term` | UTM Term tag, `false` if not set. |
| `medium` | UTM Medium tag, `false` if not set. |
| `subid` | SubID tag, `false` if not set. |
| `data1` | Extra field data1, `false` if not set. |
| `data2` | Extra field data2, `false` if not set. |
| `cpc` | Click price passed in the link, `false` if not set. |
| `cur` | Currency of the click price, a three-letter lower-case code. Default: `usd`. |

The `stats` object holds the flow statistics. `cr`, `epc` and `appr` cover the last three days, `money` covers all time. While the flow gets traffic, the values are recalculated every 10 minutes.

| Field | Description |
| --- | --- |
| `cr` | Conversion rate, in percent. |
| `epc` | Earnings per click. |
| `appr` | Approval rate, in percent. |
| `money` | Total earnings. |

The `postback` object holds the [outgoing postbacks](../docs/en/tags.md), links called when a lead changes:

| Field | Description |
| --- | --- |
| `global` | Link for any lead change, `false` if not set. |
| `new` | Link for a new lead, `false` if not set. |
| `hold` | Link for a lead put on hold, `false` if not set. |
| `approve` | Link for an approved lead, `false` if not set. |
| `cancel` | Link for a cancelled lead, `false` if not set. |
| `trash` | Link for a lead moved to trash, `false` if not set. |

With `short=1`, a `data` item holds only `id`, `user`, `gang`, `name`, `code` and `url`.

**Request example:**

```bash
curl "https://domain.com/api/flows/list.json?id={token}&fid=12345"
```

**Successful response example:**

```json
{
    "status": "ok",
    "total": 1,
    "page": 1,
    "show": 100,
    "data": {
        "12345": {
            "id": 12345,
            "user": 7,
            "gang": 0,
            "name": "My flow",
            "domain": 0,
            "code": "a1b2c3d4e5f60718",
            "url": "https://click.domain.com/a1b2c3d4e5f60718?utm_source=fb&utm_campaign=spring&subid=s1&cpc=0.4",
            "algo": 3,
            "direct": 50,
            "rotor": 0,
            "template": 0,
            "nostore": 0,
            "simple": false,
            "autourl": true,
            "nocookie": 0,
            "pixel": true,
            "filter": {
                "filter": 0,
                "bots": true,
                "filters": false,
                "geo": true,
                "lang": false,
                "adid": false,
                "geos": [ "us", "ca" ],
                "url": false,
                "site": 0,
                "spath": false,
                "method": 0
            },
            "tags": {
                "source": "fb",
                "campaign": "spring",
                "content": false,
                "term": false,
                "medium": false,
                "subid": "s1",
                "data1": false,
                "data2": false,
                "cpc": "0.4",
                "cur": "usd"
            },
            "stats": {
                "cr": 2.4,
                "epc": 0.18,
                "appr": 61.5,
                "money": 1204.5
            },
            "postback": {
                "global": false,
                "new": "https://tracker.example.com/pb?lead={click}",
                "hold": false,
                "approve": false,
                "cancel": false,
                "trash": false
            }
        }
    }
}
```

**Successful response example, `short=1`:**

```json
{
    "status": "ok",
    "total": 1,
    "page": 1,
    "show": 100,
    "data": {
        "12345": {
            "id": 12345,
            "user": 7,
            "gang": 0,
            "name": "My flow",
            "code": "a1b2c3d4e5f60718",
            "url": "https://click.domain.com/a1b2c3d4e5f60718?utm_source=fb&utm_campaign=spring&subid=s1&cpc=0.4"
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "scope"
}
```

<a id="get"></a>
## Get flow

**User URL**: `https://domain.com/api/flows/get.json?id={token}`

**Team URL**: `https://domain.com/api/flows/get.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/get.json?id={token}&scope=admin`

Returns a flow with all its settings and all its ways.

Request parameters:

| Field | Description |
| --- | --- |
| `flow`* | Flow character code. Required unless `fid` is given. If both are given, `flow` is used. |
| `fid`* | Numeric flow ID. Required unless `flow` is given. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The flow with its ways, see below. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - neither `flow` nor `fid` given, or `flow` is not a flow code.
- `bad-id` - the flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.

`data` holds every field from [Flow list](#list), and the `tags` object also has `data3`, `data4`, `data5` and the hidden fields `hide1` to `hide6`. On top of that, `data` has these fields:

| Field | Description |
| --- | --- |
| `gif` | HTML tag of the flow's tracking pixel. |
| `ways` | Flow ways: an object keyed by numeric way ID. Item fields are described below. |

Fields of a `ways` item. For more on ways, see [Working with flows](../docs/en/flows.md#ways) and [Split testing](../docs/en/split.md#ways).

| Field | Description |
| --- | --- |
| `id` | Numeric way ID. |
| `name` | Way name. |
| `active` | The way receives traffic (true/false). |
| `nostore` | `1` - clicks of this way are not stored, `0` - the flow setting applies. |
| `prio` | Way priority, `-9` to `9`. The lower the number, the higher the priority. |
| `site` | ID of the storage site for the first step, `0` if not set. |
| `spath` | Path of that site in the storage, `false` if not set. |
| `url` | First step link, `false` if not set. |
| `method` | Working method of the first step, `0` to `9`, see [Create flow](#create). |
| `nxsite` | ID of the storage site for the second step, `0` if not set. |
| `nxpath` | Path of that site in the storage, `false` if not set. |
| `nxurl` | Second step link, `false` if not set. |
| `nxmethod` | Working method of the second step. |
| `pos` | Way probability in percent, `0` - not set. |
| `w1`, `w2`, `w3`, `w4`, `w5`, `w6`, `w7` | The way works on this day of the week (true/false): `w1` is Monday, `w7` is Sunday. |
| `from` | Start time as an `HHMM` number: for example, `930` is 09:30. `false` means 00:00. |
| `to` | End time in the same format. |
| `tz` | Schedule time zone, `false` if not set. |
| `shift` | Reserved, always `0`. |
| `limit` | Cap period, `0` to `7`, see [Edit way](#edit). |
| `cap` | Cap: how many leads the way accepts per period. `0` - not set. |
| `goal` | Goal of the leads counted in the cap, see [Edit way](#edit). |
| `status` | Lead statuses counted in the cap, see [Edit way](#edit). |
| `geo` | Array of country codes the way is shown for. Empty - any country. |
| `nogeo` | Array of country codes the way is hidden for. |
| `mobile` | Device filter, `0` to `4`, see [Edit way](#edit). |
| `bots` | Bots are excluded from the way (true/false). |
| `adid` | The way is shown only to visits with an ad click ID (true/false). |
| `filter` | Reserved, always `false`. |
| `filters` | Blacklist filtering is on for the way (true/false). |
| `lang` | Browser language filtering is on for the way (true/false). |
| `uwl` | Array of words the visit link must contain. `false` if not set. |
| `ubl` | Array of words the visit link must not contain. `false` if not set. |
| `cr` | Way conversion rate, in percent. |
| `epc` | Way earnings per click. |
| `appr` | Way approval rate, in percent. |
| `money` | Way total earnings. |
| `crg` | Conversion rate by country: an object `country code → value`; `[]` when there is no data. |
| `epcg` | Earnings per click by country: an object `country code → value`; `[]` when there is no data. |
| `hide1`, `hide2`, `hide3`, `hide4`, `hide5`, `hide6` | Hidden way fields, `false` if not set. |

Way statistics are calculated the same way as flow statistics. Each item of `uwl` and `ubl` is a single word or an array of words. You get an array when one line holds several comma-separated words: the link must contain all of them.

**Request example:**

```bash
curl "https://domain.com/api/flows/get.json?id={token}&fid=12345"
```

**Successful response example** (one way shown):

```json
{
    "status": "ok",
    "data": {
        "id": 12345,
        "user": 7,
        "gang": 0,
        "name": "My flow",
        "domain": 0,
        "code": "a1b2c3d4e5f60718",
        "url": "https://click.domain.com/a1b2c3d4e5f60718?utm_source=fb&utm_campaign=spring&subid=s1&cpc=0.4",
        "gif": "<img src=\"https://click.domain.com/a1b2c3d4e5f60718/pixel.gif\" alt=\"\" width=\"1\" height=\"1\" />",
        "algo": 3,
        "direct": 50,
        "rotor": 0,
        "template": 0,
        "nostore": 0,
        "simple": false,
        "autourl": true,
        "nocookie": 0,
        "pixel": true,
        "filter": {
            "filter": 0,
            "bots": true,
            "filters": false,
            "geo": true,
            "lang": false,
            "adid": false,
            "geos": [ "us", "ca" ],
            "url": false,
            "site": 0,
            "spath": false,
            "method": 0
        },
        "tags": {
            "source": "fb",
            "campaign": "spring",
            "content": false,
            "term": false,
            "medium": false,
            "subid": "s1",
            "data1": false,
            "data2": false,
            "data3": false,
            "data4": false,
            "data5": false,
            "hide1": false,
            "hide2": false,
            "hide3": false,
            "hide4": false,
            "hide5": false,
            "hide6": false,
            "cpc": "0.4",
            "cur": "usd"
        },
        "stats": {
            "cr": 2.4,
            "epc": 0.18,
            "appr": 61.5,
            "money": 1204.5
        },
        "postback": {
            "global": false,
            "new": "https://tracker.example.com/pb?lead={click}",
            "hold": false,
            "approve": false,
            "cancel": false,
            "trash": false
        },
        "ways": {
            "679": {
                "id": 679,
                "name": "Reserve",
                "active": true,
                "nostore": 0,
                "prio": 1,
                "site": 0,
                "spath": false,
                "url": "https://reserve.example.com/offer",
                "method": 1,
                "nxsite": 0,
                "nxpath": false,
                "nxurl": "https://reserve.example.com/next",
                "nxmethod": 2,
                "pos": 30,
                "w1": true,
                "w2": true,
                "w3": true,
                "w4": true,
                "w5": true,
                "w6": false,
                "w7": false,
                "from": 900,
                "to": 1830,
                "tz": "America/New_York",
                "shift": 0,
                "limit": 1,
                "cap": 50,
                "goal": 1,
                "status": 3,
                "geo": [ "us", "ca" ],
                "nogeo": [ "ru" ],
                "mobile": 1,
                "bots": true,
                "adid": false,
                "filter": false,
                "filters": false,
                "lang": false,
                "uwl": [ "promo" ],
                "ubl": [ "test" ],
                "cr": 3.1,
                "epc": 0.22,
                "appr": 58.3,
                "money": 312.8,
                "crg": {
                    "us": 3.4,
                    "ca": 2.2
                },
                "epcg": {
                    "us": 0.25
                },
                "hide1": false,
                "hide2": false,
                "hide3": false,
                "hide4": false,
                "hide5": false,
                "hide6": false
            }
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-id"
}
```

<a id="file"></a>
## Client file

**User URL**: `https://domain.com/api/flows/file.json?id={token}`

**Team URL**: `https://domain.com/api/flows/file.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/file.json?id={token}&scope=admin`

Creates the flow's client file `index.php` for you to put on your own server. The file holds the client library and a call to the `tds()` function with the flow address. This call asks the tracker which way to show the visitor and shows it from your server, see [Link and local file](../docs/en/flows.md#link). If the flow has a trafficback (a site or a link), the file keeps it as a fallback and shows it when the tracker does not answer.

By default the file comes as a string in the `data` field. To download it as a file, put the `raw` format in the address: `api/flows/file.raw`.

Request parameters:

| Field | Description |
| --- | --- |
| `flow`* | Flow character code. Required unless `fid` is given. If both are given, `flow` is used. |
| `fid`* | Numeric flow ID. Required unless `flow` is given. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Text of the PHP file. |

In the `raw` format you get the file itself, with these headers:

```
Content-Type: text/plain
Content-Disposition: attachment; filename=index.php
```

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - neither `flow` nor `fid` given, or `flow` is not a flow code.
- `bad-id` - the flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.

In the `raw` format an error comes without a JSON body: its code is in the `X-API-Error` response header and in the HTTP status.

**Request example:**

```bash
curl -o index.php "https://domain.com/api/flows/file.raw?id={token}&fid=12345"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": "<?php\n\n/* ... */\n\n...\n\ntds( 'https://domain.com/track-tds/a1b2c3d4e5f60718' );"
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-id"
}
```

<a id="bundle"></a>
## Flow archive

**User URL**: `https://domain.com/api/flows/bundle.json?id={token}`

**Team URL**: `https://domain.com/api/flows/bundle.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/bundle.json?id={token}&scope=admin`

Builds a ZIP archive with everything the flow needs on your own server. The archive holds the client file `index.php`, the same as in [Client file](#file), and the files of every [storage site](api-sites.md) the flow uses: the trafficback site, the way sites and the sites of their second steps.

One site, the default one, goes in the archive root. So that its start page `index.php`, `index.html` or `index.htm` does not clash with the client file, it is renamed to `<path>-direct.<extension>`. Here `<path>` is the site's path in the storage with slashes replaced by hyphens. The other sites go in folders named after their storage paths.

Request parameters:

| Field | Description |
| --- | --- |
| `flow`* | Flow character code. Required unless `fid` is given. If both are given, `flow` is used. |
| `fid`* | Numeric flow ID. Required unless `flow` is given. |
| `site` | ID of the storage site to put in the archive root. It must be one of the flow's sites, otherwise it is ignored. By default, the flow's trafficback site, or one of its way sites if there is none. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |

Request the archive with the `json` extension, as in the example, so that errors come as JSON. On success you get the archive itself, with these headers:

```
Content-Type: application/zip
Content-Disposition: attachment; filename=bundle-12345.zip
```

On failure the function returns:

| Field | Description |
| --- | --- |
| `status` | Always `error`. |
| `error` | Error code, see the list below. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - neither `flow` nor `fid` given, or `flow` is not a flow code.
- `bad-id` - the flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.
- `failed` - the archive could not be built.

**Request example:**

```bash
curl -o bundle.zip "https://domain.com/api/flows/bundle.json?id={token}&fid=12345"
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-id"
}
```

<a id="caps"></a>
## Way caps

**User URL**: `https://domain.com/api/flows/caps.json?id={token}`

**Team URL**: `https://domain.com/api/flows/caps.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/caps.json?id={token}&scope=admin`

Returns the [cap](../docs/en/split.md#caps) state of every way of a flow: how many leads each way has in the current period and whether it can still take traffic. Leads are recounted at most once a minute, so you can call the function often.

Request parameters:

| Field | Description |
| --- | --- |
| `flow`* | Flow character code. Required unless `fid` is given. If both are given, `flow` is used. |
| `fid`* | Numeric flow ID. Required unless `flow` is given. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Ways: an object keyed by numeric way ID. Item fields are described below. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - neither `flow` nor `fid` given, or `flow` is not a flow code.
- `bad-id` - the flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Numeric way ID. |
| `name` | Way name. |
| `active` | The way is switched on (true/false). |
| `available` | The way can take traffic (true/false). `false` if a cap period is set and the cap is reached. A period with the cap `0` also closes the way. |
| `cap` | Way cap, `0` - not set. |
| `leads` | Leads in the current period. `0` if the way has no cap period. |

**Request example:**

```bash
curl "https://domain.com/api/flows/caps.json?id={token}&fid=12345"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "678": {
            "id": 678,
            "name": "Main",
            "active": true,
            "available": true,
            "cap": 100,
            "leads": 47
        },
        "679": {
            "id": 679,
            "name": "Reserve",
            "active": true,
            "available": false,
            "cap": 50,
            "leads": 50
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-id"
}
```

<a id="create"></a>
## Create flow

**User URL**: `https://domain.com/api/flows/create.json?id={token}`

**Team URL**: `https://domain.com/api/flows/create.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/create.json?id={token}&scope=admin`

Creates a flow with one way. The owner depends on the workspace: in the user workspace it is you, in the team and administrator workspaces it is the user given in `user`. Set the other flow settings afterwards with [Change flow](#change), and the way settings with [Edit way](#edit).

Request parameters:

| Field | Description |
| --- | --- |
| `name`* | Required. Flow name; the first way gets the same name. |
| `url`* | Link of the first way. Required if `site` is not given. |
| `site`* | ID of a [storage site](api-sites.md) for the first way. Required if `url` is not given. The site must belong to the owner or the owner's team. Someone else's site is ignored without an error, and without `url` the way is created empty. |
| `user` | Owner ID. Required in the team and administrator workspaces, ignored in the user workspace. |
| `method` | Working method of the first way, see below. Default: `0`. |
| `simple` | `1` - simplified mode, the only way is named `Default`. Default: `0`. |

Values of `method`, explained in [Traffic processing methods](../docs/en/method.md#available). All the `method` and `nxmethod` fields of a flow and its ways take the same values:

| Value | Method |
| --- | --- |
| `0` | [Redirect by URL (302)](../docs/en/method.md#http302) |
| `1` | [Redirect by URL and glue (301)](../docs/en/method.md#http301) |
| `2` | [Redirect via separate page (meta)](../docs/en/method.md#redirect) |
| `3` | [Show the URL in IFrame](../docs/en/method.md#iframe) |
| `4` | [Show the URL contents (curl)](../docs/en/method.md#curl) |
| `5` | [Show the URL contents with no changes](../docs/en/method.md#proxy) |
| `6` | [Open local file](../docs/en/method.md#local) |
| `7` | [Show error page](../docs/en/method.md#error) |
| `8` | [Show blank page](../docs/en/method.md#blank) |
| `9` | [Redirect via script (js)](../docs/en/method.md#jsgo) |

If a site is set, the way shows the [site from the storage](../docs/en/method.md#site), and `method` has no effect.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The new flow, with the first way in `ways`. The fields are those of [Get flow](#get). |

Error codes:

- `scope` - the workspace is not available to you.
- `user-required` - `user` is missing: the team and administrator workspaces need an owner.
- `limit-reached` - your plan's flow limit is reached or you have no active subscription (only on servers with paid plans).
- `no-name` - no flow name given.
- `no-way` - neither `url` nor `site` given.
- `create` - the flow could not be created.

**Request example:**

```bash
curl -X POST "https://domain.com/api/flows/create.json?id={token}" \
  --data-urlencode "name=My flow" \
  --data-urlencode "url=https://lp.example.com/offer"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12345,
        "user": 7,
        "gang": 0,
        "name": "My flow",
        "domain": 0,
        "code": "a1b2c3d4e5f60718",
        "url": "https://click.domain.com/a1b2c3d4e5f60718",
        ...
        "ways": {
            "678": {
                "id": 678,
                "name": "My flow",
                "active": true,
                ...
                "url": "https://lp.example.com/offer",
                "method": 0
            }
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-name"
}
```

<a id="clone"></a>
## Clone flow

**User URL**: `https://domain.com/api/flows/clone.json?id={token}`

**Team URL**: `https://domain.com/api/flows/clone.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/clone.json?id={token}&scope=admin`

Creates a copy of a flow with all its ways and settings. The copy belongs to the owner of the source flow and gets a new code. Its statistics, and those of its ways, start from zero.

Request parameters:

| Field | Description |
| --- | --- |
| `flow`* | Character code of the source flow. Required unless `fid` is given. If both are given, `flow` is used. |
| `fid`* | Numeric ID of the source flow. Required unless `flow` is given. |
| `name`* | Required. Name of the new flow. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The new flow, with all its ways in `ways`. The fields are those of [Get flow](#get). |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - neither `flow` nor `fid` given, or `flow` is not a flow code.
- `bad-id` - the source flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.
- `limit-reached` - your plan's flow limit is reached (only on servers with paid plans).
- `no-name` - no name given for the new flow.
- `create` - the copy could not be created.

**Request example:**

```bash
curl -X POST "https://domain.com/api/flows/clone.json?id={token}" \
  -d "fid=12345" \
  --data-urlencode "name=My flow (copy)"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12346,
        "user": 7,
        "gang": 0,
        "name": "My flow (copy)",
        "domain": 0,
        "code": "b2c3d4e5f6071829",
        "url": "https://click.domain.com/b2c3d4e5f6071829?utm_source=fb&utm_campaign=spring&subid=s1&cpc=0.4",
        ...
        "ways": {
            "681": {
                "id": 681,
                "name": "My flow",
                "active": true,
                ...
                "url": "https://lp.example.com/offer",
                "method": 0
            },
            "682": {
                "id": 682,
                "name": "Reserve",
                "active": true,
                ...
                "url": "https://reserve.example.com/offer",
                "method": 1
            },
            "683": {
                "id": 683,
                "name": "Reserve copy",
                "active": true,
                ...
                "url": "https://reserve.example.com/offer",
                "method": 1
            }
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-name"
}
```

<a id="change"></a>
## Change flow

**User URL**: `https://domain.com/api/flows/change.json?id={token}`

**Team URL**: `https://domain.com/api/flows/change.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/change.json?id={token}&scope=admin`

Changes the settings of a flow. Pass only the fields you want to change; the rest stay as they are. The name cannot be made empty.

Numbers are saved as given: the function does not check them against the value lists below. The exception is a [filter campaign](api-filter.md) or storage site the flow owner cannot use: see the `filter` and `site` fields.

Request parameters:

| Field | Description |
| --- | --- |
| `flow`* | Flow character code. Required unless `fid` is given. If both are given, `flow` is used. |
| `fid`* | Numeric flow ID. Required unless `flow` is given. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |
| `name` | New flow name. Cannot be empty. |
| `domain` | ID of the [parked domain](api-domains.md) for the flow link, `0` - the default domain. |
| `algo` | Optimization algorithm, see below. |
| `direct` | Percentage of traffic that always goes to the best way, `0` to `100`. |
| `rotor` | Rotation: `0` - keep the same way for a visitor, `1` - pick a new way on every visit. |
| `template` | Network template ID, `0` - manual settings. |
| `nostore` | Click saving mode, see below. |
| `simple` | Simplified mode, `0` or `1`. |
| `autourl` | Add the click ID to the way links automatically, `0` or `1`. Works only with a network template set in `template`. |
| `pixel` | Allow tracking via [pixels](../docs/en/pixel.md), `0` or `1`. |
| `nocookie` | Sending of extra headers and cookies, see below. |
| `filter` | ID of a filter campaign from the [Filtering API](api-filter.md), `0` - manual settings. A campaign that belongs to another user or does not exist is not linked: `filter` is reset to `0`. |
| `bots` | Bot filtering, `0` or `1`. |
| `filters` | Blacklist filtering, `0` or `1`. |
| `geo` | Country filtering, `0` or `1`. |
| `lang` | Browser language filtering, `0` or `1`. |
| `adid` | Block visits without an ad click ID, `0` or `1`. |
| `geos` | Country codes for the country and language filters: a comma-separated string or an array. If the codes include `ww` or `zz`, the list is cleared. |
| `back` | Trafficback link. |
| `site` | ID of the storage site used as trafficback, `0` - none. A site that belongs to neither the flow owner nor the owner's team is skipped without an error; the other fields are still saved. If the request has no other fields, you get the `create` error. |
| `method` | Working method of the trafficback link, values in [Create flow](#create). |
| `utms` | UTM Source tag of the flow link. |
| `utmc` | UTM Campaign tag. |
| `utmn` | UTM Content tag. |
| `utmt` | UTM Term tag. |
| `utmm` | UTM Medium tag. |
| `subid` | SubID tag. |
| `data1`, `data2`, `data3`, `data4`, `data5` | Extra data fields. |
| `hide1`, `hide2`, `hide3`, `hide4`, `hide5`, `hide6` | Hidden data fields. |
| `cpc` | Click price. |
| `cur` | Click price currency, a three-letter code. |
| `pbglobal` | Postback link for any lead change. |
| `pbnew` | Postback link for a new lead. |
| `pbhold` | Postback link for a lead moved to hold. |
| `pbapprove` | Postback link for a lead approval. |
| `pbcancel` | Postback link for a lead cancellation. |
| `pbtrash` | Postback link for a lead moved to trash. |

Values of `algo`, explained in [Optimization algorithms](../docs/en/split.md#algorithms):

| Value | Algorithm |
| --- | --- |
| `0` | Uniform distribution |
| `1` | Priority of conversion |
| `2` | Priority of conversion and approve |
| `3` | Priority of EPC |
| `4` | Priority of approve |
| `5` | Priority of profit |
| `6` | Priority of conversion by geo |
| `7` | Priority of EPC by geo |
| `8` | Stupid uniform distribution |

Values of `nostore`:

- `0` - save all clicks in the log.
- `1` - save no clicks at all.
- `2` - do not save clicks sent to trafficback.

Values of `nocookie`:

- `0` - send all the cookies and extra headers the tracker needs.
- `1` - send no extra headers or cookies to anyone.
- `2` - do not send them on trafficback only.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The changed flow, with its ways in `ways`. The fields are those of [Get flow](#get). |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - neither `flow` nor `fid` given, or `flow` is not a flow code.
- `bad-id` - the flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.
- `create` - nothing changed: no known field was passed, all fields were skipped, the name is empty or saving failed.

**Request example:**

```bash
curl -X POST "https://domain.com/api/flows/change.json?id={token}" \
  -d "fid=12345" \
  -d "algo=3" \
  -d "direct=50"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12345,
        "user": 7,
        "gang": 0,
        "name": "My flow",
        "domain": 0,
        "code": "a1b2c3d4e5f60718",
        "url": "https://click.domain.com/a1b2c3d4e5f60718?utm_source=fb&utm_campaign=spring&subid=s1&cpc=0.4",
        ...
        "algo": 3,
        "direct": 50,
        "ways": {
            "678": {
                "id": 678,
                "name": "My flow",
                "active": true,
                ...
                "url": "https://lp.example.com/offer",
                "method": 0
            }
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "create"
}
```

<a id="remove"></a>
## Delete flow

**User URL**: `https://domain.com/api/flows/remove.json?id={token}`

**Team URL**: `https://domain.com/api/flows/remove.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/remove.json?id={token}&scope=admin`

Deletes a flow with all its ways. A deleted flow cannot be restored, but the click and lead statistics of the flow and its ways stay in the reports. Domains [attached](api-domains.md#glue) to the flow stay attached to its ID: attach them to another flow or detach them.

Request parameters:

| Field | Description |
| --- | --- |
| `flow`* | Flow character code. Required unless `fid` is given. If both are given, `flow` is used. |
| `fid`* | Numeric flow ID. Required unless `flow` is given. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The deleted flow as it was, without `ways`. The fields are those of [Get flow](#get). |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - neither `flow` nor `fid` given, or `flow` is not a flow code.
- `bad-id` - the flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.
- `create` - the flow could not be deleted.

**Request example:**

```bash
curl "https://domain.com/api/flows/remove.json?id={token}&fid=12345"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12345,
        "user": 7,
        "gang": 0,
        "name": "My flow",
        "domain": 0,
        "code": "a1b2c3d4e5f60718",
        "url": "https://click.domain.com/a1b2c3d4e5f60718",
        ...
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "access-denied"
}
```

<a id="add"></a>
## Add way

**User URL**: `https://domain.com/api/flows/add.json?id={token}`

**Team URL**: `https://domain.com/api/flows/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/add.json?id={token}&scope=admin`

Adds a way to an existing flow. The new way is active and has default settings. Set its schedule, caps and filters with [Edit way](#edit).

Request parameters:

| Field | Description |
| --- | --- |
| `flow`* | Flow character code. Required unless `fid` is given. If both are given, `flow` is used. |
| `fid`* | Numeric flow ID. Required unless `flow` is given. |
| `name`* | Required. Way name. |
| `url`* | Way link. Required if `site` is not given. |
| `site`* | ID of a [storage site](api-sites.md). Required if `url` is not given. The site must belong to the flow owner or the owner's team, otherwise you get the `add` error. |
| `method` | Working method of the way, values in [Create flow](#create). Default: `0`. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The new way, with the fields of a `ways` item from [Get flow](#get) plus `flow`, the numeric flow ID. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - neither `flow` nor `fid` given, or `flow` is not a flow code.
- `bad-id` - the flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.
- `no-name` - no way name given.
- `no-way` - neither `url` nor `site` given.
- `add` - the way was not added: the site is not available to the flow owner, or saving failed.

**Request example:**

```bash
curl -X POST "https://domain.com/api/flows/add.json?id={token}" \
  -d "fid=12345" \
  -d "name=Reserve" \
  --data-urlencode "url=https://reserve.example.com/offer" \
  -d "method=1"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 679,
        "name": "Reserve",
        "active": true,
        ...
        "url": "https://reserve.example.com/offer",
        "method": 1,
        "flow": 12345
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-way"
}
```

<a id="copy"></a>
## Copy way

**User URL**: `https://domain.com/api/flows/copy.json?id={token}`

**Team URL**: `https://domain.com/api/flows/copy.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/copy.json?id={token}&scope=admin`

Copies a way with all its settings into the same flow or another flow of the same owner. The statistics of the new way start from zero. A way cannot be copied into another user's flow, even one of your own team members.

Request parameters:

| Field | Description |
| --- | --- |
| `way`* | Required. Numeric ID of the way to copy. |
| `name`* | Required. Name of the new way. |
| `flow` | Character code of the flow to copy into. Without `flow` and `fid`, the way is copied into its own flow. |
| `fid` | Numeric ID of the flow to copy into. Used if `flow` is not given. |
| `user` | Team workspace only: a member of your team. If the flow belongs to another member, you get the `wrong-user` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The new way, with the fields of a `ways` item from [Get flow](#get) plus `flow`, the numeric ID of the flow it landed in. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - `way` is missing, or `flow` is not a flow code.
- `bad-id` - the way or the target flow is not found.
- `access-denied` - in the user workspace the flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.
- `wrong-way` - the way does not belong to a flow you can access.
- `no-name` - no name given for the new way.
- `create` - the way was not copied: the target flow has another owner, or saving failed.

**Request example:**

```bash
curl -X POST "https://domain.com/api/flows/copy.json?id={token}" \
  -d "way=679" \
  -d "name=Reserve copy"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 680,
        "name": "Reserve copy",
        "active": true,
        ...
        "url": "https://reserve.example.com/offer",
        "method": 1,
        "flow": 12345
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "create"
}
```

<a id="edit"></a>
## Edit way

**User URL**: `https://domain.com/api/flows/edit.json?id={token}`

**Team URL**: `https://domain.com/api/flows/edit.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/edit.json?id={token}&scope=admin`

Changes the settings of a way. Pass only the fields you want to change; the rest stay as they are. The name cannot be made empty. Numbers are saved as given, except that values outside the ranges in the table below are moved to the nearest bound. Negative `pos`, `cap` and `goal` become `0`.

A storage site in `site` or `nxsite` must belong to the flow owner or the owner's team. Someone else's site is skipped without an error, and the other fields are still saved.

Request parameters:

| Field | Description |
| --- | --- |
| `way`* | Required. Numeric ID of the way. |
| `user` | Team workspace only: a member of your team. If the way's flow belongs to another member, you get the `wrong-user` error. |
| `name` | New way name. Cannot be empty. |
| `site` | ID of the [storage site](api-sites.md) for the first step, `0` - none. |
| `url` | Link of the first step. |
| `active` | The way receives traffic, `0` or `1`. |
| `method` | Working method of the first step, values in [Create flow](#create). |
| `nostore` | `1` - do not save the clicks of this way, `0` - the flow setting applies. |
| `pos` | Way probability in percent, from `1`; `0` - not set. Ways without a probability share the remainder equally. |
| `prio` | Priority, `-9` to `9`; the lower the number, the higher the priority. Traffic goes to the available ways with the lowest value. The next value comes into play only when none of them can take the visit. |
| `wd1`, `wd2`, `wd3`, `wd4`, `wd5`, `wd6`, `wd7` | The way works on this weekday, `0` or `1`: `wd1` is Monday, `wd7` is Sunday. |
| `fh` | Start hour of the working period, `0` to `23`. |
| `fm` | Start minute of the working period, `0` to `59`. |
| `th` | End hour of the working period, `0` to `23`. |
| `tm` | End minute of the working period, `0` to `59`. |
| `tz` | Schedule time zone, for example `Europe/Moscow`. An unknown value clears it, and the server time zone applies. |
| `limit` | Cap period, see below. |
| `cap` | Cap: how many leads the way takes per period. |
| `goal` | Goal of the leads counted in the cap, see below. |
| `status` | Statuses of the leads counted in the cap, see below. |
| `nxsite` | ID of the storage site for the second step, `0` - none. |
| `nxurl` | Link of the second step. |
| `nxmethod` | Working method of the second step, values in [Create flow](#create). |
| `geo` | Country codes the way is shown to: a comma-separated string or an array. If the codes include `ww` or `zz`, the list is cleared. |
| `nogeo` | Country codes the way is hidden from, in the same format. |
| `mobile` | Device filter, see below. |
| `bots` | Keep bots off the way, `0` or `1`. |
| `adid` | Show the way only to visits with an ad click ID, `0` or `1`. |
| `filters` | Blacklist filtering, `0` or `1`. |
| `lang` | Browser language filtering, `0` or `1`. |
| `uwl` | Words the visit URL must contain, one per line. A line of several comma-separated words matches only if the URL contains all of them. |
| `ubl` | Words the visit URL must not contain, in the same format. |
| `hide1`, `hide2`, `hide3`, `hide4`, `hide5`, `hide6` | Hidden data fields of the way. A non-empty value is used instead of the flow's value. |

The working period is set by `fh`, `fm`, `th` and `tm`. If the start is later than the end, the period runs past midnight. If both weekdays and a period are set, the weekday of the period start counts, see [Caps and limits](../docs/en/split.md#caps).

Values of `limit`:

| Value | Cap period |
| --- | --- |
| `0` | Cap disabled |
| `1` | 24 hours from the current moment |
| `2` | From midnight, the current calendar day |
| `3` | Week, 7 days from the current moment |
| `4` | Month, 30 days from the current moment |
| `5` | Year, 365 days from the current moment |
| `6` | Any time |
| `7` | Working hours: the leads of the last working period. If the period has no start and end, works as `2` |

If a cap period is set and `cap` is `0`, the way gets no traffic.

Values of `status`:

| Value | Leads counted |
| --- | --- |
| `0` | Any leads |
| `1` | Valid leads only: new, hold, approve and cancel |
| `2` | New leads only |
| `3` | Approved leads only |
| `4` | Approved and hold |
| `5` | Any except cancelled: new, hold and approve |

Values of `goal`: `0` - leads of any goal, `1` - leads without a goal, `2` to `6` - leads of goals `1` to `5`, see [Goals](../docs/en/goal.md).

Values of `mobile`:

- `0` - any traffic.
- `1` - mobile traffic only.
- `2` - desktop traffic only.
- `3` - mobile traffic: iOS only.
- `4` - mobile traffic: all but iOS.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The changed way, with the fields of a `ways` item from [Get flow](#get) plus `flow`, the numeric ID of its flow. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - `way` is missing.
- `bad-id` - the way is not found.
- `access-denied` - in the user workspace the way's flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.
- `wrong-way` - the way does not belong to a flow you can access.
- `create` - nothing changed: no known field was passed, all fields were skipped, the name is empty or saving failed.

**Request example:**

```bash
curl -X POST "https://domain.com/api/flows/edit.json?id={token}" \
  -d "way=679" \
  -d "limit=1" \
  -d "cap=50" \
  -d "status=3"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 679,
        "name": "Reserve",
        "active": true,
        ...
        "url": "https://reserve.example.com/offer",
        "method": 1,
        "limit": 1,
        "cap": 50,
        "status": 3,
        "flow": 12345
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "create"
}
```

<a id="del"></a>
## Delete way

**User URL**: `https://domain.com/api/flows/del.json?id={token}`

**Team URL**: `https://domain.com/api/flows/del.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/flows/del.json?id={token}&scope=admin`

Deletes a way from its flow; the click and lead statistics of the way stay in the reports. The last way can be deleted too, but a flow without ways gets no traffic.

Request parameters:

| Field | Description |
| --- | --- |
| `way`* | Required. Numeric ID of the way. |
| `user` | Team workspace only: a member of your team. If the way's flow belongs to another member, you get the `wrong-user` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The deleted way as it was: the fields of a `ways` item from [Get flow](#get) plus `flow`, the numeric ID of its flow. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - no active subscription (only on servers with paid plans).
- `no-id` - `way` is missing.
- `bad-id` - the way is not found.
- `access-denied` - in the user workspace the way's flow is someone else's, in the team workspace it belongs to another team.
- `wrong-user` - in the team workspace the flow belongs to a member other than the one in `user`.
- `wrong-way` - the way does not belong to a flow you can access.
- `create` - the way could not be deleted.

**Request example:**

```bash
curl "https://domain.com/api/flows/del.json?id={token}&way=680"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 680,
        "name": "Reserve copy",
        "active": true,
        ...
        "url": "https://reserve.example.com/offer",
        "method": 1,
        "flow": 12345
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "wrong-way"
}
```
