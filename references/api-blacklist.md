# Blacklists API

The blacklists API lets you manage what the traffic filter blocks: IPv4 addresses, IPv4 networks, IPv6 networks and request-header rules. Every visit that goes through a filter campaign or the tracker's flow filter is checked against them. The token, request format, errors and workspaces are described in [API interface](api.md).

Each list holds entries of one kind: single IPv4 addresses, IPv4 networks, IPv6 networks or header rules, see [List kinds](#kinds). The kind is chosen when the list is created and cannot be changed later. In the web interface the same lists are under "My filters", "Team filters" and, for administrators, "Traffic filters"; the [Blacklists](../docs/en/blacklist.md) user guide explains what the entry fields mean.

<a id="requests"></a>
## Requests and responses

Function address: `https://domain.com/api/blacklist/{function}.json?id={token}`. Parameters can be passed in the query string and in the POST body, as a form or as JSON; if a parameter is in both, the body value wins. Entry, list and campaign IDs are plain integers. An empty result comes back as an empty array `[]`.

Special cases: the `import` function accepts only `multipart/form-data`, and `export` returns a CSV file instead of JSON. When [Edit a list](#edit) rejects the mirror settings, the response also has a `message` field with an explanation in the interface language. Errors come with HTTP status 400, and the `db` error with 500. All error codes are collected in [Errors](#errors), and the numeric limits in [Limits](#limits).

| Function | What it does |
| --- | --- |
| [avail](#avail) | Lists that can be attached to a filter campaign. |
| [list](#list) | Blacklists of the current workspace. |
| [show](#show) | Entries of one list. |
| [add](#add) | Create a list. |
| [edit](#edit) | Change the settings of a list. |
| [del](#del) | Delete a list. |
| [block](#block) | Add an entry. |
| [remove](#remove) | Remove an entry. |
| [change](#change) | Change an entry. |
| [clean](#clean) | Remove all entries of a list. |
| [import](#import) | Import entries from a CSV file. |
| [export](#export) | Export entries to a CSV file. |

<a id="filtering"></a>
## How lists are used in filtering

- A filter campaign checks visits against the lists in its `list` field, see [Traffic Filtering](api-filter.md). If nothing is selected there, it uses all active default lists: the system ones, the owner's own lists and the lists of the owner's team. The tracker's flow filter uses only the default lists of the kinds IP addresses, IP networks and IPv6 addresses, never the header lists.
- An inactive list cannot be selected in a campaign and does not work as a default list either. A list already selected in a campaign, however, keeps checking visits after you turn it off. Remove it from the `list` field, see [Campaign setup](api-filter.md#set).
- White header rules all apply together: the visit has to match every one of them. For "either of two", write one regular expression, for example `/iphone|android/i`.
- New entries take effect immediately. The exception is IP network lists: an added network may start blocking, and a removed one may stop, up to 666 seconds later, about 11 minutes. This happens when the filter has recently checked an address from the same /24 block.
- A single address or header rule can also be added with the simpler [Block IP or header](api-filter.md) function. The functions on this page give full control over the lists.

<a id="scopes"></a>
## Workspaces and list owners

The `scope` parameter selects one of three workspaces, see [API interface](api.md). The workspace defines which lists a function sees and where it creates new ones.

| Workspace | Description |
| --- | --- |
| `scope=user` | Default. Your personal lists, the "My filters" section. Available to every active user. New lists are created as your personal lists, active and not default. |
| `scope=gang` | Alias: `team`. Shared lists of your team, the "Team filters" section. Available to team leads only, even if the web interface opens the team lists to all members. The optional `user` parameter must be a member of your team, otherwise the `scope` error is returned; only [Available lists](#avail) uses it. New lists are created as team lists, active and not default. |
| `scope=admin` | Administrators only. Without `gang` and `user` the function works with global lists, the "Traffic filters" section: these are system lists, including the automatically updated supplier lists. With `gang` it works with that team's lists, with `user` with that user's personal lists; if both are passed, the team wins. New lists are created in the same workspace. |

Parameters that narrow the workspace:

| Field | Description |
| --- | --- |
| `gang` | `admin` workspace only: team ID. A non-numeric value returns `bad-gang`; [Available lists](#avail) and [Create a list](#add) also check that the team exists. |
| `user` | Admin workspace: user ID. A non-numeric value returns `bad-user`; [Available lists](#avail) and [Create a list](#add) also check that the user exists. Team workspace: see above. |

Notes:

- A regular user cannot read or change global (system) lists through [List of blacklists](#list), [List entries](#show) and [Edit a list](#edit). They see such lists only in [Available lists](#avail), without the right to change them.
- A list created in the admin workspace without `gang` and `user` is a **global list**. Unlike personal and team lists, it is created **inactive** and **not default**. Activate it in [Edit a list](#edit) (`status=1`), otherwise campaigns do not offer it.
- Functions that take the `list` parameter accept only lists of the selected workspace: a list of another owner gets the `bad-list` error. The exception is the admin workspace without `gang` and `user`: a list of any owner is accepted there.

<a id="values"></a>
## Reference values

These values appear in several functions on this page.

<a id="kinds"></a>
### List kinds

The list kind is passed in the `type` parameter of [Create a list](#add) and [List of blacklists](#list), and returned in the `type` field of a list object:

- `1` - IP addresses: single IPv4 addresses.
- `2` - IP networks: IPv4 networks with a prefix length of 8 to 31.
- `3` - IPv6 addresses: IPv6 networks with a prefix length of 32 to 128; a single address is a network with prefix 128.
- `4` - Headers: rules for the values of request headers.

> [!WARNING]
> **Important!** The `type` parameter means different things in different functions. In [Create a list](#add) and [List of blacklists](#list) it is the **list kind**, 1 to 4. In [List entries](#show), [Add an entry](#block) and [Change an entry](#change) it is the **header ID** of a header-list entry, see [Header IDs](#headers).

<a id="reasons"></a>
### Reason codes

The `comment` field of an entry is the reason for blocking, a number from 0 to 255. The interface names the codes as follows:

- `1` - Public list
- `2` - Suspicious
- `3` - Corporate
- `4` - Different User-Agent
- `5` - GEO error
- `6` - Header error
- `7` - Multiple errors
- `8` - Bad request
- `9` - Bot

`0` means no reason is given. The `show` function returns the names in the interface language in `dataset.comments`.

<a id="headers"></a>
### Header IDs

In a header-list entry, the `type` field is the ID of the request header being checked:

- `1` - User-Agent
- `2` - Accept
- `3` - Accept-Charset
- `4` - Accept-Encoding
- `5` - Accept-Language
- `6` - Authorization
- `7` - Cache-Control
- `8` - Connection
- `9` - Content-Disposition
- `10` - Date
- `11` - Expect
- `12` - From
- `13` - Host
- `14` - If-Match
- `15` - If-Modified-Since
- `16` - If-None-Match
- `17` - If-Range
- `18` - If-Unmodified-Since
- `19` - Max-Forwards
- `20` - Pragma
- `21` - Proxy-Authorization
- `22` - Range
- `23` - Referer
- `24` - TE
- `25` - Trailer
- `26` - Transfer-Encoding
- `27` - Upgrade
- `28` - Via
- `30` - X-Forwarded-For
- `31` - X-Purpose
- `32` - X-FB-HTTP-Engine
- `33` - X-Frame-Options
- `34` - X-WAP-Profile
- `35` - X-Real-IP
- `36` - Client-IP
- `37` - CF-Connecting-IP
- `40` - Priority
- `41` - Sec-Fetch-Mode
- `42` - Sec-Fetch-Site
- `43` - Sec-Fetch-Dest
- `44` - Sec-Fetch-User
- `45` - Sec-CH-UA
- `46` - Sec-CH-UA-Mobile
- `47` - Sec-CH-UA-Platform
- `48` - DNT
- `49` - Origin
- `50` - Upgrade-Insecure-Requests
- `51` - Save-Data
- `52` - X-Forwarded-Host
- `53` - X-Forwarded-Proto
- `100` - Remote Address
- `101` - Remote Port
- `102` - Request Method
- `103` - Request URI
- `104` - Request Query String
- `106` - Request Scheme

The IDs 29, 38, 39 and 105 do not exist. An entry with any other ID from 1 to 255 that is not listed here is stored, but never matches anything during filtering. The `show` function returns the full ID table in `dataset.headers`.

<a id="avail"></a>
## Available lists

**User URL**: `https://domain.com/api/blacklist/avail.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/avail.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/avail.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the lists that the owner of a filter campaign can attach to it. System lists come first, then the owner's personal lists, then the lists of the owner's team, each group sorted by name. Only active lists are returned. For each list you see whether it is a default list and, if a campaign is passed, whether it is selected in that campaign. This is what the "Filters set" selector on the campaign screen shows.

This is the only place where a regular user sees the system lists: name, kind and flags, read-only.

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Filter campaign ID, see [Campaign setup](api-filter.md). The campaign must be in the current workspace, otherwise `no-site` is returned. The campaign owner becomes the list owner, and `selected` shows the campaign's selection. Without `uid` the owner is set as described for `user`, and `selected` is always `false`. |
| `gang` | `admin` workspace only: ID of a team that must exist, otherwise `bad-gang`. The campaign is looked up only among the campaigns of this team's members. |
| `user` | Admin workspace: ID of an existing user, otherwise `bad-user`. Team workspace: ID of a team member. Without `uid` it sets the list owner and is required in the team and admin workspaces, otherwise `no-user`; in the personal workspace the owner is the token owner. With `uid` the campaign is looked up only among this user's campaigns. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The offered lists, keyed by list ID. Fields are described below. |
| `dataset` | The `types` reference: kind code → kind name in the interface language, see [List kinds](#kinds). |

Error codes:

- `scope` - the workspace is not available to you.
- `bad-gang` - `gang` is not a number, or there is no such team.
- `bad-user` - `user` is not a number, or there is no such user.
- `no-site` - the campaign `uid` is not found in the current workspace.
- `no-user` - in the team or admin workspace neither `uid` nor `user` is passed, so the list owner is unknown.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | List ID. |
| `name` | List name. |
| `type` | List kind (see [List kinds](#kinds)). |
| `role` | Whose list it is: `feed` - a supplier list, updated automatically; `team` - a team list; `user` - a personal list; `admin` - a global list maintained by hand. |
| `default` | `true` if this is a default list for the owner. |
| `selected` | `true` if the list is selected in the campaign `uid`. An inactive list saved in the campaign is left out of the response. |

**Request example:**

```bash
curl "https://domain.com/api/blacklist/avail.json?id={token}&uid=7"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "3": {
            "id": 3,
            "name": "AlterCPA Lite IPv4",
            "type": 1,
            "role": "feed",
            "default": true,
            "selected": false
        },
        "12": {
            "id": 12,
            "name": "My proxies",
            "type": 2,
            "role": "user",
            "default": false,
            "selected": true
        }
    },
    "dataset": {
        "types": {
            "1": "IP addresses",
            "2": "IP networks",
            "3": "IPv6 addresses",
            "4": "Headers"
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
## List of blacklists

**User URL**: `https://domain.com/api/blacklist/list.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/list.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the blacklists of the current workspace with their settings: active lists first, each group sorted by name. In the admin workspace without `gang` and `user` these are the global lists, including supplier lists, see [Workspaces and list owners](#scopes).

Request parameters:

| Field | Description |
| --- | --- |
| `type` | Only lists of this kind, 1 to 4, see [List kinds](#kinds). Without it, lists of all kinds are returned. Any other value returns `bad-type`. |
| `search` | Search by list name. The text is split into words by spaces and commas; words shorter than 2 characters are dropped. A list is returned only if its name contains all the words, case-insensitive. If no words remain, no search is applied. |
| `page` | Page number, starting from 1. Default: 1. |
| `show` | Lists per page, 0 to 1000. Default: 0, meaning all lists at once, with no paging and no `nav` field. A page past the last one returns an empty `data`. |
| `gang` | `admin` workspace only: return the lists of this team. |
| `user` | `admin` workspace only: return the personal lists of this user. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The lists, keyed by list ID. Fields are described below. No lists means an empty array. |
| `nav` | Paging, only when `show` is greater than 0: `total` - number of matching lists, `page` - current page, `pages` - number of pages, `show` - page size. |
| `dataset` | References in the interface language: `types` - kind code → kind name, `periods` - all supported update periods, seconds → name. |

Error codes:

- `scope` - the workspace is not available to you.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `bad-type` - `type` is not a number from 1 to 4.

Fields of a `data` item. [Create a list](#add) and [Edit a list](#edit) return the same list object, and [List entries](#show) returns it in `dataset.list`:

| Field | Description |
| --- | --- |
| `id` | List ID. |
| `name` | List name. |
| `type` | List kind (see [List kinds](#kinds)). |
| `role` | Whose list it is: `feed` - a supplier list, updated automatically; `team` - a team list; `user` - a personal list; `admin` - a global list maintained by hand. |
| `user` | Owner user ID; 0 if the list is not personal. |
| `gang` | Owner team ID; 0 if the list is not a team list. |
| `status` | `true` if the list is active. Only an active list can be selected in a campaign. |
| `default` | `true` if this is a default list: campaigns with no explicit selection use it. |
| `size` | Number of entries in the list. |
| `update` | Unix time of the last successful automatic update; 0 if there has been none. |
| `locked` | `true` if the entries cannot be changed by hand: the list is a supplier list or a mirror of a file at an address. |
| `mirror` | `true` if the list mirrors the file at `url` and automatic update is on. |
| `auto` | `true` if automatic update is on. A supplier list or a mirror can have it. |
| `url` | Address of the file to mirror. It is kept when automatic update is off; empty if no address is set. |
| `period` | Mirror update period in seconds. |
| `periods` | Update periods allowed for this list, in seconds. Empty for supplier lists. |
| `check` | Unix time of the last attempt to update the mirror. |
| `fail` | Number of failed update attempts in a row. |
| `feed` | Supplier list ID; an empty string for other lists. |
| `private` | `true` if the supplier list needs an access key. |
| `key` | Access key to the supplier list. |

**Request example:**

```bash
curl "https://domain.com/api/blacklist/list.json?id={token}&type=2&show=20"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "12": {
            "id": 12,
            "name": "My proxies",
            "type": 2,
            "role": "user",
            "user": 123,
            "gang": 0,
            "status": true,
            "default": true,
            "size": 150,
            "update": 0,
            "locked": false,
            "mirror": false,
            "auto": false,
            "url": "",
            "period": 0,
            "periods": [10800, 21600, 43200, 86400, 259200, 604800],
            "check": 0,
            "fail": 0,
            "feed": "",
            "private": false,
            "key": ""
        }
    },
    "nav": {
        "total": 1,
        "page": 1,
        "pages": 1,
        "show": 20
    },
    "dataset": {
        "types": {
            "1": "IP addresses",
            "2": "IP networks",
            "3": "IPv6 addresses",
            "4": "Headers"
        },
        "periods": {
            "600": "10 minutes",
            "1800": "30 minutes",
            "3600": "1 hour",
            "10800": "3 hours",
            "21600": "6 hours",
            "43200": "12 hours",
            "86400": "1 day",
            "259200": "3 days",
            "604800": "1 week"
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-type"
}
```

<a id="show"></a>
## List entries

**User URL**: `https://domain.com/api/blacklist/show.json?id={token}&list={list}`

**Team URL**: `https://domain.com/api/blacklist/show.json?id={token}&list={list}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/show.json?id={token}&list={list}&scope=admin`

**Method**: GET or POST.

Returns the entries of one list, page by page, with search and filters. Works with any list of the current workspace, including those locked for manual editing: supplier lists and mirrors. Entries are sorted by address, or by value in header lists.

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of a list in the current workspace. |
| `search` | Search in the entries; what it matches depends on the list kind, see below. An empty string disables the search. |
| `comment` | Only entries with this reason code: digits, 0 to 255, see [Reason codes](#reasons). `0` or omitted: no filter. A non-number or a value above 255 returns `bad-comment`. |
| `type` | Header lists only: entries with this header ID, 0 to 255, see [Header IDs](#headers). `0` or omitted: no filter. A non-number or an out-of-range value returns `bad-type`. Ignored for other list kinds. |
| `page` | Page number, starting from 1. Default: 1. |
| `show` | Entries per page, 1 to 1000. Default: 50; a larger value is reduced to 1000. |
| `gang` | `admin` workspace only: ID of the team that owns the list, see [Workspaces and list owners](#scopes). |
| `user` | `admin` workspace only: ID of the user who owns the list. |

What `search` matches in each list kind:

- IP addresses - the entry with exactly this IPv4 address. An invalid address returns `bad-search`.
- IP networks - the networks that contain this IPv4 address. An invalid address returns `bad-search`.
- IPv6 addresses - the networks that contain this IPv6 address. An invalid address returns `bad-search`.
- Headers - entries whose value contains this string, case-insensitive.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The entries, keyed by entry ID. Fields are described below. A page past the last one returns an empty array. |
| `nav` | Paging: `total` - number of matching entries, `page` - current page, `pages` - number of pages, `show` - page size. |
| `dataset` | References: `list` - the list object, see [List of blacklists](#list); `comments` - reason code → name in the interface language; `headers` - header ID → header name, header lists only. |

Error codes:

- `scope` - the workspace is not available to you.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - there is no such list in the current workspace.
- `bad-search` - in an address or network list, `search` is not a valid address.
- `bad-comment` - `comment` is not a number from 0 to 255.
- `bad-type` - in a header list, `type` is not a number from 0 to 255.

Fields of a `data` item depend on the list kind. [Add an entry](#block) and [Change an entry](#change) return the same entry object:

| Field | Description |
| --- | --- |
| `id` | Entry ID; pass it in the `item` parameter of [Remove an entry](#remove) and [Change an entry](#change). |
| `ip` | IP addresses, IP networks and IPv6 addresses: the address; for a network, its first address. |
| `size` | IP networks and IPv6 addresses: prefix length. |
| `to` | IP networks and IPv6 addresses: the last address of the network. |
| `value` | Headers: text or regular expression for the header value. |
| `type` | Headers: header ID (see [Header IDs](#headers)). |
| `regexp` | Headers: `true` - `value` is a regular expression, `false` - a substring. |
| `white` | Headers: `true` - a white rule, `false` - a black rule, see [Add an entry](#block). |
| `comment` | Reason code, see [Reason codes](#reasons). |
| `ttl` | Unix time when the entry expires; 0 if it never does. |

**Request example:**

```bash
curl "https://domain.com/api/blacklist/show.json?id={token}&list=13&search=12.34.56.78"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "501": {
            "id": 501,
            "ip": "12.34.56.0",
            "size": 24,
            "to": "12.34.56.255",
            "comment": 3,
            "ttl": 0
        },
        "502": {
            "id": 502,
            "ip": "78.90.0.0",
            "size": 16,
            "to": "78.90.255.255",
            "comment": 2,
            "ttl": 1893456000
        }
    },
    "nav": {
        "total": 2,
        "page": 1,
        "pages": 1,
        "show": 50
    },
    "dataset": {
        "list": {
            "id": 12,
            "name": "My proxies",
            "type": 2,
            "role": "user",
            "user": 123,
            "gang": 0,
            "status": true,
            "default": true,
            "size": 2,
            "update": 0,
            "locked": false,
            "mirror": false,
            "auto": false,
            "url": "",
            "period": 0,
            "periods": [10800, 21600, 43200, 86400, 259200, 604800],
            "check": 0,
            "fail": 0,
            "feed": "",
            "private": false,
            "key": ""
        },
        "comments": {
            "1": "Public list",
            "2": "Suspicious",
            "3": "Corporate",
            "4": "Different User-Agent",
            "5": "GEO error",
            "6": "Header error",
            "7": "Multiple errors",
            "8": "Bad request",
            "9": "Bot"
        }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-list"
}
```

<a id="add"></a>
## Create a list

**User URL**: `https://domain.com/api/blacklist/add.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/add.json?id={token}&scope=admin`

**Method**: POST.

Creates an empty list with the given name and kind in the current workspace. The kind cannot be changed later. A new list is never a default list. Personal and team lists are created active, while a **global** list (admin workspace without `gang` and `user`) is created **inactive**: to have campaigns offer it, activate it in [Edit a list](#edit). Automatic update and the supplier fields are also set in [Edit a list](#edit).

Request parameters:

| Field | Description |
| --- | --- |
| `name`* | Required. List name, up to 100 characters; a longer name is cut to 100. HTML tags are removed, quotes become HTML entities, and leading and trailing spaces are trimmed. An empty name returns `no-name`. |
| `type`* | Required. List kind, 1 to 4, see [List kinds](#kinds). Any other value returns `bad-type`. |
| `gang` | `admin` workspace only: ID of an existing team; the list is created as that team's list. |
| `user` | `admin` workspace only: ID of an existing user; the list is created as that user's personal list. Ignored if `gang` is set. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The created list, with the fields of [List of blacklists](#list). |

Error codes:

- `scope` - the workspace is not available to you.
- `no-name` - the name is empty.
- `bad-type` - `type` is not a number from 1 to 4.
- `bad-gang` - `gang` is not a number, or there is no such team.
- `bad-user` - `user` is not a number, or there is no such user.
- `db` - the list could not be saved.

**Request example:**

```bash
curl --data-urlencode "name=Corporate networks" -d "type=2" "https://domain.com/api/blacklist/add.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 13,
        "name": "Corporate networks",
        "type": 2,
        "role": "user",
        "user": 123,
        "gang": 0,
        "status": true,
        "default": false,
        "size": 0,
        "update": 0,
        "locked": false,
        "mirror": false,
        "auto": false,
        "url": "",
        "period": 0,
        "periods": [10800, 21600, 43200, 86400, 259200, 604800],
        "check": 0,
        "fail": 0,
        "feed": "",
        "private": false,
        "key": ""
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

<a id="edit"></a>
## Edit a list

**User URL**: `https://domain.com/api/blacklist/edit.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/edit.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/edit.json?id={token}&scope=admin`

**Method**: POST.

Changes the settings of a list. Only the parameters you pass are changed; if you pass none, the list is returned as is. The kind of a list cannot be changed.

The function works on locked lists too: supplier lists and mirrors lock only their entries, and their settings can still be changed. New `status` and `default` values take effect in campaigns at once.

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of the list in the current workspace. |
| `name` | New name. It is cleaned the same way as in [Create a list](#add); an empty name returns `bad-name`. |
| `status` | Whether the list is active: `1` or `0`. Campaigns can select active lists only. |
| `default` | Default list: `1` or `0`. Campaigns with no lists selected use the default lists. |
| `key` | Supplier lists only: the access key for updates. Ignored for other lists. A supplier list with `private` set to `true` appears with updates off: pass `key` and `auto=1`. |
| `auto` | `1` or `0`. On a supplier list it turns automatic updates on or off, on other lists it turns file mirroring on or off (see below). |
| `url` | All lists except supplier lists. Address of the CSV file to mirror; an empty string clears it. |
| `period` | All lists except supplier lists. Mirror update period in seconds (see below). |
| `gang` | `admin` workspace only: ID of the team that owns the list. |
| `user` | `admin` workspace only: ID of the user who owns the list. |

> [!WARNING]
> **Important!** Only `0`, `"0"` and an empty string turn the `status`, `default` and `auto` flags off. **Any other value turns the flag on, even the string `false`**. Always pass `1` or `0`.

File mirroring (parameters `url`, `period`, `auto`):

A manual list can be turned into a copy of a CSV file published at a URL. The file has the same format that [Export entries](#export) produces for this kind of list. At every update the list becomes an exact copy of the file: entries missing from the file are removed, and manual changes are lost. While the mirror is on, the list is locked; to edit its entries by hand again, turn `auto` off. If you pass any of `url`, `period` and `auto`, the others are taken from the stored settings, and these rules apply:

- The address is a public `http` or `https` link with a host name, up to 500 characters, with no login or password. The port is 80 or 443, or none. If the host is an IP address, it must be a public IPv4 address; a host name is not resolved to an IP when the address is saved. If these rules are broken, or `auto` is turned on with an empty address, `bad-url` is returned.
- The period is one of the values allowed for the list; the list returns them in its `periods` field. Personal and team lists: 10800, 21600, 43200, 86400, 259200, 604800 seconds (3, 6, 12 hours, 1 day, 3 days, 1 week). Global lists also allow 600, 1800, 3600 seconds (10, 30 minutes, 1 hour). A wrong period returns `bad-period` when `auto` is on, and is silently stored as 0 when `auto` is off.
- The list must not be the one selected in the filtering settings for the system to write blocked addresses to. Otherwise `target` is returned: the mirror would wipe those entries.
- A user or a team can have at most 5 mirrors, otherwise `limit` is returned. Global lists have no such limit.
- After the address changes or `auto` is turned on, the update state is reset, and the file is loaded again at the next background update.
- The file is downloaded over IPv4 and from public addresses only. Up to 4 redirects are followed, and every new address is checked the same way.
- After failures the update is retried less often: the pause doubles with each failure in a row, up to 4 times. It does not exceed one day, or the period itself if that is longer.
- A file is applied only if it has at least one valid row and no more than 10% invalid rows. Personal and team lists also need at most 200 000 rows (500 for header lists) and at most 8 388 608 bytes. For global lists the size limit is 268 435 456 bytes. A file that fails these checks is not applied; the `check` and `fail` fields of the list show the last attempt and the number of failures in a row.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `message` | Localized explanation for the `bad-url`, `bad-period`, `target` and `limit` errors. |
| `data` | The updated list, as in [List of blacklists](#list). |

Error codes:

- `scope` - the workspace cannot be resolved or you have no rights to it.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - the list is not found in the current workspace.
- `bad-name` - the name is empty.
- `bad-url` - the file address is invalid, or `auto` is turned on with an empty address.
- `bad-period` - the update period is not allowed for this list while `auto` is on.
- `target` - the system writes blocked addresses to this list, so it cannot be a mirror.
- `limit` - there are already 5 mirrors.
- `db` - the changes could not be saved.

**Request example:**

```bash
curl -d "list=13" -d "status=1" -d "default=1" "https://domain.com/api/blacklist/edit.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 13,
        "name": "Corporate networks",
        "type": 2,
        "role": "user",
        "user": 123,
        "gang": 0,
        "status": true,
        "default": true,
        "size": 0,
        "update": 0,
        "locked": true,
        "mirror": true,
        "auto": true,
        "url": "https://example.com/corp-nets.csv",
        "period": 86400,
        "periods": [10800, 21600, 43200, 86400, 259200, 604800],
        "check": 0,
        "fail": 0,
        "feed": "",
        "private": false,
        "key": ""
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-period",
    "message": "Choose an update period from the list."
}
```

<a id="del"></a>
## Delete a list

**User URL**: `https://domain.com/api/blacklist/del.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/del.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/del.json?id={token}&scope=admin`

**Method**: POST.

Deletes a list with all its entries; this cannot be undone. Locked lists can be deleted too. But a supplier list comes back, inactive, with the next update of supplier lists. Campaigns and settings that selected the list keep its ID but no longer use it.

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of the list in the current workspace. |
| `gang` | `admin` workspace only: ID of the team that owns the list. |
| `user` | `admin` workspace only: ID of the user who owns the list. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Object with the `id` field: the ID of the deleted list. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no rights to it.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - the list is not found in the current workspace.
- `db` - the list could not be deleted.

**Request example:**

```bash
curl -d "list=13" "https://domain.com/api/blacklist/del.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 13
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-list"
}
```

<a id="block"></a>
## Add an entry

**User URL**: `https://domain.com/api/blacklist/block.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/block.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/block.json?id={token}&scope=admin`

**Method**: POST.

Adds one entry to a list. If the list already has the same entry, the function updates it instead of adding a duplicate; the `added` field of the response tells which happened. A locked list (a supplier list or a mirror) does not take new entries: `locked` is returned.

The required fields depend on the list kind:

- IP addresses: `ip`.
- IP networks and IPv6 addresses: `ip` and `size`.
- Headers: `value` and `type`, optionally `regexp` and `white`.

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of the list in the current workspace. |
| `ip`* | Required for IP addresses, IP networks and IPv6 addresses. An IPv4 address for IP addresses and IP networks, an IPv6 address for IPv6 addresses. For a network, any of its addresses will do: it is rounded down to the first address of the network. A missing value returns `no-ip`. An invalid, private or reserved address, such as `10.0.0.1`, `192.168.1.1`, `127.0.0.1`, `0.0.0.0`, returns `bad-ip`. |
| `size`* | Required for IP networks and IPv6 addresses. Prefix length: 8 to 31 for IP networks, 32 to 128 for IPv6 addresses. A single IPv6 address is 128. A missing or out-of-range value returns `bad-size`. |
| `value`* | Required for headers. Header text or a regular expression in UTF-8, up to 250 characters. Spaces at both ends are trimmed. A missing value returns `no-value`. An empty value, invalid UTF-8 or text over 250 characters returns `bad-value`. |
| `type`* | Required for headers. Header ID, 1 to 255, see [Header IDs](#headers). A missing or out-of-range value returns `bad-type`. |
| `regexp` | Headers only. `1` - `value` is a regular expression with delimiters, for example `/bot\d+/i`. `0` - `value` is matched as a case-insensitive substring. Default: 0. Pass `1` or `0`: any other value, even the string `false`, turns the flag on. The expression is not checked when saved, and a broken expression is skipped during filtering. |
| `white` | Headers only. `1` - a white rule: the visit is blocked if the header does **not** match or is missing. `0` - a black rule: the visit is blocked if the header matches. Default: 0. Pass `1` or `0`: any other value, even the string `false`, turns the flag on. |
| `comment` | Reason code, 0 to 255, see [Reason codes](#reasons). A non-numeric value counts as 0, a value above 255 becomes 255. Default: 0. |
| `ttl` | Unix time when the entry expires. A value above 4 294 967 295 becomes 4 294 967 295. Default: 0, the entry never expires. |

Expiry (`ttl`): the entry is deleted once this time passes. Expired entries are removed once a minute, so an entry may keep blocking visits for up to a minute after it expires. Entries that the system adds by automatic blocking get their own `ttl`.

What counts as the "same" entry:

- IP addresses: the same address.
- IP networks and IPv6 addresses: the same first address of the network and the same prefix length. The address is rounded to the network start before the comparison.
- Headers: the same pair of `type` and `value`. The value is compared case-insensitively, but exactly for rules with `regexp`.

For a found entry, only the fields you pass are updated: `comment` and `ttl` for all kinds, plus `value`, `type`, `regexp` and `white` for headers. If a header rule had duplicates, they are deleted. An entry that is not found is added as new; a list can hold any number of entries. For the delay with networks, see [How lists are used in filtering](#filtering).

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The entry, as in [List entries](#show), plus the `added` field: `true` if the entry was added, `false` if an existing one was updated. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no rights to it.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - the list is not found in the current workspace.
- `locked` - this is a supplier list or a mirror, its entries cannot be changed by hand.
- `no-ip` - `ip` is not passed.
- `no-value` - `value` is not passed.
- `bad-size` - the prefix length is out of range.
- `bad-type` - the header ID is not a number from 1 to 255.
- `bad-ip` - the address is invalid, private or reserved.
- `bad-value` - the header value is empty, longer than 250 characters or not UTF-8.
- `db` - the entry could not be saved.

**Request example:**

```bash
curl -d "list=13" -d "ip=12.34.56.0" -d "size=24" -d "comment=3" "https://domain.com/api/blacklist/block.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 503,
        "ip": "12.34.56.0",
        "size": 24,
        "to": "12.34.56.255",
        "comment": 3,
        "ttl": 0,
        "added": true
    }
}
```

**Successful response example, header list:**

```json
{
    "status": "ok",
    "data": {
        "id": 77,
        "value": "HeadlessChrome",
        "type": 1,
        "regexp": false,
        "white": false,
        "comment": 6,
        "ttl": 0,
        "added": false
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "locked"
}
```

<a id="remove"></a>
## Remove an entry

**User URL**: `https://domain.com/api/blacklist/remove.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/remove.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/remove.json?id={token}&scope=admin`

**Method**: POST.

Removes one entry. Entries of a locked list (a supplier list or a mirror) cannot be removed. To remove all entries at once, use [Clean a list](#clean); to remove the list itself, use [Delete a list](#del).

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of the list in the current workspace. |
| `item`* | Required. Entry ID, the `id` field in [List entries](#show). |
| `gang` | `admin` workspace only: ID of the team that owns the list. |
| `user` | `admin` workspace only: ID of the user who owns the list. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Object with the `id` field: the ID of the removed entry. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no rights to it.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - the list is not found in the current workspace.
- `locked` - this is a supplier list or a mirror, its entries cannot be changed by hand.
- `no-item` - `item` is not passed or equals 0.
- `bad-item` - the list has no entry with this ID.
- `db` - the entry could not be deleted.

**Request example:**

```bash
curl -d "list=13" -d "item=503" "https://domain.com/api/blacklist/remove.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 503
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

<a id="change"></a>
## Change an entry

**User URL**: `https://domain.com/api/blacklist/change.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/change.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/change.json?id={token}&scope=admin`

**Method**: POST.

Changes one entry: only the fields you pass change, the rest keep their values. New values are checked the same way as in [Add an entry](#block). If you pass none of the entry fields, the entry is returned as is. If the change would make the entry equal to another entry of the list, `duplicate` is returned. Entries of a locked list (a supplier list or a mirror) cannot be changed.

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of the list in the current workspace. |
| `item`* | Required. Entry ID, the `id` field in [List entries](#show). |
| `ip` | IP addresses, IP networks and IPv6 addresses: the new address or network start, as in [Add an entry](#block). |
| `size` | IP networks and IPv6 addresses: the new prefix length. |
| `value` | Headers: the new header text or regular expression. |
| `type` | Headers: the new header ID, see [Header IDs](#headers). |
| `regexp` | Headers: `1` or `0`, as in [Add an entry](#block). |
| `white` | Headers: `1` or `0`, as in [Add an entry](#block). |
| `comment` | Reason code, 0 to 255. |
| `ttl` | Unix time when the entry expires, or 0 for an entry that never expires. |
| `gang` | `admin` workspace only: ID of the team that owns the list. |
| `user` | `admin` workspace only: ID of the user who owns the list. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The updated entry, as in [List entries](#show). Unlike [Add an entry](#block), there is no `added` field. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no rights to it.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - the list is not found in the current workspace.
- `locked` - this is a supplier list or a mirror, its entries cannot be changed by hand.
- `no-item` - `item` is not passed or equals 0.
- `bad-item` - the list has no entry with this ID.
- `bad-size` - the prefix length is out of range.
- `bad-type` - the header ID is not a number from 1 to 255.
- `bad-ip` - the address is invalid, private or reserved.
- `bad-value` - the header value is empty, longer than 250 characters or not UTF-8.
- `duplicate` - the entry would be equal to another entry of the list.
- `db` - the entry could not be saved.

**Request example:**

```bash
curl -d "list=13" -d "item=503" -d "comment=7" -d "ttl=1893456000" "https://domain.com/api/blacklist/change.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 503,
        "ip": "12.34.56.0",
        "size": 24,
        "to": "12.34.56.255",
        "comment": 7,
        "ttl": 1893456000
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "duplicate"
}
```

<a id="clean"></a>
## Clean a list

**User URL**: `https://domain.com/api/blacklist/clean.json?id={token}`

**Team URL**: `https://domain.com/api/blacklist/clean.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/clean.json?id={token}&scope=admin`

**Method**: POST.

Removes all entries of a list; this cannot be undone. The list itself stays, with its name and settings. A locked list (a supplier list or a mirror) cannot be cleaned: `locked` is returned. To remove the list with its entries, use [Delete a list](#del); to remove one entry, use [Remove an entry](#remove).

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of the list in the current workspace. |
| `gang` | `admin` workspace only: ID of the team that owns the list. |
| `user` | `admin` workspace only: ID of the user who owns the list. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Object with the fields `id`, the list ID, and `del`, the number of removed entries, 0 for an empty list. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no rights to it.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - the list is not found in the current workspace.
- `locked` - this is a supplier list or a mirror, its entries cannot be changed by hand.
- `db` - the entries could not be deleted.

**Request example:**

```bash
curl -d "list=13" "https://domain.com/api/blacklist/clean.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 13,
        "del": 150
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "locked"
}
```

<a id="import"></a>
## Import entries

**User URL**: `https://domain.com/api/blacklist/import.json?id={token}&list={list}`

**Team URL**: `https://domain.com/api/blacklist/import.json?id={token}&list={list}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/import.json?id={token}&list={list}&scope=admin`

**Method**: POST with `Content-Type: multipart/form-data`. Send the CSV file in the `import` field, and `list` in the query string or in the form.

Merges the entries of a CSV file into a list. Import never deletes entries: entries from the file are updated or added, and the other entries of the list stay as they are. A locked list (a supplier list or a mirror) cannot be imported into. To replace the whole content of a list, empty it first with [Clean a list](#clean), or set up a file mirror in [Edit a list](#edit).

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of the list in the current workspace. |
| `import`* | Required. The CSV file, format below. |
| `gang` | `admin` workspace only: ID of the team that owns the list. |
| `user` | `admin` workspace only: ID of the user who owns the list. |

File format:

- UTF-8 encoding, a BOM at the start is skipped. There is no line of column headers: such a line would count as a rejected row. Blank lines are skipped.
- The delimiter is detected from the first lines, one for the whole file: a comma, a semicolon or a tab. Values may be in double quotes. A file from [Export entries](#export) is always accepted.
- Columns go in a fixed order; missing columns at the end of a row count as 0.
- Every row is checked the same way as in [Add an entry](#block). An invalid row is skipped and counted as rejected, and the import goes on.

Columns of the file by [list kind](#kinds):

| List kind | Columns |
| --- | --- |
| IP addresses | `ip`, `comment`, `ttl` |
| IP networks | `ip`, `size`, `comment`, `ttl` |
| IPv6 addresses | `ip`, `size`, `comment`, `ttl` |
| Headers | `value`, `type`, `regexp`, `comment`, `ttl`, `white` |

Merge rules:

- Entries are matched the same way as in [Add an entry](#block). A matched entry is **updated** with `comment` and `ttl` from the file, and for headers also `value`, `type`, `regexp` and `white`. A missing column writes 0 over the stored value, so a row without `ttl` makes the entry permanent. Other rows are **added**.
- Entries of the list that are not in the file are left alone. The only thing deleted is extra copies of header rules from the file; their number comes in `del`.
- A repeated row within the file counts as an update.
- The number of rows is not limited. The file size is up to 8 388 608 bytes (8 MiB) for personal and team lists and up to 268 435 456 bytes (256 MiB) for global lists, but no more than the server upload limit. A larger file returns `limit`.
- A file with no valid row is not an error: `add` is 0 and `bad` is the number of rows.
- For the delay with IP network lists, see [How lists are used in filtering](#filtering).

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Import totals, fields below. |

Error codes:

- `scope` - the workspace cannot be resolved or you have no rights to it.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - the list is not found in the current workspace.
- `locked` - this is a supplier list or a mirror, its entries cannot be changed by hand.
- `limit` - the file is larger than the allowed size or the upload limit.
- `no-file` - the file is not uploaded.
- `bad-file` - the uploaded file cannot be read.
- `db` - the entries could not be saved.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `add` | Number of added entries. |
| `upd` | Number of updated entries. |
| `bad` | Number of rejected rows: invalid or not saved. |
| `del` | Number of deleted duplicate header rules. Always 0 for address and network lists. |
| `size` | Number of entries in the list after the import. |

**Request example:**

```bash
curl -F "import=@nets.csv" "https://domain.com/api/blacklist/import.json?id={token}&list=13"
```

Example file `nets.csv` for an IP network list:

```
12.34.56.0,24,3,0
78.90.0.0,16,2,1893456000
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "add": 1,
        "upd": 1,
        "bad": 0,
        "del": 0,
        "size": 151
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "locked"
}
```

<a id="export"></a>
## Export entries

**User URL**: `https://domain.com/api/blacklist/export.json?id={token}&list={list}`

**Team URL**: `https://domain.com/api/blacklist/export.json?id={token}&list={list}&scope=gang`

**Admin URL**: `https://domain.com/api/blacklist/export.json?id={token}&list={list}&scope=admin`

**Method**: GET or POST.

Downloads all entries of a list as a CSV file. The extension in the address does not change the response: it is always a file, not JSON. Any list of the current workspace can be exported, locked ones included. The file has no line of column headers and no paging, and the order of lines is not guaranteed. The format is the one [Import entries](#import) reads and a mirrored file must have.

Request parameters:

| Field | Description |
| --- | --- |
| `list`* | Required. ID of the list in the current workspace. |
| `gang` | `admin` workspace only: ID of the team that owns the list. |
| `user` | `admin` workspace only: ID of the user who owns the list. |

The response is a file with `Content-Type: text/csv` named `filter-<kind>-<list_id>.csv`, where `<kind>` is the list kind: `ip`, `net`, `ip6` or `bl`. Values in a line are separated by commas; the line depends on the list kind:

| List kind | Line |
| --- | --- |
| IP addresses | `ip`, `comment`, `ttl` |
| IP networks | `ip`, `size`, `comment`, `ttl` |
| IPv6 addresses | `ip`, `size`, `comment`, `ttl` |
| Headers | `value` in double quotes, a quote inside doubled; `type`; `regexp`, 0 or 1; `comment`; `ttl`; `white`, 0 or 1 |

Error codes. An error comes as JSON instead of the file:

- `scope` - the workspace cannot be resolved or you have no rights to it.
- `bad-gang` - `gang` is not a number.
- `bad-user` - `user` is not a number.
- `no-list` - `list` is not passed or equals 0.
- `bad-list` - the list is not found in the current workspace.

**Request example:**

```bash
curl -o filter-net-13.csv "https://domain.com/api/blacklist/export.json?id={token}&list=13"
```

**Successful response example** (the file `filter-net-13.csv`):

```
12.34.56.0,24,3,0
78.90.0.0,16,2,1893456000
```

**Successful response example, header list** (the file `filter-bl-14.csv`):

```
"HeadlessChrome",1,0,6,0,0
"/^python-requests\/\d+/i",1,1,9,0,0
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-list"
}
```

<a id="errors"></a>
## Errors

All error codes of the functions on this page:

| Code | Description |
| --- | --- |
| `scope` | All functions. The workspace cannot be resolved: the user is inactive or banned, requests `admin` without being an administrator or `gang` without being a team lead, or `user` is not a member of the team. |
| `bad-gang` | All functions, `admin` workspace. `gang` is not a number, and in [avail](#avail) and [add](#add) also if there is no such team. |
| `bad-user` | All functions, `admin` workspace. `user` is not a number, and in [avail](#avail) and [add](#add) also if there is no such user. |
| `no-site` | [avail](#avail). There is no campaign `uid` in the current workspace. |
| `no-user` | [avail](#avail). `uid` is omitted and the list owner is not defined. |
| `no-name` | [add](#add). The list name is empty. |
| `bad-name` | [edit](#edit). The list name is empty. |
| `bad-type` | [list](#list) and [add](#add): the list kind is not 1 to 4. [show](#show), [block](#block) and [change](#change): the header ID is incorrect. |
| `no-list` | All functions with the `list` parameter. `list` is not passed or equals 0. |
| `bad-list` | All functions with the `list` parameter. The list is not found in the current workspace. |
| `locked` | [block](#block), [remove](#remove), [change](#change), [clean](#clean), [import](#import). This is a supplier list or a mirror. |
| `bad-search` | [show](#show). In an address or network list, the search text is not a valid address. |
| `bad-comment` | [show](#show). `comment` is not a number from 0 to 255. |
| `no-ip` | [block](#block). `ip` is not passed. |
| `no-value` | [block](#block). `value` is not passed. |
| `bad-ip` | [block](#block), [change](#change). The address is invalid, private or reserved. |
| `bad-value` | [block](#block), [change](#change). The header value is empty, longer than 250 characters or not UTF-8. |
| `bad-size` | [block](#block), [change](#change). The prefix length is out of range. |
| `no-item` | [remove](#remove), [change](#change). `item` is not passed or equals 0. |
| `bad-item` | [remove](#remove), [change](#change). There is no such entry in the list. |
| `duplicate` | [change](#change). The entry would be equal to another entry of the list. |
| `bad-url` | [edit](#edit). The file address is invalid. Comes with `message`. |
| `bad-period` | [edit](#edit). The update period is not allowed. Comes with `message`. |
| `target` | [edit](#edit). The system writes blocked addresses to this list. Comes with `message`. |
| `limit` | [edit](#edit): more than 5 mirrors. [import](#import): the file is too large. |
| `no-file` | [import](#import). The file is not uploaded. |
| `bad-file` | [import](#import). The uploaded file cannot be read. |
| `db` | [add](#add), [edit](#edit), [del](#del), [block](#block), [remove](#remove), [change](#change), [clean](#clean), [import](#import). The data could not be saved. |

<a id="limits"></a>
## Limits

| Limit | Value |
| --- | --- |
| List name | Up to 100 characters, a longer name is cut. |
| Number of lists | Not limited. |
| Number of entries in a list | Not limited. |
| Entries per page | [show](#show): 1 to 1000, default 50. [list](#list): 0 to 1000, 0 means all lists. |
| Prefix length | IP networks: 8 to 31. IPv6 addresses: 32 to 128. |
| Header rule | Text up to 250 characters, header ID 1 to 255. |
| Reason code (`comment`) | 0 to 255. |
| Expiry (`ttl`) | Unix time from 0 to 4 294 967 295; 0 means never. |
| Import file size | 8 388 608 bytes (8 MiB) for personal and team lists, 268 435 456 bytes (256 MiB) for global lists. The number of rows is not limited. |
| Mirrored lists | 5 per user or team, no limit for global lists. |
| Mirrored file | Link up to 500 characters, port 80 or 443. Size: as for an import file. Up to 200 000 rows (500 for header lists) for personal and team lists, no limit for global lists. |
| Mirror update period | 3 hours to 1 week for personal and team lists, 10 minutes to 1 week for global lists. |
| Network delay | An added IPv4 network may start blocking, and a removed one may stop, up to 666 seconds later, about 11 minutes, see [How lists are used in filtering](#filtering). |
