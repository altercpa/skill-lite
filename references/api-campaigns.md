# Filter campaigns API

Filter campaign functions create and set up campaigns, return their data and provide a ready-made filtering file for a site. The visit check and the visit log are described in the [Visit check API](api-filter.md).

The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Campaign setup](#set) | Create a campaign or change its settings |
| [Copy a campaign](#clone) | Create a campaign with the settings of an existing one |
| [Campaign list](#list) | Get all campaigns with their counters |
| [Get a campaign](#get) | Get the settings of one campaign |
| [Delete a campaign](#del) | Delete a campaign |
| [Download the filtering file](#make) | Download a ready-made `index.php` for a site |

<a id="rules"></a>
## Good to know

- You can specify a campaign by its ID in the `uid` field or by its name in the `domain` field. We recommend the ID: names are compared as exact strings, and if several campaigns share a name, the function picks the one with the highest ID.
- A campaign outside the workspace the function is called in is treated as non-existent: the function returns the `no-site` error.
- The links in the `api` field, the postback samples and the filtering file always contain the API key of the campaign **owner**, not yours. Do not share such responses and files with anyone else.

<a id="set"></a>
## filter/set - Campaign setup

**Method**: GET, POST

- User: `https://domain.com/api/filter/set.json?id={token}`
- Team: `https://domain.com/api/filter/set.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/set.json?id={token}&scope=admin`

Changes the parameters of a filter campaign or creates a new one. If you pass the campaign ID in the `uid` field, the function changes the existing campaign with this ID. If you pass only the campaign domain in the `domain` field, the function looks for a campaign with this domain and creates a new one if there is none.

When you change a campaign, parameters you do not pass keep their values. A domain passed together with the ID becomes the new name of the campaign.

<a id="set-params"></a>
### Parameters

**Campaign and sites**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Filter campaign ID (recommended). |
| `domain` | string | — | Domain or name of the filter campaign (use unique names). |
| `mode` | int | — | Work mode of the campaign, default `0`. |
| `black` | string | — | Target site: a URL or a file name. |
| `mblack` | int | — | Work mode of the target site, default `0`. |
| `white` | string | — | Dummy site: a URL or a file name. |
| `mwhite` | int | — | Work mode of the dummy site, default `0`. |

Work mode of the campaign `mode`:

| Value | Description |
| --- | --- |
| `0` | Automated: filter is enabled (default) |
| `1` | Paused: always show dummy site |
| `2` | Disabled: always show target site |
| `3` | Training: always show dummy site |
| `4` | Training: always show target site |

Work mode of the target site `mblack` and of the dummy site `mwhite`, see [Site working methods](../docs/en/code.md#methods):

| Value | Description |
| --- | --- |
| `0` | Redirect by this URL (302) |
| `5` | Redirect and glue domain (301) |
| `6` | Redirect via separate page (meta) |
| `9` | Redirect via script (JS) |
| `1` | Open file with this name |
| `2` | Show this URL in iframe |
| `7` | Show the contents by URL (curl) |
| `3` | Show the contents by URL without changes |
| `4` | Connect to WordPress |
| `8` | Show blank page |

**Traffic filters**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `geo` | list | — | Two-letter ISO codes of the countries where the filter works. Pass an array or a comma-separated string, for example `ru,kz,by` |
| `nogeo` | list | — | Two-letter ISO codes of the blocked countries. Use this when the list of allowed countries is empty. |
| `lang` | bool | — | Check the visitor's language against the list of allowed countries, default `1`. |
| `langs` | list | — | Two-letter ISO codes of the allowed languages, an array or a comma-separated list, empty by default. Takes effect only when the `lang` check is on. |
| `nolangs` | list | — | Two-letter ISO codes of the forbidden languages, an array or a comma-separated list, empty by default. Takes effect even when the `lang` check is off. |
| `proto` | int | — | IP protocol version, default `0`. |
| `mobile` | int | — | Type of allowed traffic, default `0`. |
| `os` | list | — | Allowed operating systems, an array or a comma-separated list of IDs. |
| `browser` | list | — | Allowed browsers, an array or a comma-separated list of IDs. |
| `adid` | bool | — | Check the ad network click ID, such as `fbclid`, `gclid` or `ttclid`, default `0`. |
| `trash` | int | — | Number of trash visits, default `0`. The first visits that pass all checks, up to this number, see the dummy site. |

IP protocol version `proto`:

| Value | Description |
| --- | --- |
| `0` | Receive traffic from any protocol (default) |
| `1` | Receive IPv4 traffic only |
| `2` | Receive IPv6 traffic only |

Type of allowed traffic `mobile`:

| Value | Description |
| --- | --- |
| `0` | Any traffic (default) |
| `1` | Mobile only |
| `2` | Desktop only |
| `3` | Mobile: only iOS |
| `4` | Mobile: except iOS |

Allowed operating systems `os`:

| Value | Description |
| --- | --- |
| `5` | Android |
| `8` | BlackBerry |
| `3` | Linux |
| `2` | MacOS |
| `7` | Symbian |
| `1` | Windows |
| `6` | Windows Mobile |
| `4` | iOS |

Allowed browsers `browser`:

| Value | Description |
| --- | --- |
| `1` | Chrome |
| `6` | Edge |
| `7` | Facebook |
| `2` | Firefox |
| `8` | Instagram |
| `3` | MSIE |
| `5` | Opera |
| `4` | Safari (detected on iOS and macOS only) |
| `9` | Tik-Tok |
| `10` | WebView (detected on iOS and macOS only) |

**Blacklists and whitelists**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | list | — | Blacklists of the campaign, an array or a comma-separated list of IDs, empty by default. With an empty list, the campaign uses the active lists marked "Default". |
| `ipmain` | bool | — | Check only the main IP address of the request against the blacklist, default `1`. |
| `wl` | string | — | IP address whitelist: text with one IP address or subnet per line. |
| `uwl` | string | — | Whitelist of words in the URL: text with one entry per line. If a line lists several words separated by commas, the URL must contain all of them. |
| `ubl` | string | — | Blacklist of words in the URL, in the same format as the whitelist `uwl`. |

**Log and schedule**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `log` | int | — | Visit log mode, default `0`. |
| `wd1` … `wd7` | bool | — | Accept visits on this day of the week, from Monday `wd1` to Sunday `wd7`, default `1`. |
| `fh`, `fm` | int | — | Hour (0 to 23) and minute (0 to 59) when the daily window starts. |
| `th`, `tm` | int | — | Hour (0 to 23) and minute (0 to 59) when the daily window ends. |
| `tz` | string | — | Time zone of the schedule, for example `Europe/Berlin`. The server's time zone is used by default. |

Visit log mode `log`:

| Value | Description |
| --- | --- |
| `0` | Log all visits (default) |
| `1` | Log only target visits |
| `2` | Log only dummy visits |
| `3` | Do not log visits |

The schedule lets visits through only on the selected days of the week and within the daily window. If all four time values are zero, the campaign runs around the clock. If the window starts later than it ends, it runs past midnight.

**Workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Team and administrator only: ID of the user whose campaigns the function works with. Required when you create a campaign: it will belong to this user. |
| `gang` | int | — | Administrator only: ID of the team whose members' campaigns the function works with. |

<a id="set-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/set.json?id={token}' \
  --data-urlencode 'domain=pretty-domain.com' \
  --data-urlencode 'geo=ru,kz,by' \
  --data-urlencode 'black=https://my-main-page.com/' \
  --data-urlencode 'white=http://natribu.org/'
```

<a id="set-response"></a>
### Response

```json
{
  "status": "ok",
  "id": 4567,
  "api": "https://domain.com/fltr/123-654b807372f614e64b9-4567"
}
```

| Field | Description |
| --- | --- |
| `id` | Numeric campaign ID. |
| `api` | Link to the API function that checks visits for this campaign. |

<a id="set-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-site` | There is no campaign with this ID. |  |
| `no-domain` | The campaign domain or name is missing. |  |
| `user-required` | The owner of the new campaign is missing. | Pass their ID in the `user` field. |
| `limit` | Your plan does not allow another campaign. |  |

<a id="clone"></a>
## filter/clone - Copy a campaign

**Method**: GET, POST

- User: `https://domain.com/api/filter/clone.json?id={token}`
- Team: `https://domain.com/api/filter/clone.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/clone.json?id={token}&scope=admin`

Creates a new filter campaign with all the settings of an existing one. The visit and lead counters are not copied: in the new campaign they start from zero. The new campaign belongs to the owner of the original, even if a team lead or an administrator copies it.

<a id="clone-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | yes | ID of the filter campaign to copy. |
| `domain` | string | yes | Domain or name of the new campaign (use unique names). |
| `user` | int | — | Team and administrator only: ID of the user whose campaigns the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose members' campaigns the function works with. |

<a id="clone-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/clone.json?id={token}' \
  --data-urlencode 'uid=4567' \
  --data-urlencode 'domain=pretty-domain-2.com'
```

<a id="clone-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 4568,
    "user": 123,
    "api": "https://domain.com/fltr/123-654b807372f614e64b9-4568",
    "domain": "pretty-domain-2.com",
    "mode": 0
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Data of the new campaign. The fields are the same as in [Get a campaign](#get-response). |

<a id="clone-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-site` | There is no campaign with this ID. |
| `no-domain` | The domain or name of the new campaign is missing. |
| `limit` | Your plan does not allow another campaign. |

<a id="list"></a>
## filter/list - Campaign list

**Method**: GET, POST

- User: `https://domain.com/api/filter/list.json?id={token}`
- Team: `https://domain.com/api/filter/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/list.json?id={token}&scope=admin`

Returns the list of campaigns created in the traffic filtering section. You get the whole list at once, without pagination.

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Team and administrator only: ID of the user whose campaigns you need. |
| `gang` | int | — | Administrator only: ID of the team whose members' campaigns to get. |

<a id="list-response"></a>
### Response

On success, the function returns the list of campaigns without the `status` field.

```json
[
  {
    "id": 4567,
    "user": 123,
    "api": "https://domain.com/fltr/123-654b807372f614e64b9-4567",
    "domain": "pretty-domain.com",
    "mode": 0,
    "stats": {
      "click": 180,
      "black": 123,
      "white": 57,
      "leads": 11,
      "approve": 6,
      "cancel": 1,
      "cash": 387.44,
      "cr": 8.94,
      "epc": 3.15,
      "appr": 54.55
    }
  }
]
```

| Field | Description |
| --- | --- |
| `id` | Filter campaign ID. |
| `user` | Campaign owner ID. |
| `api` | API link for checking visits for this campaign. |
| `domain` | Filter campaign name. |
| `mode` | Work mode of the campaign (see [campaign setup](#set-params)). |
| `stats` | Filter campaign statistics, the fields are listed below. |

Inside `stats`, the statistics are presented as an object with these fields:

| Field | Description |
| --- | --- |
| `click` | Total number of visits. |
| `black` | Number of target visits. |
| `white` | Number of blocked visits. |
| `leads` | Total number of leads. |
| `approve` | Number of approved leads. |
| `cancel` | Number of cancelled leads. |
| `cash` | Total earnings. |
| `cr` | Conversion rate of target visits, in percent. |
| `epc` | Earnings per target visit. |
| `appr` | Approval rate, in percent. |

The [Send postback to mini-tracker](api-filter.md#postback) function increases the lead counters and the earnings.

<a id="get"></a>
## filter/get - Get a campaign

**Method**: GET, POST

- User: `https://domain.com/api/filter/get.json?id={token}`
- Team: `https://domain.com/api/filter/get.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/get.json?id={token}&scope=admin`

Returns the data of a filter campaign. If you pass the campaign ID in the `uid` field, the function uses the campaign with this ID. If you pass the campaign domain in the `domain` field, the function looks for a campaign with this domain.

<a id="get-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Filter campaign ID (recommended). |
| `domain` | string | — | Domain or name of the filter campaign (use unique names). |
| `user` | int | — | Team and administrator only: ID of the user whose campaigns the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose members' campaigns the function works with. |

<a id="get-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/get.json?id={token}' \
  --data-urlencode 'uid=4567'
```

<a id="get-response"></a>
### Response

On success, the function returns the campaign data without the `status` field.

```json
{
  "id": 4567,
  "user": 123,
  "api": "https://domain.com/fltr/123-654b807372f614e64b9-4567",
  "domain": "pretty-domain.com",
  "mode": 0,
  "geo": [
    "ru",
    "kz",
    "by"
  ],
  "mblack": 0,
  "black": "https://my-main-page.com/",
  "mwhite": 0,
  "white": "http://natribu.org/",
  "trash": 0,
  "proto": 0,
  "mobile": 0,
  "os": [],
  "browser": [],
  "log": 0,
  "ipmain": true,
  "lang": true,
  "adid": false,
  "wd1": true,
  "wd2": true,
  "wd3": true,
  "wd4": true,
  "wd5": true,
  "wd6": true,
  "wd7": true,
  "fh": 0,
  "fm": 0,
  "th": 0,
  "tm": 0,
  "tz": "",
  "list": [],
  "langs": [],
  "nolangs": [],
  "nogeo": [],
  "uwl": [],
  "ubl": [],
  "wl": [],
  "stats": {
    "click": 180,
    "black": 123,
    "white": 57,
    "leads": 11,
    "approve": 6,
    "cancel": 1,
    "cash": 387.44,
    "cr": 8.94,
    "epc": 3.15,
    "appr": 54.55
  },
  "postback": {
    "new": "https://domain.com/api/filter/postback.json?id=123-654b807372f614e64b9&uid=4567&status=new",
    "approve": "https://domain.com/api/filter/postback.json?id=123-654b807372f614e64b9&uid=4567&status=approve",
    "paid": "https://domain.com/api/filter/postback.json?id=123-654b807372f614e64b9&uid=4567&status=approve&payout={payout}",
    "cancel": "https://domain.com/api/filter/postback.json?id=123-654b807372f614e64b9&uid=4567&status=cancel"
  }
}
```

| Field | Description |
| --- | --- |
| `id` | Filter campaign ID. |
| `user` | Campaign owner ID. |
| `api` | API link for checking visits for this campaign. |
| `domain` | Filter campaign name. |
| `mode` | Work mode of the campaign (see [campaign setup](#set-params)). |
| `geo` | Two-letter ISO codes of the countries where the filter works (array). |
| `mblack` | Work mode of the target site (see [campaign setup](#set-params)). |
| `black` | Target site: a URL or a file name. |
| `mwhite` | Work mode of the dummy site (see [campaign setup](#set-params)). |
| `white` | Dummy site: a URL or a file name. |
| `trash` | Number of trash visits still to be shown. |
| `proto` | IP protocol version (see [campaign setup](#set-params)). |
| `mobile` | Type of allowed traffic (see [campaign setup](#set-params)). |
| `os` | Allowed operating systems (array, see [campaign setup](#set-params)). |
| `browser` | Allowed browsers (array, see [campaign setup](#set-params)). |
| `log` | Visit log mode (see [campaign setup](#set-params)). |
| `ipmain` | Check only the main IP address of the request against the blacklist. |
| `lang` | Check the visitor's language against the list of allowed countries. |
| `adid` | Check the ad network click ID. |
| `wd1` … `wd7` | Accept visits on this day of the week, from Monday `wd1` to Sunday `wd7`. |
| `fh`, `fm` | Hour and minute when the daily window starts. |
| `th`, `tm` | Hour and minute when the daily window ends. |
| `tz` | Time zone of the schedule. An empty string means the server's time zone. |
| `list` | Blacklists of the campaign (array). |
| `langs` | Two-letter ISO codes of the allowed languages (array). |
| `nolangs` | Two-letter ISO codes of the forbidden languages (array). |
| `nogeo` | Two-letter ISO codes of the blocked countries (array). |
| `uwl` | Whitelist of words in the URL (array). |
| `ubl` | Blacklist of words in the URL (array). |
| `wl` | IP address whitelist (array). |
| `stats` | Filter campaign statistics. The same as in [Campaign list](#list-response). |
| `postback` | Postback samples for the mini-tracker, the fields are listed below. |

Inside `postback`, the postback samples are presented as an object with these fields:

| Field | Description |
| --- | --- |
| `new` | New lead. |
| `approve` | Approved lead. |
| `paid` | Approved lead, with the price in the `{payout}` macro. |
| `cancel` | Cancelled lead. |

<a id="get-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-site` | There is no campaign with this ID or domain. |
| `no-domain` | The campaign domain or name is missing. |

<a id="del"></a>
## filter/del - Delete a campaign

**Method**: GET, POST

- User: `https://domain.com/api/filter/del.json?id={token}`
- Team: `https://domain.com/api/filter/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/del.json?id={token}&scope=admin`

Deletes a filter campaign together with its visit log. If you pass the campaign ID in the `uid` field, the function deletes the campaign with this ID. If you pass the campaign domain in the `domain` field, the function looks for a campaign with this domain. A deleted campaign and its log cannot be restored.

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Filter campaign ID (recommended). |
| `domain` | string | — | Domain or name of the filter campaign (use unique names). |
| `user` | int | — | Team and administrator only: ID of the user whose campaigns the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose members' campaigns the function works with. |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/del.json?id={token}' \
  --data-urlencode 'uid=4567'
```

<a id="del-response"></a>
### Response

```json
{
  "status": "ok",
  "id": 4567
}
```

| Field | Description |
| --- | --- |
| `id` | Numeric ID of the deleted campaign. |

<a id="del-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-site` | There is no campaign with this ID or domain. |
| `no-domain` | The campaign domain or name is missing. |

<a id="make"></a>
## filter/make - Download the filtering file

**Method**: GET, POST

- User: `https://domain.com/api/filter/make.json?id={token}`
- Team: `https://domain.com/api/filter/make.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/make.json?id={token}&scope=admin`

Downloads a ready-made file for a filter campaign. If you pass the campaign ID in the `uid` field, the function uses the campaign with this ID. If you pass the campaign domain in the `domain` field, the function looks for a campaign with this domain. The function returns the `index.php` file.

The file depends on the [working methods](../docs/en/code.md#methods) of the target and dummy sites: if you change a method, download the file again. You can change the links and other campaign settings without downloading a new file.

> [!WARNING]
> **Important!** The file contains the campaign owner's API key in plain text, even if a team lead or an administrator downloaded it. Place the file only on the server of the campaign site.

<a id="make-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Filter campaign ID (recommended). |
| `domain` | string | — | Domain or name of the filter campaign (use unique names). |
| `user` | int | — | Team and administrator only: ID of the user whose campaigns the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose members' campaigns the function works with. |

<a id="make-request"></a>
### Request

```bash
curl -o index.php 'https://domain.com/api/filter/make.json?id={token}' \
  --data-urlencode 'uid=4567'
```

<a id="make-response"></a>
### Response

The function returns the `index.php` file on success, or an object with an error code on failure. If the tracker does not respond, the file shows the dummy site that was set in the campaign when the file was downloaded.

<a id="make-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-site` | There is no campaign with this ID or domain. |
| `no-domain` | The campaign domain or name is missing. |
