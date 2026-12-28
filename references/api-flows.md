# Flows and ways API

The flow functions let you create flows and their ways, change their settings and get the files to run them on your server. To learn how flows work, read [Flows](../docs/en/flows.md). For ways and how they are chosen, see [Split tests](../docs/en/split.md).

The token, request format, errors and workspaces are described on the [API interface](api.md) page.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Flow list](#list) | Find flows and get their settings and metrics |
| [Get a flow](#get) | Get all settings of one flow and its ways |
| [Client file](#file) | Get `index.php` to run the flow on your server |
| [Flow archive](#bundle) | Download the client file together with the flow sites |
| [Way caps](#caps) | See how many leads each way has received and whether its cap is reached |
| [Create a flow](#create) | Create a flow with its first way |
| [Clone a flow](#clone) | Create a flow with the settings and ways of an existing one |
| [Change a flow](#change) | Set up optimization, filtering, tags and postbacks of a flow |
| [Delete a flow](#remove) | Delete a flow together with its ways |
| [Add a way](#add) | Create a new way in a flow |
| [Copy a way](#copy) | Copy a way into the same or another flow |
| [Edit a way](#edit) | Set the site, filters, schedule and cap of a way |
| [Delete a way](#del) | Delete a way from a flow |

<a id="rules"></a>
## Good to know

- You can specify a flow by its character code in the `flow` field or by its numeric ID in the `fid` field. The character code is used in the flow link and never changes. A way is specified only by its numeric ID in the `way` field.
- A [storage site](api-sites.md) and a [parked domain](api-domains.md) must belong to the flow owner or the owner's team. Someone else's site or domain is not saved, but the rest of the request is still carried out, so check the `site`, `nxsite` and `domain` fields in the response.
- Country lists consist of two-letter ISO codes, passed as an array or a comma-separated string, for example `ru,kz,by`.
- Some parameter names differ from the response fields. For example, the tag from the `utms` parameter is returned in the `source` field inside `tags`, and the link from the `back` parameter in the `url` field inside `filter`.

<a id="flow"></a>
## Flow data

The functions that get, create, clone and change a flow return the whole flow, with all its settings and ways. The [flow list](#list) omits some of the fields.

| Field | Description |
| --- | --- |
| `id` | Numeric flow ID. |
| `user` | ID of the flow owner. |
| `gang` | ID of the owner's team, `0` if the owner is not in a team. |
| `name` | Flow name. |
| `domain` | ID of the [parked domain](api-domains.md) for the flow link, `0` for the system domain. |
| `code` | Flow character code. |
| `url` | Flow link for traffic, with the domain and tags. |
| `gif` | HTML code of the [pixel](../docs/en/pixel.md) for this flow. |
| `algo` | Optimization algorithm (see [Change a flow](#change-params)). |
| `direct` | Percentage of traffic that always goes to the best way. |
| `rotor` | Way rotation: `0` - the visitor keeps the same way, `1` - a new way is shown on every visit. |
| `template` | Affiliate network template ID, `0` - manual settings. |
| `nostore` | Click storing mode (see [Change a flow](#change-params)). |
| `simple` | Simplified mode with a single way. |
| `autourl` | Add the click ID to the way links automatically, by the network template. |
| `nocookie` | Additional headers and cookies mode (see [Change a flow](#change-params)). |
| `pixel` | Allow tracking via pixels. |
| `filter` | Traffic filtering settings, the fields are described below. |
| `tags` | Flow tags and data, the fields are described below. |
| `stats` | Flow metrics, the fields are described below. |
| `postback` | Outgoing [postbacks](../docs/en/tags.md), the fields are described below. |
| `ways` | List of flow ways where the key is the numeric way ID. The fields are described in [Way data](#way). |

The `filter` field is an object with the [filtering](../docs/en/filter.md) settings:

| Field | Description |
| --- | --- |
| `filter` | ID of the linked filter campaign, `0` - the manual settings in the other fields apply. |
| `bots` | Block bots by browser. |
| `filters` | Block visits by blacklists. |
| `geo` | Block visits from countries that are not in the `geos` list. |
| `lang` | Block visits if the browser language does not match the countries in the `geos` list. |
| `adid` | Block visits without an ad click ID. |
| `geos` | List of allowed countries (array). |
| `url` | Trafficback link, or `false` if it is not set. |
| `site` | ID of the storage site for the trafficback, `0` - the link is used. |
| `spath` | Path to this site in the storage, or `false` if no site is selected. |
| `method` | [Working method](#methods) for the trafficback link. |

The `tags` field is an object with the tags and data, where an empty field contains `false`:

| Field | Description |
| --- | --- |
| `source` | **UTM Source** tag. |
| `campaign` | **UTM Campaign** tag. |
| `content` | **UTM Content** tag. |
| `term` | **UTM Term** tag. |
| `medium` | **UTM Medium** tag. |
| `subid` | **SubID** tag. |
| `data1`…`data5` | Custom data. |
| `hide1`…`hide6` | Hidden data that does not appear in the link. |
| `cpc` | Click price or the macro that passes it. |
| `cur` | Three-letter ISO code of the click price currency, `usd` by default. |

The `stats` field is an object with the metrics. The conversion rate, EPC and approval rate cover the last three days and are updated every ten minutes while there is traffic:

| Field | Description |
| --- | --- |
| `cr` | Conversion rate: the ratio of valid leads to unique clicks, in percent. |
| `epc` | EPC: the ratio of earnings to unique clicks. |
| `appr` | Approval rate: the ratio of approved leads and leads on hold to valid leads, in percent. |
| `money` | All-time earnings. |

The `postback` field is an object with the postback links, where an empty field contains `false`:

| Field | Description |
| --- | --- |
| `global` | Global postback, sent on every lead change. |
| `new` | Postback sent when a lead is created in any status. |
| `hold` | Postback sent when a lead is put on hold. |
| `approve` | Postback sent when a lead is approved. |
| `cancel` | Postback sent when a lead is cancelled. |
| `trash` | Postback sent when a lead is moved to trash. |

<a id="way"></a>
## Way data

Ways are returned in the `ways` field of a flow. The functions that add, copy, edit and delete a way return one way with the same fields and an extra `flow` field.

**The way and its content**

| Field | Description |
| --- | --- |
| `id` | Numeric way ID. |
| `flow` | Numeric ID of the flow the way belongs to. Not included inside the `ways` field. |
| `name` | Way name. |
| `active` | Whether the way is active: `true` - the way accepts traffic, `false` - the way is paused. |
| `nostore` | Do not store the clicks of this way in the log, `0` or `1`. |
| `site` | ID of the [storage site](api-sites.md), `0` - the link is used. |
| `spath` | Path to this site in the storage, or `false` if no site is selected. |
| `url` | Link or file path, `false` if not set. |
| `method` | [Working method](#methods) for the link. |
| `nxsite` | ID of the second-step site, `0` - the link is used. |
| `nxpath` | Path to the second-step site in the storage, or `false` if no site is selected. |
| `nxurl` | Second-step link or file path, `false` if not set. |
| `nxmethod` | [Working method](#methods) for the second-step link. |
| `hide1`…`hide6` | Hidden data of the way, an empty field contains `false`. |

**Distribution and filters**

| Field | Description |
| --- | --- |
| `prio` | Way priority from `-9` to `9`, ways with a lower value get traffic first. |
| `pos` | Probability of showing the way in percent, `0` - not set. |
| `geo` | List of countries the way is shown for (array). |
| `nogeo` | List of countries the way is hidden from (array). |
| `mobile` | Type of allowed traffic (see [Edit a way](#edit-params)). |
| `bots` | Exclude bots by browser. |
| `adid` | Exclude visits without an ad click ID. |
| `filters` | Exclude visits by blacklists. |
| `lang` | Exclude visits if the browser language does not match the countries in the `geo` list. |
| `uwl` | White list of words in the URL (array), or `false` if it is empty. Words separated by commas on one line form a nested array. |
| `ubl` | Black list of words in the URL, in the same form. |

**Schedule and cap**

| Field | Description |
| --- | --- |
| `w1`…`w7` | Whether the way runs on this day of the week, from Monday `w1` to Sunday `w7`. |
| `from` | Start time as a number of hours and minutes, for example `930` means 09:30. For 00:00, `false` is returned. |
| `to` | End time in the same form. |
| `tz` | Schedule time zone, `false` - the server time zone. |
| `limit` | Period over which leads are counted for the cap (see [Edit a way](#edit-params)). |
| `cap` | Cap: the maximum number of leads per period. |
| `goal` | Goal of the leads counted in the cap (see [Edit a way](#edit-params)). |
| `status` | Status of the leads counted in the cap (see [Edit a way](#edit-params)). |

**Metrics**

Way metrics are calculated in the same way as [flow metrics](#flow). Fractional `cr`, `epc`, `appr` and `money` values of a way are returned as strings.

| Field | Description |
| --- | --- |
| `cr` | Conversion rate: the ratio of valid leads to unique clicks, in percent. |
| `epc` | EPC: the ratio of earnings to unique clicks. |
| `appr` | Approval rate: the ratio of approved leads and leads on hold to valid leads, in percent. |
| `money` | All-time earnings. |
| `crg` | Conversion rate by country, where the key is the country code. |
| `epcg` | EPC by country, where the key is the country code. |

<a id="list"></a>
## flows/list - Flow list

**Method**: GET, POST

- User: `https://domain.com/api/flows/list.json?id={token}`
- Team: `https://domain.com/api/flows/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/list.json?id={token}&scope=admin`

Returns a list of flows with their settings and metrics, newest first. The list does not include the ways of the flows. Use [Get a flow](#get) to get them.

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID. Aliases: uid |
| `domain` | int | — | ID of the [parked domain](api-domains.md) whose flows you need. |
| `search` | string | — | Words to look for in the flow name. |
| `short` | bool | — | Return only the main flow fields, `0` by default. |
| `page` | int | — | Page number, `1` by default. |
| `show` | int | — | Number of flows per page, `100` by default. |
| `user` | int | — | Team and administrator only: ID of the user whose flows you need. |
| `gang` | int | — | Administrator only: ID of the team whose members' flows you need. |

<a id="list-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/list.json?id={token}' \
  --data-urlencode 'search=facebook'
```

<a id="list-response"></a>
### Response

```json
{
  "status": "ok",
  "total": 1,
  "page": 1,
  "show": 100,
  "data": {
    "12345": {
      "id": 12345,
      "user": 123,
      "gang": 0,
      "name": "Facebook",
      "domain": 0,
      "code": "a1b2c3d4e5f60718",
      "url": "https://click.domain.com/a1b2c3d4e5f60718?utm_source=facebook&cpc=0.4",
      "algo": 3,
      "direct": 50,
      "rotor": 0,
      "template": 0,
      "nostore": 0,
      "simple": false,
      "autourl": true,
      "nocookie": 0,
      "pixel": false,
      "filter": {
        "filter": 0,
        "bots": true,
        "filters": false,
        "geo": true,
        "lang": false,
        "adid": false,
        "geos": [
          "ru",
          "kz"
        ],
        "url": "https://my-site.com/",
        "site": 0,
        "spath": false,
        "method": 0
      },
      "tags": {
        "source": "facebook",
        "campaign": false,
        "content": false,
        "term": false,
        "medium": false,
        "subid": false,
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
        "new": "https://my-network.com/postback?click={adid}",
        "hold": false,
        "approve": false,
        "cancel": false,
        "trash": false
      }
    }
  }
}
```

With the short parameter

```json
{
  "status": "ok",
  "total": 1,
  "page": 1,
  "show": 100,
  "data": {
    "12345": {
      "id": 12345,
      "user": 123,
      "gang": 0,
      "name": "Facebook",
      "code": "a1b2c3d4e5f60718",
      "url": "https://click.domain.com/a1b2c3d4e5f60718?utm_source=facebook&cpc=0.4"
    }
  }
}
```

| Field | Description |
| --- | --- |
| `total` | Total number of flows found. |
| `page` | Current page number. |
| `show` | Number of flows per page. |
| `data` | List of flows where the key is the numeric flow ID. |

The flow fields are described in [Flow data](#flow). The list has no `gif` and `ways` fields, and `tags` has no `data3`…`data5` and `hide1`…`hide6` fields. With the `short` parameter, a flow contains only the `id`, `user`, `gang`, `name`, `code` and `url` fields.

<a id="get"></a>
## flows/get - Get a flow

**Method**: GET, POST

- User: `https://domain.com/api/flows/get.json?id={token}`
- Team: `https://domain.com/api/flows/get.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/get.json?id={token}&scope=admin`

Returns all settings of a flow and the list of its ways.

<a id="get-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, passed instead of `flow`. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="get-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/get.json?id={token}' \
  --data-urlencode 'fid=12345'
```

<a id="get-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12345,
    "user": 123,
    "gang": 0,
    "name": "Facebook",
    "domain": 0,
    "code": "a1b2c3d4e5f60718",
    "url": "https://click.domain.com/a1b2c3d4e5f60718?utm_source=facebook&cpc=0.4",
    "gif": "<img src=\"https://click.domain.com/a1b2c3d4e5f60718/pixel.gif\" alt=\"\" width=\"1\" height=\"1\" />",
    "algo": 3,
    "direct": 50,
    "rotor": 0,
    "template": 0,
    "nostore": 0,
    "simple": false,
    "autourl": true,
    "nocookie": 0,
    "pixel": false,
    "filter": {
      "filter": 0,
      "bots": true,
      "filters": false,
      "geo": true,
      "lang": false,
      "adid": false,
      "geos": [
        "ru",
        "kz"
      ],
      "url": "https://my-site.com/",
      "site": 0,
      "spath": false,
      "method": 0
    },
    "tags": {
      "source": "facebook",
      "campaign": false,
      "content": false,
      "term": false,
      "medium": false,
      "subid": false,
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
      "new": "https://my-network.com/postback?click={adid}",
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
        "url": "https://my-reserve.com/offer",
        "method": 2,
        "nxsite": 0,
        "nxpath": false,
        "nxurl": "https://my-reserve.com/order",
        "nxmethod": 0,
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
        "tz": "Europe/Berlin",
        "limit": 2,
        "cap": 50,
        "goal": 0,
        "status": 3,
        "geo": [
          "ru",
          "kz"
        ],
        "nogeo": [],
        "mobile": 1,
        "bots": true,
        "adid": false,
        "filters": false,
        "lang": false,
        "uwl": [
          "promo",
          [
            "sale",
            "summer"
          ]
        ],
        "ubl": false,
        "cr": "3.1",
        "epc": "0.22",
        "appr": "58.3",
        "money": "312.8",
        "crg": {
          "ru": 3.4,
          "kz": 2.2
        },
        "epcg": {
          "ru": 0.25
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

| Field | Description |
| --- | --- |
| `data` | [Flow data](#flow), the ways are in the `ways` field. |

<a id="get-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The flow ID is missing or incorrect. |
| `bad-id` | There is no flow with this ID. |
| `access-denied` | The flow is not yours. |
| `wrong-user` | The flow does not belong to the member from the `user` parameter. |

<a id="file"></a>
## flows/file - Client file

**Method**: GET, POST

- User: `https://domain.com/api/flows/file.json?id={token}`
- Team: `https://domain.com/api/flows/file.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/file.json?id={token}&scope=admin`

Returns the client file of the flow, `index.php`. Put it on your own server or hosting: the tracker decides what to show, and your server shows the content of the way. To learn more about this setup, see [Link and local file](../docs/en/flows.md#link).

By default, the text of the file is returned in the `data` field. To download the file directly, replace `file.json` with `file.raw` in the address. In this case, the error code is returned in the `X-API-Error` response header.

<a id="file-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, passed instead of `flow`. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="file-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/file.json?id={token}' \
  --data-urlencode 'fid=12345'
```

<a id="file-response"></a>
### Response

```json
{
  "status": "ok",
  "data": "tds( 'https://domain.com/track-tds/a1b2c3d4e5f60718', [ 'method' => 'http302', 'url' => 'https://my-site.com/' ] );"
}
```

| Field | Description |
| --- | --- |
| `data` | Full text of the PHP file. The example shows only its last line, the one that calls the flow. |

The trafficback of the flow is written into the file at the time of download and is shown to the visitor if the tracker does not respond. If you change the trafficback, download the file again. Changes to the other flow settings take effect without replacing the file.

<a id="file-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The flow ID is missing or incorrect. |
| `bad-id` | There is no flow with this ID. |
| `access-denied` | The flow is not yours. |
| `wrong-user` | The flow does not belong to the member from the `user` parameter. |

<a id="bundle"></a>
## flows/bundle - Flow archive

**Method**: GET, POST

- User: `https://domain.com/api/flows/bundle.json?id={token}`
- Team: `https://domain.com/api/flows/bundle.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/bundle.json?id={token}&scope=admin`

Downloads a ZIP archive with everything the flow needs to run on your server. It contains the [client file](#file) `index.php` and all storage sites used in the ways, in the second step and in the trafficback.

The files of the main site are in the root of the archive, and the other sites are in separate folders. The home page of the main site is renamed so that it does not conflict with the client file, and its new name ends in `-direct`.

<a id="bundle-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, passed instead of `flow`. |
| `site` | int | — | ID of the main site, which must be one of the flow sites. The default is the trafficback site or, if the trafficback has no site, one of the way sites. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="bundle-request"></a>
### Request

```bash
curl -o bundle.zip 'https://domain.com/api/flows/bundle.json?id={token}' \
  --data-urlencode 'fid=12345'
```

<a id="bundle-response"></a>
### Response

On success, returns the file `bundle-12345.zip` with the numeric flow ID in its name. On failure, returns an object with an error code.

<a id="bundle-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The flow ID is missing or incorrect. |
| `bad-id` | There is no flow with this ID. |
| `access-denied` | The flow is not yours. |
| `wrong-user` | The flow does not belong to the member from the `user` parameter. |
| `failed` | The archive could not be built. |

<a id="caps"></a>
## flows/caps - Way caps

**Method**: GET, POST

- User: `https://domain.com/api/flows/caps.json?id={token}`
- Team: `https://domain.com/api/flows/caps.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/caps.json?id={token}&scope=admin`

Returns the state of the [caps](../docs/en/split.md#caps) of every way of a flow: how many leads it has received in the current period and whether it can accept new ones. The lead counts are updated once a minute.

<a id="caps-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, passed instead of `flow`. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="caps-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/caps.json?id={token}' \
  --data-urlencode 'fid=12345'
```

<a id="caps-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "678": {
      "id": 678,
      "name": "Facebook",
      "active": true,
      "available": true,
      "cap": 0,
      "leads": 0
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

| Field | Description |
| --- | --- |
| `data` | List of ways where the key is the numeric way ID. |

Each way in the `data` field is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric way ID. |
| `name` | Way name. |
| `active` | Whether the way is active. |
| `available` | `true` if the cap is not reached or is disabled, `false` if it is reached. Whether the way is active and on schedule is not taken into account. |
| `cap` | Cap: the maximum number of leads per period. |
| `leads` | Number of leads in the current period. Always `0` if the cap is disabled. |

<a id="caps-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The flow ID is missing or incorrect. |
| `bad-id` | There is no flow with this ID. |
| `access-denied` | The flow is not yours. |
| `wrong-user` | The flow does not belong to the member from the `user` parameter. |

<a id="create"></a>
## flows/create - Create a flow

**Method**: GET, POST

- User: `https://domain.com/api/flows/create.json?id={token}`
- Team: `https://domain.com/api/flows/create.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/create.json?id={token}&scope=admin`

Creates a new flow with one way. For the way, pass a link in the `url` field or a storage site in the `site` field. Use [Change a flow](#change) and [Edit a way](#edit) for the other settings.

<a id="create-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | yes | Flow name. The first way gets the same name. |
| `url` | string | — | Link of the first way or a file path, you can use [macros](../docs/en/macros.md#macros). |
| `site` | int | — | ID of the [storage site](api-sites.md) for the first way, used instead of the link. |
| `method` | int | — | [Working method](#methods) for the link, `0` by default. |
| `simple` | bool | — | Create the flow in simplified mode with a single way, `0` by default. The way is named `Default`. |
| `user` | int | — | Team and administrator only: ID of the owner of the new flow, required. |

<a id="create-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/create.json?id={token}' \
  --data-urlencode 'name=Facebook' \
  --data-urlencode 'url=https://my-landing.com/offer?click={click}'
```

<a id="create-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12345,
    "user": 123,
    "gang": 0,
    "name": "Facebook",
    "code": "a1b2c3d4e5f60718",
    "url": "https://click.domain.com/a1b2c3d4e5f60718",
    "ways": {
      "678": {
        "id": 678,
        "name": "Facebook",
        "active": true,
        "site": 0,
        "url": "https://my-landing.com/offer?click={click}",
        "method": 0
      }
    }
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Data of the new flow](#flow), the first way is in the `ways` field. The example shows the main fields. |

<a id="create-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `user-required` | The owner of the new flow is missing. | Pass their ID in the `user` field. |
| `no-name` | The flow name is missing. |  |
| `no-way` | No link or site is specified for the first way. |  |
| `limit-reached` | Your plan does not allow another flow, or your subscription has expired. |  |
| `create` | The flow was not created, for example because the site from `site` is not available to the flow owner and no `url` was passed. |  |

<a id="clone"></a>
## flows/clone - Clone a flow

**Method**: GET, POST

- User: `https://domain.com/api/flows/clone.json?id={token}`
- Team: `https://domain.com/api/flows/clone.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/clone.json?id={token}&scope=admin`

Creates a new flow with the same settings and ways as an existing one, but without its accumulated conversion rate, EPC, approval rate and earnings. The new flow belongs to the owner of the source flow, even if a team lead or an administrator clones it.

<a id="clone-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, passed instead of `flow`. |
| `name` | string | yes | Name of the new flow. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="clone-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/clone.json?id={token}' \
  --data-urlencode 'fid=12345' \
  --data-urlencode 'name=Facebook 2'
```

<a id="clone-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12346,
    "user": 123,
    "gang": 0,
    "name": "Facebook 2",
    "code": "b2c3d4e5f6071829",
    "url": "https://click.domain.com/b2c3d4e5f6071829?utm_source=facebook&cpc=0.4",
    "ways": {
      "680": {
        "id": 680,
        "name": "Facebook",
        "active": true,
        "site": 0,
        "url": "https://my-landing.com/offer?click={click}",
        "method": 0
      }
    }
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Data of the new flow](#flow), the ways are in the `ways` field. The example shows the main fields. |

<a id="clone-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The flow ID is missing or incorrect. |
| `bad-id` | There is no flow with this ID. |
| `access-denied` | The flow is not yours. |
| `wrong-user` | The flow does not belong to the member from the `user` parameter. |
| `no-name` | The name of the new flow is missing. |
| `limit-reached` | Your plan does not allow another flow. |
| `create` | The flow could not be created. |

<a id="change"></a>
## flows/change - Change a flow

**Method**: GET, POST

- User: `https://domain.com/api/flows/change.json?id={token}`
- Team: `https://domain.com/api/flows/change.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/change.json?id={token}&scope=admin`

Changes the settings of a flow. Parameters you do not pass keep their values. To change the settings of ways, use [Edit a way](#edit).

<a id="change-params"></a>
### Parameters

**Flow**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, passed instead of `flow`. |
| `user` | int | — | Team only: ID of the member who owns the flow. |
| `name` | string | — | New flow name. |
| `domain` | int | — | ID of the [parked domain](api-domains.md) for the flow link, `0` - the system domain. |
| `simple` | bool | — | Turn on simplified mode with a single way. |

**Traffic distribution**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `algo` | int | — | Optimization algorithm. |
| `direct` | int | — | Percentage of traffic from 0 to 100 that always goes to the best way (50 is recommended). |
| `rotor` | bool | — | Show the visitor a new way on every visit. With `0`, the visitor keeps the same way. |

Optimization algorithm `algo`, see [Optimization algorithms](../docs/en/split.md#algorithms):

| Value | Description |
| --- | --- |
| `0` | Uniform distribution (default) |
| `1` | Priority of conversion |
| `2` | Priority of conversion and approve |
| `3` | Priority of EPC |
| `4` | Priority of approve |
| `5` | Priority of profit |
| `6` | Priority of conversion by geo |
| `7` | Priority of EPC by geo |
| `8` | Stupid uniform distribution |

**Filtering and trafficback**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `filter` | int | — | ID of a [filter campaign](api-campaigns.md) of the flow owner, `0` - use the manual settings. Someone else's campaign is not linked, and the field is set to `0`. |
| `bots` | bool | — | Block bots by browser. |
| `filters` | bool | — | Block visits by blacklists. |
| `geo` | bool | — | Block visits from countries that are not in the `geos` list. |
| `lang` | bool | — | Block visits if the browser language does not match the countries in the `geos` list. |
| `adid` | bool | — | Block visits without an ad click ID. |
| `geos` | list | — | List of two-letter ISO codes of the allowed countries. |
| `back` | string | — | Trafficback link, you can use [macros](../docs/en/macros.md#macros). |
| `site` | int | — | ID of the [storage site](api-sites.md) for the trafficback, `0` - use the link. |
| `method` | int | — | [Working method](#methods) for the trafficback link. |

Visits that do not pass filtering or do not match any of the ways are sent to the trafficback. If a filter campaign is linked to the flow, the manual `bots`, `filters`, `geo`, `lang` and `adid` settings are not used.

**Tags and data**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `utms` | string | — | **UTM Source** tag. |
| `utmc` | string | — | **UTM Campaign** tag. |
| `utmn` | string | — | **UTM Content** tag. |
| `utmt` | string | — | **UTM Term** tag. |
| `utmm` | string | — | **UTM Medium** tag. |
| `subid` | string | — | **SubID** tag. |
| `data1` … `data5` | string | — | Custom data added to the flow link. |
| `hide1` … `hide6` | string | — | Hidden data that does not appear in the link. |
| `cpc` | string | — | Click price or the ad network macro that passes it. |
| `cur` | string | — | Three-letter ISO code of the click price currency, `usd` by default. |

**Integration and postbacks**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `template` | int | — | ID of the [affiliate network template](api-tracker.md#templates), `0` - manual settings. |
| `autourl` | bool | — | Add the click ID to the way links automatically. Works only together with a network template. |
| `pixel` | bool | — | Allow tracking via [pixels](../docs/en/pixel.md). |
| `pbglobal` | string | — | Global postback, sent on every lead change. |
| `pbnew` | string | — | Postback sent when a lead is created in any status. |
| `pbhold` | string | — | Postback sent when a lead is put on hold. |
| `pbapprove` | string | — | Postback sent when a lead is approved. |
| `pbcancel` | string | — | Postback sent when a lead is cancelled. |
| `pbtrash` | string | — | Postback sent when a lead is moved to trash. |

**Clicks and cookies**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `nostore` | int | — | Click storing mode. |
| `nocookie` | int | — | Additional headers and cookies mode. |

Click storing mode `nostore`:

| Value | Description |
| --- | --- |
| `0` | Store all clicks in the log (default) |
| `1` | Do not store clicks in the log |
| `2` | Do not store trafficback clicks in the log |

Additional headers and cookies mode `nocookie`:

| Value | Description |
| --- | --- |
| `0` | Send all the headers and cookies needed to work (default) |
| `1` | Do not send headers and cookies to any visitor |
| `2` | Do not send headers and cookies on the trafficback only |

<a id="change-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/change.json?id={token}' \
  --data-urlencode 'fid=12345' \
  --data-urlencode 'algo=3' \
  --data-urlencode 'direct=50' \
  --data-urlencode 'utms=facebook' \
  --data-urlencode 'cpc=0.4'
```

<a id="change-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12345,
    "user": 123,
    "gang": 0,
    "name": "Facebook",
    "code": "a1b2c3d4e5f60718",
    "url": "https://click.domain.com/a1b2c3d4e5f60718?utm_source=facebook&cpc=0.4",
    "algo": 3,
    "direct": 50
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Flow data](#flow) after the change, the ways are in the `ways` field. The example shows the main fields. |

<a id="change-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The flow ID is missing or incorrect. |
| `bad-id` | There is no flow with this ID. |
| `access-denied` | The flow is not yours. |
| `wrong-user` | The flow does not belong to the member from the `user` parameter. |
| `create` | The flow was not changed: no settings were passed, the name is empty, or the only setting is a site or domain that is not available. |

<a id="remove"></a>
## flows/remove - Delete a flow

**Method**: GET, POST

- User: `https://domain.com/api/flows/remove.json?id={token}`
- Team: `https://domain.com/api/flows/remove.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/remove.json?id={token}&scope=admin`

Deletes a flow together with all its ways. A deleted flow cannot be restored, but the click and lead statistics stay in the reports. Domains linked to the flow are not released automatically: [link them](api-domains.md#glue) to another flow or unlink them.

<a id="remove-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, passed instead of `flow`. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="remove-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/remove.json?id={token}' \
  --data-urlencode 'fid=12345'
```

<a id="remove-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12345,
    "user": 123,
    "gang": 0,
    "name": "Facebook",
    "code": "a1b2c3d4e5f60718"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Data of the deleted flow](#flow) without the `ways` field. The example shows the main fields. |

<a id="remove-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The flow ID is missing or incorrect. |
| `bad-id` | There is no flow with this ID. |
| `access-denied` | The flow is not yours. |
| `wrong-user` | The flow does not belong to the member from the `user` parameter. |
| `create` | The flow could not be deleted. |

<a id="add"></a>
## flows/add - Add a way

**Method**: GET, POST

- User: `https://domain.com/api/flows/add.json?id={token}`
- Team: `https://domain.com/api/flows/add.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/add.json?id={token}&scope=admin`

Adds a new way to a flow. For the way, pass a link in the `url` field or a storage site in the `site` field. The new way is active and accepts traffic right away. Set its filters, schedule and cap with [Edit a way](#edit).

<a id="add-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, passed instead of `flow`. |
| `name` | string | yes | Way name. |
| `url` | string | — | Link or file path, you can use [macros](../docs/en/macros.md#macros). |
| `site` | int | — | ID of the [storage site](api-sites.md), used instead of the link. |
| `method` | int | — | [Working method](#methods) for the link, `0` by default. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="add-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/add.json?id={token}' \
  --data-urlencode 'fid=12345' \
  --data-urlencode 'name=Reserve' \
  --data-urlencode 'url=https://my-reserve.com/offer' \
  --data-urlencode 'method=2'
```

<a id="add-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 679,
    "name": "Reserve",
    "active": true,
    "site": 0,
    "url": "https://my-reserve.com/offer",
    "method": 2,
    "flow": 12345
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Data of the new way](#way). The example shows the main fields. |

<a id="add-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The flow ID is missing or incorrect. |
| `bad-id` | There is no flow with this ID. |
| `access-denied` | The flow is not yours. |
| `wrong-user` | The flow does not belong to the member from the `user` parameter. |
| `no-name` | The way name is missing. |
| `no-way` | No link or site is specified for the way. |
| `add` | The way was not added, for example because the site from `site` is not available to the flow owner and no `url` was passed. |

<a id="copy"></a>
## flows/copy - Copy a way

**Method**: GET, POST

- User: `https://domain.com/api/flows/copy.json?id={token}`
- Team: `https://domain.com/api/flows/copy.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/copy.json?id={token}&scope=admin`

Creates a copy of a way with all its settings, but without its accumulated conversion rate, EPC, approval rate and earnings. By default the copy goes into the same flow. To copy the way into another flow, specify the ID of that flow. Both flows must belong to the same user.

<a id="copy-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `way` | int | yes | Numeric ID of the way to copy. |
| `name` | string | yes | Name of the new way. |
| `flow` | string | — | Character code of the flow to copy the way into. |
| `fid` | int | — | Numeric ID of that flow, passed instead of `flow`. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="copy-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/copy.json?id={token}' \
  --data-urlencode 'way=679' \
  --data-urlencode 'name=Reserve 2'
```

<a id="copy-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 681,
    "name": "Reserve 2",
    "active": true,
    "site": 0,
    "url": "https://my-reserve.com/offer",
    "method": 2,
    "flow": 12345
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Data of the new way](#way). The example shows the main fields. |

<a id="copy-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The way ID is missing or the flow ID is incorrect. |
| `bad-id` | There is no way or flow with this ID. |
| `wrong-way` | The way is not in the flow. |
| `access-denied` | The source or selected flow is not yours. |
| `wrong-user` | The source or selected flow does not belong to the member from the `user` parameter. |
| `no-name` | The name of the new way is missing. |
| `create` | The way was not copied: the selected flow belongs to another user. |

<a id="edit"></a>
## flows/edit - Edit a way

**Method**: GET, POST

- User: `https://domain.com/api/flows/edit.json?id={token}`
- Team: `https://domain.com/api/flows/edit.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/edit.json?id={token}&scope=admin`

Changes the settings of a way. Parameters you do not pass keep their values.

<a id="edit-params"></a>
### Parameters

**The way and its content**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `way` | int | yes | Numeric way ID. |
| `user` | int | — | Team only: ID of the member who owns the flow. |
| `name` | string | — | New way name. |
| `active` | bool | — | Whether the way is active. With `0`, no traffic is sent to the way. |
| `site` | int | — | ID of the [storage site](api-sites.md), `0` - use the link. |
| `url` | string | — | Link or file path, you can use [macros](../docs/en/macros.md#macros). |
| `method` | int | — | [Working method](#methods) for the link. |
| `nostore` | bool | — | Do not store the clicks of this way in the log. With `0`, the flow setting applies. |
| `hide1` … `hide6` | string | — | Hidden data of the way, used instead of the hidden data of the flow. |

**Second step**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `nxsite` | int | — | ID of the second-step site, `0` - use the link. |
| `nxurl` | string | — | Second-step link or file path. |
| `nxmethod` | int | — | [Working method](#methods) for the second-step link. |

**Distribution and filters**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pos` | int | — | Probability of showing the way in percent from 1 to 100, `0` - share the remainder among the ways without a set probability. |
| `prio` | int | — | Way priority from -9 to 9, `0` by default. Ways with a lower value get traffic first. |
| `geo` | list | — | List of two-letter ISO codes of the countries the way is shown for. |
| `nogeo` | list | — | List of two-letter ISO codes of the countries the way is hidden from. |
| `mobile` | int | — | Type of allowed traffic, `0` by default. |
| `bots` | bool | — | Exclude bots by browser. |
| `adid` | bool | — | Exclude visits without an ad click ID. |
| `filters` | bool | — | Exclude visits by blacklists. |
| `lang` | bool | — | Exclude visits if the browser language does not match the countries in the `geo` list. |
| `uwl` | string | — | White list of words in the URL, passed as text, one entry per line. Words separated by commas on one line must all be present in the URL. |
| `ubl` | string | — | Black list of words in the URL, in the same format as the white list `uwl`. |

Traffic is split between the ways that match the visitor and have the lowest `prio` value. Ways with the next value are used only if none of those match. This is convenient for setting up backup ways.

Type of allowed traffic `mobile`:

| Value | Description |
| --- | --- |
| `0` | Any traffic (default) |
| `1` | Mobile only |
| `2` | Desktop only |
| `3` | Mobile: only iOS |
| `4` | Mobile: except iOS |

**Schedule**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `wd1` … `wd7` | bool | — | Whether the way runs on this day of the week, from Monday `wd1` to Sunday `wd7`, `1` by default. |
| `fh`, `fm` | int | — | Start hour (from 0 to 23) and minute (from 0 to 59) of the working period. |
| `th`, `tm` | int | — | End hour (from 0 to 23) and minute (from 0 to 59) of the working period. |
| `tz` | string | — | Time zone of the schedule and the cap, for example `Europe/Berlin`. The server time zone is used by default. |

If all four time values are zero, the way runs around the clock. If the start is later than the end, the period runs past midnight and belongs to the day of the week on which it started.

**Cap**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `limit` | int | — | Period over which leads are counted, `0` by default. |
| `cap` | int | — | Maximum number of leads per period. If a period is selected, specify a value above zero, otherwise the way does not accept traffic. |
| `status` | int | — | Status of the leads counted in the cap, `0` by default. |
| `goal` | int | — | [Goal](../docs/en/goal.md) of the leads counted in the cap, `0` by default. |

Period `limit` over which leads are counted, see [Caps and limits](../docs/en/split.md#caps):

| Value | Description |
| --- | --- |
| `0` | Cap disabled (default) |
| `1` | 24 hours from the current moment |
| `2` | From midnight, the current calendar day |
| `3` | Week, 7 days from the current moment |
| `4` | Month, 30 days from the current moment |
| `5` | Year, 365 days from the current moment |
| `6` | Any time |
| `7` | Working hours, the last working period by the schedule (from midnight if no working time is set) |

Lead status `status`:

| Value | Description |
| --- | --- |
| `0` | Any leads (default) |
| `1` | Valid leads only: new, on hold, approved and cancelled |
| `2` | Awaiting leads: new only |
| `3` | Approved leads |
| `4` | Approved and on hold |
| `5` | Any leads except cancelled: new, on hold and approved |

Lead goal `goal`:

| Value | Description |
| --- | --- |
| `0` | Leads with any goal or without one (default) |
| `1` | Leads without a goal |
| `2` | Leads with the first goal |
| `3` | Leads with the second goal |
| `4` | Leads with the third goal |
| `5` | Leads with the fourth goal |
| `6` | Leads with the fifth goal |

<a id="edit-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/edit.json?id={token}' \
  --data-urlencode 'way=679' \
  --data-urlencode 'geo=ru,kz' \
  --data-urlencode 'limit=2' \
  --data-urlencode 'cap=50' \
  --data-urlencode 'status=3'
```

<a id="edit-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 679,
    "name": "Reserve",
    "active": true,
    "site": 0,
    "url": "https://my-reserve.com/offer",
    "method": 2,
    "limit": 2,
    "cap": 50,
    "status": 3,
    "geo": [
      "ru",
      "kz"
    ],
    "flow": 12345
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Way data](#way) after the change. The example shows the main fields. |

<a id="edit-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The way ID is missing. |
| `bad-id` | There is no way with this ID. |
| `wrong-way` | The way is not in the flow. |
| `access-denied` | The flow the way belongs to is not yours. |
| `wrong-user` | The flow the way belongs to does not belong to the member from the `user` parameter. |
| `create` | The way was not changed: no settings were passed, the name is empty, or the only setting is a site that is not available. |

<a id="del"></a>
## flows/del - Delete a way

**Method**: GET, POST

- User: `https://domain.com/api/flows/del.json?id={token}`
- Team: `https://domain.com/api/flows/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/flows/del.json?id={token}&scope=admin`

Deletes a way from a flow. A deleted way cannot be restored, but the click and lead statistics stay in the reports. A flow with no ways left does not accept traffic.

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `way` | int | yes | Numeric way ID. |
| `user` | int | — | Team only: ID of the member who owns the flow. |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/flows/del.json?id={token}' \
  --data-urlencode 'way=681'
```

<a id="del-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 681,
    "name": "Reserve 2",
    "active": true,
    "site": 0,
    "url": "https://my-reserve.com/offer",
    "method": 2,
    "flow": 12345
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Data of the deleted way](#way). The example shows the main fields. |

<a id="del-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The way ID is missing. |
| `bad-id` | There is no way with this ID. |
| `wrong-way` | The way is not in the flow. |
| `access-denied` | The flow the way belongs to is not yours. |
| `wrong-user` | The flow the way belongs to does not belong to the member from the `user` parameter. |
| `create` | The way could not be deleted. |

<a id="methods"></a>
## Working methods

The methods are the same for ways, the second step and the trafficback. If a storage site is selected, the method is not used. For more information, see [Available working methods](../docs/en/method.md#available).

| Value | Description |
| --- | --- |
| `0` | [Redirect by URL (302)](../docs/en/method.md#http302) (default) |
| `1` | [Redirect by URL and glue (301)](../docs/en/method.md#http301) |
| `2` | [Redirect via separate page (meta)](../docs/en/method.md#redirect) |
| `9` | [Redirect via script (js)](../docs/en/method.md#jsgo) |
| `3` | [Show the URL in IFrame](../docs/en/method.md#iframe) |
| `4` | [Show the URL contents (curl)](../docs/en/method.md#curl) |
| `5` | [Show the URL contents with no changes](../docs/en/method.md#proxy) |
| `6` | [Open local file](../docs/en/method.md#local) |
| `7` | [Show error page](../docs/en/method.md#error) |
| `8` | [Show blank page](../docs/en/method.md#blank) |
