# Ad spend import API

Ad spend import functions set the click price for your traffic and manage integrations that automatically download ad spend data from ad networks and analytics systems. These are the same integrations as in the "Spend" section of your account, read more in [Spend analytics](../docs/en/spend.md#auto).

The token, request format, errors and workspaces are described on the [API interface](api.md) page.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Ad spend import](#spend) | Set the click price for the ROI calculation |
| [Connector types](#types) | Find out which ad networks you can connect |
| [Tags for matching ad spend](#tags) | Find out which tag can carry the ad ID |
| [Integration list](#list) | Find integrations and see when they were checked |
| [Integration form](#form) | Get all settings of one integration |
| [Create an integration](#add) | Create an integration with an ad network |
| [Edit an integration](#edit) | Set the keys and the schedule, turn the integration on or off |
| [Run an unscheduled check](#update) | Start a check as soon as possible |
| [Delete an integration](#del) | Delete an integration and its log |
| [Integration request log](#log) | Find out why ad spend is not being downloaded |

<a id="spend"></a>
## tracker/spend - Ad spend import

**Method**: GET, POST

- User: `https://domain.com/api/tracker/spend.json?id={token}`
- Team: `https://domain.com/api/gangs/spend.json?id={token}`
- Administrator: `https://domain.com/api/tracker/spend.json?id={token}&scope=admin`

The function sets the click price for the traffic that matches your conditions. The tracker uses this price to calculate ROI. The request must include the `cpc`, `cost` or `zero` parameter and at least one condition: dates, flow, way, country, domain or tags. Pass the price and its conditions together: either in the address or in the request body.

> [!WARNING]
> **Important!** The new price replaces the old one on every click that matches the conditions, and the old prices cannot be restored. Empty or unreadable conditions and `filter` are ignored, so the price goes to every click the other conditions select. This is what happens with `from=abc`, `utm_source=`, `geo=`, `way=abc` or a mistyped flow code. A date of digits only is read as a Unix timestamp: `from=20261001` excludes no clicks, and `to=20261031` matches none. Check the conditions before you send the request.
>
> An administrator with `scope=admin` and without `user` or `gang` changes the clicks of all users. An empty `user`, `wm` or `gang`, or one that is not a number, is ignored too: the request then changes the clicks of the whole team or of all users. At the user address, an empty `gang` from a team lead changes only their own clicks.

<a id="spend-params"></a>
### Parameters

**Price**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `cost` | float | — | Total price of all clicks for the period, split equally between them. |
| `cpc` | float | — | Price of one click. |
| `zero` | bool | — | Reset the click price to zero. Pass `1` instead of `cpc` and `cost`. |
| `currency` | string | — | Three-letter ISO code of the click price currency, `usd` by default. Aliases: curr, cur |

**Conditions**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `from` | date | — | Start date of the period in the `YYYY-MM-DD` format, as a Unix timestamp or with a time, for example `2026-11-24 15:30:00`. |
| `to` | date | — | End date of the period in the same formats. |
| `flow` | string | — | Flow character code. You can pass several codes separated by commas. |
| `way` | string | — | Numeric ID of a way within the flow. You can pass several IDs separated by commas. |
| `geo` | string | — | Two-letter ISO code of the click country. |
| `domain` | string | — | Domain the click was recorded on. |
| `utm_source` | string | — | **UTM Source** tag the click was recorded with. |
| `utm_campaign` | string | — | **UTM Campaign** tag the click was recorded with. |
| `utm_content` | string | — | **UTM Content** tag the click was recorded with. |
| `utm_term` | string | — | **UTM Term** tag the click was recorded with. |
| `utm_medium` | string | — | **UTM Medium** tag the click was recorded with. |
| `subid` | string | — | **SubID** tag the click was recorded with. |
| `customer` | string | — | **Customer** tag the click was recorded with. |

**Narrowing the selection**

These parameters narrow the selection and work only together with conditions.

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `valid` | bool | — | Set the price for valid clicks only: target clicks that passed the filter. |
| `unique` | bool | — | Set the price for unique clicks only. |
| `filter` | int | — | Set the price only for clicks with the given [filter result](api-stats.md#filters), from `1` to `7`. |

**Several prices**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `batch` | list | — | Array of requests that set a price. POST only. |

**Workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Team and administrator only: ID of the user whose clicks you want to change. An administrator can also pass it without `scope`, then `any`, `0` or an empty value mean all users. |
| `wm` | int | — | Team only: ID of a member, the same as `user`. |
| `gang` | int | — | Team and administrator only: ID of the team whose clicks you want to change. A team lead can pass the ID of their team at the user address instead of calling the team address. An administrator needs `scope=admin` for another team: without it, the price goes to their own clicks or, if they are a team lead, to their own team's clicks. |

You can also update several prices with one request: put all the requests into the `batch` array and send it with POST. Each request in the array has its own price and conditions, and the workspace parameters are passed once, outside the array.

<a id="spend-request"></a>
### Request

One price

```bash
curl 'https://domain.com/api/tracker/spend.json?id={token}' \
  --data-urlencode 'flow=ef1c' \
  --data-urlencode 'from=2026-11-01' \
  --data-urlencode 'to=2026-11-07' \
  --data-urlencode 'cost=250' \
  --data-urlencode 'currency=usd'
```

Several prices

```bash
curl 'https://domain.com/api/tracker/spend.json?id={token}' \
  -H 'Content-Type: application/json' \
  --data-raw '{"batch": [{"flow": "face", "cost": 1984, "currency": "usd"}, {"from": "2020-04-04 00:00:00", "to": "2020-04-07 23:59:59", "cpc": 1.337, "currency": "eur"}]}'
```

<a id="spend-response"></a>
### Response

```json
{
  "status": "ok",
  "ok": 1,
  "bad": 0
}
```

| Field | Description |
| --- | --- |
| `ok` | Number of successful price requests: usually `1`, with `batch` it counts all requests of the array. A request without a price or without conditions is skipped, and a mistyped flow code does not count as a condition. With `cpc` or `zero`, a request succeeds even if no clicks match. |
| `bad` | Number of failed price requests, for example when no clicks match for a `cost` amount or all the conditions passed are empty or unreadable. |

<a id="spend-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `empty` | There is nothing to set: the price or the conditions are missing. |
| `no-gang` | You called the team address, but you are not in a team. |
| `access` | You called the team address, but you are not the team lead. |

<a id="setup"></a>
## How to connect an ad network

1. Choose a network in the [connector reference](#connectors) and see which keys and settings it needs.
2. [Create an integration](#add) of this type. A new integration is always turned off.
3. [Edit the integration](#edit): set the keys, the settings and the schedule, then turn it on with the `status=1` parameter.
4. Pass the ad, ad set or campaign ID in the flow link, in the tag you selected in the `field` parameter.
5. Check the result in the [request log](#log).

> [!WARNING]
> **Important!** Without the ad, ad set or campaign ID in a tag, ad spend is not imported: the tracker cannot match your clicks to the ad network data.

<a id="rules"></a>
## Good to know

- An integration belongs to one user or to the whole team. The team workspace shows only the integrations of the team itself, not the personal integrations of its members.
- Ad spend is assigned to the clicks of the integration owner: the user or the whole team.
- Enabled integrations are checked on a schedule. The scheduler runs every ten minutes, so a check can start a little later than planned.
- Network names, setting names and hints come in the language set in the profile of the token owner.

<a id="types"></a>
## adv/types - Connector types

**Method**: GET, POST

- User: `https://domain.com/api/adv/types.json?id={token}`
- Team: `https://domain.com/api/adv/types.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/types.json?id={token}&scope=admin`

The function returns the list of ad networks and analytics systems that the ad spend import works with. Pass the character code of a network in the `type` parameter of other functions. The keys and settings of each network are described in the [connector reference](#connectors).

<a id="types-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Array of names, the key is the character code of the connector type. |

<a id="tags"></a>
## adv/tags - Tags for matching ad spend

**Method**: GET, POST

- User: `https://domain.com/api/adv/tags.json?id={token}`
- Team: `https://domain.com/api/adv/tags.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/tags.json?id={token}&scope=admin`

The function returns the list of click tags that can hold the ad, ad set or campaign ID. Pass the number of a tag in this list, starting from `0`, in the `field` parameter when you [edit an integration](#edit).

<a id="tags-response"></a>
### Response

```json
{
  "status": "ok",
  "data": [
    "utm_content",
    "utm_term",
    "utm_medium",
    "utm_campaign",
    "utm_source",
    "domain",
    "subid",
    "flow",
    "way",
    "customer"
  ]
}
```

| Field | Description |
| --- | --- |
| `data` | Array of tag names. |

Tag numbers:

| Value | Description |
| --- | --- |
| `0` | UTM Content tag. |
| `1` | UTM Term tag. |
| `2` | UTM Medium tag. |
| `3` | UTM Campaign tag. |
| `4` | UTM Source tag. |
| `5` | Domain where the click happened. |
| `6` | SubID tag. |
| `7` | Numeric flow ID. |
| `8` | Numeric way ID. |
| `9` | Customer tag. |

<a id="list"></a>
## adv/list - Integration list

**Method**: GET, POST

- User: `https://domain.com/api/adv/list.json?id={token}`
- Team: `https://domain.com/api/adv/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/list.json?id={token}&scope=admin`

The function returns the list of integrations with the time of the last and the next check. Enabled integrations come first, then disabled ones, sorted by name within each group.

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `type` | string | — | Character code of the [connector type](#connectors). |
| `search` | string | — | Search by words in the integration name, at least two characters. |
| `show` | int | — | Number of integrations per page, all of them by default. |
| `page` | int | — | Page number, `1` by default. Works together with `show`. |
| `user` | int | — | Administrator only: ID of the user whose integrations you need. |
| `gang` | int | — | Administrator only: ID of the team whose integrations you need. |

<a id="list-request"></a>
### Request

```bash
curl 'https://domain.com/api/adv/list.json?id={token}' \
  --data-urlencode 'type=facebook' \
  --data-urlencode 'show=20'
```

<a id="list-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `total` | Total number of integrations that match the request. |
| `page` | Page number. |
| `show` | Number of integrations per page, `0` - all are shown. |
| `data` | Array of integrations, the key is the integration ID. The fields are described below. |

Inside `data`, each integration is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric integration ID. |
| `name` | Integration name. |
| `status` | State of the integration: `1` - on, `0` - off. |
| `type` | Character code of the connector type. |
| `typename` | Name of the connector type. |
| `last` | Time of the last scheduled check as a Unix timestamp, `0` - no checks yet. |
| `next` | Time of the next scheduled check as a Unix timestamp, `0` - no time set yet. |

<a id="form"></a>
## adv/form - Integration form

**Method**: GET, POST

- User: `https://domain.com/api/adv/form.json?id={token}`
- Team: `https://domain.com/api/adv/form.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/form.json?id={token}&scope=admin`

The function returns all settings of an integration together with the descriptions of the fields and the choices. This data is enough to build your own edit form.

<a id="form-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `adv` | int | yes | Numeric integration ID. |

<a id="form-request"></a>
### Request

```bash
curl 'https://domain.com/api/adv/form.json?id={token}' \
  --data-urlencode 'adv=12'
```

<a id="form-response"></a>
### Response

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
    "account": "",
    "api": "EAAB...",
    "key": "",
    "repeat": 4,
    "period": 2,
    "unique": 1,
    "valid": 1,
    "source": "",
    "field": 0,
    "meta": {
      "mode": 0,
      "proxy": "",
      "pauth": ""
    },
    "fields": [
      {
        "type": "select",
        "name": "facebook_mode",
        "head": "Contains",
        "value": 0,
        "options": [
          "ID of ad",
          "ID of adset",
          "ID of campaign"
        ]
      },
      {
        "type": "text",
        "name": "facebook_proxy",
        "head": "Proxy for requests",
        "descr": "Specify the protocol, IP address and port, for example: socks5://1.2.3.4:56",
        "value": ""
      },
      {
        "type": "text",
        "name": "facebook_pauth",
        "head": "Proxy authorization",
        "descr": "Specify the login and password separated by a colon, for example: user:pass",
        "value": ""
      }
    ],
    "desc": "To integrate with Facebook directly, provide your API token. Register on developers.facebook.com, create an application like Other - Business. After creation, go to the Marketing API, in the Tools section, check all the boxes and click Get Token. The recommended review period is yesterday and today. The recommended check frequency is three times a day. You can specify a list of account IDs for which you want to display statistics. Accounts are separated by commas. If no accounts are specified, the statistics are downloaded for all accounts."
  },
  "dataset": {
    "auths": [
      "api"
    ],
    "tags": [
      "utm_content",
      "utm_term",
      "utm_medium",
      "utm_campaign",
      "utm_source",
      "domain",
      "subid",
      "flow",
      "way",
      "customer"
    ],
    "repeats": [
      "Once a day",
      "Each hour",
      "Once 3 hours",
      "Twice a day",
      "3 times per day",
      "Once 3 days"
    ],
    "periods": [
      "Today",
      "Yesterday",
      "Today and yesterday",
      "3 days",
      "1 week"
    ]
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Integration settings, the fields are described below. |
| `dataset` | Choices for the form, the fields are described below. |

The `data` field holds the integration settings:

| Field | Description |
| --- | --- |
| `id` | Numeric integration ID. |
| `type` | Character code of the connector type. |
| `typename` | Name of the connector type. |
| `status` | State of the integration: `1` - on, `0` - off. |
| `name` | Integration name. |
| `url` | Service address. |
| `login` | Login. |
| `pass` | Password. |
| `account` | ID of the user or account in the ad network. |
| `api` | API key or token of the ad network. |
| `key` | Secret key. |
| `repeat` | Check frequency (see [Edit an integration](#edit-params)). |
| `period` | Download period (see [Edit an integration](#edit-params)). |
| `unique` | Assign ad spend to unique clicks only. |
| `valid` | Assign ad spend only to clicks that passed the filters. |
| `source` | UTM Source tag of the clicks that ad spend is assigned to. An empty string - any tag. |
| `field` | Number of the [tag](#tags) with the ad, ad set or campaign ID. |
| `meta` | Array of saved connector settings. The names come without the network name: `facebook_mode` is stored in the `mode` field. `null` if no settings have been saved yet. |
| `fields` | Array of connector setting descriptions, the fields are described below. |
| `desc` | Instructions for connecting the network, may contain HTML links. |

Inside `fields`, each connector setting is an object with these fields:

| Field | Description |
| --- | --- |
| `type` | Kind of the input field: `text`, `textarea`, `select` or `checkbox`. |
| `name` | Parameter name for [editing the integration](#edit). |
| `head` | Setting name. |
| `descr` | Hint for the setting, if there is one. |
| `value` | Current value of the setting. |
| `checked` | State of the checkbox, for the `checkbox` kind only: `1` - checked. |
| `options` | Array of choices, for the `select` kind only. Pass the key of a choice in the parameter, or its number starting from `0` for a plain list. |

The `dataset` field holds the choices:

| Field | Description |
| --- | --- |
| `auths` | List of access key fields that this network needs: `url`, `login`, `pass`, `account`, `api`, `key`. |
| `tags` | List of [tags](#tags) for the `field` field. |
| `repeats` | List of check frequency choices for the `repeat` field. |
| `periods` | List of download period choices for the `period` field. |

<a id="form-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The integration ID is missing. |
| `not-found` | There is no integration with this ID. |
| `access` | This integration does not belong to you. |

<a id="add"></a>
## adv/add - Create an integration

**Method**: GET, POST

- User: `https://domain.com/api/adv/add.json?id={token}`
- Team: `https://domain.com/api/adv/add.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/add.json?id={token}&scope=admin`

The function creates an integration with the chosen ad network. A new integration is turned off and has no access keys: set them and turn the integration on with the [edit](#edit) function. You cannot change the connector type after creation.

In the team workspace, the integration is created for the whole team. In the administrator workspace, specify the owner in the `user` or `gang` parameter.

<a id="add-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `type` | string | yes | Character code of the [connector type](#connectors). |
| `name` | string | — | Integration name, up to 100 characters. |
| `user` | int | — | Administrator only: ID of the user who will own the integration. |
| `gang` | int | — | Administrator only: ID of the team that will own the integration. |

<a id="add-request"></a>
### Request

```bash
curl 'https://domain.com/api/adv/add.json?id={token}' \
  --data-urlencode 'type=facebook' \
  --data-urlencode 'name=FB main'
```

<a id="add-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | The created integration, the fields are described below. |

The `data` field contains:

| Field | Description |
| --- | --- |
| `id` | Numeric integration ID. |
| `type` | Character code of the connector type. |
| `name` | Integration name. |

<a id="add-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `bad-type` | The connector type is missing or not found. |  |
| `no-user` | The administrator did not specify the owner of the integration. | Pass the `user` or `gang` parameter. |
| `db` | A system error occurred while working with the database. |  |

<a id="edit"></a>
## adv/edit - Edit an integration

**Method**: GET, POST

- User: `https://domain.com/api/adv/edit.json?id={token}`
- Team: `https://domain.com/api/adv/edit.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/edit.json?id={token}&scope=admin`

The function changes the settings of an integration and turns it on and off. Pass only the parameters you want to change, the others keep their values. The exception is the connector settings: they are always saved as a set.

> [!WARNING]
> **Important!** If you change at least one connector setting, pass all of them. Settings that are not in the request are reset: for example, a request with only the `facebook_mode` parameter deletes the saved proxy.

<a id="edit-params"></a>
### Parameters

**Integration and schedule**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `adv` | int | yes | Numeric integration ID. |
| `status` | bool | — | Turn the integration on. |
| `name` | string | — | Integration name, up to 100 characters. |
| `repeat` | int | — | Check frequency, `0` for a new integration. |
| `period` | int | — | Period to download ad spend for, `0` for a new integration. |

Check frequency `repeat`:

| Value | Description |
| --- | --- |
| `0` | Once a day. |
| `1` | Every hour. |
| `2` | Every three hours. |
| `3` | Twice a day. |
| `4` | Three times a day. |
| `5` | Every three days. |

Download period `period`:

| Value | Description |
| --- | --- |
| `0` | Today. |
| `1` | Yesterday. |
| `2` | Today and yesterday (recommended). |
| `3` | Three previous days and today. |
| `4` | Week: six previous days and today. |

**Access keys**

The [connector reference](#connectors) shows which of these fields your network needs.

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `url` | string | — | Service address. |
| `login` | string | — | Login. |
| `pass` | string | — | Password. |
| `account` | string | — | ID of the user or account in the ad network. |
| `api` | string | — | API key or token of the ad network. |
| `key` | string | — | Secret key. |

**Click selection**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `field` | int | — | Number of the [tag](#tags) in which you pass the ad, ad set or campaign ID. `0` for a new integration - the UTM Content tag. |
| `source` | string | — | Assign ad spend only to clicks with this UTM Source tag, up to 250 characters. An empty string - any tag. |
| `unique` | bool | — | Assign ad spend to unique clicks only, `1` for a new integration. |
| `valid` | bool | — | Assign ad spend only to clicks that passed the filters, `1` for a new integration. |

**Connector settings**

Each network has its own settings, their names and values are listed in the [connector reference](#settings).

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `facebook_mode`, `facebook_proxy`, `facebook_pauth` | string | — | Facebook settings. |
| `tiktok_mode`, `tiktok_accs`, `tiktok_proxy`, `tiktok_pauth` | string | — | TikTok Ads settings. |
| `bigo_mode`, `bigo_refresh` | string | — | BIGO Ads settings. |
| `dolphin_type`, `dolphin_cur` | string | — | Dolphin and Dolphin Cloud settings. |
| `fbtool_mode`, `fbtool_ast`, `fbtool_accs` | string | — | FBtool settings. |
| `mixadvert_mode` | int | — | MixAdvert setting. |
| `luckyads_mode`, `luckyads_cur` | string | — | LuckyAds settings. |
| `vk_mode`, `vk_reset` | int | — | VKontakte settings. |

<a id="edit-request"></a>
### Request

```bash
curl 'https://domain.com/api/adv/edit.json?id={token}' \
  --data-urlencode 'adv=12' \
  --data-urlencode 'status=1' \
  --data-urlencode 'api=EAAB...' \
  --data-urlencode 'repeat=4' \
  --data-urlencode 'period=2' \
  --data-urlencode 'field=0'
```

<a id="edit-response"></a>
### Response

The function returns the integration after the change. The fields inside `data` are the same as in the [integration form](#form-response), but without `fields` and `desc`.

<a id="edit-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The integration ID is missing. |
| `not-found` | There is no integration with this ID. |
| `access` | This integration does not belong to you. |
| `db` | A system error occurred while working with the database. |

<a id="update"></a>
## adv/update - Run an unscheduled check

**Method**: GET, POST

- User: `https://domain.com/api/adv/update.json?id={token}`
- Team: `https://domain.com/api/adv/update.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/update.json?id={token}&scope=admin`

The function schedules the next check for the current moment. The check starts at the next run of the scheduler, within ten minutes. A disabled integration is not checked, so first turn it on with the [edit](#edit) function.

<a id="update-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `adv` | int | yes | Numeric integration ID. |

<a id="update-request"></a>
### Request

```bash
curl 'https://domain.com/api/adv/update.json?id={token}' \
  --data-urlencode 'adv=12'
```

<a id="update-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12,
    "next": 1752614400
  }
}
```

| Field | Description |
| --- | --- |
| `data` | The new schedule, the fields are described below. |

The `data` field contains:

| Field | Description |
| --- | --- |
| `id` | Numeric integration ID. |
| `next` | Time of the next check as a Unix timestamp. |

<a id="update-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The integration ID is missing. |
| `not-found` | There is no integration with this ID. |
| `access` | This integration does not belong to you. |
| `db` | A system error occurred while working with the database. |

<a id="del"></a>
## adv/del - Delete an integration

**Method**: GET, POST

- User: `https://domain.com/api/adv/del.json?id={token}`
- Team: `https://domain.com/api/adv/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/del.json?id={token}&scope=admin`

The function deletes an integration together with its [request log](#log). You cannot restore the integration, but the ad spend it has already assigned to clicks stays in the statistics.

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `adv` | int | yes | Numeric integration ID. |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/adv/del.json?id={token}' \
  --data-urlencode 'adv=12'
```

<a id="del-response"></a>
### Response

```json
{
  "status": "ok"
}
```

<a id="del-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The integration ID is missing. |
| `not-found` | There is no integration with this ID. |
| `access` | This integration does not belong to you. |
| `db` | A system error occurred while working with the database. |

<a id="log"></a>
## adv/log - Integration request log

**Method**: GET, POST

- User: `https://domain.com/api/adv/log.json?id={token}`
- Team: `https://domain.com/api/adv/log.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/adv/log.json?id={token}&scope=admin`

The function returns the log of requests to ad networks, newest first. The network responses in this log show why ad spend is not being downloaded.

<a id="log-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `adv` | int | — | Numeric integration ID, by default the entries of all integrations are shown. |
| `error` | bool | — | Request result: `1` - failed only, `0` - successful only. All are shown by default. |
| `show` | int | — | Number of entries per page, all of them by default. |
| `page` | int | — | Page number, `1` by default. Works together with `show`. |
| `user` | int | — | Administrator only: ID of the user whose entries you need. |
| `gang` | int | — | Administrator only: ID of the team whose entries you need. |

<a id="log-request"></a>
### Request

```bash
curl 'https://domain.com/api/adv/log.json?id={token}' \
  --data-urlencode 'adv=14' \
  --data-urlencode 'error=1' \
  --data-urlencode 'show=20'
```

<a id="log-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `total` | Total number of entries that match the request. |
| `page` | Page number. |
| `show` | Number of entries per page, `0` - all are shown. |
| `data` | Array of log entries, the key is the entry ID. The fields are described below. |

Inside `data`, each entry is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric entry ID. |
| `adv` | Numeric integration ID. |
| `time` | Time of the request as a Unix timestamp. |
| `url` | Request address. |
| `post` | Request body. |
| `reply` | Response of the ad network. |
| `cc` | Request settings in JSON format: headers and proxy. |
| `error` | Request result: `1` - the network sent an empty response or did not answer, `0` - a response was received. |
| `status` | HTTP status of the response, `0` - the network did not answer. |
| `timer` | Request duration in seconds. |

<a id="connectors"></a>
## Connector reference

Pass the access keys and settings to the [edit an integration](#edit) function. The [setup recommendations](../docs/en/spend.md#example) explain where to get the keys and which tags to put in the link.

| Type | Name | Access keys | Settings |
| --- | --- | --- | --- |
| `facebook` | FB: Facebook | `api` - API token | `facebook_mode`, `facebook_proxy`, `facebook_pauth` |
| `tiktok` | TikTok Ads | `api` - Long-term Access Token | `tiktok_mode`, `tiktok_accs`, `tiktok_proxy`, `tiktok_pauth` |
| `bigo` | BIGO Ads | `api` - Client ID, `key` - Secret | `bigo_mode`, `bigo_refresh` |
| `dolphin` | FB: Dolphin | `url` - address of your Dolphin server, `api` - token of a user, not of an administrator | `dolphin_type`, `dolphin_cur` |
| `dolphincl` | FB: Dolphin Cloud | `api` - authorization token for integrations | `dolphin_type`, `dolphin_cur` |
| `fbtool` | FB: FBtool | `api` - API key | `fbtool_mode`, `fbtool_ast`, `fbtool_accs` |
| `mgid` | MGid | `login` - email, `pass` - password | none |
| `mixadvert` | MixAdvert | `login` - login, `api` - token from the API section | `mixadvert_mode` |
| `adpartner` | AdPartner | `api` - API key | none |
| `luckyads` | LuckyAds | `api` - token from the API section | `luckyads_mode`, `luckyads_cur` |
| `vk` | VK: VKontakte | `login` - client ID, `key` - secret key | `vk_mode`, `vk_reset` |

<a id="settings"></a>
### Connector settings

| Setting | Description |
| --- | --- |
| `facebook_mode`, `tiktok_mode`, `bigo_mode`, `fbtool_mode`, `mixadvert_mode`, `luckyads_mode`, `vk_mode`, `dolphin_type` | Which ID you pass in the tag: of the ad, ad set or campaign. The values are described below. |
| `facebook_proxy`, `tiktok_proxy` | Proxy for requests: protocol, IP address and port, for example: `socks5://1.2.3.4:56` |
| `facebook_pauth`, `tiktok_pauth` | Proxy login and password separated by a colon, for example: `user:pass` |
| `tiktok_accs` | Comma-separated list of advertiser IDs to download ad spend for. Set at least one, otherwise no ad spend is downloaded. |
| `fbtool_accs` | Comma-separated list of account IDs to download ad spend for. If empty, all accounts are used. |
| `fbtool_ast` | Status of the campaigns to download: `all` - all, `active` - active, `paused` - paused, `disapproved` - disapproved. |
| `dolphin_cur`, `luckyads_cur` | Three-letter ISO code of the ad spend currency, `usd` by default. |
| `bigo_refresh` | Refresh Token that your BIGO Ads manager issued with the Client ID and Secret. If empty, the old one is kept. |
| `vk_reset` | Automatically delete outdated tokens when requesting data, 0 or 1. |

Which ID is passed in the tag:

| Setting | `0` | `1` | `2` |
| --- | --- | --- | --- |
| `facebook_mode`, `fbtool_mode`, `bigo_mode` | Ad | Ad set | Campaign |
| `tiktok_mode` | Ad | Ad group | Campaign |
| `vk_mode` | Banner | Group | Campaign |
| `dolphin_type` | Campaign | Ad set | Ad |
| `luckyads_mode` | Campaign | Ad group | Ad |
| `mixadvert_mode` | Campaign | Teaser | none |

For MGid and AdPartner, pass the campaign ID in the tag.
