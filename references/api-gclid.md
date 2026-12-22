# Google conversions API

The Google conversions API manages offline conversion exports that Google Ads fetches by link as a CSV file. An export is a lead selection plus file settings, and the tracker itself never calls Google. The token, request format, errors and workspaces are described in [API interface](api.md).

> [!NOTE]
> **Add-on module.** This API exists only on trackers with the "Google conversions" module installed. Without the module, `gclid` calls return the `func` error with HTTP status 500.

<a id="owner"></a>
## Workspaces and owners

An export has one owner: a user or a team. The `scope` parameter defines whose exports a function sees, see [Workspaces and permissions](api.md#scope).

- `user` (default) - your exports.
- `gang` or `team` - your team's exports, for the team lead only. The `user` parameter does not change which exports you get, but a user outside the team gives the `scope` error.
- `admin` or `sys` - the exports of the user in `user` or the team in `gang`, for administrators only. Pass exactly one of these parameters.

A function does not work with another owner's export and returns `access`.

> [!WARNING]
> **Important!** A team export file contains no conversions, only the header line. To send data to Google, create exports in the user workspace.

<a id="list"></a>
## Export list

**User URL**: `https://domain.com/api/gclid/list.json?id={token}`

**Team URL**: `https://domain.com/api/gclid/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/list.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the exports of the selected owner, newest first.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |
| `search` | Search by name. |
| `domain` | Domain ID. `0` does not filter, so exports on the system domain cannot be selected on their own. |
| `item` | Code of the gclid field, see [Fields with gclid](#tags). |
| `page` | Page number, starting from `1`. Default: `1`. |
| `show` | Exports per page, `0` for all at once. Default: `50`. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Exports keyed by export ID. An empty list `[]` if nothing is found. |
| `nav` | Pagination: `total`, `page`, `pages`, `show`. Absent when `show=0`. |

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Numeric export ID. |
| `name` | Name. |
| `item` | Code of the lead field that holds the Google Click ID. |
| `domain` | Domain ID of the link, `0` for the system domain. |
| `geo` | Array of country codes, empty for any. |
| `last` | Time of the last download in production mode in UNIX Timestamp format, `0` if none. |
| `url` | Link to the [conversion file](#file). If the domain is not available to you, the link uses the system domain. |

Error codes:

- `scope` - the workspace is not available to you.

**Request example:**

```bash
curl "https://domain.com/api/gclid/list.json?id={token}&show=10"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "12": {
            "id": 12,
            "name": "Google Ads RU",
            "item": "lead_adid",
            "domain": 7,
            "geo": ["ru", "kz"],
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

**Error response example:**

```json
{
    "status": "error",
    "error": "scope"
}
```

<a id="show"></a>
## Get an export

**User URL**: `https://domain.com/api/gclid/show.json?id={token}&doc={doc}`

**Team URL**: `https://domain.com/api/gclid/show.json?id={token}&doc={doc}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/show.json?id={token}&doc={doc}&scope=admin&user={user}`

**Method**: GET or POST.

Returns all settings of one export.

Request parameters:

| Field | Description |
| --- | --- |
| `doc` | Required. Export ID. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The full export record: all fields of the [list](#list) and the fields below. |

Additional fields of `data`:

| Field | Description |
| --- | --- |
| `user` | ID of the owner user, `0` for a team export. |
| `gang` | ID of the owner team, `0` for a personal export. |
| `offers` | Array of offer IDs. Does not affect the export, see [Offers](#offers). |
| `flows` | Array of flow IDs, empty for any. |
| `utms` | Filter by the `utm_source` tag, an empty string for no filter. |
| `utmc` | Filter by the `utm_campaign` tag. |
| `utmn` | Filter by the `utm_content` tag. |
| `utmt` | Filter by the `utm_term` tag. |
| `utmm` | Filter by the `utm_medium` tag. |
| `utmd` | Filter by the `domain` tag. |
| `trash` | `1` - trash is not exported, `0` - it is. |
| `cancel` | `1` - declined leads are not exported, `0` - they are. |
| `mode` | File mode: `0` - production, `1` - setup, see [Conversion file](#file). |
| `login` | Login for the HTTP authorization of the file. |
| `pass` | Password for the HTTP authorization of the file, in plain text. |
| `lead` | ID of the last lead served in production mode, `0` if nothing has been served yet. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - `doc` is not passed.
- `not-found` - there is no such export.
- `access` - the export belongs to another owner.

**Request example:**

```bash
curl "https://domain.com/api/gclid/show.json?id={token}&doc=12"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12,
        "name": "Google Ads RU",
        "item": "lead_adid",
        "domain": 7,
        "geo": ["ru", "kz"],
        "last": 0,
        "url": "https://shop.example.com/google-conversions-3f1c8a06e2b74d59.csv",
        "user": 13,
        "gang": 0,
        "offers": [],
        "flows": [41],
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

**Error response example:**

```json
{
    "status": "error",
    "error": "not-found"
}
```

<a id="add"></a>
## Create an export

**User URL**: `https://domain.com/api/gclid/add.json?id={token}`

**Team URL**: `https://domain.com/api/gclid/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/add.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Creates an export. The owner comes from the selected workspace.

Request parameters:

| Field | Description |
| --- | --- |
| `name` | Required. Name, up to 50 characters, the rest is cut off. |
| `item` | Required. A code from the [Fields with gclid](#tags) function, case does not matter. |
| `domain` | An ID from the [Link domains](#domains) function. The value is not checked: for an unavailable domain the link uses the system one. Default: `0`, the system domain. |
| `flows` | Flow IDs: an array or a comma-separated string. Empty for any. |
| `geo` | Country codes: an array or a comma-separated string. Empty for any. |
| `offers` | Offer IDs: an array or a comma-separated string. They are saved but do not affect the export. |
| `utms` | Filter by the `utm_source` tag, exact match. |
| `utmc` | Filter by the `utm_campaign` tag. |
| `utmn` | Filter by the `utm_content` tag. |
| `utmt` | Filter by the `utm_term` tag. |
| `utmm` | Filter by the `utm_medium` tag. |
| `utmd` | Filter by the `domain` tag. |
| `trash` | `1` - do not export trash, `0` - export it. Default: `1`. |
| `cancel` | `1` - do not export declined leads, `0` - export them. Default: `0`. |
| `mode` | `1` - setup mode, any other value - production. Default: `0`. |
| `login` | Login for the HTTP authorization of the file. With a colon inside, authorization fails. |
| `pass` | Password for the HTTP authorization of the file. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

In text fields, quotes are stored as `&#34;` and `&#39;`, and HTML tags are removed. So do not use quotes or `<` in `login` and `pass`: authorization with them fails.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#show) of the new export. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-name` - `name` is not passed.
- `no-item` - `item` is not passed.
- `bad-item` - the code is not among the [Fields with gclid](#tags).
- `db` - the export could not be saved.

**Request example:**

```bash
curl "https://domain.com/api/gclid/add.json?id={token}" \
  --data-urlencode "name=Google Ads RU" \
  -d item=lead_adid -d domain=7 -d flows=41 -d geo=ru,kz -d utms=google
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-item"
}
```

<a id="edit"></a>
## Edit an export

**User URL**: `https://domain.com/api/gclid/edit.json?id={token}&doc={doc}`

**Team URL**: `https://domain.com/api/gclid/edit.json?id={token}&doc={doc}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/edit.json?id={token}&doc={doc}&scope=admin&user={user}`

**Method**: GET or POST.

Changes only the fields you pass, and without any returns the export as it is. The owner, `last` and `lead` cannot be changed, and new filters do not bring already served leads back into the file.

Request parameters:

| Field | Description |
| --- | --- |
| `doc` | Required. Export ID. |
| `name`, `item`, `domain` | As in [Create an export](#add). An empty `name` is saved too. |
| `flows`, `geo`, `offers` | As in [Create an export](#add). An empty string clears the filter. |
| `utms`, `utmc`, `utmn`, `utmt`, `utmm`, `utmd` | Tag filters. An empty string clears the filter. |
| `trash`, `cancel`, `mode` | As in [Create an export](#add). |
| `login`, `pass` | As in [Create an export](#add). An empty string clears the value. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#show) of the export after the change. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - `doc` is not passed.
- `not-found` - there is no such export.
- `access` - the export belongs to another owner.
- `bad-item` - the code is not among the [Fields with gclid](#tags), an empty `item` is rejected too.
- `db` - the export could not be saved.

**Request example:**

```bash
curl "https://domain.com/api/gclid/edit.json?id={token}&doc=12" -d mode=1 -d geo=ru,kz,by
```

<a id="clone"></a>
## Clone an export

**User URL**: `https://domain.com/api/gclid/clone.json?id={token}&doc={doc}`

**Team URL**: `https://domain.com/api/gclid/clone.json?id={token}&doc={doc}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/clone.json?id={token}&doc={doc}&scope=admin&user={user}`

**Method**: GET or POST.

Creates a copy of an export with all its settings, including `mode`, `login` and `pass`. The copy has its own link, and its export mark is reset: `last` and `lead` are `0`.

Request parameters:

| Field | Description |
| --- | --- |
| `doc` | Required. ID of the source export. |
| `name` | Required. Name of the copy. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#show) of the copy. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - `doc` is not passed.
- `not-found` - there is no source export.
- `access` - the export belongs to another owner.
- `no-name` - `name` is not passed.
- `db` - the copy could not be saved.

**Request example:**

```bash
curl "https://domain.com/api/gclid/clone.json?id={token}&doc=12" --data-urlencode "name=Google Ads RU 2"
```

<a id="del"></a>
## Delete an export

**User URL**: `https://domain.com/api/gclid/del.json?id={token}&doc={doc}`

**Team URL**: `https://domain.com/api/gclid/del.json?id={token}&doc={doc}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/del.json?id={token}&doc={doc}&scope=admin&user={user}`

**Method**: GET or POST.

Deletes an export. Its link stops serving the file.

Request parameters:

| Field | Description |
| --- | --- |
| `doc` | Required. Export ID. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Object with the `id` of the deleted export. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - `doc` is not passed.
- `not-found` - there is no such export.
- `access` - the export belongs to another owner.
- `db` - the export could not be deleted.

**Request example:**

```bash
curl "https://domain.com/api/gclid/del.json?id={token}&doc=12"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12
    }
}
```

<a id="file"></a>
## Conversion file

The link in the `url` field looks like `https://<domain>/google-conversions-<code>.csv`. The site on the selected domain serves the file, so the domain must be connected to the tracker. No API token is needed to download it: anyone who knows the link gets the file. You can protect it with a login and password.

```
Google Click ID,Conversion Name,Conversion Time,Conversion Value,Conversion Currency
EXAMPLE-GCLID,reg,2026-07-16 14:22:05+0300,14.0000,USD
```

| Field | Description |
| --- | --- |
| `Google Click ID` | Value of the lead's `item` field. Leads with an empty field are left out. |
| `Conversion Name` | Goal code of the lead, `leads` without a goal. |
| `Conversion Time` | Lead creation time in the time zone of the owner's profile, with the offset. |
| `Conversion Value` | Lead price. |
| `Conversion Currency` | Currency of the price. |

The file holds the owner's leads that pass all filters, at most 100,000 lines at a time. Which ones depends on the mode:

- `mode=0`, production: leads after the `lead` mark and not older than 90 days, oldest first. Every download moves `lead` and `last`. A lead is served once: if its goal or price changes later, it does not come back.
- `mode=1`, setup: the newest leads of any age, newest first. The mark does not move.

If both `login` and `pass` are set, the file is protected by HTTP Basic authorization. A wrong pair gets status 401.

> [!WARNING]
> **Important!** In production mode every download moves the mark, including your own from a browser. Conversions already served do not appear in the file again. Check the link in `mode=1`.

The API cannot reset the mark. Use the "Reset" button in your account or [clone the export](#clone), but the copy has a new link.

<a id="tags"></a>
## Fields with gclid

**URL**: `https://domain.com/api/gclid/tags.json?id={token}`

**Method**: GET or POST.

Returns the codes for the `item` parameter: the lead fields that can hold the Google Click ID. Usually it is `lead_adid`: the ad click ID goes there, `gclid` included.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok`. |
| `data` | Object: field code and its name. |

**Successful response example:**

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

<a id="domains"></a>
## Link domains

**User URL**: `https://domain.com/api/gclid/domains.json?id={token}`

**Team URL**: `https://domain.com/api/gclid/domains.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/domains.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the domains for the `domain` parameter. First comes `0`, the system domain, then your parked domains and your team's domains. In the team workspace, and for an administrator without `user`, there is only the system one.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Object: domain ID and its name. |

Error codes:

- `scope` - the workspace is not available to you.

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "0": "click.example.com",
        "7": "shop.example.com"
    }
}
```

<a id="offers"></a>
## Offers

**User URL**: `https://domain.com/api/gclid/offers.json?id={token}`

**Team URL**: `https://domain.com/api/gclid/offers.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/offers.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Offers play no part in selecting leads, so the function always returns an empty list.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | An empty list. |

Error codes:

- `scope` - the workspace is not available to you.

**Successful response example:**

```json
{
    "status": "ok",
    "data": []
}
```

<a id="flows"></a>
## Flows

**User URL**: `https://domain.com/api/gclid/flows.json?id={token}`

**Team URL**: `https://domain.com/api/gclid/flows.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/flows.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the owner's flows for the `flows` parameter. The flows are sorted by name. In the team workspace, and for an administrator without `user`, the list is empty.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Object: flow ID and its name. |

Error codes:

- `scope` - the workspace is not available to you.

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "41": "Google RU",
        "42": "Main flow"
    }
}
```

<a id="geo"></a>
## Country codes

**URL**: `https://domain.com/api/gclid/geo.json?id={token}`

**Method**: GET or POST.

Returns the country codes for the `geo` parameter: about 250 pairs of code and name. The names come in your interface language.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok`. |
| `data` | Object: country code and its name. |

**Successful response example (shortened):**

```json
{
    "status": "ok",
    "data": {
        "de": "Germany",
        "ru": "Russia"
    }
}
```

<a id="goals"></a>
## Goals

**User URL**: `https://domain.com/api/gclid/goals.json?id={token}`

**Team URL**: `https://domain.com/api/gclid/goals.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/gclid/goals.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the owner's enabled goals. An export has no goal filter. The goal code of a lead goes into the `Conversion Name` column, so give the conversion action in Google Ads the same name.

The list is empty if there are no goals, in the team workspace and for an administrator without `user`.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Object: goal number and its code. |

Error codes:

- `scope` - the workspace is not available to you.

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "1": "reg",
        "2": "dep"
    }
}
```
