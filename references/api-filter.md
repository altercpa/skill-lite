# Filtering API

Filtering functions quickly check visits to your sites and decide whether to show the visitor the target site or the dummy site. The visit check runs on a separate interface built for the shortest response time.

The same page covers the functions for filter campaigns, the visit log and adding entries to blacklists. The lists themselves are created and edited with the [blacklist API](api-blacklist.md).

Replace the values in curly braces in the function addresses, such as `{host}`, `{list}`, `{ip}`, `{uid}` and `{status}`, with your own, without the braces. The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="check"></a>
## Check the visit

**URL**: `https://domain.com/fltr/{user}-{key}-{id}`

**Method**: POST.

Replace `{user}` and `{key}` with the API ID and key from your profile, and `{id}` with the ID of your filter campaign. The "Manual" button of the campaign in your account shows the ready address. The old address `https://domain.com/clo/{user}-{key}-{id}` accepts the same request.

Send a POST request to this address with the visitor's `$_SERVER` fields in the body. A successful response always has `status` set to `ok`, the decision in `action` (`allow` or `deny`) and the address of the site to show in `url`. On failure `status` is `error` and the error code comes in `error`.

The response is always JSON with HTTP status 200; the address has no format extension. The decision is repeated in the `X-Action` response header: `allow` or `deny`, and always `deny` on failure.

Send the body as `x-www-form-urlencoded`. JSON is not supported: a JSON body counts as empty, and a request with an empty body returns the `no-data` error. Parameters in the request URL are not read. We read these `$_SERVER` fields:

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

Request headers can also be passed under their usual names, for example `user-agent` or `accept-language`. The exceptions are `HTTP_CF_CONNECTING_IPV6`, `HTTP_X_HOST` and `HTTP_X_CLIENT_KNOWN_BOT`, which are read under these names only. The visitor IP address is also found only under the names of the list above.

The IP address comes from the first of these fields that holds a public address: `HTTP_CF_CONNECTING_IPV6`, `HTTP_CF_CONNECTING_IP`, `HTTP_CLIENT_IP`, `HTTP_X_REAL_IP`, `HTTP_X_FORWARDED_FOR`. From a list of addresses in `HTTP_X_FORWARDED_FOR` the first public one is taken. If none of these fields holds a public address, `REMOTE_ADDR` is used.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `action` | The **decision** on the visit: `allow` - a target visit, show the target site; `deny` - a suspicious visit, show the dummy site. |
| `result` | The **real result** of the check, whatever the training mode: `allow` or `deny`. In training mode `result` may differ from `action`. |
| `url` | Address of the site to show for this check result. |
| `target` | Target site URL. Returned whatever the check result, if the campaign has one. |
| `dummy` | Dummy site URL. Returned whatever the check result, if the campaign has one. |
| `type` | Which site to show: `black` - the target site, `white` - the dummy site. Always matches `action`: `allow` is `black`, `deny` is `white`. The file from [Download filtering file](#make) reads this field. |
| `ip` | Visitor IP address taken from the request headers, or `false` if it could not be found. |
| `geo` | Visitor country code, two lower-case letters. `zz` - the country is unknown, `false` - the IP address is not in the geo database. |
| `reason` | Check result code, see [check result codes](#reasons) below. `0` - the visit passed all checks. In training mode it is the real result, like `result`. Always `0` for paused and disabled campaigns. |
| `error` | Error code, only when `status` is `error`, see the list below. |

Error codes:

- `access-denied` - no access to the check: the user is banned, the key is wrong or the campaign belongs to someone else.
- `bad-request` - a wrong check address.
- `bad-site` - the campaign is not found.
- `no-data` - the request body is empty.

In `url`, `target` and `dummy` the macros are replaced with values: `{geo}` - the country code in lower case, `{geoup}` - in upper case, `{ip}` - the visitor IP address.

**Request example:**

```bash
curl 'https://domain.com/fltr/123-abcd-45' \
  --data-urlencode 'REMOTE_ADDR=91.203.45.12' \
  --data-urlencode 'HTTP_USER_AGENT=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/118.0.0.0 Safari/537.36' \
  --data-urlencode 'HTTP_ACCEPT_LANGUAGE=ru-RU,ru;q=0.9' \
  --data-urlencode 'REQUEST_URI=/'
```

**Example in PHP:**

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

**Successful response example:**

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

**Error response example:**

```json
{
    "status": "error",
    "error": "access-denied"
}
```

<a id="reasons"></a>
### Check result codes and order of checks

The `reason` field of the response and the `result` field of the [visit log](#log) hold one of these codes:

- `0` - the visit passed all checks and the target site is shown, or the visitor IP address is in the `wl` whitelist.
- `1` - a request for a service file: favicon, source maps (`.js.map`, `.css.map` and others), `manifest.json`, `webmanifest.json`, `service-worker.js`, `apple-touch-icon.png`, `browserconfig.xml`, `crossdomain.xml`, `opensearch.xml`, `ads.txt`, `security.txt`.
- `2` - a wrong device: the device type `mobile`, the operating system `os` or the browser `browser` is not allowed.
- `3` - a blocked country: it is not in `geo` or it is in `nogeo`.
- `4` - the IP address is blacklisted.
- `5` - the IP network is blacklisted.
- `6` - the IPv6 address is blacklisted. A Facebook crawler address with `face:b00c` falls here too, if at least one IPv6 address list applies to the campaign. The `list` field of the log is then `0`.
- `7` - a request header is blacklisted, a header required by a white rule is missing or does not match, or the User-Agent is empty.
- `8` - a bot or a preview: a browser or messenger preview, a translator proxy, a spy service referrer, no IP address, a bot or an unrecognized User-Agent, `HTTP_X_CLIENT_KNOWN_BOT` set to `true` or `1`.
- `9` - a wrong protocol (`proto`).
- `10` - a wrong visitor language (`langs`, `nolangs`, `lang`).
- `11` - one of the first trash visits, or a request for a path that scanners usually probe: `/cgi-bin/`, `/cgi-sys/`, `/.well-known/`, `/well-known/`, `.htaccess`, `nginx.conf`, `robots.txt`, `sitemap.xml`, `humans.txt`, `readme.md`, `changelog.md`, `/.env`, `composer.json`, `package.json`, `babel.config.js`, `webpack.config.js`, `dockerfile`, `docker-compose.yml`, `.gitignore`. Each of the first trash visits lowers the `trash` counter by one; requests for these paths leave it as it is.
- `12` - the URL failed the word lists: no match with `uwl` or a match with `ubl`.
- `13` - no ad network click ID (`adid`).
- `14` - a visit outside the campaign schedule (`wd1`..`wd7`, `fh`, `fm`, `th`, `tm`, `tz`).

The paths of codes `1` and `11` are searched anywhere in `REQUEST_URI`, the query string included, ignoring case.

The checks run in this order, and the first one that fires decides the result:

1. IP whitelist `wl` (`0`).
2. Previews, translators and missing IP (`8`).
3. Invalid and probing paths (`1`, `11`).
4. User-Agent (`7`, `8`).
5. Device, operating system and browser (`2`).
6. Protocol (`9`).
7. Country and language (`3`, `10`).
8. Ad click ID (`13`).
9. URL lists (`12`).
10. IP address and network blacklists (`4`, `5`, `6`).
11. Header rules (`7`).
12. First trash visits (`11`).
13. Schedule (`14`).

Blacklist header rules come in two kinds. A black rule blocks the visit if the header matches the value. A white rule blocks the visit if the header is missing or does not match the value, see [Block IP address or header](#block). White rules all apply together: the visit has to match every one of them.

The campaign mode (`mode`) changes the response like this:

- Pause (`1`): the answer is always `deny`. Disabled (`2`): the answer is always `allow`. Neither mode runs any checks.
- Training (`3`, `4`): all checks run, but `action`, `type` and `url` always point to the dummy site (`3`) or the target site (`4`). The real check result comes in `result` and `reason`.

Checked visits are written to the campaign's [visit log](#log) as the `log` mode sets, see [Campaign setup](#set). The campaign counters (`stats` in [Campaigns list](#list)) grow with each visit by its real check result: `black` for allowed visits, `white` for blocked ones. In pause every visit counts as blocked, in the disabled mode as allowed.

<a id="scopes"></a>
## Workspaces and campaign owners

The functions for campaigns and the visit log work in one of three workspaces, set by the `scope` parameter, see [API interface](api.md). The workspace decides whose campaigns the function sees and changes. These functions are [Campaign setup](#set), [Copy campaign](#clone), [Campaigns list](#list), [Get campaign info](#get), [Delete campaign](#del), [Download filtering file](#make), [Block IP address or header](#block), [Visit log](#log), [Visit statistics](#stats) and [Clear the visit log](#clear).

The visit check and the [postback](#postback) do not use workspaces.

| Workspace | Description |
| --- | --- |
| `scope=user` | Default. Your own campaigns. Available to every active user. |
| `scope=gang` | Alias: `team`. The campaigns of all members of your team, for team leads only. The optional `user` parameter limits the function to one member; if that user is not in your team, the `scope` error is returned. |
| `scope=admin` | Aliases: `sys`, `system`, `all`. Administrators only. Without `gang` and `user` the function works with the campaigns of all users. `user` keeps the campaigns of one user, `gang` those of the members of one team. If both are passed, a campaign must meet both conditions. |

The workspace parameters may come in the query string or in the POST body:

| Field | Description |
| --- | --- |
| `gang` | `admin` workspace only: team ID. |
| `user` | In the `gang` workspace, the ID of a team member; in `admin`, a user ID. In both workspaces it is required to create a campaign with [Campaign setup](#set): the campaign is created for this user. |

Notes:

- If the workspace is not available to you, the `scope` error is returned. This happens when you are not a team lead, have no administrator rights, the `user` is not in your team, or the account is banned or inactive.
- A campaign outside the current workspace is treated as non-existent, for example `no-site` is returned.
- The `api` links, the postback links of [Get campaign info](#get) and the file of [Download filtering file](#make) always carry the API key of the campaign **owner**, not yours. In the team and admin workspaces these are other users' keys, so keep such responses and files private.
- [Clear the visit log](#clear) does not work in the team workspace and returns the `access` error.
- The blacklists attached to campaigns and receiving new entries are managed with the [blacklist API](api-blacklist.md).

<a id="set"></a>
## Campaign setup

**URL**: `https://domain.com/api/filter/set.json?id={token}&domain={host}`

**Method**: GET or POST.

Changes the settings of a filter campaign or creates a new one. If `uid` is passed, the function changes the campaign with this ID. Without `uid`, it looks for a campaign named as in `domain` and, if there is none, creates a new one with the other parameters passed.

Parameters you do not pass keep their values. If both `uid` and `domain` are passed and `domain` differs from the stored name, the campaign is renamed. The campaign is looked up in the [workspace](#scopes) of the request.

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Filter campaign ID (recommended). |
| `domain` | Domain or name of the campaign, preferably unique. The name only serves to find the campaign: the domain of the visit is not compared with it. HTML tags are removed and quotes become HTML entities. A URL is not parsed and is stored whole. |
| `mode` | Campaign mode, see below. |
| `geo` | Countries where the filter works: two-letter ISO codes as an array or a comma-separated string, for example `ru,kz,by`. If the list contains `ww` or `zz`, the whole list is saved empty. |
| `mblack` | Target site mode, see below. |
| `mwhite` | Dummy site mode, see below. |
| `black` | Target site: link or file name. |
| `white` | Dummy site: link or file name. |
| `trash` | Number of trash visits, integer. This many first visits that pass the checks get the dummy site, and each one lowers the value by one. Default: 0. |
| `proto` | IP protocol version, see below. Default: 0. |
| `mobile` | Allowed traffic type, see below. Default: 0. |
| `os` | Allowed operating systems, see below: an array or comma-separated IDs. |
| `browser` | Allowed browsers, see below: an array or comma-separated IDs. |
| `ipmain` | Check only the main IP address of the request against the whitelist and blacklists: 0 or 1. With 0, all public addresses from the IP address fields are checked, see [Check the visit](#check). Default: 1. |
| `lang` | Check that the visitor's language fits the allowed countries: 0 or 1. Default: 1. If `langs` is set, the language is checked against it, otherwise against the languages of the countries in `geo`. The first two letters of each language in `Accept-Language` are compared, and without this header the check fails. |
| `adid` | Check the ad network click ID: 0 or 1. It needs a non-empty parameter in `QUERY_STRING`: `fbclid`, `gclid`, `gbraid`, `wbraid`, `adclid`, `adsclid`, `rb_clickid`, `clid`, `ttclid`, `ttlid`, `twclid`, `msclkid`, `yclid`, `bbg`, `external_id`, `adid`, `unique_id` or `uid`. Default: 0. |
| `list` | IDs of the campaign's blacklists, as an array or comma-separated. Empty by default. Only lists available to the campaign owner are accepted: system, personal and team lists, see [blacklist API](api-blacklist.md). Other IDs are silently dropped. If the list is empty, the campaign uses the active lists marked "Default", see [blacklists](../docs/en/blacklist.md). |
| `langs` | Allowed languages: two-letter ISO codes as an array or comma-separated. Empty by default. |
| `nolangs` | Forbidden languages: two-letter ISO codes as an array or comma-separated. Empty by default. Visitors with such a language are always blocked, even when the `lang` check is off. |
| `nogeo` | Countries from which access is denied: two-letter ISO codes. Use it when the list of allowed countries is empty. If the list contains `ww` or `zz`, the whole list is saved empty. |
| `uwl` | Whitelist of words in the URL: text, one per line. Comma-separated words on one line must all be present in the URL. Words are searched, ignoring case, in the visit address: the protocol by `HTTPS`, the host from `HTTP_X_FORWARDED_HOST`, `HTTP_X_HOST` or `HTTP_HOST`, and `REQUEST_URI`. |
| `ubl` | Blacklist of words in the URL: text in the same format as `uwl`. |
| `wl` | Whitelist of IP addresses and subnets: text, one per line. Write a subnet as `12.34.56.0/24`. An IPv4 mask from 1 to 7 counts as 8, above 31 as a single address. An IPv6 address always becomes a subnet: the mask is limited to 32 to 64 and is 64 if not given. |
| `log` | Visit log mode, see below. Default: 0. |
| `wd1`..`wd7` | Weekdays on which visits are allowed, 0 or 1: `wd1` is Monday, `wd7` is Sunday. Visits on other days are blocked with code `14`. |
| `fh`, `fm` | Start of the daily window: hour (0-23) and minute (0-59). |
| `th`, `tm` | End of the daily window: hour (0-23) and minute (0-59). If the start is later than the end, the window runs past midnight. |
| `tz` | Schedule time zone in the IANA format, for example `Europe/Berlin`. An unknown zone is saved empty, and the server time zone applies. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). In the team and admin workspaces `user` is required to create a campaign: it is the campaign owner. |

The values of `mode`, `mobile`, `proto`, `log`, `mblack` and `mwhite` are not checked against the lists below: any number from 0 to 255 is saved as it is. Values of `fh`, `fm`, `th` and `tm` outside the range are moved to its limit. Only `0`, an empty string and JSON `false` turn the flags `ipmain`, `lang`, `adid` and `wd1`..`wd7` off. Any other value turns a flag on, even the string `false`.

Campaign modes (`mode`):

- `0` - Automatic: filter enabled (default)
- `1` - Pause: always show the dummy site
- `2` - Disabled: always show the target site
- `3` - Training: always show the dummy site
- `4` - Training: always show the target site

Target site (`mblack`) and dummy site (`mwhite`) modes:

- `0` - Redirect by link (302)
- `5` - Redirect and glue domain (301)
- `6` - Redirect via separate page (meta)
- `9` - Redirect via script (JS)
- `1` - Open file with this name
- `2` - Show this link in iframe
- `7` - Show content by link (curl)
- `3` - Show content by link without changes
- `4` - Embed to WordPress
- `8` - Show blank page

IP protocol versions (`proto`):

- `0` - Accept traffic of any protocol (default)
- `1` - Accept only IPv4 traffic
- `2` - Accept only IPv6 traffic

Types of allowed traffic (`mobile`):

- `0` - Any traffic (default)
- `1` - Mobile traffic only
- `2` - Desktop traffic only
- `3` - Mobile traffic: iOS only
- `4` - Mobile traffic: excluding iOS

Allowed operating systems (`os`):

- `5` - Android
- `8` - BlackBerry
- `3` - Linux
- `2` - MacOS
- `7` - Symbian
- `1` - Windows
- `6` - Windows Mobile
- `4` - iOS

Allowed browsers (`browser`):

- `1` - Chrome
- `6` - Edge
- `7` - Facebook
- `2` - Firefox
- `8` - Instagram
- `3` - MSIE
- `5` - Opera
- `4` - Safari (detected on iOS and macOS only)
- `9` - Tik-Tok
- `10` - WebView (detected on iOS and macOS only)

Visit log modes (`log`):

- `0` - Log all visits (default)
- `1` - Log only target visits (allowed)
- `2` - Log only dummy visits (blocked)
- `3` - Do not log visits

Campaign schedule (`wd1`..`wd7`, `fh`, `fm`, `th`, `tm`, `tz`): a visit is allowed only on the selected weekdays and inside the daily window, counted in the `tz` time zone. The window applies if any of its four time values is not zero; if all four are zero, there is no time limit. A visit outside the schedule is blocked with code `14`.

The window includes its limits. With only a start set, the window lasts until midnight, and with only an end set, it begins at midnight. A night window belongs to the day it started on: the hours after midnight into Saturday are allowed by `wd5`, the Friday flag.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `id` | Numeric campaign ID. |
| `api` | Visit check address for this campaign. |

Error codes:

- `scope` - the workspace is not available to you, see [Workspaces](#scopes).
- `no-site` - no campaign with this `uid` in the current workspace.
- `no-domain` - neither the ID nor the domain or name of the campaign is passed.
- `user-required` - a campaign has to be created, but `user` is not passed (team and admin workspaces).
- `limit` - your plan does not allow one more campaign.
- `db` - database error.

**Request example:**

```bash
curl 'https://domain.com/api/filter/set.json?id={token}' \
  -d 'domain=pretty-domain.com' \
  -d 'geo=ru,ua,by' \
  -d 'black=https://my-main-page.com/' \
  -d 'white=http://natribu.org/'
```

**Successful response example:**

```json
{
    "status": "ok",
    "id": 4567,
    "api": "https://domain.com/fltr/123-654b807372f614e64b9-4567"
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-domain"
}
```

<a id="clone"></a>
## Copy campaign

**URL**: `https://domain.com/api/filter/clone.json?id={token}&uid={uid}&domain={host}`

**Method**: GET or POST.

Creates a new filter campaign with the settings of an existing one: the mode, countries, target and dummy sites, blacklists, schedule and the other parameters of [Campaign setup](#set). The visit and lead counters are not copied: the copy starts from zero. The `trash` value is copied as it is now: the trash visits the source campaign has left.

The copy belongs to the owner of the source campaign, even when a team lead or an administrator creates it. The name is not checked for uniqueness. The source campaign is looked up in the [workspace](#scopes) of the request.

Request parameters:

| Field | Description |
| --- | --- |
| `uid`* | Required. ID of the campaign to copy. |
| `domain`* | Required. Name of the new campaign. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `data` | The new campaign in the same form as in [Get campaign info](#get), including its `id` and the `api` link. |

Error codes:

- `scope` - the workspace is not available to you, see [Workspaces](#scopes).
- `no-site` - no campaign with this `uid` in the current workspace, or `uid` is not passed.
- `no-domain` - the name of the new campaign is not passed.
- `limit` - your plan does not allow one more campaign.
- `db` - database error.

**Request example:**

```bash
curl 'https://domain.com/api/filter/clone.json?id={token}&uid=4567&domain=pretty-domain-2.com'
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 4568,
        "user": 123,
        "api": "https://domain.com/fltr/123-654b807372f614e64b9-4568",
        "domain": "pretty-domain-2.com",
        "mode": 0,
        "geo": [ "ru", "ua", "by" ],
        "mblack": 0,
        "black": "https://my-main-page.com/",
        "mwhite": 0,
        "white": "http://natribu.org/",
        ...
        "stats": {
            "click": 0,
            "black": 0,
            "white": 0,
            "leads": 0,
            "approve": 0,
            "cancel": 0,
            "cash": 0,
            "cr": 0,
            "epc": 0,
            "appr": 0
        },
        "postback": {
            "new": "https://domain.com/api/filter/postback.json?id=123-654b807372f614e64b9&uid=4568&status=new",
            "approve": "https://domain.com/api/filter/postback.json?id=123-654b807372f614e64b9&uid=4568&status=approve",
            "paid": "https://domain.com/api/filter/postback.json?id=123-654b807372f614e64b9&uid=4568&status=approve&payout={payout}",
            "cancel": "https://domain.com/api/filter/postback.json?id=123-654b807372f614e64b9&uid=4568&status=cancel"
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-site"
}
```

<a id="list"></a>
## Campaigns list

**URL**: `https://domain.com/api/filter/list.json?id={token}`

**Method**: GET or POST.

Returns filter campaigns. In the team workspace these are the campaigns of all team members, in the admin workspace the campaigns of all users, see [Workspaces](#scopes). There is no paging, and the order of campaigns is not guaranteed. The function has no filters of its own; only the workspace parameters narrow the list:

| Field | Description |
| --- | --- |
| `user` | In the team workspace, only the campaigns of this member. In the admin workspace, only the campaigns of this user. |
| `gang` | Admin workspace only: the campaigns of the members of this team. |

The function returns a list of campaigns with these fields, an empty list is `[]`:

| Field | Description |
| --- | --- |
| `id` | Filter campaign ID. |
| `user` | Campaign owner ID. |
| `api` | Visit check address for this campaign. It contains the API key of the campaign owner. |
| `domain` | Campaign name. |
| `mode` | Campaign mode, see [campaign setup](#set). |
| `stats` | Campaign statistics, fields below. |

Error codes:

- `scope` - the workspace is not available to you, see [Workspaces](#scopes). The error comes as an object with `status` and `error` fields, not as a list.

The statistics fields are the campaign's running totals. For figures from the visit log, use [Visit statistics](#stats).

- `click` - all visits.
- `black` - target visits.
- `white` - blocked visits.
- `leads` - all leads.
- `approve` - approved leads.
- `cancel` - declined leads.
- `cash` - total earnings, rounded to two decimals.
- `cr` - conversion rate of target visits in percent, two decimals.
- `epc` - earnings per target visit, two decimals. The earnings are rounded down to a whole number before the division.
- `appr` - approval rate in percent, two decimals.

The lead and earnings counters are raised by [Send postback to mini-tracker](#postback): `leads` grows with each new lead postback, `approve` and `cancel` with each approval and decline postback.

**Request example:**

```bash
curl 'https://domain.com/api/filter/list.json?id={token}'
```

**Successful response example:**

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
    },
    ...
]
```

**Error response example:**

```json
{
    "status": "error",
    "error": "scope"
}
```

<a id="get"></a>
## Get campaign info

**URL**: `https://domain.com/api/filter/get.json?id={token}&domain={host}`

**Method**: GET or POST.

Returns the data of a filter campaign. The campaign is looked up in the [workspace](#scopes) of the request by `uid` or by the name in `domain`.

`domain` is compared with the campaign name as an exact string; a URL is not parsed. If several campaigns have this name, the one with the highest ID is returned.

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Filter campaign ID (recommended). If it is passed, `domain` is ignored. |
| `domain` | Domain or name of the campaign, preferably unique. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `id` | Filter campaign ID. |
| `user` | Campaign owner ID. |
| `api` | Visit check address for this campaign. It contains the API key of the campaign owner. |
| `domain` | Campaign name. |
| `mode` | Campaign mode, see [campaign setup](#set). |
| `geo` | Countries where the filter works: an array of two-letter ISO codes. |
| `mblack` | Target site mode, see [campaign setup](#set). |
| `black` | Target site: link or file name. |
| `mwhite` | Dummy site mode, see [campaign setup](#set). |
| `white` | Dummy site: link or file name. |
| `trash` | Number of trash visits. |
| `proto` | IP protocol version, see [campaign setup](#set). |
| `mobile` | Allowed traffic type, see [campaign setup](#set). |
| `os` | Allowed operating systems, an array, see [campaign setup](#set). |
| `browser` | Allowed browsers, an array, see [campaign setup](#set). |
| `ipmain` | Check only the main IP address of the request against the whitelist and blacklists. |
| `lang` | Check that the visitor's language fits the allowed countries. |
| `adid` | Check the ad network click ID. |
| `list` | IDs of the campaign's blacklists, an array. |
| `langs` | Allowed languages: an array of two-letter ISO codes. |
| `nolangs` | Forbidden languages: an array of two-letter ISO codes. |
| `nogeo` | Countries from which access is denied: an array of two-letter ISO codes. |
| `uwl` | Whitelist of words in the URL, an array. |
| `ubl` | Blacklist of words in the URL, an array. |
| `wl` | Whitelist of IP addresses, an array. |
| `log` | Visit log mode: `0` - all visits, `1` - target visits only, `2` - dummy visits only, `3` - no logging, see [campaign setup](#set). |
| `wd1`..`wd7` | Weekdays on which visits are allowed, boolean: `wd1` is Monday, `wd7` is Sunday. |
| `fh`, `fm` | Start of the daily window: hour and minute. |
| `th`, `tm` | End of the daily window: hour and minute. |
| `tz` | Schedule time zone in the IANA format. An empty string means the server time zone. |
| `stats` | Campaign statistics, as in [Campaigns list](#list). |
| `postback` | Postback samples for the mini-tracker, see below. |

Error codes:

- `scope` - the workspace is not available to you, see [Workspaces](#scopes).
- `no-site` - the campaign is not found in the current workspace.
- `no-domain` - neither the ID nor the domain or name of the campaign is passed.

Postback samples in `postback`:

- `new` - new lead.
- `approve` - approved lead.
- `paid` - approved lead with the payout in the `{payout}` macro.
- `cancel` - declined lead.

**Request example:**

```bash
curl 'https://domain.com/api/filter/get.json?id={token}&uid=4567'
```

**Successful response example:**

```json
{
    "id": 4567,
    "user": 123,
    "api": "https://domain.com/fltr/123-654b807372f614e64b9-4567",
    "domain": "pretty-domain.com",
    "mode": 0,
    "geo": [ "ru", "ua", "by" ],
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
    "lang": false,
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

**Error response example:**

```json
{
    "status": "error",
    "error": "no-site"
}
```

<a id="del"></a>
## Delete campaign

**URL**: `https://domain.com/api/filter/del.json?id={token}&domain={host}`

**Method**: GET or POST.

Deletes a filter campaign together with its visit log. This cannot be undone.

Pass the campaign ID in `uid` or its domain in `domain`. If several campaigns have this domain, the one with the highest ID is deleted. You can delete only a campaign of the current [workspace](#scopes).

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Campaign ID. The preferred way to name a campaign. |
| `domain` | Campaign domain or name. Keep campaign names unique. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `id` | ID of the deleted campaign. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no access to it, see [Workspaces](#scopes).
- `no-site` - the campaign is not found in the current workspace.
- `no-domain` - neither `uid` nor `domain` is passed.
- `db` - database error.

**Request example:**

```bash
curl 'https://domain.com/api/filter/del.json?id={token}&uid=4567'
```

**Successful response example:**

```json
{
    "status": "ok",
    "id": 4567
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-site"
}
```

<a id="make"></a>
## Download filtering file

**URL**: `https://domain.com/api/filter/make.json?id={token}&domain={host}`

**Method**: GET or POST.

Returns a ready-made `index.php` file for the filter campaign's site. Pass the campaign ID in `uid` or its domain in `domain`; the campaign is looked up in the request's [workspace](#scopes).

The file depends on how the target and dummy sites work (`mblack` and `mwhite`, see [Site working methods](../docs/en/code.md#methods)). Download it again after you change a method. Links and other settings can change without a new file. If the tracker does not answer, though, the file shows the dummy site at the `white` address it had when downloaded, or `home.html` if that was empty.

The file holds the API key of the campaign **owner** in plain text, even when a team lead or an administrator downloads it. Do not publish the file anywhere except the campaign's server.

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Campaign ID. The preferred way to name a campaign. |
| `domain` | Campaign domain or name. Keep campaign names unique. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). |

On success the function returns the `index.php` file, on failure JSON:

| Field | Description |
| --- | --- |
| `status` | Always `error`. |
| `error` | Error code. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no access to it, see [Workspaces](#scopes).
- `no-site` - the campaign is not found in the current workspace.
- `no-domain` - neither `uid` nor `domain` is passed.

**Request example:**

```bash
curl -o index.php 'https://domain.com/api/filter/make.json?id={token}&uid=4567'
```

**File example** (target and dummy sites with the "Redirect by link" method):

```php
<?php
error_reporting( 0 );
$curl = curl_init( "https://domain.com/fltr/123-654b807372f614e64b9-4567" );
curl_setopt( $curl, CURLOPT_POST, true );
curl_setopt( $curl, CURLOPT_POSTFIELDS, http_build_query($_SERVER) );
curl_setopt( $curl, CURLOPT_USERAGENT, "Mozilla/5.0 (Windows NT 6.1; WOW64; rv:135.0) Gecko/20100101 Firefox/135.0" );
curl_setopt( $curl, CURLOPT_RETURNTRANSFER, true );
curl_setopt( $curl, CURLOPT_SSL_VERIFYHOST, 0 );
curl_setopt( $curl, CURLOPT_SSL_VERIFYPEER, 0 );
curl_setopt( $curl, CURLOPT_PROTOCOLS, CURLPROTO_HTTP | CURLPROTO_HTTPS );
curl_setopt( $curl, CURLOPT_REDIR_PROTOCOLS, CURLPROTO_HTTP | CURLPROTO_HTTPS );
curl_setopt( $curl, CURLOPT_ENCODING, "" );
$result = curl_exec( $curl );
curl_close( $curl );
$result = empty($result) ? array( "type" => "white", "url" => 'http://natribu.org/' ) : json_decode( $result, true );
if ( $_GET ) $result["url"] .= ( ( strpos( $result["url"], "?" ) !== false ) ? "&" : "?" ) . http_build_query( $_GET );
header( "Location: ".$result["url"] );
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-site"
}
```

<a id="block"></a>
## Block IP address or header

**URL**: `https://domain.com/api/filter/block.json?id={token}&list={list}&ip={ip}`

**Method**: GET or POST.

Adds one entry to a blacklist: an IP address, a network or a header rule. The kind of entry follows from the kind of list (IP addresses, IP networks, IPv6 addresses or headers), not from the request parameters. Entry fields and IDs are described in [Blacklists](../docs/en/blacklist.md).

Which lists you can change depends on the [workspace](#scopes):

- user workspace - your personal lists;
- team workspace - your team's lists and the personal lists of the member passed in `user`;
- admin workspace - any list, or the lists of the passed `user` or `gang`.

A list you have no access to returns `bad-list`.

The lists themselves are created, configured and cleared with the [blacklist API](api-blacklist.md). Its [Add an entry](api-blacklist.md) function does more: it sets an expiry and updates an existing entry.

An entry added here never expires. An IP address or network already in the list returns `failed`, while a header rule with the same fields is added again. A new IPv4 network can take up to 11 minutes to apply to recently checked addresses.

The function does not check whether a list is locked: an entry is added to a supplier list or a mirror, but it disappears when the list is loaded from its source again.

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. Blacklist ID. |
| `ip` | IP address or network address: IPv4 for IP address and IP network lists, IPv6 for IPv6 address lists. Required for these lists. Private and reserved addresses are rejected with `bad-ip`. |
| `size` | Network size: 8 to 31 for IPv4, 32 to 128 for IPv6. Required for network lists. We recommend 24 for IPv4 and 64 for IPv6. The address is rounded down to the start of the network. |
| `value` | Header value: text or a regular expression, up to 250 characters, UTF-8. Spaces at both ends are trimmed. Required for header lists. |
| `regexp` | 1 - match a regular expression, 0 - search for a substring, case-insensitive. Write the expression with delimiters and modifiers, for example `/^curl\//i`. It is not validated on save, and a broken expression is skipped during filtering. Pass `1` or `0`: any other value, even the string `false`, turns the flag on. |
| `white` | Header lists only: 1 - white rule, 0 - black rule. A white rule blocks a visit if the header does **not** match `value` or is not sent at all. By default the rule is black: it blocks a visit if the header matches. Pass `1` or `0`: any other value, even the string `false`, turns the flag on. |
| `type` | Header ID, 1 to 255, see [Header IDs](api-blacklist.md). Required for header lists. A rule with an unknown ID is saved but never fires. |
| `comment` | Comment on the entry: a number, see [Reason codes](api-blacklist.md) in the blacklist API. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `id` | ID of the added entry. |
| `ip` | IP address list: the address as you passed it. IP network list: the first address of the network as an integer. IPv6 list: the first address of the network as a string. Not returned for header lists. |
| `size` | Network lists only: network size. |
| `value` | Header lists only: header value. |
| `type` | Header lists only: header ID. |
| `regexp` | Header lists only: whether the rule is a regular expression, boolean. |
| `white` | Header lists only: whether the rule is white, boolean. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no access to it, see [Workspaces](#scopes).
- `no-list` - the `list` parameter is not passed or equals 0.
- `bad-list` - the blacklist is not found or not available in the current workspace.
- `bad-ip` - the IP address is invalid, private or reserved.
- `bad-size` - invalid network size.
- `bad-type` - the header ID is not a number from 1 to 255.
- `bad-value` - the header value is empty, longer than 250 characters or not UTF-8.
- `failed` - the entry was not saved, for example because it is already in the list.

**Request example:**

```bash
curl 'https://domain.com/api/filter/block.json?id={token}&list=12&ip=12.34.56.78'
```

**Successful response example:**

```json
{
    "status": "ok",
    "id": 1234567,
    "ip": "12.34.56.78"
}
```

**Request example, header list:**

```bash
curl 'https://domain.com/api/filter/block.json?id={token}&list=13&type=1&value=HeadlessChrome'
```

**Successful response example, header list:**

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

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-list"
}
```

<a id="postback"></a>
## Send postback to mini-tracker

**URL**: `https://domain.com/api/filter/postback.json?id={token}&uid={uid}&status={status}`

**Method**: GET or POST.

Sends a lead to the [built-in mini-tracker](../docs/en/tracker.md): increases the lead counter of the given status (new, approved or rejected) and, for an approved lead, the earnings. There is no deduplication: every call counts again.

The function does not use [workspaces](#scopes), and the `scope` parameter has no effect on it. It works only with the campaigns of the token owner.

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Required. Filter campaign ID. |
| `payout` | Payout for an approved lead. The decimal separator may be a point or a comma. A negative value decreases the earnings. |
| `status` | Required. Lead status, see below. |

Lead statuses:

- **New** - `lead`, `wait`, `process`, `hold`, `new`
- **Approved** - `approve`, `sale`, `approved`, `confirm`, `confirmed`
- **Rejected** - `cancel`, `trash`, `cancelled`, `reject`, `fake`

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `filter` | Filter campaign ID. |

Error codes:

- `no-id` - the campaign ID is not passed.
- `bad-id` - the campaign is not found or belongs to another user.
- `bad-status` - the status is not recognized.

**Request example:**

```bash
curl 'https://domain.com/api/filter/postback.json?id={token}&uid=4567&status=approve&payout=12.5'
```

**Successful response example:**

```json
{
    "status": "ok",
    "filter": 4567
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-status"
}
```

<a id="log"></a>
## Visit log

**URL**: `https://domain.com/api/filter/log.json?id={token}`

**Method**: GET or POST.

Returns one page of the filter campaigns' visit log, newest visits first. A record describes one checked visit: the check result, the blacklist that blocked it, the country, the IP address, the device, the User-Agent, the IP addresses found and the captured request headers. Which visits you see depends on the [workspace](#scopes): your own, your team members' or, for an administrator, all of them.

A visit reaches the log with a delay, not at once. The campaign's log mode (`log`, see [Campaign setup](#set)) sets which visits are written. Visits checked by a flow bound to a campaign are logged but not added to the campaign counters in [Campaigns list](#list). So the number of records can differ from the campaign counters. To delete records, use [Clear the visit log](#clear).

Request parameters:

| Field | Description |
| --- | --- |
| `page` | Page number. Default: 1. |
| `show` | Records per page, up to 1000. Default: 50. |
| `site` | Campaign ID: only its visits. |
| `list` | Blacklist ID: only the visits it blocked. |
| `result` | Check result, see below. |
| `ip` | Visitor IP address, IPv4 or IPv6. An invalid address is ignored. |
| `ua32` | User-Agent: the `ua32` value of a log record. The value `0` is ignored. |
| `geo` | Country, two-letter code. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). |

Values of the `result` filter:

- `-2` - allowed visits only: the target site was shown, result `0`.
- `-1` - blocked visits only, any non-zero result.
- `0`..`14` - exactly this [check result code](#reasons).

An invalid filter value is ignored. The `ip` and `ua32` filters compare 32-bit hashes, so other addresses or User-Agents with the same hash may match too, for example other IPv6 addresses.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Records of the page: an object keyed by record ID, newest first. An empty page is an empty array. Record fields are below. |
| `nav` | Paging: `total` - records matching the filters, `page` - current page, `pages` - number of pages, `show` - page size. A page past the last one returns empty `data`. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no access to it, see [Workspaces](#scopes).

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Record ID. |
| `user` | Campaign owner ID. |
| `site` | Campaign ID. |
| `time` | Visit time, Unix timestamp. |
| `result` | Check result code from 0 to 14, see [check result codes](#reasons). `0` - the target site was shown. |
| `list` | ID of the blacklist that blocked the visit. `0` - no list blocked it. |
| `geo` | Country code, two lowercase letters. `zz` - country unknown. |
| `ip` | Visitor IP address (IPv4 or IPv6). |
| `mobile` | `true` if the User-Agent is mobile. |
| `os` | Operating system ID, see [campaign settings](#set). `0` - unknown. |
| `browser` | Browser ID, see [campaign settings](#set). `0` - unknown, `11` - bot. |
| `ua` | Visitor's User-Agent. |
| `ua32` | 32-bit CRC32 hash of the User-Agent. Pass it to the `ua32` filter. |
| `ips` | Array of IP addresses found in the request headers. |
| `headers` | Captured request headers except User-Agent: an object `{ "header name": "value" }`. A header with no known name is keyed by its numeric ID. |

By default records are kept for 90 days, and the raw visit data (`ua`, `ips`, `headers`) for 30 days. When the raw data expire, the record stays in the log, but `ua` becomes an empty string and `ips` and `headers` empty arrays.

**Request example:**

```bash
curl 'https://domain.com/api/filter/log.json?id={token}&site=4567&result=-1&show=20'
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "8452107": {
            "id": 8452107,
            "user": 123,
            "site": 4567,
            "time": 1791979245,
            "result": 0,
            "list": 0,
            "geo": "ru",
            "ip": "91.203.45.12",
            "mobile": true,
            "os": 5,
            "browser": 1,
            "ua": "Mozilla/5.0 (Linux; Android 13; Pixel 7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/118.0.0.0 Mobile Safari/537.36",
            "ua32": 2903417785,
            "ips": [ "91.203.45.12" ],
            "headers": {
                "Accept-Language": "ru-RU,ru;q=0.9,en-US;q=0.8"
            }
        },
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
            "ips": [ "66.249.66.1" ],
            "headers": []
        }
    },
    "nav": {
        "total": 2,
        "page": 1,
        "pages": 1,
        "show": 50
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

<a id="stats"></a>
## Visit statistics

**URL**: `https://domain.com/api/filter/stats.json?id={token}&item=date`

**Method**: GET or POST.

Returns statistics of checked visits for a period, by day or by campaign: how many visits in total, how many got the target site (`black`) and how many the dummy site (`white`), and how the block reasons split. Only campaigns of the request's [workspace](#scopes) count.

Statistics are built from the [visit log](#log): they count the visits written as the campaign's log mode sets, within the log retention period, 90 days by default. So the numbers can differ from the campaign counters in [Campaigns list](#list). The counters build up over all time and leave out flow checks.

Request parameters:

| Field | Description |
| --- | --- |
| `item`* | Required. Grouping: `date` - a row per calendar day, `site` - a row per campaign. |
| `from` | First day of the period, `YYYY-MM-DD`. A date later than `to` is replaced with `to`. Default: 6 days before `to`, a 7-day period. |
| `to` | Last day of the period, inclusive, `YYYY-MM-DD`. A date after today is replaced with today. Default: today. |
| `site` | Campaign ID: count only its visits. |
| `page` | Page number of the rows. Default: 1. |
| `show` | Rows per page, up to 1000. Default: 50. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). |

The period can be of any length. Days are counted in the time zone given in `dataset.tz`. That is the server's time zone, or yours if the server lets users pick one and you have set it in your profile.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Rows of the page: an object keyed by row ID (`id`). With `item=date` rows run from the newest day to the oldest, with `item=site` alphabetically by campaign name. Days and campaigns with no visits in the period are left out. An empty page is an empty array. Row fields are below. |
| `nav` | Paging, as in [Visit log](#log). `total` - number of rows, that is days or campaigns. |
| `dataset` | Reference data. `results` - labels of the check result codes `0`..`14` in the account language, the position in the list equals the code. `tz` - the time zone the days are counted in. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no access to it, see [Workspaces](#scopes).
- `no-item` - `item` is not passed.
- `bad-item` - `item` is neither `date` nor `site`.
- `bad-from` - `from` is not a date in the `YYYY-MM-DD` format.
- `bad-to` - `to` is not a date in the `YYYY-MM-DD` format.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | With `item=date`: the day as the integer `YYYYMMDD`. With `item=site`: campaign ID. |
| `name` | With `item=date`: the day as `YYYY-MM-DD`. With `item=site`: campaign name, or `ID <id>` if the campaign is not found or not available in the workspace. |
| `user` | With `item=site` only: campaign owner ID. `0` if the campaign is not found. |
| `click` | Total logged visits. |
| `black` | Target visits, result `0`. |
| `black_pct` | Share of target visits in `click`, percent, one decimal place. |
| `white` | Blocked visits, any non-zero result. |
| `white_pct` | Share of blocked visits in `click`, percent, one decimal place. |
| `reason` | Object: the number of visits per check result code from `1` to `14`. Every key is always present, zero for a code with no visits. |
| `reason_pct` | Object with the same keys: the share of each code in `click`, percent, one decimal place. |

**Request example:**

```bash
curl 'https://domain.com/api/filter/stats.json?id={token}&item=date&from=2026-10-13&to=2026-10-14'
```

**Successful response example:**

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
            "reason": { "1": 2, "2": 14, "3": 9, "4": 6, "5": 3, "6": 1, "7": 2, "8": 8, "9": 0, "10": 4, "11": 3, "12": 0, "13": 5, "14": 0 },
            "reason_pct": { "1": 1.1, "2": 7.8, "3": 5, "4": 3.3, "5": 1.7, "6": 0.6, "7": 1.1, "8": 4.4, "9": 0, "10": 2.2, "11": 1.7, "12": 0, "13": 2.8, "14": 0 }
        },
        "20261013": {
            "id": 20261013,
            "name": "2026-10-13",
            "click": 40,
            "black": 31,
            "black_pct": 77.5,
            "white": 9,
            "white_pct": 22.5,
            "reason": { "1": 0, "2": 3, "3": 2, "4": 1, "5": 0, "6": 0, "7": 0, "8": 2, "9": 0, "10": 0, "11": 0, "12": 0, "13": 1, "14": 0 },
            "reason_pct": { "1": 0, "2": 7.5, "3": 5, "4": 2.5, "5": 0, "6": 0, "7": 0, "8": 5, "9": 0, "10": 0, "11": 0, "12": 0, "13": 2.5, "14": 0 }
        }
    },
    "nav": {
        "total": 2,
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

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-item"
}
```

<a id="clear"></a>
## Clear the visit log

**URL**: `https://domain.com/api/filter/clear.json?id={token}&site={site}`

**Method**: GET or POST.

Deletes the [visit log](#log) records that match the filters. The filters are the same as in [Visit log](#log). This cannot be undone. After a clean-up the figures in [Visit log](#log) and [Visit statistics](#stats) go down, while the campaign counters in [Campaigns list](#list) stay. Visits that have not reached the log yet still appear in it after the clean-up. Records are looked up in the request's [workspace](#scopes). In the team workspace the function is not available and returns the `access` error.

> [!WARNING]
> **Important!** Without filters the function deletes the whole log of your workspace: for a user, the visits of all their campaigns; for an administrator without `user` and `gang`, the visits of all users. A zero `site`, `list` or `ua32`, or an empty value of any filter, is not a filter. To clear the log of one campaign, always pass its ID in `site`.

Request parameters:

| Field | Description |
| --- | --- |
| `site` | Campaign ID: delete only its records. |
| `list` | Blacklist ID: delete only the visits it blocked. |
| `result` | Check result: `-2` - allowed visits only, `-1` - blocked visits only, `0`..`14` - exactly this [check result code](#reasons). |
| `ip` | Visitor IP address, IPv4 or IPv6. |
| `ua32` | User-Agent: the `ua32` value of a log record. |
| `geo` | Country, two-letter code. |
| `user`, `gang` | Workspace selection, see [Workspaces](#scopes). |

The `ip` and `ua32` filters compare 32-bit hashes, so records of other addresses or User-Agents with the same hash may be deleted too, for example other IPv6 addresses. Unlike [Visit log](#log), an invalid filter value is not ignored here but returns an error.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Deletion result: `del` - the number of log records deleted. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no access to it, see [Workspaces](#scopes).
- `access` - the function is called in the team workspace.
- `bad-user`, `bad-gang` - in the admin workspace, `user` or `gang` is not a number.
- `bad-site`, `bad-list`, `bad-result`, `bad-ip`, `bad-ua32`, `bad-geo` - invalid value of the filter with that name.
- `db` - database error.

**Request example:**

```bash
curl 'https://domain.com/api/filter/clear.json?id={token}&site=4567&result=-1'
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "del": 57
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-result"
}
```
