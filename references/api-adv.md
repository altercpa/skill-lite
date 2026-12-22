# Ad spend import API

The ad spend import API manages integrations that pull expense statistics from ad networks on a schedule. An integration writes the cost onto tracker clicks just like the [manual expense import](api-tracker.md), only automatically.

Each integration works through the connector of its network: Facebook, TikTok, BIGO Ads, VK, MGid, LuckyAds, Dolphin, Dolphin Cloud, FBtool, MixAdvert or AdPartner. In your account the same integrations are set up in the Spend section, see [Spend analytics](../docs/en/spend.md#auto). The functions do not depend on your plan: they never return `unpaid`. The token, request format, errors and workspaces are described in [API interface](api.md).

An integration belongs either to one user or to a whole team: the team workspace does not show the members' personal integrations. The `scope` parameter picks the workspace, see [Workspaces and permissions](api.md#scope):

- `user` (default) - the integrations of the token's owner.
- `gang` or `team` - the team's integrations, for the team lead. A `user` parameter, if passed, must be a team member and does not narrow the result.
- `admin` (or `sys`) - every integration in the tracker, for administrators. The `user` and `gang` parameters narrow the [list](#list) and the [log](#log), and set the owner on [creation](#add).

To connect a new integration:

1. Pick a code from the [connector types](#types).
2. [Create](#add) the integration with this type and a name. It starts disabled, and its type cannot be changed later.
3. Open the [form](#form): it shows which credentials and settings the connector needs.
4. [Edit](#edit) the integration: fill them in and pass `status=1`.
5. Watch it in the [list](#list) and the [log](#log). [Run now](#update) starts a check without waiting for the schedule.

<a id="types"></a>
## Connector types

**User URL**: `https://domain.com/api/adv/types.json?id={token}`

**Team URL**: `https://domain.com/api/adv/types.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/types.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the connectors the tracker imports expenses through: the type code and the name. The other functions take the type code in the `type` parameter. The list is the same for everyone; the names come in the interface language of the token's owner, sorted by name. Here `scope` only checks that you have access to the workspace.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Connector names keyed by type code, see the list below. |

Error codes:

- `scope` - the workspace is not available to you.

Type codes in `data`:

- `facebook` - FB: Facebook
- `tiktok` - TikTok Ads
- `bigo` - BIGO Ads
- `dolphin` - FB: Dolphin
- `dolphincl` - FB: Dolphin Cloud
- `fbtool` - FB: FBtool
- `mgid` - MGid
- `mixadvert` - MixAdvert
- `adpartner` - AdPartner
- `luckyads` - LuckyAds
- `vk` - VK: VKontakte

The credentials and settings of each type are described in [Connectors](#connectors).

**Request example:**

```bash
curl "https://domain.com/api/adv/types.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "adpartner": "AdPartner",
        "bigo": "BIGO Ads",
        "dolphin": "FB: Dolphin",
        "dolphincl": "FB: Dolphin Cloud",
        "fbtool": "FB: FBtool",
        "facebook": "FB: Facebook",
        "luckyads": "LuckyAds",
        "mgid": "MGid",
        "mixadvert": "MixAdvert",
        "tiktok": "TikTok Ads",
        "vk": "VK: VKontakte"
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

<a id="tags"></a>
## Spend matching tags

**User URL**: `https://domain.com/api/adv/tags.json?id={token}`

**Team URL**: `https://domain.com/api/adv/tags.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/tags.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the click fields that can hold the ad ID. These are the values of the integration's `field` setting.

The connector gets the ad ID from the ad network and looks for clicks that have it in the chosen field. So in your links, pass the ad ID in exactly that field. The list is the same for everyone; `scope` only checks that you have access to the workspace.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Field names. The position in the list is the `field` value, counting from `0`. |

Error codes:

- `scope` - the workspace is not available to you.

Values of `data` (position - field):

- `0` - `utm_content`
- `1` - `utm_term`
- `2` - `utm_medium`
- `3` - `utm_campaign`
- `4` - `utm_source`
- `5` - `domain`
- `6` - `subid`
- `7` - `flow`
- `8` - `way`
- `9` - `customer`

**Request example:**

```bash
curl "https://domain.com/api/adv/tags.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": [
        "utm_content", "utm_term", "utm_medium", "utm_campaign", "utm_source",
        "domain", "subid", "flow", "way", "customer"
    ]
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "scope"
}
```

<a id="list"></a>
## Integrations list

**User URL**: `https://domain.com/api/adv/list.json?id={token}`

**Team URL**: `https://domain.com/api/adv/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/list.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the integrations of the workspace, filtered and paginated. An integration must match every filter passed. Active integrations come first, then the rest, each group sorted by name.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: only this user's integrations. |
| `gang` | For `scope=admin`: only this team's integrations. With both `user` and `gang`, an integration must match both. |
| `type` | Connector type code, case-insensitive. An unknown code is ignored and no filter is applied. |
| `search` | Search by integration name. Every word must be found, part of a word is enough. A query shorter than two characters is ignored. |
| `page` | Page number, starting from `1`. Default: `1`. |
| `show` | Page size. Default: `0`, all records at once; `page` then has no effect. |

For `scope=admin` without `user` and `gang` every integration of the tracker is returned.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `total` | How many integrations match the filters, across all pages. |
| `page` | Current page. |
| `show` | Page size. |
| `data` | Integrations keyed by their IDs. An empty array if nothing is found. |

Error codes:

- `scope` - the workspace is not available to you.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Integration ID. |
| `name` | Integration name. |
| `status` | Integration status, values below. |
| `type` | Connector type code. |
| `typename` | Connector name in the interface language of the token's owner. |
| `last` | Unix time of the last scheduled check. `0` if there has been none yet. |
| `next` | Unix time of the next scheduled check. `0` for a new integration. |

Values of `status`:

- `0` - disabled, the scheduler skips it.
- `1` - active.

**Request example:**

```bash
curl "https://domain.com/api/adv/list.json?id={token}&type=facebook&show=20"
```

**Successful response example:**

```json
{
    "status": "ok",
    "total": 2,
    "page": 1,
    "show": 20,
    "data": {
        "12": {
            "id": 12,
            "name": "FB main",
            "status": 1,
            "type": "facebook",
            "typename": "FB: Facebook",
            "last": 1752600000,
            "next": 1752610800
        },
        "15": {
            "id": 15,
            "name": "FB test",
            "status": 0,
            "type": "facebook",
            "typename": "FB: Facebook",
            "last": 0,
            "next": 0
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

<a id="form"></a>
## Integration form

**User URL**: `https://domain.com/api/adv/form.json?id={token}`

**Team URL**: `https://domain.com/api/adv/form.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/form.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns in one call everything needed for the edit form of an integration: the saved fields, the connector settings and the reference lists for the drop-downs. Credentials come in clear text, as saved.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |
| `adv` | Required. Integration ID. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The integration and the descriptions of its connector settings, fields below. |
| `dataset` | Reference lists for the form, fields below. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - the `adv` parameter is missing or `0`.
- `not-found` - no integration has this ID, or its connector type is no longer available.
- `access` - the integration is outside your workspace: it belongs to another user or team.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Integration ID. |
| `type` | Connector type code. Set at creation and never changes. |
| `typename` | Connector name in the interface language of the token's owner. |
| `status` | `1` - active, `0` - disabled. |
| `name` | Integration name. |
| `url` | Credential: address. Used only if listed in `dataset.auths`. |
| `login` | Credential: login. Used only if listed in `dataset.auths`. |
| `pass` | Credential: password. Used only if listed in `dataset.auths`. |
| `user` | Credential: user or account ID. Used only if listed in `dataset.auths`. |
| `api` | Credential: API key or token. Used only if listed in `dataset.auths`. |
| `key` | Credential: secret key. Used only if listed in `dataset.auths`. |
| `repeat` | Check frequency, values below. |
| `period` | The report period requested on each check, values below. |
| `unique` | `1` - expenses go to unique clicks only, `0` - to all clicks. `1` for a new integration. |
| `valid` | `1` - expenses go to target clicks only, that is, clicks not filtered out, `0` - to all clicks. `1` for a new integration. |
| `source` | Expenses go only to clicks with this `utm_source`. Empty - to all clicks. |
| `field` | The click field that holds the ad ID, see [Spend matching tags](#tags). |
| `meta` | The saved connector settings: an object keyed by setting name without the connector prefix, such as `mode` and `proxy`. `null` until the settings are saved for the first time. |
| `fields` | Descriptions of the connector settings, fields below. An empty array if the connector has no settings. |
| `desc` | Setup instructions in the interface language of the token's owner: where to get the credentials and which period and frequency to choose. May contain simple HTML such as links. |

All six credential fields are always returned, even those the connector does not use. `dataset.auths` tells you which ones it needs.

Values of `repeat` (check frequency):

- `0` - Once a day (every 24 hours)
- `1` - Each hour
- `2` - Once 3 hours (every 3 hours)
- `3` - Twice a day (every 12 hours)
- `4` - 3 times per day (every 8 hours)
- `5` - Once 3 days (every 72 hours)

The interval is counted from the previous check and varies randomly by 10% either way. The scheduler runs every ten minutes, so a check may start a little late.

Values of `period` (the days requested from the network):

- `0` - Today: the current day.
- `1` - Yesterday: the previous day only.
- `2` - Today and yesterday: the previous day and the current day.
- `3` - 3 days: the three previous days and the current day.
- `4` - 1 week: the six previous days and the current day.

Each `fields` item describes one connector setting:

| Field | Description |
| --- | --- |
| `type` | Input type: `text`, `textarea`, `select` or `checkbox`. |
| `name` | Parameter name for [Edit integration](#edit). |
| `head` | Label of the setting. |
| `descr` | Hint. Missing if the connector gives none. |
| `value` | Current value. `null` if the setting has not been saved and has no default. Missing for `checkbox`. |
| `checked` | For `checkbox` only: `1` if the box is checked, `null` if not. |
| `options` | For `select` only: the choices. For a list, pass the position of the choice. For an object, such as currencies or campaign statuses, pass the key. |

Fields of `dataset`:

| Field | Description |
| --- | --- |
| `auths` | The credentials the connector uses: some of `url`, `user`, `login`, `pass`, `api` and `key`. |
| `tags` | The same list as in [spend matching tags](#tags). |
| `repeats` | Labels of the `repeat` values, position = value. |
| `periods` | Labels of the `period` values, position = value. |

The credentials and settings of each connector are described in [Connectors](#connectors).

**Request example:**

```bash
curl "https://domain.com/api/adv/form.json?id={token}&adv=12"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12,
        "type": "facebook",
        "typename": "FB: Facebook",
        "status": 1,
        "name": "FB main",
        "url": "",
        "login": "",
        "pass": "",
        "user": "",
        "api": "EAAB...",
        "key": "",
        "repeat": 4,
        "period": 2,
        "unique": 1,
        "valid": 1,
        "source": "",
        "field": 0,
        "meta": { "mode": 0, "proxy": "", "pauth": "" },
        "fields": [
            { "type": "select", "name": "facebook_mode", "head": "Contains", "value": 0, "options": [ "ID of ad", "ID of adset", "ID of campaign" ] },
            { "type": "text", "name": "facebook_proxy", "head": "Proxy for requests", "descr": "Specify the protocol, IP address and port, for example: socks5://1.2.3.4:56", "value": "" },
            { "type": "text", "name": "facebook_pauth", "head": "Proxy authorization", "descr": "Specify the login and password separated by a colon, for example: user:pass", "value": "" }
        ],
        "desc": "To integrate with Facebook directly, provide your API token. Register on developers.facebook.com, create an application like Other - Business. After creation, go to the Marketing API, in the Tools section, check all the boxes and click Get Token. The recommended review period is yesterday and today. The recommended check frequency is three times a day."
    },
    "dataset": {
        "auths": [ "api" ],
        "tags": [ "utm_content", "utm_term", "utm_medium", "utm_campaign", "utm_source", "domain", "subid", "flow", "way", "customer" ],
        "repeats": [ "Once a day", "Each hour", "Once 3 hours", "Twice a day", "3 times per day", "Once 3 days" ],
        "periods": [ "Today", "Yesterday", "Today and yesterday", "3 days", "1 week" ]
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

<a id="add"></a>
## Create integration

**User URL**: `https://domain.com/api/adv/add.json?id={token}`

**Team URL**: `https://domain.com/api/adv/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/add.json?id={token}&scope=admin`

**Method**: GET or POST.

Creates an integration with just a connector type and a name. Pass the credentials, schedule and settings later to [Edit integration](#edit); the [form](#form) shows which of them the connector needs.

A new integration is disabled, with `status` set to `0`. The scheduler checks active integrations only, so it will not run until you pass `status=1` in an [edit](#edit). Other defaults: `repeat`, `period` and `field` are `0`, `unique` and `valid` are `1`, and the credentials are empty.

Request parameters:

| Field | Description |
| --- | --- |
| `type` | Required. Connector type code, see [Connector types](#types). Case-insensitive. |
| `name` | Integration name, up to 100 characters; longer names are cut. An empty name is saved too. |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). It decides the owner: the token's owner, the team lead's team or, for `admin`, the user or team given below. |
| `user` | For `scope=admin`: the owner of the new integration. |
| `gang` | For `scope=admin`: the team that owns the new integration. If both `user` and `gang` are passed, the team owns it. |

With `scope=gang` the owner is always your team.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The new integration, fields below. |

Error codes:

- `scope` - the workspace is not available to you.
- `bad-type` - `type` is empty or not a connector type code.
- `no-user` - for `scope=admin`: neither `user` nor `gang` is passed.
- `db` - the integration could not be saved.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | ID of the new integration. |
| `type` | Connector type code. |
| `name` | Integration name from the request. The cut to 100 characters does not show here. |

**Request example:**

```bash
curl "https://domain.com/api/adv/add.json?id={token}" -d type=facebook --data-urlencode "name=FB main"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 42,
        "type": "facebook",
        "name": "FB main"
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

<a id="edit"></a>
## Edit integration

**User URL**: `https://domain.com/api/adv/edit.json?id={token}`

**Team URL**: `https://domain.com/api/adv/edit.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/edit.json?id={token}&scope=admin`

**Method**: GET or POST.

Changes any part of an integration: the common fields, `status` included, and the connector settings. Every parameter except `adv` is optional, and only the ones you pass are saved. An explicit `0` or an empty string counts as passed. If the request has no known parameter, nothing changes and the function returns the integration as it is.

**Connector settings are saved as a whole.** Their names are the `name` values of `fields` in the [form](#form). If the request has at least one setting, all settings are rebuilt from the request instead of being merged with the saved ones. A setting you do not pass is reset to an empty value, or to `0` for a drop-down. For example, a request with only `facebook_mode` empties `facebook_proxy` and `facebook_pauth`. To change one setting, pass the whole set as the [form](#form) returned it. The only exception is `bigo_refresh`, see [Connectors](#connectors).

Request parameters:

| Field | Description |
| --- | --- |
| `adv` | Required. Integration ID. |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |
| `status` | `0` or an empty value disables the integration; `1` or any other value enables it, even the text `false`. |
| `name` | Integration name, up to 100 characters. |
| `url` | Credential: address. |
| `login` | Credential: login. |
| `pass` | Credential: password. |
| `user` | Credential: user or account ID. |
| `api` | Credential: API key or token. |
| `key` | Credential: secret key. |
| `period` | Report period, `0` to `4`, see the [form](#form). |
| `repeat` | Check frequency, `0` to `5`, see the [form](#form). |
| `unique` | `1` - expenses go to unique clicks only, `0` - to all clicks. An empty value counts as `0`, any other one as `1`, even the text `false`. |
| `valid` | `1` - expenses go to target clicks only, `0` - to all clicks. An empty value counts as `0`, any other one as `1`, even the text `false`. |
| `source` | Expenses go only to clicks with this `utm_source`, up to 250 characters. Empty - to all clicks. |
| `field` | The click field that holds the ad ID, `0` to `9`, see [Spend matching tags](#tags). |
| *connector settings* | Names from `fields` in the [form](#form), for example `facebook_mode`. Pass the whole set, see above. |

Text is saved without HTML tags, and quotation marks are stored as the codes `&#34;` and `&#39;`, so keep quotes out of credentials. `period`, `repeat` and `field` are saved as they come, without checking them against the lists, so pass only the listed values.

The connector `type` cannot be changed; passing it does nothing. Only `status` enables or disables an integration, there is no separate function for it.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The integration after the change, fields below. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - the `adv` parameter is missing or `0`.
- `not-found` - no integration has this ID, or its connector type is no longer available.
- `access` - the integration is outside your workspace: it belongs to another user or team.
- `db` - the changes could not be saved.

The fields of `data` are the same as in the [form](#form), minus `fields` and `desc`. Call the [form](#form) again to get the setting descriptions. Identify the connector by `type`: in this response `typename` may repeat the type code instead of the name.

**Request example:**

```bash
curl "https://domain.com/api/adv/edit.json?id={token}" -d adv=12 -d status=1 -d period=2 -d repeat=4 --data-urlencode "api=EAAB..."
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12,
        "type": "facebook",
        "typename": "FB: Facebook",
        "status": 1,
        "name": "FB main",
        "url": "",
        "login": "",
        "pass": "",
        "user": "",
        "api": "EAAB...",
        "key": "",
        "repeat": 4,
        "period": 2,
        "unique": 1,
        "valid": 1,
        "source": "",
        "field": 0,
        "meta": { "mode": 0, "proxy": "", "pauth": "" }
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "access"
}
```

<a id="update"></a>
## Run integration now

**User URL**: `https://domain.com/api/adv/update.json?id={token}`

**Team URL**: `https://domain.com/api/adv/update.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/update.json?id={token}&scope=admin`

**Method**: GET or POST.

Moves the next check of the integration to now. The scheduler runs every ten minutes and picks it up on its next run, without waiting for the `repeat` interval. The function does not run the check itself. The account interface has no such button.

The function does not enable the integration, and the scheduler skips a disabled one in any case. So pass `status=1` to [Edit integration](#edit) first.

Request parameters:

| Field | Description |
| --- | --- |
| `adv` | Required. Integration ID. |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The new schedule, fields below. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - the `adv` parameter is missing or `0`.
- `not-found` - no integration has this ID.
- `access` - the integration is outside your workspace: it belongs to another user or team.
- `db` - the change could not be saved.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Integration ID. |
| `next` | Unix time of the next check, that is, the current time. |

**Request example:**

```bash
curl "https://domain.com/api/adv/update.json?id={token}" -d adv=12
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12,
        "next": 1752614400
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

<a id="del"></a>
## Delete integration

**User URL**: `https://domain.com/api/adv/del.json?id={token}`

**Team URL**: `https://domain.com/api/adv/del.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/del.json?id={token}&scope=admin`

**Method**: GET or POST.

Deletes the integration together with its records in the [request log](#log).

Request parameters:

| Field | Description |
| --- | --- |
| `adv` | Required. Integration ID. |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |

A successful response has no `data` field. Expenses the integration has already written onto clicks stay.

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - the `adv` parameter is missing or `0`.
- `not-found` - no integration has this ID.
- `access` - the integration is outside your workspace: it belongs to another user or team.
- `db` - the integration could not be deleted.

**Request example:**

```bash
curl "https://domain.com/api/adv/del.json?id={token}" -d adv=12
```

**Successful response example:**

```json
{
    "status": "ok"
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "access"
}
```

<a id="log"></a>
## Integration request log

**User URL**: `https://domain.com/api/adv/log.json?id={token}`

**Team URL**: `https://domain.com/api/adv/log.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/adv/log.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the log of requests that connectors sent to the ad networks: use it to find out why an integration does not work. The newest records come first. Requests are stored as sent.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: only the records of this user's integrations. |
| `gang` | For `scope=admin`: only the records of this team's integrations. |
| `adv` | Integration ID: only its records. Without it, the records of every integration in the workspace. |
| `error` | Filter by result, values below. Without it, all records. |
| `page` | Page number, starting from `1`. Default: `1`. |
| `show` | Page size. Default: `0`, all records at once; `page` then has no effect. |

Values of `error`: `0` or an empty value - successful requests only, any other value such as `1` - failed requests only. If the parameter is not passed, there is no filter.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `total` | How many records match the filters, across all pages. |
| `page` | Current page. |
| `show` | Page size. |
| `data` | Log records keyed by their IDs. An empty array if nothing is found. |

Error codes:

- `scope` - the workspace is not available to you.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Record ID. |
| `adv` | ID of the integration that sent the request. |
| `time` | Unix time of the request. |
| `url` | Full request URL. |
| `post` | Request body, if there was one. |
| `reply` | Response body as received. |
| `cc` | Request options as JSON: headers, proxy and so on. |
| `error` | `1` if the response body was empty: such a request counts as failed. Otherwise `0`. |
| `status` | HTTP status of the response. `0` if the request did not complete. |
| `timer` | Request duration in seconds. |

**Request example:**

```bash
curl "https://domain.com/api/adv/log.json?id={token}&adv=14&error=1&show=20"
```

**Successful response example:**

```json
{
    "status": "ok",
    "total": 1,
    "page": 1,
    "show": 20,
    "data": {
        "501": {
            "id": 501,
            "adv": 14,
            "time": 1752610801,
            "url": "https://dolphin.example.com/new/campaigns",
            "post": "{\"users_ids\":[7],\"accounts_ids\":-1,\"cabs_ids\":-1,\"adsets_ids\":-1,\"campaigns_ids\":-1}",
            "reply": "",
            "cc": "{\"header\":[\"Content-type: application\\/json\",\"Authorization: 7-abc\"]}",
            "error": 1,
            "status": 0,
            "timer": 15.039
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

<a id="connectors"></a>
## Connectors

Each connector has its own credentials and settings. In the [form](#form), `auths` and `fields` show them, and `desc` tells where to get the keys. Pass the setting names to [Edit integration](#edit) as they are. Step-by-step setup for each network is in [Spend analytics](../docs/en/spend.md#example).

| Type | Name | Credentials | Settings |
| --- | --- | --- | --- |
| `facebook` | FB: Facebook | `api` - access token | `facebook_mode`, `facebook_proxy`, `facebook_pauth` |
| `tiktok` | TikTok Ads | `api` - long-term access token | `tiktok_mode`, `tiktok_accs`, `tiktok_proxy`, `tiktok_pauth` |
| `bigo` | BIGO Ads | `api` - Client ID, `key` - Secret | `bigo_refresh`, `bigo_mode` |
| `dolphin` | FB: Dolphin | `url` - address of your Dolphin server, `api` - the user's own token, not the administrator's | `dolphin_type`, `dolphin_cur` |
| `dolphincl` | FB: Dolphin Cloud | `api` - the token for integrations | `dolphin_type`, `dolphin_cur` |
| `fbtool` | FB: FBtool | `api` - API key | `fbtool_mode`, `fbtool_ast`, `fbtool_accs` |
| `mgid` | MGid | `login` - email, `pass` - password | none |
| `mixadvert` | MixAdvert | `login` - login, `api` - token from the API section | `mixadvert_mode` |
| `adpartner` | AdPartner | `api` - API key | none |
| `luckyads` | LuckyAds | `api` - token from the API section | `luckyads_mode`, `luckyads_cur` |
| `vk` | VK: VKontakte | `login` - client ID, `key` - secret key | `vk_mode`, `vk_reset` |

Settings:

| Field | Description |
| --- | --- |
| `*_mode`, `dolphin_type` | What the ID in the `field` click field belongs to: an ad, an ad set or a campaign. The values differ by connector, see the table below. The exact list is in `options`. |
| `facebook_proxy`, `tiktok_proxy` | Proxy for requests: protocol, address and port, for example `socks5://1.2.3.4:56`. |
| `facebook_pauth`, `tiktok_pauth` | Proxy login and password separated by a colon, for example `user:pass`. |
| `tiktok_accs` | Comma-separated IDs of the advertisers to take statistics for. |
| `fbtool_accs` | Comma-separated IDs of the accounts to take statistics for. Empty - all accounts. |
| `fbtool_ast` | Status of the campaigns to load: `all`, `active`, `paused` or `disapproved`. |
| `dolphin_cur`, `luckyads_cur` | Statistics currency: a lower-case code such as `usd` (default) or `eur`. All codes are in `options`. |
| `bigo_refresh` | The Refresh Token your BIGO Ads manager issued with the Client ID and Secret. |
| `vk_reset` | Checkbox: automatically delete outdated tokens on request. Any value except an empty one or `0` checks it; without the parameter it is cleared. |

Values of `*_mode` and `dolphin_type`:

| Setting | Values |
| --- | --- |
| `facebook_mode`, `fbtool_mode`, `bigo_mode` | `0` - ad, `1` - ad set, `2` - campaign |
| `tiktok_mode` | `0` - ad, `1` - ad group, `2` - campaign |
| `dolphin_type` | `0` - campaign, `1` - ad set, `2` - ad |
| `luckyads_mode` | `0` - campaign, `1` - ad set, `2` - ad |
| `mixadvert_mode` | `0` - campaign, `1` - teaser |
| `vk_mode` | `0` - banner, `1` - group, `2` - campaign |

In the [form](#form), the `value` of `mixadvert_mode` stays `null` even after saving. Look for the saved value in `meta`.

For `bigo`, the scheduled check keeps the access token, its expiry time and the current refresh token in `meta`. BIGO may issue a new refresh token, so `meta` can change without any [edit](#edit) on your side. An edit keeps these tokens if `bigo_refresh` is not passed or equals the saved value; a different value replaces them.
