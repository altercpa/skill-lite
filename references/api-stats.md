# Tracker statistics API

These functions fetch leads, clicks and summary statistics from the tracker. This page covers the [leads list](#leads), the [details of one lead](#lead) with its status history, the [click statistics](#stats) and the [click list](#clicks). The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="common"></a>
## General rules

Each function has two addresses. The user URL returns your own data, the team URL returns your team's data and works with the token of any team lead. The `scope`, `user` and `gang` parameters choose the workspace; the general rules are in [Workspaces and permissions](api.md#scope).

| Field | Description |
| --- | --- |
| `scope` | Workspace. `user` - your own data; this is the default, and any unknown value falls back to it. `gang` or `team` - your team's data, for the team lead only. The team URL always returns team data and ignores `scope`. `admin`, `sys`, `system` or `all` - data of all users, for the administrator only; the subscription is not checked then. |
| `user` | User ID. With `scope=gang` and on the team URL, picks one member of your team; `0` or an empty value means the whole team. A member of another team or an unknown user gives the `scope` error. With `scope=admin`, picks any single user. Ignored with `scope=user`. |
| `gang` | Team ID. Only with `scope=admin`: picks one team, and can be combined with `user`. Ignored otherwise. |

A member's data counts in the team statistics only for the time they were in the team. See [Team work](../docs/en/team.md) for details. You cannot pick a former member with `user`: you get the `scope` error, though the data from their time in the team stays in the team totals.

> [!NOTE]
> Amounts and ratios (`price`, `cost`, `spend`, `cr` and others) come as a number when the value is whole. A fractional value comes as a string with a fixed number of decimals, for example `"34.2575"`. Convert them to numbers on your side.

<a id="leads"></a>
## Leads list

**User URL**: `https://domain.com/api/tracker/leads.json?id={token}`

**Team URL**: `https://domain.com/api/gangs/leads.json?id={token}`

**Method**: GET or POST.

Returns leads in the `leads` field. Without `show` you get all matching leads, up to 10000. Use `show` and `page` for pagination, `sort` and `order` for the order. Do not fetch more than a thousand leads at once: a 500 error means the request ran out of memory. If that happens, shorten the period or paginate.

An unknown status, flow or click, or a malformed date or IP address is not applied and does not narrow the result. A numeric filter with a non-number value counts as `0`.

Request parameters:

| Field | Description |
| --- | --- |
| `from` | Period start, `YYYY-MM-DD` in the tracker time zone. |
| `to` | Period end, `YYYY-MM-DD` in the tracker time zone. |
| `ufrom` | Period start, Unix Timestamp. |
| `uto` | Period end, Unix Timestamp. |
| `status` | Lead status, see the list below. |
| `st` | Lead status as a number: `1` new, `2` on hold, `3` approved, `4` declined, `5` trash. |
| `geo` | Lead country, two-letter ISO code. |
| `flow` | Flow character code. |
| `f` | Numeric flow ID. |
| `way` | Way ID. |
| `click` | Character click ID. |
| `c` | Numeric click ID, the `id` of the [click list](#clicks). |
| `site` | Site ID. |
| `goal` | Character code of an enabled goal. An unknown or disabled goal is ignored. The code is looked up in your goal settings, or in those of the member named in `user`. In the team and `admin` workspaces, pass `user` if members use different codes. |
| `gl` | Goal number, `1` to `5`; `0` - leads without a goal. |
| `filter` | Filter result, see the list below. |
| `mobile` | Traffic type: `0` - desktop, `1` - mobile. |
| `os` | Operating system ID, see the list below. |
| `browser` | Browser ID, see the list below. |
| `hour` | Hour the lead arrived, 0 to 23, in the same time zone as `from` and `to`. |
| `domain` | Domain the lead was sent from. |
| `ip` | Lead IP address. |
| `utm_source` | **UTM Source** tag. |
| `utm_campaign` | **UTM Campaign** tag. |
| `utm_content` | **UTM Content** tag. |
| `utm_term` | **UTM Term** tag. |
| `utm_medium` | **UTM Medium** tag. |
| `subid` | **SubID** tag. |
| `customer` | **Customer** tag. |
| `sort` | Field to sort by, see the list below. Without it, leads come in the order they were added. |
| `order` | Sort direction: `asc` or `desc`. Has no effect without `sort`. Default: `desc`. |
| `user` | Team member ID. On the team URL, returns only this member's leads, see [General rules](#common). |
| `show` | Leads per page, at most `1000`. A larger value is cut to `1000`, and the response shows `1000`. Enables pagination. Without it, or with a value below `1`, you get all matching leads, up to 10000, and `show` is `-1` in the response. |
| `page` | Page number, starting from `1`. Works together with `show`. |

Lead statuses (`status`):

- `new` - new.
- `hold` - on hold.
- `approve` - approved.
- `cancel` - declined.
- `trash` - in trash.
- `valid` - valid, a virtual status: everything except trash.
- `wait` - pending, a virtual status: new and on hold.
- `good` - good, a virtual status: on hold and approved.
- `bad` - bad, a virtual status: declined and trash.

Filter result (`filter`):

- `0` - target visits.
- `1` - blocked: bot.
- `2` - blocked: blacklist.
- `3` - blocked: country.
- `4` - blocked: language.
- `5` - blocked: filter campaign.
- `6` - trafficback: no way of the flow fitted the visit.
- `7` - blocked: no ad click ID.

Sort fields (`sort`):

- `id` / `lead_id` - lead ID; also used when `sort` has an unknown value.
- `time` / `date` - lead arrival time.
- `status` - lead status.
- `filter` - filter result.
- `goal` - goal ID.
- `price` - lead price.
- `cost` - lead check amount.
- `geo` - lead country.
- `flow` - flow ID.
- `way` - way ID.
- `site` - site ID.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `leads` | Leads, the fields are described below. |
| `page` | Current page number, as in the request. Default: `1`. |
| `show` | Page size, at most `1000`, or `-1` if pagination was not requested. |
| `total` | Number of matching leads. With pagination it is the full count, otherwise the number of leads returned. |
| `error` | Error code, only when `status` is `error`. The codes are listed below. |

Error codes:

- `scope` - the `scope` workspace is not available to you, see [General rules](#common).
- `no-gang` - you are not in a team; team URL only.
- `access` - you are not a team lead; team URL only.
- `payment-required` - your subscription has expired, renew it.

Fields of a `leads` item:

| Field | Description |
| --- | --- |
| `id` | Lead ID. |
| `user` | ID of the user who owns the lead. |
| `time` | Lead arrival time, Unix Timestamp. |
| `click` | Character click ID. |
| `uid` | Lead ID on the advertiser's side. |
| `flow` | Flow character code. |
| `way` | Way ID. |
| `site` | Site ID. |
| `siteurl` | Site URL. |
| `filter` | Filter result, see the list above. |
| `status` | Lead status, see the list above. |
| `custom` | Lead status as text, exactly as the advertiser sent it. |
| `goal` | Goal character code, from the same settings as the `goal` filter. |
| `price` | Lead price. Present in any status. |
| `currency` | Lead price currency. Default: `usd`. |
| `cost` | Lead check amount, not your payout. |
| `costcur` | Check amount currency. Default: `usd`. |
| `ip` | Lead IP address. |
| `geo` | Lead country, two-letter ISO code. |
| `name` | Customer's name. |
| `phone` | Customer's phone as entered, not checked or corrected. |
| `email` | Customer's email as entered, not checked or corrected. |
| `comment` | Lead comment. |
| `meta` | Additional lead fields. |
| `os` | Operating system ID detected from `ua`, see the list below. `0` if no User Agent was stored. |
| `browser` | Browser ID detected from `ua`, see the list below. `0` if no User Agent was stored. |
| `ua` | Browser User Agent. |
| `adid` | Ad click ID: `fbclid`, `gclid`, `adclid`, `clid` or `adid`. |
| `data1` | Custom data 1. |
| `data2` | Custom data 2. |
| `data3` | Custom data 3. |
| `data4` | Custom data 4. |
| `data5` | Custom data 5. |
| `utm_source` | UTM Source tag. |
| `utm_campaign` | UTM Campaign tag. |
| `utm_content` | UTM Content tag. |
| `utm_term` | UTM Term tag. |
| `utm_medium` | UTM Medium tag. |
| `domain` | Domain the lead was sent from. |
| `subid` | `subid` tag. |
| `customer` | Customer tag. |

A value the lead does not have comes as `false`, and an empty `meta` comes as an empty array.

Operating systems (`os`):

- `0` - Other
- `1` - Windows
- `2` - MacOS
- `3` - Linux
- `4` - iOS
- `5` - Android
- `6` - Windows Mobile
- `7` - Symbian
- `8` - BlackBerry

Browsers (`browser`):

- `0` - Other
- `1` - Chrome
- `2` - Firefox
- `3` - MSIE
- `4` - Safari
- `5` - Opera
- `6` - Edge
- `7` - Facebook
- `8` - Instagram
- `9` - Tik-Tok
- `10` - WebView
- `11` - Bot

**Request example:**

```bash
curl "https://domain.com/api/tracker/leads.json?id={token}&status=approve&from=2026-08-01&to=2026-08-31&show=100"
```

**Successful response example:**

```json
{
    "status": "ok",
    "page": 1,
    "show": 100,
    "total": 512,
    "leads": [
        {
            "id": 1,
            "user": 13,
            "time": 1691303223,
            "click": "5f3a9c1d7b2e4a60",
            "uid": "c1vvkg272m16",
            "flow": "8d2e6b1c0a94f375",
            "way": 123,
            "site": 42,
            "siteurl": "https://meow.pro/c8/cfb72fe561f0/",
            "filter": 0,
            "status": "approve",
            "custom": "Confirmed",
            "goal": "paid",
            "price": 18,
            "currency": "usd",
            "cost": 35,
            "costcur": "eur",
            "ip": "12.34.56.78",
            "geo": "de",
            "name": "Hans",
            "phone": "+49 (30) 226-511-83",
            "email": "noreply@gmx.de",
            "comment": "Confirmed on sunday",
            "meta": {
                "foo": "bar",
                "bar": "foo"
            },
            "os": 2,
            "browser": 4,
            "ua": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Safari/605.1.15",
            "adid": "bf9d4aa8-4979-11ee-94c6-005056aec456",
            "data1": "wj80b89eit8epaarikhe2oge",
            "data2": false,
            "data3": false,
            "data4": false,
            "data5": false,
            "utm_source": "fb",
            "utm_campaign": "1013444211662",
            "utm_content": "432211555332166",
            "utm_term": false,
            "utm_medium": false,
            "domain": "meow.pro",
            "subid": "purr",
            "customer": "vendoso"
        },
        ...
    ]
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "payment-required"
}
```

<a id="lead"></a>
## Lead details

**User URL**: `https://domain.com/api/tracker/lead.json?id={token}&lead={lead_id}`

**Team URL**: `https://domain.com/api/gangs/lead.json?id={token}&lead={lead_id}`

**Method**: GET or POST.

Returns the full card of one lead by its ID, with the history of changes: how its status, price and check amount changed.

Request parameters:

| Field | Description |
| --- | --- |
| `lead`\* | Required. Lead ID. |
| `user` | Team member ID. On the team URL, the lead must belong to this member. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. The codes are listed below. |
| `data` | The lead, the fields are described below. |

Error codes:

- `scope` - the `scope` workspace is not available to you, see [General rules](#common).
- `payment-required` - your subscription has expired, renew it.
- `no-lead` - the `lead` parameter is missing or empty.
- `not-found` - there is no such lead or it is not yours; on the team URL, not your team's.
- `no-gang` - you are not in a team; team URL only.
- `access` - you are not a team lead; team URL only.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Lead ID. |
| `user` | ID of the user who owns the lead. |
| `gang` | ID of the team the lead belongs to, or `0` if there is none. |
| `time` | Lead arrival time, Unix Timestamp. |
| `date` | Lead arrival date as a number in `YYYYMMDD` format. |
| `status` | Lead status, see [Leads list](#leads). |
| `custom` | Lead status as text, exactly as the advertiser sent it. |
| `goal` | Goal character code, from the goal settings of the lead's owner. |
| `price` | Lead price. Present in any status. |
| `currency` | Lead price currency. Default: `usd`. |
| `source` | Where the lead came from, the fields are described below. |
| `buyer` | Customer data, the fields are described below. |
| `visitor` | Visitor data, the fields are described below. |
| `tags` | Lead tags, the fields are described below. |
| `meta` | Additional lead fields. |
| `changes` | Changes of the lead, oldest first, the fields are described below. An empty list if there were none. |

A value the lead does not have comes as `false`, and an empty `meta` comes as an empty array.

Fields of `source`:

| Field | Description |
| --- | --- |
| `click` | Character click ID. |
| `uid` | Lead ID on the advertiser's side. |
| `flow` | Flow character code. |
| `way` | Way ID. |
| `site` | Site ID. |
| `siteurl` | Site URL. |
| `filter` | Filter result, see [Leads list](#leads). |

Fields of `buyer`:

| Field | Description |
| --- | --- |
| `name` | Customer's name. |
| `phone` | Customer's phone as entered, not checked or corrected. |
| `email` | Customer's email as entered, not checked or corrected. |
| `comment` | Lead comment. |
| `cost` | Lead check amount, not your payout. |
| `costcur` | Check amount currency. Default: `usd`. |

Fields of `visitor`:

| Field | Description |
| --- | --- |
| `ip` | Lead IP address. |
| `geo` | Lead country, two-letter ISO code. |
| `mobile` | Traffic type: `0` - desktop, `1` - mobile. |
| `os` | Operating system ID detected from `ua`, see [Leads list](#leads). `0` if no User Agent was stored. |
| `browser` | Browser ID detected from `ua`, see [Leads list](#leads). `0` if no User Agent was stored. |
| `ua` | Browser User Agent. |

Fields of `tags`:

| Field | Description |
| --- | --- |
| `adid` | Ad click ID: `fbclid`, `gclid`, `adclid`, `clid` or `adid`. |
| `data1` | Custom data 1. |
| `data2` | Custom data 2. |
| `data3` | Custom data 3. |
| `data4` | Custom data 4. |
| `data5` | Custom data 5. |
| `utm_source` | UTM Source tag. |
| `utm_campaign` | UTM Campaign tag. |
| `utm_content` | UTM Content tag. |
| `utm_term` | UTM Term tag. |
| `utm_medium` | UTM Medium tag. |
| `domain` | Domain the lead was sent from. |
| `subid` | `subid` tag. |
| `customer` | Customer tag. |

A `changes` entry appears when the lead's status, price or check amount changes. Fields of a `changes` item:

| Field | Description |
| --- | --- |
| `id` | Change ID. |
| `time` | Time of the change, Unix Timestamp. |
| `from` | Status number before the change, see the list below. |
| `to` | Status number after the change, see the list below. Equals `from` if only the price or check amount changed. |
| `from_status` | Status before the change, see [Leads list](#leads). `false` if unknown. |
| `to_status` | Status after the change, see [Leads list](#leads). `false` if unknown. |
| `price` | Lead price after the change. |
| `cost` | Lead check amount after the change. |

Status numbers (`from`, `to`):

- `1` - new.
- `2` - on hold.
- `3` - approved.
- `4` - declined.
- `5` - trash.

**Request example:**

```bash
curl "https://domain.com/api/tracker/lead.json?id={token}&lead=77"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 77,
        "user": 13,
        "gang": 0,
        "time": 1760698200,
        "date": 20261017,
        "status": "approve",
        "custom": "Confirmed",
        "goal": "paid",
        "price": 18,
        "currency": "usd",
        "source": {
            "click": "c47be0913f6a28d5",
            "uid": "c1vvkg272m16",
            "flow": "8d2e6b1c0a94f375",
            "way": 123,
            "site": 42,
            "siteurl": "https://meow.pro/c8/cfb72fe561f0/",
            "filter": 0
        },
        "buyer": {
            "name": "Hans",
            "phone": "+49 (30) 226-511-83",
            "email": "noreply@gmx.de",
            "comment": "Confirmed on sunday",
            "cost": 35,
            "costcur": "eur"
        },
        "visitor": {
            "ip": "12.34.56.78",
            "geo": "de",
            "mobile": 0,
            "os": 2,
            "browser": 4,
            "ua": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like Gecko) Safari/605.1.15"
        },
        "tags": {
            "adid": "bf9d4aa8-4979-11ee-94c6-005056aec456",
            "data1": "wj80b89eit8epaarikhe2oge",
            "data2": false,
            "data3": false,
            "data4": false,
            "data5": false,
            "utm_source": "fb",
            "utm_campaign": "1013444211662",
            "utm_content": "432211555332166",
            "utm_term": false,
            "utm_medium": false,
            "domain": "meow.pro",
            "subid": "purr",
            "customer": "vendoso"
        },
        "meta": {
            "foo": "bar"
        },
        "changes": [
            {
                "id": 301,
                "time": 1760698260,
                "from": 1,
                "to": 2,
                "from_status": "new",
                "to_status": "hold",
                "price": 0,
                "cost": 35
            },
            {
                "id": 307,
                "time": 1760698500,
                "from": 2,
                "to": 3,
                "from_status": "hold",
                "to_status": "approve",
                "price": 18,
                "cost": 35
            }
        ]
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "not-found"
}
```

<a id="stats"></a>
## Click statistics

**User URL**: `https://domain.com/api/tracker/stats.json?id={token}`

**Team URL**: `https://domain.com/api/gangs/stats.json?id={token}`

**Method**: GET or POST.

Returns a summary of clicks and leads for a period, grouped by the field you choose and broken down by goals. [Goal](../docs/en/goal.md) and [event](../docs/en/event.md) statistics are added to the rows only when the data belongs to one user: your own data, or a request with `user`. Use `show` and `page` for pagination, `sort` and `order` for the row order. The whole result is sorted first and only then split into pages.

Request parameters:

| Field | Description |
| --- | --- |
| `from`\* | Required. Period start, `YYYY-MM-DD`. |
| `to`\* | Required. Period end, `YYYY-MM-DD`. |
| `tz` | Report time zone, for example `Europe/Moscow`. Applies to the `from` and `to` dates, the `hour` filter and the `date` and `hour` groupings. An unknown zone gives the `bad-tz` error. Default: the tracker time zone. |
| `item`\* | Required. What to group by, see the list below. |
| `geo` | Lead country, two-letter ISO code. |
| `flow` | Flow character code. |
| `f` | Numeric flow ID, takes priority over `flow`. |
| `way` | Way ID. |
| `site` | ID of the first-step or second-step site. |
| `filter` | Filter result, see the list below. |
| `hour` | Hour of the click and lead, 0 to 23, in the same time zone as `from` and `to`. |
| `mobile` | Traffic type: `0` - desktop, `1` - mobile. |
| `os` | Operating system ID, see the list below. |
| `browser` | Browser ID, see the list below. |
| `domain` | Domain the lead was sent from. |
| `ip` | Lead IP address. |
| `utm_source` | UTM Source tag. |
| `utm_campaign` | UTM Campaign tag. |
| `utm_content` | UTM Content tag. |
| `utm_term` | UTM Term tag. |
| `utm_medium` | UTM Medium tag. |
| `customer` | Customer tag. |
| `subid` | `subid` tag. |
| `user` | Team member ID. On the team URL, counts this member only, see [General rules](#common). |
| `currency` | ISO currency code: earnings, check amounts and expenses are converted to it. The names `curr` and `cur` are accepted too. Without it, amounts in different currencies are added up as they are. With an unknown code, expenses come as `0`, and earnings and check amounts are converted to US dollars. |
| `sort` | Field to sort the rows by: `name`, `id`, `click`, `unique`, `spend`, `next`, `cn`, `ch`, `ca`, `cc`, `ct`, `cv`, `total`, `mt`, `mh`, `ma`, `mmt`, `mmh`, `mma`, `mct`, `mch`, `mca`, `ur`, `cr`, `crt`, `epc`, `epl`, `eplv`, `eplt`, `appr`, `app`, `per`, `cpc`, `cpa`, `cpv`, `cpl`, `profit` or `roi`. These are the field names of `stats`/`total` below. Any other value sorts by `name`. Without `sort`, dates go from newest to oldest, hours ascending, other groupings by name. |
| `order` | Sort direction: `asc` or `desc`. Has no effect without `sort`. Default: `desc`. |
| `show` | Rows per page. Enables pagination; `0` means `100`. Without it, you get all rows and `show` is `-1` in the response. |
| `page` | Page number, starting from `1`. Works together with `show`. |

Groupings (`item`):

- `date` - date of the click and lead.
- `hour` - hour of the click and lead.
- `flow` - flow.
- `way` - way.
- `site` - site.
- `filter` - filter result.
- `geo` - country.
- `mobile` - device type.
- `os` - operating system.
- `browser` - browser.
- `ip` - IP address.
- `utmd` - domain.
- `utmu` - customer.
- `subid` - SubID tag.
- `utms` - UTM Source tag.
- `utmc` - UTM Campaign tag.
- `utmn` - UTM Content tag.
- `utmt` - UTM Term tag.
- `utmm` - UTM Medium tag.
- `user` - team member, the `name` field holds their email.

An unknown `item` gives no error, just an empty result.

Filter result (`filter`):

- `0` - target visits.
- `1` - blocked: bot.
- `2` - blocked: blacklist.
- `3` - blocked: country.
- `4` - blocked: language.
- `5` - blocked: filter campaign.
- `6` - trafficback: no way of the flow fitted the visit.
- `7` - blocked: no ad click ID.
- `-1` - any blocked visit (every value except `0`).

Operating systems (`os`):

- `0` - Other
- `1` - Windows
- `2` - MacOS
- `3` - Linux
- `4` - iOS
- `5` - Android
- `6` - Windows Mobile
- `7` - Symbian
- `8` - BlackBerry

Browsers (`browser`):

- `0` - Other
- `1` - Chrome
- `2` - Firefox
- `3` - MSIE
- `4` - Safari
- `5` - Opera
- `6` - Edge
- `7` - Facebook
- `8` - Instagram
- `9` - Tik-Tok
- `10` - WebView
- `11` - Bot

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `stats` | Statistics rows, the fields are described below. It is an object keyed by row ID. When the IDs run `0`, `1`, `2` without gaps (hours, for example), it comes as a JSON list. So iterate over the values and take the ID from the `id` field. |
| `total` | Totals for the whole request, not just the current page. |
| `page` | Current page number, as in the request. Default: `1`. |
| `show` | Page size, or `-1` if pagination was not requested. |
| `items` | Number of rows before pagination. Use it to count the pages. |
| `error` | Error code, only when `status` is `error`. The codes are listed below. |

Error codes:

- `scope` - the `scope` workspace is not available to you, see [General rules](#common).
- `no-gang` - you are not in a team; team URL only.
- `access` - you are not a team lead; team URL only.
- `no-item` - the grouping is not set.
- `no-from` - the period start date is missing or invalid.
- `no-to` - the period end date is missing or invalid.
- `bad-tz` - unknown time zone.
- `payment-required` - your subscription has expired, renew it.

Fields of a `stats` row and of `total`:

| Field | Description |
| --- | --- |
| `id` | Row ID: a flow, way or site ID, a date as the number `YYYYMMDD`, an hour from 0 to 23, a country code, a tag value and so on. |
| `name` | Row name: the name of a flow, way, site or country, a date `YYYY-MM-DD`, an hour range and so on. Standard names come in the user's language. |
| `click` | Total number of clicks. |
| `unique` | Number of unique clicks. |
| `next` | Number of clicks that moved to the second step. |
| `per` | Moves to the second step as a percentage of unique clicks. |
| `ur` | Unique clicks as a percentage of all clicks. |
| `total` | Total number of leads. |
| `cv` | Number of valid leads. |
| `cn` | Number of new leads. |
| `ch` | Number of leads on hold. |
| `ca` | Number of approved leads. |
| `cc` | Number of cancelled leads. |
| `ct` | Number of leads in trash. |
| `mt` | Earnings from leads on hold and approved. |
| `mh` | Earnings from leads on hold. |
| `ma` | Earnings from approved leads. |
| `mct` | Check amount of leads on hold and approved. |
| `mch` | Check amount of leads on hold. |
| `mca` | Check amount of approved leads. |
| `mmt` | Average check amount of leads on hold and approved. |
| `mmh` | Average check amount of leads on hold. |
| `mma` | Average check amount of approved leads. |
| `cr` | Conversion: valid leads to unique clicks, as a percentage. |
| `crt` | Total conversion: all leads to unique clicks, as a percentage. |
| `epc` | EPC: total earnings per unique click. |
| `epl` | EPL: average earnings per lead on hold or approved. |
| `eplv` | EPL by valid leads: total earnings per valid lead. |
| `eplt` | EPL by all leads: total earnings per lead. |
| `appr` | Approval rate: leads on hold and approved to valid leads, as a percentage. |
| `app` | Total approval rate: leads on hold and approved to all leads, as a percentage. |
| `cpc` | Average cost per unique click. |
| `cpl` | Average cost per lead in any status. |
| `cpv` | Average cost per valid lead. |
| `cpa` | Average cost per approved lead. |
| `spend` | Expenses on all clicks. |
| `profit` | Profit: earnings from approved leads minus expenses. |
| `roi` | ROI as a percentage. Above zero is profit, zero means you broke even, -100 means everything was lost. |
| `roic` | ROI label for styling: `green` for a positive ROI, `red` for a negative one, `gray` for zero. |
| `goal` | Statistics for each enabled [goal](../docs/en/goal.md): an object keyed by goal number, `1` to `5`; the fields are described below. Present only when the data belongs to one user. |
| `event` | Statistics for each enabled [event](../docs/en/event.md): an object keyed by event number, `1` to `5`; the fields are described below. Present only when the data belongs to one user. |

`total` has the same fields as a `stats` row, except `id` and `name`.

Fields of a goal inside `goal`:

| Field | Description |
| --- | --- |
| `code` | Goal character code. |
| `name` | Goal name. |
| `part` | This goal's share of the row's leads, as a percentage rounded to a whole number. In `total` it is the share of all the leads of the request. |
| `cn`, `ch`, `ca`, `cc`, `ct`, `cv`, `total`, `mt`, `mh`, `ma`, `mct`, `mch`, `mca`, `mmt`, `mmh`, `mma`, `epl`, `eplv`, `eplt`, `appr`, `app` | The same figures as for the row, but for this goal's leads only. |
| `unique` | Unique clicks of the whole row: the base of the goal's `cr`, `crt` and `epc`. |
| `cr`, `crt`, `epc` | The same ratios as for the row, for this goal's leads. |
| `ur`, `per` | Always `0`: clicks are not tied to a goal. |

Fields of an event inside `event`:

| Field | Description |
| --- | --- |
| `code` | Event character code. |
| `name` | Event name. |
| `total` | Number of events. |
| `cr` | Percentage of the row's unique clicks, at most `1000`. |
| `crt` | Percentage of all the row's clicks, at most `1000`. |
| `crn` | Percentage of the moves to the second step, at most `1000`. |
| `dr` | How far `cr` is from `100`: `100 - cr`. |
| `drt` | The same for `crt`: `100 - crt`. |
| `drn` | The same for `crn`: `100 - crn`. |

**Request example:**

```bash
curl "https://domain.com/api/tracker/stats.json?id={token}&item=date&from=2026-08-01&to=2026-08-31&show=100"
```

**Successful response example:**

```json
{
    "status": "ok",
    "stats": {
        "20260805": {
            "click": 55,
            "unique": 50,
            "spend": 11,
            "next": 10,
            "cn": 1,
            "ch": 1,
            "ca": 2,
            "cc": 0,
            "ct": 2,
            "mh": 20,
            "ma": 135,
            "mch": 25,
            "mca": 100,
            "id": 20260805,
            "name": "2026-08-05",
            "mt": 155,
            "mmt": "41.67",
            "mmh": 25,
            "mma": 50,
            "mct": 125,
            "cv": 4,
            "total": 6,
            "ur": "90.9",
            "cr": 8,
            "crt": 12,
            "epc": "3.10",
            "epl": "51.67",
            "eplv": "38.75",
            "eplt": "25.83",
            "appr": 75,
            "app": 50,
            "per": 20,
            "cpc": "0.220",
            "cpa": "5.500",
            "cpv": "2.750",
            "cpl": "1.833",
            "profit": 124,
            "roi": 1128,
            "roic": "green"
        },
        ...
    },
    "total": {
        "click": 175,
        "unique": 160,
        "spend": "35.20",
        "next": 30,
        "cn": 3,
        "ch": 4,
        "ca": 6,
        "cc": 1,
        "ct": 5,
        "mh": 80,
        "ma": 420,
        "mch": 95,
        "mca": 300,
        "mt": 500,
        "mmt": "39.50",
        "mmh": "23.75",
        "mma": 50,
        "mct": 395,
        "cv": 14,
        "total": 19,
        "ur": "91.4",
        "cr": "8.75",
        "crt": "11.88",
        "epc": "3.13",
        "epl": 50,
        "eplv": "35.71",
        "eplt": "26.32",
        "appr": "71.4",
        "app": "52.6",
        "per": "18.8",
        "cpc": "0.220",
        "cpa": "5.867",
        "cpv": "2.514",
        "cpl": "1.853",
        "profit": "384.80",
        "roi": 1094,
        "roic": "green"
    },
    "page": 1,
    "show": 100,
    "items": 12
}
```

Example of a `stats` row with the `goal` and `event` blocks:

```json
{
    "id": 20260805,
    "name": "2026-08-05",
    ...
    "event": {
        "1": {
            "total": 30,
            "code": "pageview",
            "name": "Page View",
            "cr": 60,
            "crt": "54.55",
            "crn": 300,
            "dr": 40,
            "drt": 45.45,
            "drn": -200
        }
    },
    "goal": {
        "1": {
            "cn": 1,
            "ch": 1,
            "ca": 1,
            "cc": 0,
            "ct": 1,
            "mh": 20,
            "ma": 75,
            "mch": 25,
            "mca": 50,
            "code": "reg",
            "name": "Registration",
            "mt": 95,
            "mmt": "37.50",
            "mmh": 25,
            "mma": 50,
            "mct": 75,
            "cv": 3,
            "total": 4,
            "unique": 50,
            "ur": 0,
            "cr": 6,
            "crt": 8,
            "epc": "1.90",
            "epl": "47.50",
            "eplv": "31.67",
            "eplt": "23.75",
            "appr": "66.7",
            "app": 50,
            "per": 0,
            "part": 67
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-item"
}
```

<a id="clicks"></a>
## Click list

**User URL**: `https://domain.com/api/tracker/clicks.json?id={token}`

**Team URL**: `https://domain.com/api/gangs/clicks.json?id={token}`

**Method**: GET or POST.

Returns clicks: every visit that reached a flow, with or without a lead. The clicks come in the `data` field, not in `leads` as in the leads list. Without `show` you get all matching clicks, up to 10000. Use `show` and `page` for pagination, `sort` and `order` for the order.

The list holds recent clicks only. Clicks older than "Fast clicks time" in the tracker settings (15 days by default) move to the archive and leave the list, but the [click statistics](#stats) still count them. An unknown flow or click, or a malformed date or IP address is not applied and does not narrow the result. A numeric filter with a non-number value counts as `0`.

Request parameters:

| Field | Description |
| --- | --- |
| `from` | Period start, `YYYY-MM-DD` in the tracker time zone. |
| `to` | Period end, `YYYY-MM-DD` in the tracker time zone. |
| `ufrom` | Period start, Unix Timestamp. |
| `uto` | Period end, Unix Timestamp. |
| `geo` | Click country, two-letter ISO code. |
| `ip` | Click IP address. |
| `flow` | Flow character code. |
| `f` | Numeric flow ID. |
| `way` | Way ID. |
| `site` | Site ID. |
| `click` | Character click ID. |
| `filter` | Filter result, see the list below. |
| `mobile` | Traffic type: `0` - desktop, `1` - mobile. |
| `os` | Operating system ID, see the list below. |
| `browser` | Browser ID, see the list below. |
| `unique` | `1` - unique clicks only, `0` - repeat clicks only. |
| `next` | `1` - clicks that moved to the second step, `0` - the rest. |
| `hour` | Hour of the click, 0 to 23, in the same time zone as `from` and `to`. |
| `domain` | Domain the click came from. |
| `utm_source` | **UTM Source** tag. |
| `utm_campaign` | **UTM Campaign** tag. |
| `utm_content` | **UTM Content** tag. |
| `utm_term` | **UTM Term** tag. |
| `utm_medium` | **UTM Medium** tag. |
| `subid` | **SubID** tag. |
| `customer` | **Customer** tag. |
| `sort` | Field to sort by, see the list below. Without it, clicks come in the order they were added. |
| `order` | Sort direction: `asc` or `desc`. Has no effect without `sort`. Default: `desc`. |
| `user` | Team member ID. On the team URL, returns only this member's clicks, see [General rules](#common). |
| `show` | Clicks per page, at most `1000`. A larger value is cut to `1000`, and the response shows `1000`. Enables pagination. Without it, or with a value below `1`, you get all matching clicks, up to 10000, and `show` is `-1` in the response. |
| `page` | Page number, starting from `1`. Works together with `show`. |

Filter result (`filter`):

- `0` - target visits.
- `1` - blocked: bot.
- `2` - blocked: blacklist.
- `3` - blocked: country.
- `4` - blocked: language.
- `5` - blocked: filter campaign.
- `6` - trafficback: no way of the flow fitted the visit.
- `7` - blocked: no ad click ID.

Operating systems (`os`):

- `0` - Other
- `1` - Windows
- `2` - MacOS
- `3` - Linux
- `4` - iOS
- `5` - Android
- `6` - Windows Mobile
- `7` - Symbian
- `8` - BlackBerry

Browsers (`browser`):

- `0` - Other
- `1` - Chrome
- `2` - Firefox
- `3` - MSIE
- `4` - Safari
- `5` - Opera
- `6` - Edge
- `7` - Facebook
- `8` - Instagram
- `9` - Tik-Tok
- `10` - WebView
- `11` - Bot

Sort fields (`sort`):

- `id` / `click_id` - click ID; also used when `sort` has an unknown value.
- `time` / `date` - click time.
- `filter` - filter result.
- `price` - click price.
- `geo` - click country.
- `mobile` - device type.
- `os` - operating system.
- `browser` - browser.
- `flow` - flow ID.
- `way` - way ID.
- `site` - site ID.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `data` | Clicks, the fields are described below. |
| `page` | Current page number, as in the request. Default: `1`. |
| `show` | Page size, at most `1000`, or `-1` if pagination was not requested. |
| `total` | Number of matching clicks. With pagination it is the full count, otherwise the number of clicks returned. |
| `error` | Error code, only when `status` is `error`. The codes are listed below. |

Error codes:

- `scope` - the `scope` workspace is not available to you, see [General rules](#common).
- `no-gang` - you are not in a team; team URL only.
- `access` - you are not a team lead; team URL only.
- `payment-required` - your subscription has expired, renew it.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Numeric click ID. |
| `user` | ID of the user who owns the click. |
| `time` | Click time, Unix Timestamp. |
| `click` | Character click ID. |
| `flow` | Flow character code. |
| `offer` | Offer ID, always `0` in the tracker. |
| `way` | Way ID. |
| `site` | Site ID. |
| `sitenext` | ID of the site shown on the second step, if there was one. |
| `siteurl` | Site URL, or `false` if the click has no site. |
| `filter` | Filter result, see the list above. |
| `unique` | Whether the click is unique: `true` or `false`. |
| `next` | Whether the click moved to the second step: `true` or `false`. |
| `price` | Click price. |
| `currency` | Click price currency. Default: `usd`. |
| `ip` | Click IP address. |
| `geo` | Click country, two-letter ISO code. |
| `mobile` | Whether the click came from a mobile device: `true` or `false`. |
| `os` | Operating system ID detected from `ua`, see the list above. `0` if no User Agent was stored. |
| `browser` | Browser ID detected from `ua`, see the list above. `0` if no User Agent was stored. |
| `ua` | Browser User Agent, or `false` if it was not stored. |
| `adid` | Ad click ID: `fbclid`, `gclid`, `adclid`, `clid` or `adid`. |
| `data1` | Custom data 1. |
| `data2` | Custom data 2. |
| `data3` | Custom data 3. |
| `data4` | Custom data 4. |
| `data5` | Custom data 5. |
| `utm_source` | UTM Source tag. |
| `utm_campaign` | UTM Campaign tag. |
| `utm_content` | UTM Content tag. |
| `utm_term` | UTM Term tag. |
| `utm_medium` | UTM Medium tag. |
| `domain` | Domain the click came from. |
| `subid` | `subid` tag. |
| `customer` | Customer tag. |

**Request example:**

```bash
curl "https://domain.com/api/tracker/clicks.json?id={token}&from=2026-08-01&to=2026-08-31&show=100"
```

**Successful response example:**

```json
{
    "status": "ok",
    "page": 1,
    "show": 100,
    "total": 2048,
    "data": [
        {
            "id": 4821,
            "user": 13,
            "time": 1691303001,
            "click": "5f3a9c1d7b2e4a60",
            "flow": "8d2e6b1c0a94f375",
            "offer": 0,
            "way": 123,
            "site": 42,
            "sitenext": 0,
            "siteurl": "https://meow.pro/c8/cfb72fe561f0/",
            "filter": 0,
            "unique": true,
            "next": false,
            "price": "0.150000",
            "currency": "usd",
            "ip": "12.34.56.78",
            "geo": "de",
            "mobile": false,
            "os": 1,
            "browser": 1,
            "ua": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
            "adid": false,
            "data1": "wj80b89eit8epaarikhe2oge",
            "data2": false,
            "data3": false,
            "data4": false,
            "data5": false,
            "utm_source": "fb",
            "utm_campaign": "1013444211662",
            "utm_content": false,
            "utm_term": false,
            "utm_medium": false,
            "domain": "meow.pro",
            "subid": "purr",
            "customer": false
        },
        ...
    ]
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "payment-required"
}
```
