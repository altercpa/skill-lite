# Google conversions API

The Google conversions API manages [offline conversion exports](../docs/en/gclid.md) that Google Ads downloads from a link as a CSV file. An export stores the conditions for selecting leads and the file settings. The token, request format, errors and workspaces are described in [API interface](api.md).

> [!NOTE]
> **Add-on module.** These functions are available only on trackers with the "Google conversions" module installed. Without it, any `gclid` call returns the `func` error.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Export list](#list) | Find exports and get their links |
| [Get an export](#show) | Get all settings of one export |
| [Create an export](#add) | Create an export and get a link for Google Ads |
| [Edit an export](#edit) | Change the lead selection, domain, mode or file password |
| [Clone an export](#clone) | Create a copy of an export with a new link |
| [Delete an export](#del) | Delete an export and disable its link |
| [Fields with gclid](#tags) | Find out which lead field the Google Click ID can be taken from |
| [Link domains](#domains) | Find out which domains can be used for the link |
| [Flows](#flows) | Get the flows for lead selection |
| [Country codes](#geo) | Get the country codes for lead selection |
| [Goals](#goals) | Find out the conversion names that go into the file |

<a id="rules"></a>
## Good to know

- An export belongs to a user or a team. A user's file contains the user's leads, a team's file contains the team's leads.
- The link to a team's file always uses the tracker's system domain.
- In the administrator workspace, specify the owner of the export: a user in the `user` parameter or a team in the `gang` parameter, but not both at once. An export without an owner produces an empty file.
- Pass lists of flows and countries as an array or a comma-separated string, for example: `ru,kz,by`.

<a id="record"></a>
## Export data

The functions that get, create, edit and clone an export return it with all its settings. The [export list](#list) function returns only the main fields.

| Field | Description |
| --- | --- |
| `id` | Numeric export ID. |
| `name` | Export name. |
| `item` | Code of the [lead field](#tags) that the Google Click ID is taken from. |
| `domain` | ID of the [link domain](#domains), `0` for the system domain. |
| `geo` | List of lead countries (array), empty for any country. |
| `last` | Time of the last file download in production mode as a Unix timestamp, `0` if the file has not been downloaded yet. |
| `url` | Link to the [conversion file](#file) to enter in Google Ads. |
| `user` | ID of the user who owns the export, `0` for a team export. |
| `gang` | ID of the team that owns the export, `0` for a user export. |
| `flows` | List of flow IDs (array), empty for any flow. |
| `utms` | Value of the **UTM Source** tag for lead selection, an empty string for any. |
| `utmc` | Value of the **UTM Campaign** tag for lead selection. |
| `utmn` | Value of the **UTM Content** tag for lead selection. |
| `utmt` | Value of the **UTM Term** tag for lead selection. |
| `utmm` | Value of the **UTM Medium** tag for lead selection. |
| `utmd` | Domain that the lead was sent from, for lead selection. |
| `trash` | Do not export leads in trash, `0` or `1`. |
| `cancel` | Do not export cancelled leads, `0` or `1`. |
| `mode` | [File mode](#file): `0` - production, `1` - setup. |
| `login` | Login for downloading the file. |
| `pass` | Password for downloading the file. |
| `lead` | ID of the last lead exported in production mode, `0` if no leads have been exported yet. |

<a id="list"></a>
## gclid/list - Export list

**Method**: GET, POST

- User: `https://domain.com/api/gclid/list.json?id={token}`
- Team: `https://domain.com/api/gclid/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/list.json?id={token}&scope=admin`

Returns the list of exports with their links. New exports come first.

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `search` | string | — | Words to search for in the export name. |
| `domain` | int | — | ID of the [link domain](#domains). |
| `item` | string | — | Code of the [gclid field](#tags). |
| `page` | int | — | Page number, default `1`. |
| `show` | int | — | Exports per page, default `50`. Pass `0` to get all exports at once. |
| `user` | int | — | Administrator only: ID of the user who owns the export. |
| `gang` | int | — | Administrator only: ID of the team that owns the export. |

<a id="list-request"></a>
### Request

```bash
curl 'https://domain.com/api/gclid/list.json?id={token}' \
  --data-urlencode 'show=10'
```

<a id="list-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "12": {
      "id": 12,
      "name": "Google Ads RU",
      "item": "lead_adid",
      "domain": 7,
      "geo": [
        "ru",
        "kz"
      ],
      "last": 0,
      "url": "https://shop.example.com/google-conversions-3f1c8a06e2b74d59.csv"
    }
  },
  "nav": {
    "total": 1,
    "page": 1,
    "pages": 1,
    "show": 10
  }
}
```

| Field | Description |
| --- | --- |
| `data` | The exports, keyed by numeric export ID. The fields are described in [Export data](#record). |
| `nav` | Pagination data, the fields are listed below. Not returned if `show` is `0`. |

Inside `nav`, the data is an object with these fields:

| Field | Description |
| --- | --- |
| `total` | Total number of exports found. |
| `page` | Number of the current page. |
| `pages` | Number of pages. |
| `show` | Exports per page. |

<a id="show"></a>
## gclid/show - Get an export

**Method**: GET, POST

- User: `https://domain.com/api/gclid/show.json?id={token}`
- Team: `https://domain.com/api/gclid/show.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/show.json?id={token}&scope=admin`

Returns all settings of one export.

<a id="show-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `doc` | int | yes | Numeric export ID. |
| `user` | int | — | Administrator only: ID of the user who owns the export. |
| `gang` | int | — | Administrator only: ID of the team that owns the export. |

<a id="show-request"></a>
### Request

```bash
curl 'https://domain.com/api/gclid/show.json?id={token}' \
  --data-urlencode 'doc=12'
```

<a id="show-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12,
    "name": "Google Ads RU",
    "item": "lead_adid",
    "domain": 7,
    "geo": [
      "ru",
      "kz"
    ],
    "last": 0,
    "url": "https://shop.example.com/google-conversions-3f1c8a06e2b74d59.csv",
    "user": 13,
    "gang": 0,
    "flows": [
      41
    ],
    "utms": "google",
    "utmc": "",
    "utmn": "",
    "utmt": "",
    "utmm": "",
    "utmd": "",
    "trash": 1,
    "cancel": 0,
    "mode": 0,
    "login": "",
    "pass": "",
    "lead": 0
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Export data](#record). |

<a id="show-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The export ID is missing. |
| `not-found` | There is no export with this ID. |
| `access` | The export belongs to another owner. |

<a id="add"></a>
## gclid/add - Create an export

**Method**: GET, POST

- User: `https://domain.com/api/gclid/add.json?id={token}`
- Team: `https://domain.com/api/gclid/add.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/add.json?id={token}&scope=admin`

Creates a new export and returns it with the file link. Enter this link in Google Ads as the source for scheduled conversion uploads.

<a id="add-params"></a>
### Parameters

**File and link**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | yes | Export name, up to 50 characters. |
| `item` | string | yes | Code of the [gclid field](#tags), usually `lead_adid`. |
| `domain` | int | — | ID of the [link domain](#domains), default `0` - the system domain. |
| `mode` | int | — | [File mode](#file): `0` - production (default), `1` - setup. |
| `login` | string | — | Login for downloading the file, up to 50 characters without quotes, colons or `<`. Takes effect only together with the password. |
| `pass` | string | — | Password for downloading the file, up to 50 characters without quotes or `<`. |

**Lead selection**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `flows` | list | — | List of [flow](#flows) IDs. Any flow by default. |
| `geo` | list | — | List of two-letter ISO [country](#geo) codes. Any country by default. |
| `utms` | string | — | Value of the **UTM Source** tag, must match exactly. |
| `utmc` | string | — | Value of the **UTM Campaign** tag. |
| `utmn` | string | — | Value of the **UTM Content** tag. |
| `utmt` | string | — | Value of the **UTM Term** tag. |
| `utmm` | string | — | Value of the **UTM Medium** tag. |
| `utmd` | string | — | Domain that the lead was sent from. |
| `trash` | bool | — | Do not export leads in trash, default `1`. |
| `cancel` | bool | — | Do not export cancelled leads, default `0`. |

**Owner**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user to create the export for. |
| `gang` | int | — | Administrator only: ID of the team to create the export for. |

<a id="add-request"></a>
### Request

```bash
curl 'https://domain.com/api/gclid/add.json?id={token}' \
  --data-urlencode 'name=Google Ads RU' \
  --data-urlencode 'item=lead_adid' \
  --data-urlencode 'domain=7' \
  --data-urlencode 'flows=41' \
  --data-urlencode 'geo=ru,kz' \
  --data-urlencode 'utms=google'
```

<a id="add-response"></a>
### Response

Returns the [data of the new export](#record) in the same format as [Get an export](#show).

<a id="add-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-name` | The export name is missing. |  |
| `no-item` | The Google Click ID field is missing. |  |
| `bad-item` | There is no field with this code. | Choose a code from the list of [gclid fields](#tags). |
| `bad-login` | A login is passed, but nothing is left of it after tags and spaces are removed. | Pass another login, or an empty string to remove it. |
| `bad-pass` | A password is passed, but nothing is left of it after tags and spaces are removed. | Pass another password, or an empty string to remove it. |

<a id="edit"></a>
## gclid/edit - Edit an export

**Method**: GET, POST

- User: `https://domain.com/api/gclid/edit.json?id={token}`
- Team: `https://domain.com/api/gclid/edit.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/edit.json?id={token}&scope=admin`

Changes the export settings. Pass only the parameters you want to change: the others keep their values. To remove a selection condition, the login or the password, pass an empty string.

In production mode, new conditions apply only to leads that arrived after the last exported one. Earlier leads will not get into the file, even if they match these conditions.

<a id="edit-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `doc` | int | yes | Numeric export ID. |
| `name` | string | — | Export name, up to 50 characters. |
| `item` | string | — | Code of the [gclid field](#tags). |
| `domain` | int | — | ID of the [link domain](#domains), `0` - the system domain. |
| `mode` | int | — | [File mode](#file): `0` - production, `1` - setup. |
| `login` | string | — | Login for downloading the file, with the same requirements as in [Create an export](#add). |
| `pass` | string | — | Password for downloading the file, with the same requirements as in [Create an export](#add). |
| `flows` | list | — | List of [flow](#flows) IDs. |
| `geo` | list | — | List of two-letter ISO [country](#geo) codes. |
| `utms` | string | — | Value of the **UTM Source** tag. |
| `utmc` | string | — | Value of the **UTM Campaign** tag. |
| `utmn` | string | — | Value of the **UTM Content** tag. |
| `utmt` | string | — | Value of the **UTM Term** tag. |
| `utmm` | string | — | Value of the **UTM Medium** tag. |
| `utmd` | string | — | Domain that the lead was sent from. |
| `trash` | bool | — | Do not export leads in trash. |
| `cancel` | bool | — | Do not export cancelled leads. |
| `user` | int | — | Administrator only: ID of the user who owns the export. |
| `gang` | int | — | Administrator only: ID of the team that owns the export. |

<a id="edit-request"></a>
### Request

```bash
curl 'https://domain.com/api/gclid/edit.json?id={token}' \
  --data-urlencode 'doc=12' \
  --data-urlencode 'mode=1' \
  --data-urlencode 'geo=ru,kz,by'
```

<a id="edit-response"></a>
### Response

Returns the updated [export data](#record) in the same format as [Get an export](#show).

<a id="edit-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-id` | The export ID is missing. |  |
| `not-found` | There is no export with this ID. |  |
| `access` | The export belongs to another owner. |  |
| `bad-item` | There is no field with this code. | Choose a code from the list of [gclid fields](#tags). |
| `bad-login` | A login is passed, but nothing is left of it after tags and spaces are removed. | Pass another login, or an empty string to remove it. |
| `bad-pass` | A password is passed, but nothing is left of it after tags and spaces are removed. | Pass another password, or an empty string to remove it. |

<a id="clone"></a>
## gclid/clone - Clone an export

**Method**: GET, POST

- User: `https://domain.com/api/gclid/clone.json?id={token}`
- Team: `https://domain.com/api/gclid/clone.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/clone.json?id={token}&scope=admin`

Creates a copy of an export with all its settings, including the mode, login and password. The copy gets a new link and exports leads from scratch, including those already exported through the original link.

<a id="clone-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `doc` | int | yes | Numeric ID of the original export. |
| `name` | string | yes | Name of the copy, up to 50 characters. |
| `user` | int | — | Administrator only: ID of the user who owns the export. |
| `gang` | int | — | Administrator only: ID of the team that owns the export. |

<a id="clone-request"></a>
### Request

```bash
curl 'https://domain.com/api/gclid/clone.json?id={token}' \
  --data-urlencode 'doc=12' \
  --data-urlencode 'name=Google Ads RU 2'
```

<a id="clone-response"></a>
### Response

Returns the [data of the copy](#record) in the same format as [Get an export](#show).

<a id="clone-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The ID of the original export is missing. |
| `not-found` | There is no export with this ID. |
| `access` | The export belongs to another owner. |
| `no-name` | The name of the copy is missing. |

<a id="del"></a>
## gclid/del - Delete an export

**Method**: GET, POST

- User: `https://domain.com/api/gclid/del.json?id={token}`
- Team: `https://domain.com/api/gclid/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/del.json?id={token}&scope=admin`

Deletes an export. A deleted export cannot be restored, and the file at its link is no longer available.

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `doc` | int | yes | Numeric export ID. |
| `user` | int | — | Administrator only: ID of the user who owns the export. |
| `gang` | int | — | Administrator only: ID of the team that owns the export. |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/gclid/del.json?id={token}' \
  --data-urlencode 'doc=12'
```

<a id="del-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12
  }
}
```

| Field | Description |
| --- | --- |
| `data` | An object where `id` is the ID of the deleted export. |

<a id="del-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The export ID is missing. |
| `not-found` | There is no export with this ID. |
| `access` | The export belongs to another owner. |

<a id="file"></a>
## Conversion file

Google Ads downloads the file from the link in the `url` field of the export. This does not require an API token: anyone who knows the link can get the file. To protect the file, set a login and password for the export and enter the same ones in the upload settings in Google Ads. If they are wrong, the server responds with status 401.

Sample file contents:

```
Google Click ID,Conversion Name,Conversion Time,Conversion Value,Conversion Currency
EXAMPLE-GCLID,reg,2026-07-16 14:22:05+0300,14.0000,USD
```

| Column | Description |
| --- | --- |
| `Google Click ID` | Value of the lead field selected in `item`. Leads where this field is empty are not included in the file. |
| `Conversion Name` | Code of the lead's [goal](../docs/en/goal.md), or `leads` for leads without a goal. The conversion action in Google Ads must have exactly the same name. |
| `Conversion Time` | Time when the lead arrived, with the UTC offset, in the time zone of the export owner. For a team export, the tracker's time zone is used. |
| `Conversion Value` | Lead price (payout). |
| `Conversion Currency` | Currency of the lead price. |

A single download contains no more than 100000 leads. Which leads get into the file depends on `mode`:

| Value | Description |
| --- | --- |
| `0` | Production mode: only new leads no older than 90 days, oldest first. Each lead is exported once, even if its goal or price changes later. |
| `1` | Setup: the newest leads of any age. Every download includes them again. |

> [!WARNING]
> **Important!** In production mode, leads count as exported after any download, even if you just opened the link in a browser. Google will not get them anymore. Test the link in setup mode.

To export leads again, click "Reset" in the list of exports in your account, or [clone the export](#clone) and enter the new link in Google Ads.

<a id="tags"></a>
## gclid/tags - Fields with gclid

**Method**: GET, POST

**URL**: `https://domain.com/api/gclid/tags.json?id={token}`

Returns the lead fields that can contain the Google Click ID. Pass the field code in the `item` parameter. Usually `lead_adid` is the right one: the tracker saves the ad click ID, including `gclid`, in this field.

<a id="tags-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "lead_adid": "adid",
    "utms": "utm_source",
    "utmc": "utm_campaign",
    "utmn": "utm_content",
    "utmt": "utm_term",
    "utmm": "utm_medium",
    "subid": "subid",
    "lead_data1": "data1",
    "lead_data2": "data2"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | List of fields: the key is the field code, the value is the parameter name in the link. |

<a id="domains"></a>
## gclid/domains - Link domains

**Method**: GET, POST

- User: `https://domain.com/api/gclid/domains.json?id={token}`
- Team: `https://domain.com/api/gclid/domains.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/domains.json?id={token}&scope=admin`

Returns the domains that can be used for the file link: the system domain, the user's [parked domains](api-domains.md) and the team's domains. Pass the domain ID in the `domain` parameter. Team exports can use only the system domain.

<a id="domains-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user whose domains you need. |

<a id="domains-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "0": "click.example.com",
    "7": "shop.example.com"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | The domains, keyed by domain ID. `0` is the system domain. |

<a id="flows"></a>
## gclid/flows - Flows

**Method**: GET, POST

- User: `https://domain.com/api/gclid/flows.json?id={token}`
- Team: `https://domain.com/api/gclid/flows.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/flows.json?id={token}&scope=admin`

Returns the user's flows sorted by name. Pass the flow ID in the `flows` parameter. For a team, the list is empty: to get the IDs of its members' flows, use the [flow list](api-flows.md#list).

<a id="flows-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user whose flows you need. |

<a id="flows-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "41": "Google RU",
    "42": "Main flow"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | List of flows: the key is the numeric flow ID, the value is its name. |

<a id="geo"></a>
## gclid/geo - Country codes

**Method**: GET, POST

**URL**: `https://domain.com/api/gclid/geo.json?id={token}`

Returns the countries with names in your interface language. Pass the country code in the `geo` parameter. The example shows part of the list.

<a id="geo-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "de": "Germany",
    "ru": "Russia"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | List of countries: the key is the two-letter ISO code, the value is the country name. |

<a id="goals"></a>
## gclid/goals - Goals

**Method**: GET, POST

- User: `https://domain.com/api/gclid/goals.json?id={token}`
- Team: `https://domain.com/api/gclid/goals.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/gclid/goals.json?id={token}&scope=admin`

Returns the user's enabled [goals](../docs/en/goal.md). The goal code is used in the `Conversion Name` column of the [conversion file](#file), so create a conversion action with the same name in Google Ads for each goal. For a team, the list is empty because each member sets their own goals.

<a id="goals-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user whose goals you need. |

<a id="goals-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "1": "reg",
    "2": "dep"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | List of goals: the key is the goal number, the value is the goal code. |
