# Postbacks 2.0 API

The Postbacks 2.0 API manages the rules by which the tracker sends an HTTP request or a Telegram message when something happens to a lead. Unlike [flow postbacks](../docs/en/tags.md#postback), one rule covers all leads of its owner. The token, request format, errors and workspaces are described in [API interface](api.md).

> [!NOTE]
> **Add-on module.** This API exists only on trackers with the "Postbacks 2.0" module installed. Without the module, `p2b` calls return the `func` error with HTTP status 500.

<a id="owner"></a>
## Workspaces and owners

The `scope` parameter defines whose postbacks a function sees, see [Workspaces and permissions](api.md#scope).

- `user` (default) - your postbacks. They fire on your leads.
- `gang` or `team` - your team's postbacks, for the team lead only. They fire on the team's leads. The `user` parameter does not change which postbacks you get, but a user outside the team gives the `scope` error.
- `admin` or `sys` - for administrators only: the postbacks of the user in `user` or the team in `gang`. Pass one of these parameters.

If you pass `user=0&gang=0` or neither parameter in the administrator workspace, the function works with system postbacks. They fire on the leads of every tracker user.

A function does not work with another owner's postback and returns `access`.

<a id="rules"></a>
## When it fires

A postback fires if it is enabled (`active`), the event is checked, and the tag and goal match. A postback with no events checked never fires.

| Field | Description |
| --- | --- |
| `global` | A lead is created, or any change to a lead is saved. |
| `new` | A lead is created or returned to the "New" status. |
| `hold` | A lead is moved to "Hold". |
| `approve` | A lead is moved to "Approve". |
| `cancel` | A lead is moved to "Cancel". |
| `trash` | A lead is moved to "Trash". |

Selection by tag (`filter` and `value`):

- `filter` is empty - all leads.
- `value` is set - the lead field must match it exactly.
- `value` is `*` - the lead field is not empty.
- `value` is empty - only leads where this field is empty.

Selection by goal (`goal`): an empty list means any goal, otherwise only the listed goal numbers. Number `0` is a lead without a goal.

<a id="send"></a>
## How it is sent

If `post` is not empty, a POST request goes out, otherwise GET. The address must start with `http://` or `https://`, or the request is not sent. The tracker waits at most 5 seconds for the response and does not follow redirects.

- `async=1` (default): sends go through a queue about once a minute. Macros take the lead data as it is at sending time.
- `async=0`: the request goes out at once, while the lead change is being processed.

Sends appear in the [outgoing postbacks log](api-logs.md#postbacks).

A proxy in `proxy`: `host:port`, `host:port:user:pass` or `scheme://user:pass@host:port`. The form with a scheme and no login does not work. If the field is empty, the server proxy applies when one is set up.

<a id="telegram"></a>
### Telegram

With `type=1` your bot sends the message:

- `url` - the bot token.
- `header` - the chat ID.
- `post` - the message text with Markdown formatting.

Markdown characters in macro values are escaped, so they do not break the message. The `format` field is not used.

<a id="auth"></a>
### Authorization before sending

With `auth=1` the tracker first sends a request to `aurl` and takes a token from the response. The main postback gets it in the `{token}` macro.

- `apost`, `aheader`, `aformat` - body, headers and body format of the authorization request.
- `apath` - dotted path to the token in the JSON response, for example `data.access_token`. If the path is empty, the whole response is the token.
- `avalid` - how many minutes to keep the token. `0` - request it before every send.

If `apath` is set and the response holds no token there, the main postback is not sent. Without `apath` the response is not checked: the postback goes out even if authorization failed, and such a token is kept for `avalid` minutes.

<a id="macros"></a>
## Macros

Macros are substituted into `url`, `post`, `header`, `aurl`, `apost` and `aheader`. All [flow postback macros](../docs/en/tags.md#macros) work. There are also:

| Field | Description |
| --- | --- |
| `{fid}` | Numeric flow ID, `{flow}` gives its character code. |
| `{flowname}` | Flow name. |
| `{url}` | Flow link. |
| `{wayname}` | Way name. |
| `{sitename}` | Local site name. |
| `{siteurl}` | Local site address. |
| `{customer}` | Customer tag. |
| `{cost}` | Lead cost. |
| `{costcur}` | Cost currency. |
| `{gbraid}`, `{wbraid}`, `{ttclid}`, `{msclkid}`, `{yclid}` | The same ad click ID as `{adid}`. |
| `{token}` | Token from the authorization request, see [Authorization before sending](#auth). |

Values are URL-encoded, in a body of format `3` they are escaped for JSON. Headers get them URL-encoded too: `+`, `/` and `=` arrive as `%2B`, `%2F` and `%3D`. An unknown macro stays in the text as it is, and `{meta:key}` without a value is removed.

<a id="list"></a>
## Postback list

**User URL**: `https://domain.com/api/p2b/list.json?id={token}`

**Team URL**: `https://domain.com/api/p2b/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/p2b/list.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the postbacks of the selected owner, sorted by name.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |
| `search` | Search by name. |
| `filter` | Only postbacks with this tag, see [Tags](#tags). |
| `value` | Only postbacks with this tag value. |
| `event` | Only with this event, a number from the [Events](#events) function. |
| `type` | `0` - HTTP, `1` - Telegram. |
| `page` | Page number, starting from `1`. Default: `1`. |
| `show` | Postbacks per page, `0` for all at once. Default: `50`. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Postbacks keyed by postback ID. An empty list `[]` if nothing is found. |
| `nav` | Pagination: `total`, `page`, `pages`, `show`. Absent when `show=0`. |

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Numeric postback ID. |
| `active` | `1` - enabled, `0` - paused. |
| `name` | Name. |
| `type` | `0` - HTTP, `1` - Telegram. |
| `filter` | Code of the tag field, an empty string for no selection. |
| `value` | Tag value. |
| `global`, `new`, `hold`, `approve`, `cancel`, `trash` | `1` if the event is checked, see [When it fires](#rules). |
| `async` | `1` - sent through the queue. |
| `nolog` | `1` - not logged. |
| `auth` | `1` - with authorization before sending. |

Error codes:

- `scope` - the workspace is not available to you.

**Request example:**

```bash
curl "https://domain.com/api/p2b/list.json?id={token}&event=3"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "21": {
            "id": 21,
            "active": 1,
            "name": "Approve to tracker",
            "type": 0,
            "filter": "utms",
            "value": "fb",
            "global": 0,
            "new": 0,
            "hold": 0,
            "approve": 1,
            "cancel": 0,
            "trash": 0,
            "async": 1,
            "nolog": 0,
            "auth": 0
        }
    },
    "nav": {
        "total": 1,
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

<a id="show"></a>
## Get a postback

**User URL**: `https://domain.com/api/p2b/show.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/p2b/show.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/p2b/show.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Returns all settings of one postback.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. Postback ID. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The full postback record: all fields of the [list](#list) and the fields below. |

Additional fields of `data`:

| Field | Description |
| --- | --- |
| `user` | ID of the owner user, `0` for a team or system postback. |
| `gang` | ID of the owner team, `0` for a personal or system one. |
| `goal` | Array of goal numbers, empty for any. |
| `url` | Request address, the bot token for Telegram. |
| `post` | Request body, the message text for Telegram. |
| `format` | Body format, see [Body formats](#formats). |
| `header` | Request headers, the chat ID for Telegram. |
| `proxy` | Postback proxy, an empty string if not set. |
| `aurl` | Authorization request address. |
| `apost` | Authorization request body. |
| `aformat` | Body format of the authorization request. |
| `aheader` | Authorization request headers. |
| `apath` | Path to the token in the response. |
| `avalid` | How many minutes to keep the token. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - `pb` is not passed.
- `not-found` - there is no such postback.
- `access` - the postback belongs to another owner.

**Request example:**

```bash
curl "https://domain.com/api/p2b/show.json?id={token}&pb=21"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 21,
        "active": 1,
        "name": "Approve to tracker",
        "type": 0,
        "filter": "utms",
        "value": "fb",
        "global": 0,
        "new": 0,
        "hold": 0,
        "approve": 1,
        "cancel": 0,
        "trash": 0,
        "async": 1,
        "nolog": 0,
        "auth": 0,
        "user": 13,
        "gang": 0,
        "goal": [],
        "url": "https://example.com/pb?click={click}&status={status}&payout={price}",
        "post": "",
        "format": 0,
        "header": "",
        "proxy": "",
        "aurl": "",
        "apost": "",
        "aformat": 0,
        "aheader": "",
        "apath": "",
        "avalid": 60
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
## Create a postback

**User URL**: `https://domain.com/api/p2b/add.json?id={token}`

**Team URL**: `https://domain.com/api/p2b/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/p2b/add.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Creates a postback, enabled at once. Check at least one event, or it never fires.

Request parameters:

| Field | Description |
| --- | --- |
| `name` | Required. Name. |
| `url` | Required. Request address, the bot token for Telegram. |
| `type` | `0` - HTTP, `1` - Telegram. Default: `0`. |
| `post` | Request body, the message text for Telegram. Required when `type=1`. |
| `header` | Headers, one per line, the chat ID for Telegram. Required when `type=1`. |
| `format` | Body format, see [Body formats](#formats). Default: `0`. |
| `global`, `new`, `hold`, `approve`, `cancel`, `trash` | `1` to check the event. Default: `0`. |
| `filter` | A field code from the [Tags](#tags) function. Empty for no selection. |
| `value` | Tag value, see [When it fires](#rules). |
| `goal` | Goal numbers: an array or a comma-separated string. Pass "no goal" alone as an array: `goal[]=0`. |
| `async` | `1` - send through the queue, `0` - at once. Default: `1`. |
| `nolog` | `1` - do not log the sends. Default: `0`. |
| `proxy` | Proxy, see [How it is sent](#send). |
| `auth` | `1` - authorization before sending, see [Authorization before sending](#auth). Default: `0`. |
| `aurl`, `apost`, `aheader`, `apath` | Settings of the authorization request. |
| `aformat` | Body format of the authorization request. Default: `0`. |
| `avalid` | How many minutes to keep the token, a negative number means `0`. Default: `60`. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The values of `url`, `type` and `format` are not checked on saving. In text fields HTML tags are removed, and quotes are stored as `&#34;` and `&#39;`. On sending, `&#34;` in a body of format `0` or `3` becomes a double quote again, while a single quote goes out as `&#39;`. In Telegram text both are restored.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#show) of the new postback. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-name` - `name` is not passed.
- `no-url` - `url` is not passed.
- `no-post` - `post` is not passed with `type=1`.
- `no-header` - `header` is not passed with `type=1`.
- `bad-filter` - the code is not among the [Tags](#tags).
- `db` - the postback could not be saved.

**Request example, HTTP postback on approval:**

```bash
curl "https://domain.com/api/p2b/add.json?id={token}" \
  --data-urlencode "name=Approve to tracker" \
  --data-urlencode "url=https://example.com/pb?click={click}&status={status}&payout={price}" \
  -d approve=1 -d filter=utms -d value=fb
```

**Request example, a Telegram message about a new lead:**

```bash
curl "https://domain.com/api/p2b/add.json?id={token}" \
  --data-urlencode "name=New lead to chat" \
  -d type=1 -d url=123456:bot-token -d header=-1001234567890 \
  --data-urlencode "post=New lead #{id}: {flowname}, {geo}" \
  -d new=1
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-url"
}
```

<a id="edit"></a>
## Edit a postback

**User URL**: `https://domain.com/api/p2b/edit.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/p2b/edit.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/p2b/edit.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Changes only the fields you pass, and without any returns the postback as it is. The same function enables and pauses a postback. The owner cannot be changed.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. Postback ID. |
| `active` | `1` - enable, `0` - pause. |
| `name`, `type`, `url`, `post`, `header`, `format` | As in [Create a postback](#add). Required fields are not checked on change. |
| `global`, `new`, `hold`, `approve`, `cancel`, `trash` | Only the passed events change. |
| `filter`, `value`, `goal` | As in [Create a postback](#add). An empty `filter` or `goal` removes the selection. |
| `async`, `nolog`, `proxy` | As in [Create a postback](#add). |
| `auth`, `aurl`, `apost`, `aformat`, `aheader`, `apath`, `avalid` | As in [Create a postback](#add). |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#show) of the postback after the change. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - `pb` is not passed.
- `not-found` - there is no such postback.
- `access` - the postback belongs to another owner.
- `bad-filter` - the code is not among the [Tags](#tags).
- `db` - the postback could not be saved.

**Request example, pause:**

```bash
curl "https://domain.com/api/p2b/edit.json?id={token}&pb=21" -d active=0
```

<a id="clone"></a>
## Clone a postback

**User URL**: `https://domain.com/api/p2b/clone.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/p2b/clone.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/p2b/clone.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Creates a copy of a postback with all its settings. The copy is always enabled, even if the source postback is paused.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. ID of the source postback. |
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
- `no-id` - `pb` is not passed.
- `not-found` - there is no source postback.
- `access` - the postback belongs to another owner.
- `no-name` - `name` is not passed.
- `db` - the copy could not be saved.

**Request example:**

```bash
curl "https://domain.com/api/p2b/clone.json?id={token}&pb=21" --data-urlencode "name=Approve to tracker 2"
```

<a id="del"></a>
## Delete a postback

**User URL**: `https://domain.com/api/p2b/del.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/p2b/del.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/p2b/del.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Deletes a postback together with its sends waiting in the queue.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. Postback ID. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | For `scope=admin`: ID of the owner user. |
| `gang` | For `scope=admin`: ID of the owner team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Object with the `id` of the deleted postback. |

Error codes:

- `scope` - the workspace is not available to you.
- `no-id` - `pb` is not passed.
- `not-found` - there is no such postback.
- `access` - the postback belongs to another owner.
- `db` - the postback could not be deleted.

**Request example:**

```bash
curl "https://domain.com/api/p2b/del.json?id={token}&pb=21"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 21
    }
}
```

<a id="events"></a>
## Events

**URL**: `https://domain.com/api/p2b/events.json?id={token}`

**Method**: GET or POST.

Returns the six postback events. The names come in your interface language.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok`. |
| `data` | Array of events: `id` - number for the `event` filter, `key` - name of the event field, `name` - title. |

**Successful response example:**

```json
{
    "status": "ok",
    "data": [
        {"id": 0, "key": "global", "name": "Global"},
        {"id": 1, "key": "new", "name": "New"},
        {"id": 2, "key": "hold", "name": "Hold"},
        {"id": 3, "key": "approve", "name": "Approve"},
        {"id": 4, "key": "cancel", "name": "Cancel"},
        {"id": 5, "key": "trash", "name": "Trash"}
    ]
}
```

<a id="tags"></a>
## Tags

**URL**: `https://domain.com/api/p2b/tags.json?id={token}`

**Method**: GET or POST.

Returns the codes of the lead fields you can set in `filter`.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok`. |
| `data` | Object: field code and its name in your interface language. |

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "utms": "UTM Source",
        "utmc": "UTM Campaign",
        "utmn": "UTM Content",
        "utmt": "UTM Term",
        "utmm": "UTM Medium",
        "utmd": "Domain",
        "utmu": "Customer",
        "subid": "SubID",
        "lead_data1": "Data-1",
        "lead_data2": "Data-2",
        "lead_data3": "Data-3",
        "lead_data4": "Data-4",
        "lead_data5": "Data-5",
        "flow_id": "Flow ID",
        "way_id": "Way ID"
    }
}
```

<a id="goals"></a>
## Goals

**User URL**: `https://domain.com/api/p2b/goals.json?id={token}`

**Team URL**: `https://domain.com/api/p2b/goals.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/p2b/goals.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the owner's enabled goals for the `goal` parameter. Position `0` in the array means "no goal". If the numbers have gaps, an object keyed by number comes instead of the array.

The list is empty if there are no goals, in the team workspace and for an administrator without `user`. The `goal` of a team postback still accepts goal numbers from `1` to `5`.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Array of goal names, the position is the goal number. |

Error codes:

- `scope` - the workspace is not available to you.

**Successful response example:**

```json
{
    "status": "ok",
    "data": ["No goal", "Registration", "Deposit"]
}
```

<a id="formats"></a>
## Body formats

**URL**: `https://domain.com/api/p2b/formats.json?id={token}`

**Method**: GET or POST.

Returns the body formats for `format` and `aformat`. The format codes:

- `0` - a `key=value&foo=bar` string, `form-urlencoded`.
- `1` - one "key value" pair per line, sent as `form-urlencoded`.
- `2` - one "key value" pair per line, sent as `multipart/form-data`.
- `3` - JSON as it is, with the `Content-type: application/json` header.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok`. |
| `data` | Array of format names, the position is the format code. |

**Successful response example:**

```json
{
    "status": "ok",
    "data": [
        "Normal: key=value&foo=bar in form-urlencoded format",
        "Fields: key and value separated by space, one per line, in form-urlencoded format",
        "Fields: key and value separated by space, one per line, in multipart format",
        "JSON: raw data plus Content-type header"
    ]
}
```

<a id="types"></a>
## Send types

**URL**: `https://domain.com/api/p2b/types.json?id={token}`

**Method**: GET or POST.

Returns the types for the `type` field: `0` - HTTP postback, `1` - Telegram.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok`. |
| `data` | Array of type names, the position is the type code. |

**Successful response example:**

```json
{
    "status": "ok",
    "data": ["PB", "TG"]
}
```
