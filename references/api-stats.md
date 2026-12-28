# Traffic statistics API

Statistics functions give access to [reports on leads and clicks](../docs/en/stats.md). The token, request format, errors and workspaces are described on the [API interface](api.md) page.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Leads list](#leads) | Export leads for a period, filtered by the criteria you need |
| [Lead details](#lead) | Get one lead and the history of its changes |
| [Click statistics](#stats) | Count clicks and leads, broken down by the criterion you choose |
| [Click list](#clicks) | Export recent clicks |

<a id="rules"></a>
## Good to know

- Team data includes only the clicks and leads that members received while working in the team. After a member leaves, their data stays in the team's overall reports, but you can no longer select this member in the `user` field. Read more in [Teamwork](../docs/en/team.md).
- Fractional amounts and metrics are returned as strings, for example `"34.25"`, and whole ones as numbers. Convert them to numbers on your side.
- If a lead or a click has no value, its field contains `false`, or `0` if the field is numeric. An empty `meta` is returned as an empty array, and an unknown country in `geo` as an empty string or the `zz` code.
- Each user sets [goal](../docs/en/goal.md) codes in their own settings. The `goal` field of a lead and the `goal` filter use the codes from the lead owner's settings, so in team data they may differ from member to member.

<a id="leads"></a>
## tracker/leads - Leads list

**Method**: GET, POST

- User: `https://domain.com/api/tracker/leads.json?id={token}`
- Team: `https://domain.com/api/gangs/leads.json?id={token}`
- Administrator: `https://domain.com/api/tracker/leads.json?id={token}&scope=admin`

Returns the list of leads as an array in the `leads` field. One request can return at most 10000 leads, but we do not recommend exporting more than a thousand at a time. If you get error 500, your request has run out of memory: shorten the period or turn on pagination with the `show` parameter.

<a id="leads-params"></a>
### Parameters

**Period and status**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `from` | date | — | Start date of the report in the `YYYY-MM-DD` format and the tracker time zone. |
| `to` | date | — | End date of the report in the `YYYY-MM-DD` format and the tracker time zone. |
| `ufrom` | int | — | Start date of the report as a Unix timestamp. |
| `uto` | int | — | End date of the report as a Unix timestamp. |
| `hour` | int | — | Hour the lead arrived (a number from 0 to 23) in the tracker time zone. |
| `status` | string | — | [Lead status](#statuses) code or status group. |
| `st` | int | — | Numeric [lead status](#statuses). |
| `goal` | string | — | Goal code from the settings of the lead owner. |
| `gl` | int | — | Goal number from 1 to 5, `0` - leads without a goal. |

**Lead source**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `f` | int | — | Numeric flow ID. |
| `way` | int | — | Numeric way ID. |
| `click` | string | — | Click ID. |
| `c` | int | — | Numeric click ID, the `id` field of the [click list](#clicks). |
| `site` | int | — | Numeric site ID. |
| `filter` | int | — | [Filter result](#filters). |

**Visitor**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `geo` | string | — | Two-letter ISO code of the lead country. |
| `ip` | string | — | Lead IP address. |
| `mobile` | int | — | Traffic type: `0` - desktop traffic, `1` - mobile traffic. |
| `os` | int | — | [Operating system](#os) ID. |
| `browser` | int | — | [Browser](#browsers) ID. |

**Tags**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `domain` | string | — | Domain the lead was sent from. |
| `utm_source` | string | — | Value of the **UTM Source** tag. |
| `utm_campaign` | string | — | Value of the **UTM Campaign** tag. |
| `utm_content` | string | — | Value of the **UTM Content** tag. |
| `utm_term` | string | — | Value of the **UTM Term** tag. |
| `utm_medium` | string | — | Value of the **UTM Medium** tag. |
| `subid` | string | — | Value of the **SubID** tag. |
| `customer` | string | — | Value of the **Customer** tag. |

**Sorting and pages**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `sort` | string | — | Field to sort by. By default, leads are listed in the order they were added. |
| `order` | string | — | Sort direction: `asc` - ascending, `desc` - descending (default). Works together with `sort`. |
| `show` | int | — | Number of leads per page, at most 1000. Turns on pagination. |
| `page` | int | — | Page number, `1` by default. Works together with `show`. |

Sort field `sort`:

| Value | Description |
| --- | --- |
| `id` or `lead_id` | Numeric lead ID. |
| `time` or `date` | Time the lead arrived. |
| `status` | Lead status. |
| `filter` | Filter result. |
| `goal` | Goal number. |
| `price` | Lead price. |
| `cost` | Order amount of the lead. |
| `geo` | Lead country. |
| `flow` | Numeric flow ID. |
| `way` | Way ID. |
| `site` | Site ID. |

**Workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Team and administrator only: ID of the user whose leads you need. |
| `gang` | int | — | Administrator only: ID of the team whose leads you need. |

<a id="leads-request"></a>
### Request

```bash
curl 'https://domain.com/api/tracker/leads.json?id={token}' \
  --data-urlencode 'status=approve' \
  --data-urlencode 'from=2026-08-01' \
  --data-urlencode 'to=2026-08-31' \
  --data-urlencode 'show=100'
```

<a id="leads-response"></a>
### Response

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
      "time": 1786184823,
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
      "phone": "493022651183",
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
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `leads` | Array of leads, the fields are described below. |
| `page` | Page number. |
| `show` | Number of leads per page, `-1` if pagination is off. |
| `total` | Total number of leads that match the request. Without pagination, the number of leads in the response. |

Inside `leads`, each lead is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric lead ID. |
| `user` | ID of the user who owns the lead. |
| `time` | Time the lead arrived as a Unix timestamp. |
| `click` | Click ID. |
| `uid` | Unique lead ID on the advertiser's side. |
| `flow` | Flow character code. |
| `way` | Numeric way ID. |
| `site` | Numeric site ID. |
| `siteurl` | Site URL. |
| `filter` | [Filter result](#filters). |
| `status` | [Lead status](#statuses) code. |
| `custom` | The actual text status of the lead, as the advertiser sent it. |
| `goal` | Goal code from the settings of the lead owner. |
| `price` | Lead price (present in any status). |
| `currency` | Currency of the lead price, `usd` by default. |
| `cost` | Order amount of the lead (not the payout, which is listed above!). |
| `costcur` | Currency of the order amount, `usd` by default. |
| `ip` | Lead IP address. |
| `geo` | Two-letter ISO code of the lead country. |
| `name` | Customer's name. |
| `phone` | Customer's phone number, digits only (no validation). |
| `email` | Customer's email (no correction or validation). |
| `comment` | Comment on the lead. |
| `meta` | Array of custom lead fields. |
| `os` | [Operating system](#os) ID. |
| `browser` | [Browser](#browsers) ID. |
| `ua` | Browser User-Agent. |
| `adid` | Ad click ID (`fbclid`, `gclid`, `adclid`, `clid`, `adid` and others). |
| `data1` | Custom data 1. |
| `data2` | Custom data 2. |
| `data3` | Custom data 3. |
| `data4` | Custom data 4. |
| `data5` | Custom data 5. |
| `utm_source` | Value of the UTM Source tag. |
| `utm_campaign` | Value of the UTM Campaign tag. |
| `utm_content` | Value of the UTM Content tag. |
| `utm_term` | Value of the UTM Term tag. |
| `utm_medium` | Value of the UTM Medium tag. |
| `domain` | Domain the lead was sent from. |
| `subid` | Value of the SubID tag. |
| `customer` | Value of the Customer tag. |

<a id="leads-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-gang` | You called the team address, but you are not in a team. |  |
| `access` | You called the team address, but you are not a team lead. |  |
| `payment-required` | Your subscription has expired. | Renew your subscription. |

<a id="lead"></a>
## tracker/lead - Lead details

**Method**: GET, POST

- User: `https://domain.com/api/tracker/lead.json?id={token}`
- Team: `https://domain.com/api/gangs/lead.json?id={token}`
- Administrator: `https://domain.com/api/tracker/lead.json?id={token}&scope=admin`

Returns the data of a single lead by its numeric ID, along with its change history: how the status, price and order amount of the lead changed.

<a id="lead-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `lead` | int | yes | Numeric lead ID. |
| `user` | int | — | Team and administrator only: ID of the user who owns the lead. |
| `gang` | int | — | Administrator only: ID of the team that owns the lead. |

<a id="lead-request"></a>
### Request

```bash
curl 'https://domain.com/api/tracker/lead.json?id={token}' \
  --data-urlencode 'lead=77'
```

<a id="lead-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 77,
    "user": 13,
    "gang": 0,
    "time": 1792234200,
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
      "phone": "493022651183",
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
        "time": 1792234260,
        "from": 1,
        "to": 2,
        "from_status": "new",
        "to_status": "hold",
        "price": 0,
        "cost": 35
      },
      {
        "id": 307,
        "time": 1792234500,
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

| Field | Description |
| --- | --- |
| `data` | Lead data, the fields are described below. |

Inside `data`, the lead is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric lead ID. |
| `user` | ID of the user who owns the lead. |
| `gang` | ID of the team that owns the lead, or `0`. |
| `time` | Time the lead arrived as a Unix timestamp. |
| `date` | Date the lead arrived as a number in the `YYYYMMDD` format. |
| `status` | [Lead status](#statuses) code. |
| `custom` | The actual text status of the lead, as the advertiser sent it. |
| `goal` | Goal code from the settings of the lead owner. |
| `price` | Lead price (present in any status). |
| `currency` | Currency of the lead price, `usd` by default. |
| `source` | Lead source, the fields are described below. |
| `buyer` | Customer data, the fields are described below. |
| `visitor` | Visitor data, the fields are described below. |
| `tags` | Lead tags, the fields are described below. |
| `meta` | Array of custom lead fields. |
| `changes` | Array of lead changes from the oldest to the newest, the fields are described below. |

Lead source `source`:

| Field | Description |
| --- | --- |
| `click` | Click ID. |
| `uid` | Unique lead ID on the advertiser's side. |
| `flow` | Flow character code. |
| `way` | Numeric way ID. |
| `site` | Numeric site ID. |
| `siteurl` | Site URL. |
| `filter` | [Filter result](#filters). |

Customer data `buyer`:

| Field | Description |
| --- | --- |
| `name` | Customer's name. |
| `phone` | Customer's phone number, digits only (no validation). |
| `email` | Customer's email (no correction or validation). |
| `comment` | Comment on the lead. |
| `cost` | Order amount of the lead (not the payout!). |
| `costcur` | Currency of the order amount, `usd` by default. |

Visitor data `visitor`:

| Field | Description |
| --- | --- |
| `ip` | Lead IP address. |
| `geo` | Two-letter ISO code of the lead country. |
| `mobile` | Traffic type: `0` - desktop traffic, `1` - mobile traffic. |
| `os` | [Operating system](#os) ID. |
| `browser` | [Browser](#browsers) ID. |
| `ua` | Browser User-Agent. |

Lead tags `tags`:

| Field | Description |
| --- | --- |
| `adid` | Ad click ID (`fbclid`, `gclid`, `adclid`, `clid`, `adid` and others). |
| `data1` | Custom data 1. |
| `data2` | Custom data 2. |
| `data3` | Custom data 3. |
| `data4` | Custom data 4. |
| `data5` | Custom data 5. |
| `utm_source` | Value of the UTM Source tag. |
| `utm_campaign` | Value of the UTM Campaign tag. |
| `utm_content` | Value of the UTM Content tag. |
| `utm_term` | Value of the UTM Term tag. |
| `utm_medium` | Value of the UTM Medium tag. |
| `domain` | Domain the lead was sent from. |
| `subid` | Value of the SubID tag. |
| `customer` | Value of the Customer tag. |

An entry in the `changes` array appears every time the status, price or order amount of the lead changes. It has these fields:

| Field | Description |
| --- | --- |
| `id` | Change ID. |
| `time` | Time of the change as a Unix timestamp. |
| `from` | Numeric [lead status](#statuses) before the change. |
| `to` | Numeric lead status after the change. Same as `from` if only the price or order amount changed. |
| `from_status` | [Lead status](#statuses) code before the change. |
| `to_status` | Lead status code after the change. |
| `price` | Lead price after the change. |
| `cost` | Order amount of the lead after the change. |

<a id="lead-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-lead` | No lead ID is specified. |  |
| `not-found` | No lead with this ID was found, or it is not yours. |  |
| `no-gang` | You called the team address, but you are not in a team. |  |
| `access` | You called the team address, but you are not a team lead. |  |
| `payment-required` | Your subscription has expired. | Renew your subscription. |

<a id="stats"></a>
## tracker/stats - Click statistics

**Method**: GET, POST

- User: `https://domain.com/api/tracker/stats.json?id={token}`
- Team: `https://domain.com/api/gangs/stats.json?id={token}`
- Administrator: `https://domain.com/api/tracker/stats.json?id={token}&scope=admin`

Collects overall statistics on clicks and leads for the selected period, grouped by the criterion you choose and broken down by goal.

The breakdown by [goals](../docs/en/goal.md) and [events](../docs/en/event.md) is available only for a single user's data: in your own statistics or when `user` is specified.

<a id="stats-params"></a>
### Parameters

**Period and grouping**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `from` | date | yes | Start date of the report in the `YYYY-MM-DD` format. |
| `to` | date | yes | End date of the report in the `YYYY-MM-DD` format. |
| `item` | string | yes | Criterion to group the statistics by. |
| `tz` | string | — | Time zone of the report, for example `Europe/Moscow`. The default is the time zone from your profile or, if none is set there, the tracker time zone. |
| `currency` | string | — | Three-letter ISO code of the currency to convert the earnings, order amounts and ad spend into. By default, amounts in different currencies are added up without conversion. Aliases: curr, cur |

Grouping criterion `item`:

| Value | Description |
| --- | --- |
| `date` | Date of the click and lead. |
| `hour` | Hour of the click and lead. |
| `flow` | Flow. |
| `way` | Way. |
| `site` | Site. |
| `filter` | Filter results. |
| `geo` | Country. |
| `mobile` | Device. |
| `os` | Operating system. |
| `browser` | Browser. |
| `ip` | IP address. |
| `utmd` | Domain. |
| `utmu` | Customer. |
| `subid` | SubID tag. |
| `utms` | UTM Source tag. |
| `utmc` | UTM Campaign tag. |
| `utmn` | UTM Content tag. |
| `utmt` | UTM Term tag. |
| `utmm` | UTM Medium tag. |
| `user` | User, useful for teams and administrators. |

**Source**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `f` | int | — | Numeric flow ID. |
| `way` | int | — | Numeric way ID. |
| `site` | int | — | Numeric ID of the site of the first or second step. |
| `filter` | int | — | [Filter result](#filters), `-1` - all non-target visits. |

**Visitor**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `geo` | string | — | Two-letter ISO code of the click and lead country. |
| `ip` | string | — | IP address of the click and lead. |
| `hour` | int | — | Hour of the click and lead (a number from 0 to 23) in the report time zone. |
| `mobile` | int | — | Traffic type: `0` - desktop traffic, `1` - mobile traffic. |
| `os` | int | — | [Operating system](#os) ID. |
| `browser` | int | — | [Browser](#browsers) ID. |

**Tags**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `domain` | string | — | Domain the click came to and the lead was sent from. |
| `utm_source` | string | — | Value of the **UTM Source** tag. |
| `utm_campaign` | string | — | Value of the **UTM Campaign** tag. |
| `utm_content` | string | — | Value of the **UTM Content** tag. |
| `utm_term` | string | — | Value of the **UTM Term** tag. |
| `utm_medium` | string | — | Value of the **UTM Medium** tag. |
| `subid` | string | — | Value of the **SubID** tag. |
| `customer` | string | — | Value of the **Customer** tag. |

**Sorting and pages**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `sort` | string | — | Field to sort by: `id`, `name` or any numeric metric from the [response fields](#stats-response). By default, dates go from newest to oldest, hours in ascending order, and other items by name. |
| `order` | string | — | Sort direction: `asc` - ascending, `desc` - descending (default). Works together with `sort`. |
| `show` | int | — | Number of rows per page. Turns on pagination. Without it the function returns all rows. |
| `page` | int | — | Page number, `1` by default. Works together with `show`. |

**Workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Team and administrator only: ID of the user whose statistics you need. |
| `gang` | int | — | Administrator only: ID of the team whose statistics you need. |

<a id="stats-request"></a>
### Request

```bash
curl 'https://domain.com/api/tracker/stats.json?id={token}' \
  --data-urlencode 'item=date' \
  --data-urlencode 'from=2026-08-01' \
  --data-urlencode 'to=2026-08-31' \
  --data-urlencode 'show=100'
```

<a id="stats-response"></a>
### Response

```json
{
  "status": "ok",
  "stats": {
    "20260805": {
      "id": 20260805,
      "name": "2026-08-05",
      "click": 55,
      "unique": 50,
      "spend": 11,
      "next": 10,
      "cn": 1,
      "ch": 1,
      "ca": 2,
      "cc": 0,
      "ct": 2,
      "cv": 4,
      "total": 6,
      "mt": 155,
      "mh": 20,
      "ma": 135,
      "mct": 125,
      "mch": 25,
      "mca": 100,
      "mmt": "41.67",
      "mmh": 25,
      "mma": 50,
      "ur": "90.9",
      "per": 20,
      "cr": 8,
      "crt": 12,
      "epc": "3.10",
      "epl": "51.67",
      "eplv": "38.75",
      "eplt": "25.83",
      "appr": 75,
      "app": 50,
      "cpc": "0.22",
      "cpa": "5.5",
      "cpv": "2.75",
      "cpl": "1.833",
      "profit": 124,
      "roi": 1128,
      "roic": "green",
      "goal": {
        "1": {
          "code": "reg",
          "name": "Registration",
          "part": 67,
          "unique": 50,
          "cn": 1,
          "ch": 1,
          "ca": 1,
          "cc": 0,
          "ct": 1,
          "cv": 3,
          "total": 4,
          "mt": 95,
          "mh": 20,
          "ma": 75,
          "mct": 75,
          "mch": 25,
          "mca": 50,
          "mmt": "37.50",
          "mmh": 25,
          "mma": 50,
          "ur": 0,
          "per": 0,
          "cr": 6,
          "crt": 8,
          "epc": "1.90",
          "epl": "47.50",
          "eplv": "31.67",
          "eplt": "23.75",
          "appr": "66.7",
          "app": 50
        }
      },
      "event": {
        "1": {
          "code": "pageview",
          "name": "Page View",
          "total": 30,
          "cr": 60,
          "crt": "54.55",
          "crn": 300,
          "dr": 40,
          "drt": 45.45,
          "drn": -200
        }
      }
    }
  },
  "total": {
    "click": 175,
    "unique": 160,
    "spend": "35.20",
    "cv": 14,
    "total": 19,
    "mt": 500,
    "ma": 420,
    "cr": "8.75",
    "epc": "3.13",
    "profit": "384.80",
    "roi": 1094,
    "roic": "green"
  },
  "page": 1,
  "show": 100,
  "items": 12
}
```

| Field | Description |
| --- | --- |
| `stats` | Array of statistics results keyed by item ID. The fields are described below. |
| `total` | Totals for the whole request, not only for the current page. |
| `page` | Page number. |
| `show` | Number of rows per page, `-1` if pagination is off. |
| `items` | Total number of rows on all pages. |

For some groupings, for example by hour, `stats` is returned as a plain list without keys. Take the item ID from the `id` field, not from the key.

Each item of the `stats` array and the `total` field are objects with the fields below. The only fields missing from `total` are `id` and `name`:

| Field | Description |
| --- | --- |
| `id` | ID of the statistics item. For dates, a number in the `YYYYMMDD` format. |
| `name` | Name of the statistics item. For users, the email. |
| `click` | Total number of clicks. |
| `unique` | Number of unique clicks. |
| `ur` | Unique clicks as a percentage of all clicks. |
| `next` | Number of jumps to the second step. |
| `per` | Jumps to the second step as a percentage of unique clicks. |
| `total` | Total number of leads. |
| `cv` | Number of valid leads. |
| `cn` | Number of new leads. |
| `ch` | Number of leads on hold. |
| `ca` | Number of approved leads. |
| `cc` | Number of cancelled leads. |
| `ct` | Number of leads in trash. |
| `mt` | Total earnings for approved leads and leads on hold. |
| `mh` | Earnings for leads on hold. |
| `ma` | Earnings for approved leads. |
| `mct` | Total order amount of approved leads and leads on hold. |
| `mch` | Order amount of leads on hold. |
| `mca` | Order amount of approved leads. |
| `mmt` | Average order amount of approved leads and leads on hold. |
| `mmh` | Average order amount of leads on hold. |
| `mma` | Average order amount of approved leads. |
| `cr` | Conversion: the ratio of valid leads to unique clicks. |
| `crt` | Total conversion: the ratio of all leads to unique clicks. |
| `epc` | EPC: the ratio of total earnings to unique clicks. |
| `epl` | EPL: the average price of approved leads and leads on hold. |
| `eplv` | EPL of valid leads: the ratio of total earnings to valid leads. |
| `eplt` | EPL of all leads: the ratio of total earnings to all leads. |
| `appr` | Approval rate: the ratio of approved leads and leads on hold to valid leads. |
| `app` | Total approval rate: the ratio of approved leads and leads on hold to all leads. |
| `cpc` | Average cost of a unique click. |
| `cpl` | Average cost of a lead in any status. |
| `cpv` | Average cost of a valid lead. |
| `cpa` | Average cost of an approved lead. |
| `spend` | Total ad spend for all clicks. |
| `profit` | Profit: earnings from approved leads minus the ad spend. |
| `roi` | ROI in percent: a positive number means a profit, zero means the investment was fully recovered, and -100 means it was lost entirely. |
| `roic` | Color for displaying ROI: `green` - positive, `red` - negative, `gray` - zero. |
| `goal` | Array with statistics for each enabled goal, keyed by goal number from 1 to 5. |
| `event` | Array with statistics for each enabled event, keyed by event number from 1 to 5. |

The goal statistics inside the `goal` field are calculated from the leads of that goal:

| Field | Description |
| --- | --- |
| `code` | Goal code. |
| `name` | Goal name. |
| `part` | Leads of this goal as a percentage of all leads. |
| `unique` | Number of unique clicks of the whole item. It is used to calculate `cr`, `crt` and `epc`. |
| `cn`, `ch`, `ca`, `cc`, `ct`, `cv`, `total` | Number of the goal's leads by status, as in the overall statistics. |
| `mt`, `mh`, `ma`, `mct`, `mch`, `mca`, `mmt`, `mmh`, `mma` | Earnings and order amounts of the goal's leads, as in the overall statistics. |
| `cr`, `crt`, `epc`, `epl`, `eplv`, `eplt`, `appr`, `app` | Metrics for the goal's leads, as in the overall statistics. |
| `ur`, `per` | Not calculated for goals, always `0`. |

The event statistics inside the `event` field:

| Field | Description |
| --- | --- |
| `code` | Event code. |
| `name` | Event name. |
| `total` | Number of events. |
| `cr` | Events as a percentage of unique clicks, at most `1000`. |
| `crt` | Events as a percentage of all clicks, at most `1000`. |
| `crn` | Events as a percentage of jumps to the second step, at most `1000`. |
| `dr` | Difference between 100 and `cr`. |
| `drt` | Difference between 100 and `crt`. |
| `drn` | Difference between 100 and `crn`. |

<a id="stats-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-item` | No criterion to group the statistics by is specified. |  |
| `no-from` | No start date is specified for the statistics period. |  |
| `no-to` | No end date is specified for the statistics period. |  |
| `bad-tz` | The time zone is invalid. |  |
| `no-gang` | You called the team address, but you are not in a team. |  |
| `access` | You called the team address, but you are not a team lead. |  |
| `payment-required` | Your subscription has expired. | Renew your subscription. |

<a id="clicks"></a>
## tracker/clicks - Click list

**Method**: GET, POST

- User: `https://domain.com/api/tracker/clicks.json?id={token}`
- Team: `https://domain.com/api/gangs/clicks.json?id={token}`
- Administrator: `https://domain.com/api/tracker/clicks.json?id={token}&scope=admin`

Returns the list of clicks as an array in the `data` field. One request can return at most 10000 clicks. For large exports, turn on pagination with the `show` parameter.

The list includes only recent clicks. The administrator sets how long they are kept in the "Fast clicks time" field of the tracker settings: 15 days by default, which is also the minimum. Older clicks are available only in the [click statistics](#stats).

<a id="clicks-params"></a>
### Parameters

**Period and source**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `from` | date | — | Start date of the report in the `YYYY-MM-DD` format and the tracker time zone. |
| `to` | date | — | End date of the report in the `YYYY-MM-DD` format and the tracker time zone. |
| `ufrom` | int | — | Start date of the report as a Unix timestamp. |
| `uto` | int | — | End date of the report as a Unix timestamp. |
| `hour` | int | — | Hour of the click (a number from 0 to 23) in the tracker time zone. |
| `flow` | string | — | Flow character code. |
| `f` | int | — | Numeric flow ID. |
| `way` | int | — | Numeric way ID. |
| `site` | int | — | Numeric site ID. |
| `click` | string | — | Click ID. |
| `filter` | int | — | [Filter result](#filters). |
| `unique` | int | — | Click uniqueness: `1` - unique clicks only, `0` - repeat clicks only. |
| `next` | int | — | Jump to the second step: `1` - only clicks with a jump, `0` - only clicks without one. |

**Visitor**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `geo` | string | — | Two-letter ISO code of the click country. |
| `ip` | string | — | Click IP address. |
| `mobile` | int | — | Traffic type: `0` - desktop traffic, `1` - mobile traffic. |
| `os` | int | — | [Operating system](#os) ID. |
| `browser` | int | — | [Browser](#browsers) ID. |

**Tags**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `domain` | string | — | Domain the click came to. |
| `utm_source` | string | — | Value of the **UTM Source** tag. |
| `utm_campaign` | string | — | Value of the **UTM Campaign** tag. |
| `utm_content` | string | — | Value of the **UTM Content** tag. |
| `utm_term` | string | — | Value of the **UTM Term** tag. |
| `utm_medium` | string | — | Value of the **UTM Medium** tag. |
| `subid` | string | — | Value of the **SubID** tag. |
| `customer` | string | — | Value of the **Customer** tag. |

**Sorting and pages**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `sort` | string | — | Field to sort by. By default, clicks are listed in the order they were added. |
| `order` | string | — | Sort direction: `asc` - ascending, `desc` - descending (default). Works together with `sort`. |
| `show` | int | — | Number of clicks per page, at most 1000. Turns on pagination. |
| `page` | int | — | Page number, `1` by default. Works together with `show`. |

Sort field `sort`:

| Value | Description |
| --- | --- |
| `id` or `click_id` | Numeric click ID. |
| `time` or `date` | Time of the click. |
| `filter` | Filter result. |
| `price` | Click price. |
| `geo` | Click country. |
| `mobile` | Traffic type. |
| `os` | Operating system. |
| `browser` | Browser. |
| `flow` | Numeric flow ID. |
| `way` | Way ID. |
| `site` | Site ID. |

**Workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Team and administrator only: ID of the user whose clicks you need. |
| `gang` | int | — | Administrator only: ID of the team whose clicks you need. |

<a id="clicks-request"></a>
### Request

```bash
curl 'https://domain.com/api/tracker/clicks.json?id={token}' \
  --data-urlencode 'from=2026-08-01' \
  --data-urlencode 'to=2026-08-31' \
  --data-urlencode 'show=100'
```

<a id="clicks-response"></a>
### Response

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
      "time": 1786184601,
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
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `data` | Array of clicks, the fields are described below. |
| `page` | Page number. |
| `show` | Number of clicks per page, `-1` if pagination is off. |
| `total` | Total number of clicks that match the request. Without pagination, the number of clicks in the response. |

Inside `data`, each click is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric click ID. |
| `user` | ID of the user who owns the click. |
| `time` | Time of the click as a Unix timestamp. |
| `click` | Click ID. |
| `flow` | Flow character code. |
| `offer` | Offer ID, always `0` in the tracker. |
| `way` | Numeric way ID. |
| `site` | Numeric site ID. |
| `sitenext` | Numeric ID of the second step site, or `0`. |
| `siteurl` | Site URL. |
| `filter` | [Filter result](#filters). |
| `unique` | `true` if the click is unique, `false` if it is a repeat. |
| `next` | `true` if the visitor went on to the second step, `false` if not. |
| `price` | Click price. |
| `currency` | Currency of the click price, `usd` by default. |
| `ip` | Click IP address. |
| `geo` | Two-letter ISO code of the click country. |
| `mobile` | `true` if the click came from a mobile device, `false` if from a desktop. |
| `os` | [Operating system](#os) ID. |
| `browser` | [Browser](#browsers) ID. |
| `ua` | Browser User-Agent. |
| `adid` | Ad click ID (`fbclid`, `gclid`, `adclid`, `clid`, `adid` and others). |
| `data1` | Custom data 1. |
| `data2` | Custom data 2. |
| `data3` | Custom data 3. |
| `data4` | Custom data 4. |
| `data5` | Custom data 5. |
| `utm_source` | Value of the UTM Source tag. |
| `utm_campaign` | Value of the UTM Campaign tag. |
| `utm_content` | Value of the UTM Content tag. |
| `utm_term` | Value of the UTM Term tag. |
| `utm_medium` | Value of the UTM Medium tag. |
| `domain` | Domain the click came to. |
| `subid` | Value of the SubID tag. |
| `customer` | Value of the Customer tag. |

<a id="clicks-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-gang` | You called the team address, but you are not in a team. |  |
| `access` | You called the team address, but you are not a team lead. |  |
| `payment-required` | Your subscription has expired. | Renew your subscription. |

<a id="statuses"></a>
## Lead statuses

The lead status as a code and as a number:

| Value | Description |
| --- | --- |
| `new` or `1` | New leads. |
| `hold` or `2` | Leads on hold. |
| `approve` or `3` | Approved leads. |
| `cancel` or `4` | Cancelled leads. |
| `trash` or `5` | Leads in trash. |

Status groups for the `status` parameter in the [leads list](#leads):

| Value | Description |
| --- | --- |
| `valid` | Valid leads (all except trash). |
| `wait` | Waiting leads (new and on hold). |
| `good` | Good leads (on hold and approved). |
| `bad` | Bad leads (cancelled and trash). |

<a id="filters"></a>
## Filter results

| Value | Description |
| --- | --- |
| `0` | Target visits. |
| `1` | Blocked: bot. |
| `2` | Blocked: blacklist. |
| `3` | Blocked: country. |
| `4` | Blocked: language. |
| `5` | Blocked: filter campaign. |
| `6` | Trafficback: the visit did not match any way of the flow. |
| `7` | Blocked: no ad click ID. |

<a id="os"></a>
## Operating systems

| Value | Description |
| --- | --- |
| `0` | Other |
| `1` | Windows |
| `2` | MacOS |
| `3` | Linux |
| `4` | iOS |
| `5` | Android |
| `6` | Windows Mobile |
| `7` | Symbian |
| `8` | BlackBerry |

<a id="browsers"></a>
## Browsers

| Value | Description |
| --- | --- |
| `0` | Other |
| `1` | Chrome |
| `2` | Firefox |
| `3` | MSIE |
| `4` | Safari |
| `5` | Opera |
| `6` | Edge |
| `7` | Facebook |
| `8` | Instagram |
| `9` | Tik-Tok |
| `10` | WebView |
| `11` | Bot |
