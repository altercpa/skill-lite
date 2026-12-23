# Blacklists API

Blacklist functions let you create your own lists of IP addresses, subnets and headers, fill them and attach them to traffic filtering. To learn how the lists work, read [Blacklists](../docs/en/blacklist.md).

The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Available lists](#avail) | Find out which lists you can attach to a filter campaign |
| [List of blacklists](#list) | Find your lists and get their settings |
| [List entries](#show) | View the contents of a list or check whether it contains an address |
| [Create a list](#add) | Create an empty list of the kind you need |
| [Edit a list](#edit) | Rename a list, turn it on or off, set up loading from a URL |
| [Delete a list](#del) | Delete a list with its entries |
| [Add an entry](#block) | Block an address, a subnet or a header |
| [Remove an entry](#remove) | Remove one entry from a list |
| [Change an entry](#change) | Correct an entry, its comment or expiry time |
| [Clear a list](#clean) | Delete all entries but keep the list itself |
| [Import entries](#import) | Add entries from a CSV file to a list |
| [Export entries](#export) | Download all entries of a list as a CSV file |

<a id="rules"></a>
## Good to know

- Each list contains entries of one [kind](#kinds): addresses, subnets or headers. You choose the kind when you create the list, and it cannot be changed later.
- In the user workspace you can use your personal lists, in the team workspace the team's shared lists. Team functions are available only to team leads, even if shared access to the lists is enabled in the settings.
- In the administrator workspace, without the `user` and `gang` fields, you create system lists and see them in the [List of blacklists](#list). By ID, you can work with any list in the tracker.
- If a list is loaded automatically from an external source, you cannot change its entries manually. Such a list has `locked` set to `true`, but you can still change its settings.
- To block one address or header quickly, you can also use [Block IP address or header](api-filter.md#block).

<a id="filtering"></a>
## How lists are used in filtering

- A [filter campaign](api-campaigns.md#set) checks visits against the lists selected in its `list` field. If none are selected, all active default lists are used: system, personal and team.
- The blacklist check in tracker flows and ways (the `filters` parameter) uses only the active default lists with addresses and subnets. Header lists work in the tracker only if a filter campaign is linked to the flow.
- If you turn off a list that is already selected in a campaign, it keeps working in that campaign. To stop using it there, remove the list from the campaign's `list` field.
- New entries take effect immediately. IPv4 subnets are the exception: adding or removing them can take up to 11 minutes to take effect.

> [!WARNING]
> **Important!** All whitelist header rules apply together: a visit is blocked if even one of them is not met. To allow several variants, combine them into one regular expression, for example `/iphone|android/i`.

<a id="record"></a>
## List data

The functions that get, create and edit lists return each list as an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric list ID. |
| `name` | List name. |
| `type` | [List kind](#kinds). |
| `role` | List ownership (see [the table](#roles)). |
| `user` | ID of the owner of a personal list, `0` for other lists. |
| `gang` | ID of the team that owns the list, `0` for other lists. |
| `status` | Whether the list is active: `true` - you can select it in campaigns, `false` - the list is hidden. |
| `default` | Default list: used in campaigns with no lists selected. |
| `size` | Number of entries in the list. |
| `locked` | The entries of the list are updated automatically and cannot be changed manually. |
| `mirror` | The list is loaded from a file at a URL (see [loading from a URL](#mirror)). |
| `auto` | Automatic updates of the list are on. |
| `url` | URL of the file the list is loaded from. |
| `period` | How often the list is updated from the URL, in seconds. |
| `periods` | [Update periods](#periods) allowed for this list, in seconds (array). Empty for a supplier list. |
| `update` | Time of the last successful update as a Unix timestamp, `0` if there have been no updates yet. |
| `check` | Time of the last attempt to update from the URL, as a Unix timestamp. |
| `fail` | Number of consecutive failed update attempts. |
| `feed` | The supplier's ID of the list, an empty string for other lists. |
| `private` | Updating this supplier list requires an access key. |
| `key` | Access key of the supplier list. |

<a id="roles"></a>
### List ownership

List ownership `role`:

| Value | Description |
| --- | --- |
| `user` | Personal list of a user. |
| `team` | Shared list of a team. |
| `admin` | System list maintained by the administrator. |
| `feed` | System list of a supplier, updated automatically. |

<a id="entry"></a>
## Entry data

The fields of an entry depend on the [list kind](#kinds):

| Field | Description |
| --- | --- |
| `id` | Numeric entry ID. |
| `ip` | IP address or the first address of the subnet. Lists of addresses and subnets only. |
| `size` | Subnet size. IPv4 subnets and IPv6 addresses only. |
| `to` | Last address of the subnet. IPv4 subnets and IPv6 addresses only. |
| `value` | Header content or regular expression. Header lists only. |
| `type` | [Header ID](#headers). Header lists only. |
| `regexp` | Match by regular expression instead of by substring. Header lists only. |
| `white` | Whitelist rule: the visit is blocked if the header is missing or does not match. Header lists only. |
| `comment` | Comment on the entry (see [reason codes](#reasons)). |
| `ttl` | Expiry time of the entry as a Unix timestamp, `0` - never expires. |

<a id="avail"></a>
## blacklist/avail - Available lists

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/avail.json?id={token}`
- Team: `https://domain.com/api/blacklist/avail.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/avail.json?id={token}&scope=admin`

Returns the active lists you can attach to a filter campaign: system lists, personal lists of the campaign owner and lists of the owner's team. Pass the IDs of the lists you need in the `list` field of [Campaign setup](api-campaigns.md#set).

<a id="avail-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Filter campaign ID. The response marks the lists selected in it. |
| `user` | int | — | Team and administrator only: ID of the user whose lists you need. Required if no campaign is passed in the `uid` field. |
| `gang` | int | — | Administrator only: ID of the team whose campaigns are searched for `uid`. |

<a id="avail-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/avail.json?id={token}' \
  --data-urlencode 'uid=7'
```

<a id="avail-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Available lists keyed by list ID. The fields are listed below. |
| `dataset` | Reference data: the `types` field contains the names of the [list kinds](#kinds) in your interface language. |

Inside `data`, each list is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric list ID. |
| `name` | List name. |
| `type` | [List kind](#kinds). |
| `role` | [List ownership](#roles). |
| `default` | Default list: used in campaigns with no lists selected. |
| `selected` | The list is selected in the campaign from the `uid` field. Always `false` if no campaign is specified. |

<a id="avail-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-site` | There is no campaign with this ID. |  |
| `no-user` | The user or campaign is missing. | In the team and administrator workspaces, pass `user` or `uid`. |
| `bad-user` | There is no user with this ID. |  |
| `bad-gang` | There is no team with this ID. |  |

<a id="list"></a>
## blacklist/list - List of blacklists

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/list.json?id={token}`
- Team: `https://domain.com/api/blacklist/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/list.json?id={token}&scope=admin`

Returns blacklists with their settings. Active lists come first, then hidden ones, each group sorted by name. To get the entries themselves, use [List entries](#show).

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `type` | int | — | [Kind of lists](#kinds) to get, 1 to 4. |
| `search` | string | — | Words to search for in the list name. |
| `show` | int | — | Lists per page, up to 1000. Turns pagination on. By default, all lists are returned. |
| `page` | int | — | Page number, default `1`. Works together with `show`. |
| `user` | int | — | Administrator only: ID of the user whose personal lists you need. |
| `gang` | int | — | Administrator only: ID of the team whose lists you need. |

<a id="list-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/list.json?id={token}' \
  --data-urlencode 'type=2' \
  --data-urlencode 'show=20'
```

<a id="list-response"></a>
### Response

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
      "periods": [
        10800,
        21600,
        43200,
        86400,
        259200,
        604800
      ],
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

| Field | Description |
| --- | --- |
| `data` | Lists keyed by list ID. The fields are described in [List data](#record). |
| `nav` | Pagination data, the fields are listed below. Returned only if the request has the `show` parameter. |
| `dataset` | Reference data in your interface language: `types` - names of the [list kinds](#kinds), `periods` - names of the [update periods](#periods). |

Inside `nav`, the data is an object with these fields:

| Field | Description |
| --- | --- |
| `total` | Total number of lists matching the request. |
| `page` | Page number. |
| `pages` | Number of pages. |
| `show` | Lists per page. |

<a id="list-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `bad-type` | Invalid list kind. |
| `bad-user` | Invalid user ID. |
| `bad-gang` | Invalid team ID. |

<a id="show"></a>
## blacklist/show - List entries

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/show.json?id={token}`
- Team: `https://domain.com/api/blacklist/show.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/show.json?id={token}&scope=admin`

Returns the entries of one list page by page. Use the search to find out whether an address is in the list and which subnet blocks it.

<a id="show-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `search` | string | — | Address or text to search for, depending on the list kind. |
| `comment` | int | — | [Reason code](#reasons) of the entries to get. |
| `type` | int | — | [Header ID](#headers) of the entries to get. Header lists only. |
| `page` | int | — | Page number, default `1`. |
| `show` | int | — | Entries per page, up to 1000, default `50`. |
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

What `search` finds in lists of each kind:

| List kind | What it finds |
| --- | --- |
| IP addresses | The entry with this address. |
| IP networks, IPv6 addresses | All subnets that contain this address. |
| Headers | Entries whose content includes this text. |

<a id="show-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/show.json?id={token}' \
  --data-urlencode 'list=12' \
  --data-urlencode 'search=12.34.56.78'
```

<a id="show-response"></a>
### Response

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
    }
  },
  "nav": {
    "total": 1,
    "page": 1,
    "pages": 1,
    "show": 50
  },
  "dataset": {
    "list": {
      "id": 12,
      "name": "My proxies",
      "type": 2,
      "size": 150
    },
    "comments": {
      "1": "Public list",
      "2": "Suspicious",
      "3": "Corporate"
    }
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Entries keyed by entry ID. The fields are described in [Entry data](#entry). |
| `nav` | Pagination data: total number of entries `total`, page number `page`, number of pages `pages` and entries per page `show`. |
| `dataset` | List data and reference data, the fields are listed below. |

Inside `dataset`, the data is an object with these fields. The example shows a shortened version:

| Field | Description |
| --- | --- |
| `list` | List settings. All fields are described in [List data](#record). |
| `comments` | Names of the [reason codes](#reasons) in your interface language. |
| `headers` | Names of the [headers](#headers) keyed by ID. Header lists only. |

<a id="show-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-list` | The list ID is missing. |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |
| `bad-search` | The IP address to search for is invalid. |
| `bad-comment` | Invalid reason code. |
| `bad-type` | Invalid header ID. |
| `bad-user` | Invalid user ID. |
| `bad-gang` | Invalid team ID. |

<a id="add"></a>
## blacklist/add - Create a list

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/add.json?id={token}`
- Team: `https://domain.com/api/blacklist/add.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/add.json?id={token}&scope=admin`

Creates an empty blacklist. A personal or team list is active right away but is not used by default. To make it work in all campaigns with no lists selected, turn on the `default` parameter in [Edit a list](#edit).

A system list is hidden when created. Once you have filled it, activate it with the `status` parameter.

<a id="add-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | yes | List name, up to 100 characters. |
| `type` | int | yes | [List kind](#kinds), 1 to 4. |
| `user` | int | — | Administrator only: ID of the user who will own the list. |
| `gang` | int | — | Administrator only: ID of the team that will own the list. In the administrator workspace without `user` and `gang`, a system list is created. |

<a id="add-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/add.json?id={token}' \
  --data-urlencode 'name=Corporate networks' \
  --data-urlencode 'type=2'
```

<a id="add-response"></a>
### Response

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
    "size": 0
  }
}
```

| Field | Description |
| --- | --- |
| `data` | The created list. The example shows the main fields. All of them are described in [List data](#record). |

<a id="add-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-name` | The list name is missing. |
| `bad-type` | The list kind is missing or invalid. |
| `bad-user` | There is no user with this ID. |
| `bad-gang` | There is no team with this ID. |

<a id="edit"></a>
## blacklist/edit - Edit a list

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/edit.json?id={token}`
- Team: `https://domain.com/api/blacklist/edit.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/edit.json?id={token}&scope=admin`

Changes the settings of a list. Pass only the parameters you want to change: the others keep their values. The new settings take effect immediately.

<a id="edit-params"></a>
### Parameters

**Main settings**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `name` | string | — | List name, up to 100 characters. |
| `status` | bool | — | Activate the list. A hidden list cannot be selected in a campaign. |
| `default` | bool | — | Use the list by default in all campaigns with no lists selected. |

**Loading from a URL**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `auto` | bool | — | Update the list automatically from the file at `url`. For a supplier list, this turns its updates on. |
| `url` | string | — | URL of a CSV file with entries, up to 500 characters. |
| `period` | int | — | [Update period](#periods) in seconds. Required when you turn on `auto`. |

**Administrator only**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `key` | string | — | Access key of the supplier list. If the `private` field is `true`, pass the key together with `auto=1` to update the list. |
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

<a id="edit-request"></a>
### Request

Use the list by default

```bash
curl 'https://domain.com/api/blacklist/edit.json?id={token}' \
  --data-urlencode 'list=13' \
  --data-urlencode 'status=1' \
  --data-urlencode 'default=1'
```

Loading from a URL

```bash
curl 'https://domain.com/api/blacklist/edit.json?id={token}' \
  --data-urlencode 'list=13' \
  --data-urlencode 'auto=1' \
  --data-urlencode 'url=https://example.com/corp-nets.csv' \
  --data-urlencode 'period=86400'
```

<a id="edit-response"></a>
### Response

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
    "size": 0
  }
}
```

Loading setup error

```json
{
  "status": "error",
  "error": "bad-period",
  "message": "Choose an update period from the list."
}
```

| Field | Description |
| --- | --- |
| `data` | The updated list. The example shows the main fields. All of them are described in [List data](#record). |
| `message` | Explanation in your interface language. Returned only with the `bad-url`, `bad-period`, `target` and `limit` errors. |

<a id="edit-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-list` | The list ID is missing. |  |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |  |
| `bad-name` | The list name is empty. |  |
| `bad-url` | The file URL is missing or invalid. | Check the [URL requirements](#mirror). |
| `bad-period` | The update period is missing or not allowed for this list. | Choose a value from the `periods` field of the list. |
| `target` | The tracker itself adds blocked addresses to this list, so it cannot be loaded from a URL. | Create a separate list for loading. |
| `limit` | 5 lists are already loaded from URLs. | Turn off loading for one of them. |
| `bad-user` | Invalid user ID. |  |
| `bad-gang` | Invalid team ID. |  |

<a id="mirror"></a>
### Loading a list from a URL

If you maintain a list on your own server or in another service, the tracker can load it regularly by itself. Publish a [CSV file](#csv) and pass the `auto`, `url` and `period` parameters. The first load runs shortly after the setup. You can see its result in the `update`, `check` and `fail` fields of the list.

> [!WARNING]
> **Important!** When loaded, the list becomes an exact copy of the file: all entries that are not in the file are deleted.

- While loading is on, you cannot change entries manually. To be able to edit them again, pass `auto=0`. The entries stay in the list.
- The URL must be public and start with `http` or `https`, with no login or password. Only ports 80 and 443 are allowed.
- A user or a team can load up to 5 lists from URLs. A file can be up to 8 MB and 200000 entries, or 500 entries for a header list.
- For system lists, the number of such lists and of entries is not limited, and a file can be up to 256 MB.
- The file is not loaded if it has no valid lines or if more than 10% of its lines are invalid. In that case the list does not change.
- After failed attempts, the tracker requests the file less often.

<a id="periods"></a>
### Update periods

Update period `period`:

| Value | Description |
| --- | --- |
| `600` | 10 minutes, system lists only. |
| `1800` | 30 minutes, system lists only. |
| `3600` | 1 hour, system lists only. |
| `10800` | 3 hours. |
| `21600` | 6 hours. |
| `43200` | 12 hours. |
| `86400` | 1 day. |
| `259200` | 3 days. |
| `604800` | 1 week. |

<a id="del"></a>
## blacklist/del - Delete a list

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/del.json?id={token}`
- Team: `https://domain.com/api/blacklist/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/del.json?id={token}&scope=admin`

Deletes a list with all its entries. A deleted list cannot be restored. Campaigns that had it selected stop using it.

A deleted supplier list comes back with the next update, but hidden. If you do not need such a list, just turn it off in [Edit a list](#edit).

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/del.json?id={token}' \
  --data-urlencode 'list=13'
```

<a id="del-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 13
  }
}
```

| Field | Description |
| --- | --- |
| `data` | An object where `id` is the ID of the deleted list. |

<a id="del-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-list` | The list ID is missing. |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |
| `bad-user` | Invalid user ID. |
| `bad-gang` | Invalid team ID. |

<a id="block"></a>
## blacklist/block - Add an entry

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/block.json?id={token}`
- Team: `https://domain.com/api/blacklist/block.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/block.json?id={token}&scope=admin`

Adds one entry to a blacklist. Depending on the [list kind](#kinds), it can block IP addresses and subnets or headers.

If the same address, subnet or header is already in the list, the function does not create a duplicate but updates the existing entry with the fields you pass. This is how you can extend its expiry time.

<a id="block-params"></a>
### Parameters

**Main fields**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `comment` | int | — | Comment on the entry (see [reason codes](#reasons)), default `0`. |
| `ttl` | int | — | Expiry time of the entry as a Unix timestamp, default `0` - never expires. After this time, the entry is deleted. |

**Address or subnet**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `ip` | string | — | IP address or any address of the subnet to block. Required for lists of addresses and subnets. |
| `size` | int | — | Subnet size: 8 to 31 for IPv4 and 32 to 128 for IPv6 (we recommend 24 for IPv4 and 64 for IPv6). Required for lists of IPv4 subnets and IPv6 addresses. |

**Header**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `value` | string | — | Header content or regular expression, up to 250 characters. Required for header lists. |
| `type` | int | — | [Header ID](#headers) to check. Required for header lists. |
| `regexp` | bool | — | Match by regular expression instead of by substring. Write the expression with delimiters, for example `/bot\d+/i`. |
| `white` | bool | — | Create a whitelist rule: block the visit if the header is missing or does not match the given content. |

**Administrator only**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

<a id="block-request"></a>
### Request

Subnet

```bash
curl 'https://domain.com/api/blacklist/block.json?id={token}' \
  --data-urlencode 'list=13' \
  --data-urlencode 'ip=12.34.56.0' \
  --data-urlencode 'size=24' \
  --data-urlencode 'comment=3'
```

Header

```bash
curl 'https://domain.com/api/blacklist/block.json?id={token}' \
  --data-urlencode 'list=14' \
  --data-urlencode 'value=HeadlessChrome' \
  --data-urlencode 'type=1' \
  --data-urlencode 'comment=6'
```

<a id="block-response"></a>
### Response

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

Header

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
    "added": true
  }
}
```

| Field | Description |
| --- | --- |
| `data` | The added or updated entry. The fields are described in [Entry data](#entry). |
| `data.added` | `true` if a new entry was added, `false` if an existing one was updated. |

<a id="block-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-list` | The list ID is missing. |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |
| `locked` | The entries of this list are updated automatically and cannot be changed manually. |
| `no-ip` | The IP address is missing. |
| `no-value` | The header content is missing. |
| `bad-ip` | Invalid IP address, or an address from a private or reserved range. |
| `bad-size` | Invalid subnet size. |
| `bad-value` | The header content is empty, longer than 250 characters or not UTF-8. |
| `bad-type` | Invalid header ID. |
| `bad-user` | Invalid user ID. |
| `bad-gang` | Invalid team ID. |

<a id="remove"></a>
## blacklist/remove - Remove an entry

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/remove.json?id={token}`
- Team: `https://domain.com/api/blacklist/remove.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/remove.json?id={token}&scope=admin`

Removes one entry from a list by its ID. To find the ID, use the search in [List entries](#show).

<a id="remove-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `item` | int | yes | Numeric entry ID. |
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

<a id="remove-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/remove.json?id={token}' \
  --data-urlencode 'list=13' \
  --data-urlencode 'item=503'
```

<a id="remove-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 503
  }
}
```

| Field | Description |
| --- | --- |
| `data` | An object where `id` is the ID of the removed entry. |

<a id="remove-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-list` | The list ID is missing. |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |
| `locked` | The entries of this list are updated automatically and cannot be changed manually. |
| `no-item` | The entry ID is missing. |
| `bad-item` | There is no entry with this ID in the list. |
| `bad-user` | Invalid user ID. |
| `bad-gang` | Invalid team ID. |

<a id="change"></a>
## blacklist/change - Change an entry

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/change.json?id={token}`
- Team: `https://domain.com/api/blacklist/change.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/change.json?id={token}&scope=admin`

Changes one entry of a list by its ID. Pass only the fields you want to change: the others keep their values. The values must meet the same requirements as in [Add an entry](#block).

<a id="change-params"></a>
### Parameters

**Main fields**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `item` | int | yes | Numeric entry ID. |
| `comment` | int | — | Comment on the entry (see [reason codes](#reasons)). |
| `ttl` | int | — | Expiry time of the entry as a Unix timestamp, `0` - never expires. |

**Address or subnet**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `ip` | string | — | IP address or any address of the subnet. |
| `size` | int | — | Subnet size. |

**Header**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `value` | string | — | Header content or regular expression. |
| `type` | int | — | [Header ID](#headers) to check. |
| `regexp` | bool | — | Match by regular expression instead of by substring. |
| `white` | bool | — | Make this a whitelist rule: block the visit if the header is missing or does not match the given content. |

**Administrator only**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

<a id="change-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/change.json?id={token}' \
  --data-urlencode 'list=13' \
  --data-urlencode 'item=503' \
  --data-urlencode 'comment=7' \
  --data-urlencode 'ttl=1893456000'
```

<a id="change-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | The updated entry. The fields are described in [Entry data](#entry). |

<a id="change-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-list` | The list ID is missing. |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |
| `locked` | The entries of this list are updated automatically and cannot be changed manually. |
| `no-item` | The entry ID is missing. |
| `bad-item` | There is no entry with this ID in the list. |
| `bad-ip` | Invalid IP address, or an address from a private or reserved range. |
| `bad-size` | Invalid subnet size. |
| `bad-value` | The header content is empty, longer than 250 characters or not UTF-8. |
| `bad-type` | Invalid header ID. |
| `duplicate` | The list already contains exactly the same entry. |
| `bad-user` | Invalid user ID. |
| `bad-gang` | Invalid team ID. |

<a id="clean"></a>
## blacklist/clean - Clear a list

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/clean.json?id={token}`
- Team: `https://domain.com/api/blacklist/clean.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/clean.json?id={token}&scope=admin`

Deletes all entries of a list but keeps the list and its settings. Deleted entries cannot be restored, so we recommend saving them with [export](#export) first.

<a id="clean-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

<a id="clean-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/clean.json?id={token}' \
  --data-urlencode 'list=13'
```

<a id="clean-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 13,
    "del": 150
  }
}
```

| Field | Description |
| --- | --- |
| `data` | An object where `id` is the list ID and `del` is the number of deleted entries. |

<a id="clean-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-list` | The list ID is missing. |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |
| `locked` | The entries of this list are updated automatically and cannot be changed manually. |
| `bad-user` | Invalid user ID. |
| `bad-gang` | Invalid team ID. |

<a id="import"></a>
## blacklist/import - Import entries

**Method**: POST

- User: `https://domain.com/api/blacklist/import.json?id={token}`
- Team: `https://domain.com/api/blacklist/import.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/import.json?id={token}&scope=admin`

Adds entries from a [CSV file](#csv) to a list. Matching entries are updated, and the other entries in the list are kept. To replace the contents of the list completely, [clear](#clean) it first.

Invalid lines in the file are skipped, and the response shows how many there were. The file can be up to 8 MB, or up to 256 MB for system lists. The tracker server may set a lower upload limit.

> [!WARNING]
> **Important!** The comment and expiry time of matching entries are replaced with the values from the file. If a line has no `ttl`, the entry never expires.

<a id="import-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `import` | file | yes | CSV file with entries. |
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

<a id="import-request"></a>
### Request

```bash
curl 'https://domain.com/api/blacklist/import.json?id={token}' \
  --form-string 'list=13' \
  -F 'import=@nets.csv'
```

<a id="import-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Import results, the fields are listed below. |

Inside `data`, the results are an object with these fields:

| Field | Description |
| --- | --- |
| `add` | Number of added entries. |
| `upd` | Number of updated entries. |
| `bad` | Number of invalid lines skipped. |
| `del` | Number of removed duplicates. Header lists only, always `0` for other lists. |
| `size` | Total number of entries in the list after the import. |

<a id="import-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-list` | The list ID is missing. |  |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |  |
| `locked` | The entries of this list are updated automatically and cannot be changed manually. |  |
| `no-file` | No file was uploaded. | Pass the file in the `import` field in `multipart/form-data` format. |
| `bad-file` | The uploaded file could not be read. |  |
| `limit` | The file is larger than allowed. | Split the file into parts. |
| `bad-user` | Invalid user ID. |  |
| `bad-gang` | Invalid team ID. |  |

<a id="export"></a>
## blacklist/export - Export entries

**Method**: GET, POST

- User: `https://domain.com/api/blacklist/export.json?id={token}`
- Team: `https://domain.com/api/blacklist/export.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/blacklist/export.json?id={token}&scope=admin`

Downloads all entries of a list as a [CSV file](#csv). You can load this file into another list of the same kind with [import](#import).

<a id="export-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `list` | int | yes | Numeric list ID. |
| `user` | int | — | Administrator only: ID of the user who owns the list. |
| `gang` | int | — | Administrator only: ID of the team that owns the list. |

<a id="export-request"></a>
### Request

```bash
curl -o filter-net-13.csv 'https://domain.com/api/blacklist/export.json?id={token}' \
  --data-urlencode 'list=13'
```

<a id="export-response"></a>
### Response

The function returns a CSV file on success, or an object with an error code on failure. The file name consists of the list kind and ID, for example `filter-net-13.csv`.

<a id="export-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-list` | The list ID is missing. |
| `bad-list` | There is no list with this ID, or it is not available in this workspace. |
| `bad-user` | Invalid user ID. |
| `bad-gang` | Invalid team ID. |

<a id="csv"></a>
## CSV file format

The same format is used for [import](#import), [export](#export) and [loading from a URL](#mirror). The file is in UTF-8, columns are separated by commas, and header content is enclosed in quotes. No line with column names is needed. Import and loading from a URL also accept files separated by semicolons or tabs.

The column order depends on the [list kind](#kinds), and the column contents match the [entry](#entry) fields:

| List kind | Columns |
| --- | --- |
| IP addresses | `ip`, `comment`, `ttl` |
| IP networks | `ip`, `size`, `comment`, `ttl` |
| IPv6 addresses | `ip`, `size`, `comment`, `ttl` |
| Headers | `value`, `type`, `regexp`, `comment`, `ttl`, `white` |

The `regexp` and `white` columns contain `0` or `1`. You can omit the last columns: `0` is saved for them.

**Sample file with IPv4 subnets:**

```
12.34.56.0,24,3,0
78.90.0.0,16,2,1893456000
```

**Sample file with headers:**

```
"HeadlessChrome",1,0,6,0,0
"/^python-requests\/\d+/i",1,1,9,0,0
```

<a id="kinds"></a>
## List kinds

List kind `type`:

| Value | Description |
| --- | --- |
| `1` | IP addresses: single IPv4 addresses. |
| `2` | IP networks: IPv4 address ranges, subnet size from 8 to 31. |
| `3` | IPv6 addresses: IPv6 subnets, size from 32 to 128. Specify a single address as a subnet of size 128. |
| `4` | Headers: rules for the content of request headers. |

<a id="reasons"></a>
## Reason codes

The `comment` field helps you remember later why you blocked an address. It does not affect the check result:

| Value | Description |
| --- | --- |
| `0` | No reason given (default). |
| `1` | Public list. |
| `2` | Suspicious. |
| `3` | Corporate. |
| `4` | Different User-Agent. |
| `5` | GEO error. |
| `6` | Header error. |
| `7` | Multiple errors. |
| `8` | Bad request. |
| `9` | Bot. |

You can also use your own codes up to 255, but they have no name in the interface.

<a id="headers"></a>
## Header IDs

The `type` of the header whose content the entry checks:

| Value | Description |
| --- | --- |
| `1` | User-Agent |
| `2` | Accept |
| `3` | Accept-Charset |
| `4` | Accept-Encoding |
| `5` | Accept-Language |
| `6` | Authorization |
| `7` | Cache-Control |
| `8` | Connection |
| `9` | Content-Disposition |
| `10` | Date |
| `11` | Expect |
| `12` | From |
| `13` | Host |
| `14` | If-Match |
| `15` | If-Modified-Since |
| `16` | If-None-Match |
| `17` | If-Range |
| `18` | If-Unmodified-Since |
| `19` | Max-Forwards |
| `20` | Pragma |
| `21` | Proxy-Authorization |
| `22` | Range |
| `23` | Referer |
| `24` | TE |
| `25` | Trailer |
| `26` | Transfer-Encoding |
| `27` | Upgrade |
| `28` | Via |
| `30` | X-Forwarded-For |
| `31` | X-Purpose |
| `32` | X-FB-HTTP-Engine |
| `33` | X-Frame-Options |
| `34` | X-WAP-Profile |
| `35` | X-Real-IP |
| `36` | Client-IP |
| `37` | CF-Connecting-IP |
| `40` | Priority |
| `41` | Sec-Fetch-Mode |
| `42` | Sec-Fetch-Site |
| `43` | Sec-Fetch-Dest |
| `44` | Sec-Fetch-User |
| `45` | Sec-CH-UA |
| `46` | Sec-CH-UA-Mobile |
| `47` | Sec-CH-UA-Platform |
| `48` | DNT |
| `49` | Origin |
| `50` | Upgrade-Insecure-Requests |
| `51` | Save-Data |
| `52` | X-Forwarded-Host |
| `53` | X-Forwarded-Proto |
| `54` | X-Client-CF-ASN |
| `100` | Remote Address |
| `101` | Remote Port |
| `102` | Request Method |
| `103` | Request URI |
| `104` | Request Query String |
| `106` | Request Scheme |
