# Visit check API

Filtering functions let you check visits to your sites as fast as possible. The visit check has a separate interface built for minimal response time and maximum performance. The other functions work with the [visit log and statistics](../docs/en/visits.md), [blacklists](../docs/en/blacklist.md) and the [mini-tracker](../docs/en/tracker.md). To create and set up filter campaigns, use the [Filter campaigns API](api-campaigns.md).

The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Check a visit](#check) | Check a visit and find out which site to show the visitor |
| [Block IP address or header](#block) | Add an IP address, a subnet or a header to a blacklist |
| [Send postback to mini-tracker](#postback) | Pass a lead to the built-in mini-tracker |
| [Visit log](#log) | View the checked visits |
| [Visit statistics](#stats) | Get visit statistics by day or by campaign |
| [Clear the visit log](#clear) | Delete log records |

<a id="rules"></a>
## Good to know

- A visit appears in the log after a short delay. The campaign's log mode in the `log` field determines which visits are recorded. By default, records are kept for 90 days, and the User-Agent, IP addresses and headers of a visit for 30 days.
- The campaign counters in the `stats` field accumulate over the campaign's whole lifetime. The visit log and statistics are based on log records and include visits checked by a flow linked to the campaign, so their figures may differ from the counters.
- To create and set up blacklists, use the [Blacklists API](api-blacklist.md).

<a id="check"></a>
## /fltr/{user}-{key}-{id} - Check a visit

**Method**: POST

**URL**: `https://domain.com/fltr/{user}-{key}-{id}`

Checks a visit and tells you which site to show the visitor. In the address, replace `{user}` and `{key}` with the API ID and key from your profile, and `{id}` with the ID of your filter campaign. To get the exact URL, click the "Manual" button of the campaign in your account. The old address `https://domain.com/clo/{user}-{key}-{id}` also works.

The response is always JSON with HTTP status 200, even on an error. The `X-Action` response header repeats the required action. On an error, it contains `deny`.

<a id="check-params"></a>
### Parameters

To check a visit, send a POST request with the fields of your `$_SERVER` array in the body. The body must be in `x-www-form-urlencoded` format. JSON and URL parameters are not supported. We analyze these fields of the `$_SERVER` array:

```
HTTP_USER_AGENT, HTTP_ACCEPT, HTTP_ACCEPT_CHARSET, HTTP_ACCEPT_ENCODING,
HTTP_ACCEPT_LANGUAGE, HTTP_AUTHORIZATION, HTTP_CACHE_CONTROL, HTTP_CONNECTION,
HTTP_CONTENT_DISPOSITION, HTTP_DATE, HTTP_EXPECT, HTTP_FROM,
HTTP_HOST, HTTP_IF_MATCH, HTTP_IF_MODIFIED_SINCE, HTTP_IF_NONE_MATCH,
HTTP_IF_RANGE, HTTP_IF_UNMODIFIED_SINCE, HTTP_MAX_FORWARDS, HTTP_PRAGMA,
HTTP_PROXY_AUTHORIZATION, HTTP_RANGE, HTTP_REFERER, HTTP_TE,
HTTP_TRAILER, HTTP_TRANSFER_ENCODING, HTTP_UPGRADE, HTTP_VIA,
HTTP_X_FORWARDED_FOR, REMOTE_ADDR, REMOTE_PORT, REQUEST_METHOD,
REQUEST_URI, QUERY_STRING, HTTP_CF_CONNECTING_IP, HTTP_CLIENT_IP,
HTTP_X_REAL_IP, HTTP_X_PURPOSE, HTTP_X_FB_HTTP_ENGINE, HTTP_CF_CONNECTING_IPV6,
HTTP_X_FRAME_OPTIONS, HTTP_X_WAP_PROFILE, HTTP_PRIORITY, HTTP_SEC_FETCH_MODE,
HTTP_SEC_FETCH_SITE, HTTP_SEC_FETCH_DEST, HTTP_SEC_FETCH_USER, HTTP_SEC_CH_UA,
HTTP_SEC_CH_UA_MOBILE, HTTP_SEC_CH_UA_PLATFORM, HTTP_DNT, HTTP_ORIGIN,
HTTP_UPGRADE_INSECURE_REQUESTS, HTTP_SAVE_DATA, HTTP_X_FORWARDED_HOST, HTTP_X_FORWARDED_PROTO,
REQUEST_SCHEME, HTTPS, HTTP_X_HOST, HTTP_X_CLIENT_KNOWN_BOT
```

<a id="check-request"></a>
### Request

Example of sending the request:

```php
$curl = curl_init( 'https://domain.com/fltr/123-abcd-45' );
curl_setopt( $curl, CURLOPT_POST, true );
curl_setopt( $curl, CURLOPT_POSTFIELDS, http_build_query( $_SERVER ) );
curl_setopt( $curl, CURLOPT_RETURNTRANSFER, true );
$result = curl_exec( $curl );
curl_close( $curl );
$result = $result ? json_decode( $result, true ) : [];
if ( isset( $result['action'] ) && $result['action'] == 'allow' ) {
    include( 'target-index.php' );
} else include( 'dummy-index.php' );
```

<a id="check-response"></a>
### Response

```json
{
  "status": "ok",
  "result": "allow",
  "action": "allow",
  "type": "black",
  "url": "http://black.site/url",
  "ip": "91.203.45.12",
  "geo": "ru",
  "reason": 0,
  "target": "http://black.site/url",
  "dummy": "http://white.site/"
}
```

| Field | Description |
| --- | --- |
| `action` | The **action** to take based on the check: `allow` - the visit is legitimate, show the target site, `deny` - the visit is suspicious, show the dummy site. |
| `result` | The **actual result** of the check, regardless of training mode: `allow` or `deny`. In training mode, `result` may differ from `action`. |
| `type` | The site to show: `black` - the target site, `white` - the dummy site. Always matches `action`. |
| `url` | URL of the site to request. Depends on the check result. |
| `target` | URL of the target site. If there is one, it is always returned, regardless of the check result. |
| `dummy` | URL of the dummy site. If there is one, it is always returned, regardless of the check result. |
| `ip` | Visitor's IP address, or `false` if it could not be determined. |
| `geo` | Two-letter ISO code of the visitor's country. `zz` or `false` if the country could not be determined. |
| `reason` | Code of the actual check result (see [check result codes](#reasons)). Always `0` for a paused or disabled campaign. |

In `url`, `target` and `dummy`, the `{geo}` and `{geoup}` macros are replaced with the country code in lower and upper case, and the `{ip}` macro with the visitor's IP address.

<a id="check-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `access-denied` | Access to the check is denied: the key is wrong, the user is blocked or the campaign is not yours. |
| `bad-request` | The check URL is invalid. |
| `bad-site` | The campaign was not found. |
| `no-data` | The request body is empty. |

<a id="block"></a>
## filter/block - Block IP address or header

**Method**: GET, POST

- User: `https://domain.com/api/filter/block.json?id={token}`
- Team: `https://domain.com/api/filter/block.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/block.json?id={token}&scope=admin`

Adds data to the selected blacklist. Depending on the kind of list, it can block IP addresses and ranges or headers. For the contents of the fields and the IDs they use, see the [blacklist documentation](../docs/en/blacklist.md).

In the user workspace you can use your personal lists, in the team workspace the team's lists. An administrator can use any list. To add an entry to a member's personal list, a team lead passes that member in the `user` field. The entry never expires. A new IPv4 subnet can take up to 11 minutes to start working. To set an expiry time or update an existing entry, use [Add an entry](api-blacklist.md#block).

<a id="block-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Blacklist ID. |
| `ip` | string | — | IP address or subnet address to block. For lists of IP addresses and subnets. |
| `size` | int | — | Size of the subnet to block, 8 to 31 for IPv4 and 32 to 128 for IPv6 (we recommend 24 for IPv4 and 64 for IPv6). For lists of IPv4 subnets and IPv6 addresses. |
| `value` | string | — | Header content to block, up to 250 characters. For header lists. |
| `type` | int | — | Type of the header to block (see [header IDs](api-blacklist.md#headers)). For header lists. |
| `regexp` | bool | — | Match by regular expression instead of by substring. Write the expression with delimiters, for example `/^curl\//i`. |
| `white` | bool | — | Create a whitelist rule: block the visit if the header is missing or does not match the given content. |
| `comment` | int | — | Comment on the blocked entry (see [reason codes](api-blacklist.md#reasons)). |
| `user` | int | — | Team and administrator only: ID of the user whose lists the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose lists the function works with. |

<a id="block-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/block.json?id={token}' \
  --data-urlencode 'list=12' \
  --data-urlencode 'ip=12.34.56.78'
```

List of headers

```bash
curl 'https://domain.com/api/filter/block.json?id={token}' \
  --data-urlencode 'list=13' \
  --data-urlencode 'type=1' \
  --data-urlencode 'value=HeadlessChrome'
```

<a id="block-response"></a>
### Response

```json
{
  "status": "ok",
  "id": 1234567,
  "ip": "12.34.56.78"
}
```

List of headers

```json
{
  "status": "ok",
  "id": 77,
  "value": "HeadlessChrome",
  "type": 1,
  "regexp": false,
  "white": false
}
```

| Field | Description |
| --- | --- |
| `id` | ID of the added entry. |
| `ip` | Blocked IP address or, for subnets, the first address of the subnet: an integer for IPv4, a string for IPv6. Lists of IP addresses and subnets only. |
| `size` | Subnet size. Lists of IPv4 subnets and IPv6 addresses only. |
| `value` | Header content. Header lists only. |
| `type` | Header type. Header lists only. |
| `regexp` | `true` for a regular expression, `false` for a substring search. Header lists only. |
| `white` | `true` for a whitelist rule, `false` for a blacklist rule. Header lists only. |

<a id="block-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-list` | The blacklist ID is missing. |
| `bad-list` | There is no blacklist with this ID, or it is not available to you. |
| `locked` | The entries of this list are updated automatically and cannot be changed manually. |
| `bad-ip` | Invalid IP address. Private and reserved addresses are not accepted. |
| `bad-size` | Invalid subnet size. |
| `bad-value` | Invalid header content to block. |
| `bad-type` | Invalid type of the header to block. |
| `failed` | The entry could not be saved, for example because this IP address is already in the list. |

<a id="postback"></a>
## filter/postback - Send postback to mini-tracker

**Method**: GET, POST

**URL**: `https://domain.com/api/filter/postback.json?id={token}`

Updates the [built-in mini-tracker](../docs/en/tracker.md#mini): increases the counters of new, approved and cancelled leads and adds to the earnings. Events are not deduplicated in any way. The function works only with your own campaigns.

Only postbacks with a status that means a new lead increase the total number of leads. Send a postback both when a lead arrives and when it is approved or cancelled, otherwise the conversion rate and the approval rate will be wrong.

<a id="postback-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | yes | Filter campaign ID. |
| `status` | string | yes | Lead status. |
| `payout` | float | — | Payout for an approved lead. A negative amount reduces the earnings. |

Lead status `status`:

| Value | Description |
| --- | --- |
| `lead`, `wait`, `process`, `hold`, `new` | New |
| `approve`, `sale`, `approved`, `confirm`, `confirmed` | Approved |
| `cancel`, `trash`, `cancelled`, `reject`, `fake` | Cancelled |

<a id="postback-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/postback.json?id={token}' \
  --data-urlencode 'uid=4567' \
  --data-urlencode 'status=approve' \
  --data-urlencode 'payout=12.5'
```

<a id="postback-response"></a>
### Response

```json
{
  "status": "ok",
  "filter": 4567
}
```

| Field | Description |
| --- | --- |
| `filter` | Filter campaign ID. |

<a id="postback-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The filter campaign ID is missing. |
| `bad-id` | Invalid filter campaign ID: the campaign does not exist or is not yours. |
| `bad-status` | The status was not recognized. |

<a id="log"></a>
## filter/log - Visit log

**Method**: GET, POST

- User: `https://domain.com/api/filter/log.json?id={token}`
- Team: `https://domain.com/api/filter/log.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/log.json?id={token}&scope=admin`

Returns the visit log of filter campaigns page by page in the `data` field, newest visits first. Each record describes one checked visit: the check result, the blacklist that was triggered, the country, the IP address, the device and the request headers.

<a id="log-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `site` | int | — | Filter campaign ID. |
| `result` | int | — | Visit check result. |
| `list` | int | — | ID of the blacklist that blocked the visit. |
| `ip` | string | — | Visitor's IP address. |
| `geo` | string | — | Two-letter ISO code of the visitor's country. |
| `ua32` | int | — | User-Agent ID from the `ua32` field of a log record. |
| `page` | int | — | Page number, default `1`. |
| `show` | int | — | Records per page, up to 1000, default `50`. |
| `user` | int | — | Team and administrator only: ID of the user whose campaign visits you need. |
| `gang` | int | — | Administrator only: ID of the team whose campaign visits you need. |

Visit check result `result`:

| Value | Description |
| --- | --- |
| `-2` | Target visits. |
| `-1` | Blocked visits with any code. |
| `0` to `14` | Visits with this [check result code](#reasons). |

<a id="log-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/log.json?id={token}' \
  --data-urlencode 'site=4567' \
  --data-urlencode 'result=-1' \
  --data-urlencode 'show=20'
```

<a id="log-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "8452106": {
      "id": 8452106,
      "user": 123,
      "site": 4567,
      "time": 1791979231,
      "result": 8,
      "list": 0,
      "geo": "us",
      "ip": "66.249.66.1",
      "mobile": false,
      "os": 0,
      "browser": 11,
      "ua": "Googlebot/2.1 (+http://www.google.com/bot.html)",
      "ua32": 1187530224,
      "ips": [
        "66.249.66.1"
      ],
      "headers": {
        "Accept-Language": "en-US,en;q=0.9"
      }
    }
  },
  "nav": {
    "total": 1,
    "page": 1,
    "pages": 1,
    "show": 20
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Log records: an object keyed by record ID. The fields are listed below. |
| `nav` | Pagination: `total` - number of records matching the request, `page` - page number, `pages` - number of pages, `show` - records per page. |

Inside `data`, each visit is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Record ID. |
| `user` | Campaign owner ID. |
| `site` | Filter campaign ID. |
| `time` | Time of the visit as a Unix timestamp. |
| `result` | Check result code from `0` to `14` (see [check result codes](#reasons)). |
| `list` | ID of the blacklist that blocked the visit, or `0`. |
| `geo` | Two-letter ISO code of the visitor's country, `zz` if unknown. |
| `ip` | Visitor's IP address. |
| `mobile` | `true` for a visit from a mobile device, `false` for a desktop. |
| `os` | Operating system ID (see [campaign setup](api-campaigns.md#set-params)), `0` if unknown. |
| `browser` | Browser ID (see [campaign setup](api-campaigns.md#set-params)), `0` if unknown, `11` for a bot. |
| `ua` | Visitor's User-Agent. |
| `ua32` | User-Agent ID for the `ua32` filter. |
| `ips` | Array of IP addresses found in the request headers. |
| `headers` | Request headers except User-Agent: an object keyed by header name. |

Once the storage period of the visit data ends, `ua` becomes an empty string, and `ips` and `headers` become empty arrays.

<a id="log-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `bad-ip` | Invalid IP address. |

<a id="stats"></a>
## filter/stats - Visit statistics

**Method**: GET, POST

- User: `https://domain.com/api/filter/stats.json?id={token}`
- Team: `https://domain.com/api/filter/stats.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/filter/stats.json?id={token}&scope=admin`

Returns statistics on checked visits for the chosen period, by day or by campaign: how many visits were shown the target site, how many the dummy site and why. The statistics are based on the visit log, so they include only recorded visits that are still within the log's storage period.

<a id="stats-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `item` | string | yes | How to group the statistics: `date` - day, `site` - filter campaign. |
| `from` | date | — | Start date of the report as `YYYY-MM-DD`, default 6 days before the end date. |
| `to` | date | — | End date of the report as `YYYY-MM-DD`, default today. |
| `site` | int | — | Filter campaign ID. |
| `page` | int | — | Page number, default `1`. |
| `show` | int | — | Rows per page, up to 1000, default `50`. |
| `user` | int | — | Team and administrator only: ID of the user whose campaign visits to count. |
| `gang` | int | — | Administrator only: ID of the team whose campaign visits to count. |

<a id="stats-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/stats.json?id={token}' \
  --data-urlencode 'item=date' \
  --data-urlencode 'from=2026-10-13' \
  --data-urlencode 'to=2026-10-14'
```

<a id="stats-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "20261014": {
      "id": 20261014,
      "name": "2026-10-14",
      "click": 180,
      "black": 123,
      "black_pct": 68.3,
      "white": 57,
      "white_pct": 31.7,
      "reason": {
        "1": 2,
        "2": 14,
        "3": 9,
        "4": 6,
        "5": 3,
        "6": 1,
        "7": 2,
        "8": 8,
        "9": 0,
        "10": 4,
        "11": 3,
        "12": 0,
        "13": 5,
        "14": 0
      },
      "reason_pct": {
        "1": 1.1,
        "2": 7.8,
        "3": 5,
        "4": 3.3,
        "5": 1.7,
        "6": 0.6,
        "7": 1.1,
        "8": 4.4,
        "9": 0,
        "10": 2.2,
        "11": 1.7,
        "12": 0,
        "13": 2.8,
        "14": 0
      }
    }
  },
  "nav": {
    "total": 1,
    "page": 1,
    "pages": 1,
    "show": 50
  },
  "dataset": {
    "results": [
      "Site shown successfully",
      "Request to invalid path or domain",
      "Traffic from wrong device",
      "Request from blocked country",
      "IP address blacklisted",
      "IP network blacklisted",
      "IPv6 address blacklisted",
      "One of request headers blacklisted",
      "Bot or site preview",
      "Traffic via wrong protocol",
      "Wrong visitor language",
      "First trash visits",
      "URL blacklisted",
      "No AD click ID",
      "Visit outside the campaign timetable"
    ],
    "tz": "Europe/Berlin"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Statistics rows: an object keyed by row ID. Days are sorted from newest to oldest, campaigns alphabetically. The fields are listed below. |
| `nav` | Pagination, the same as in [Visit log](#log-response). |
| `dataset` | Reference data: `results` - names of the check result codes in your profile language, `tz` - the time zone used to count the days. |

Inside `data`, each statistics row is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Row ID: the day as a number in `YYYYMMDD` format, or the filter campaign ID. |
| `name` | Row name: the day as `YYYY-MM-DD`, or the filter campaign name. |
| `user` | Campaign owner ID, only when grouped by campaign. |
| `click` | Total number of visits. |
| `black` | Number of target visits. |
| `black_pct` | Share of target visits, in percent. |
| `white` | Number of blocked visits. |
| `white_pct` | Share of blocked visits, in percent. |
| `reason` | Number of visits for each [check result code](#reasons) from `1` to `14`. |
| `reason_pct` | Share of visits for each check result code, in percent. |

<a id="stats-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-item` | The grouping element is missing. |
| `bad-item` | Invalid grouping element. |
| `bad-from` | Invalid start date of the report. |
| `bad-to` | Invalid end date of the report. |

<a id="clear"></a>
## filter/clear - Clear the visit log

**Method**: GET, POST

- User: `https://domain.com/api/filter/clear.json?id={token}`
- Administrator: `https://domain.com/api/filter/clear.json?id={token}&scope=admin`

Deletes the visit log records that match the conditions you pass. The conditions are the same as in [Visit log](#log). Deleted records cannot be restored. The counters in the campaign list do not change.

> [!WARNING]
> **Important!** Without conditions, the function deletes the entire log. For a user, that means the visits of all their campaigns, and for an administrator, the visits of all users. To clear the log of a single campaign, always pass its ID in `site`.

<a id="clear-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `site` | int | — | Filter campaign ID. |
| `result` | int | — | Visit check result: `-2` - target visits, `-1` - blocked visits, `0` to `14` - visits with this [check result code](#reasons). |
| `list` | int | — | ID of the blacklist that blocked the visit. |
| `ip` | string | — | Visitor's IP address. |
| `geo` | string | — | Two-letter ISO code of the visitor's country. |
| `ua32` | int | — | User-Agent ID from the `ua32` field of a log record. |
| `user` | int | — | Administrator only: ID of the user whose campaign visits to delete. |
| `gang` | int | — | Administrator only: ID of the team whose campaign visits to delete. |

<a id="clear-request"></a>
### Request

```bash
curl 'https://domain.com/api/filter/clear.json?id={token}' \
  --data-urlencode 'site=4567' \
  --data-urlencode 'result=-1'
```

<a id="clear-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "del": 57
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Cleanup result: `del` - number of deleted log records. |

<a id="clear-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `access` | The function was called in the team workspace, but only a user or an administrator can clear the log. |
| `bad-site`, `bad-list`, `bad-result`, `bad-ip`, `bad-ua32`, `bad-geo` | Invalid value of the condition with the same name. |
| `bad-user`, `bad-gang` | Invalid user or team ID. |

<a id="reasons"></a>
## Check result codes

The `reason` field of the [visit check](#check) and the `result` field of the [visit log](#log) contain one of these codes:

| Value | Description |
| --- | --- |
| `0` | The visit passed all checks, or the visitor's IP address is in the campaign's whitelist. |
| `1` | Request for a service file: favicon, source map, manifest and the like. |
| `2` | Wrong device: traffic type, operating system or browser. |
| `3` | Blocked by country. |
| `4` | IP address blacklisted. |
| `5` | IP network blacklisted. |
| `6` | IPv6 address blacklisted. |
| `7` | Request header blacklisted, a whitelist header rule not met, or an empty User-Agent. |
| `8` | Bot or site preview. |
| `9` | Wrong IP protocol version. |
| `10` | Wrong visitor language. |
| `11` | One of the first trash visits, or a request for a path that scanners usually request. |
| `12` | The URL failed the whitelist or blacklist of words. |
| `13` | No ad network click ID. |
| `14` | Visit outside the campaign schedule. |

The first check that is triggered determines the result. In the training modes, all checks run in full, but the visitor always sees the same site. In a paused or disabled campaign, no checks run.
