# Postbacks 2.0 API

The [Postbacks 2.0](../docs/en/p2b.md) API manages the rules by which the tracker sends an HTTP request or a Telegram message when a lead changes. Unlike [flow postbacks](../docs/en/tags.md#postback), one rule covers all leads of its owner. The token, request format, errors and workspaces are described in [API interface](api.md).

> [!NOTE]
> **Add-on module.** These functions are available only on trackers with the "Postbacks 2.0" module installed. Without it, any `p2b` call returns the `func` error.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Postback list](#list) | Find postbacks by name, tag, event or type |
| [Get a postback](#show) | Get all settings of one postback |
| [Create a postback](#add) | Set up an HTTP request or a Telegram message |
| [Edit a postback](#edit) | Change the settings of a postback, pause or enable it |
| [Clone a postback](#clone) | Create a copy of a postback |
| [Delete a postback](#del) | Delete a postback and cancel its queued deliveries |
| [Events](#events) | Find out the numbers and names of events |
| [Tags](#tags) | Find out which fields you can use to select leads |
| [Goals](#goals) | Find out the goal numbers and codes for lead selection |
| [Body formats](#formats) | Find out which formats you can send data in |
| [Delivery types](#types) | Find out which delivery methods are available |

<a id="rules"></a>
## Good to know

- A user's postback fires on the user's leads, a team's postback on the team's leads.
- An administrator specifies the postback owner in the `user` or `gang` parameter. Without these parameters, the functions work with system postbacks, which fire on the leads of all users of the tracker.
- HTML tags are stripped from text fields, and quotes are returned as `&#34;` and `&#39;`. When a postback is sent, double quotes are restored in request bodies of formats `0` and `3`, and both double and single quotes are restored in Telegram messages.

<a id="when"></a>
## When it fires

A postback fires if it is enabled, one of the selected events occurs, and the lead matches the tag and the goal. Be sure to select at least one event, otherwise the postback will never fire. Postback events:

| Value | Description |
| --- | --- |
| `global` | A lead is created or changed in any way. |
| `new` | A lead is created in any status or returned to the "New" status. |
| `hold` | A lead is put on hold. |
| `approve` | A lead is approved. |
| `cancel` | A lead is cancelled. |
| `trash` | A lead is moved to trash. |

If a lead is created directly in another status, for example as approved, only the `global` and `new` events fire.

To select leads by tag, specify the tag code in the `filter` field and the required value in the `value` field:

| Value | Description |
| --- | --- |
| Any text | Leads whose tag value matches this text exactly. |
| `*` | Leads whose tag is filled in. |
| Empty string | Leads whose tag is not filled in. |

To select leads by goal, list goal numbers or [codes](../docs/en/goal.md#setup) in the `goal` field: `reg` and `=reg` are the same. The number `0` means a lead without a goal.

A number is compared with the number of the lead's goal, a code with the code the lead's owner gave that goal. In a team postback and in a system postback, use codes: different users may have different goals under the same number.

<a id="send"></a>
## How it is sent

If the request body `post` is set, the postback is sent as a POST request, otherwise as a GET request. The URL must start with `http://` or `https://`. The tracker waits up to 5 seconds for a response and does not follow redirects.

By default, postbacks are sent through a queue about once a minute, and we recommend this approach. With `async=0`, the postback is sent immediately, but the lead update has to wait for your server to respond.

Deliveries of user and team postbacks are recorded in the [outgoing postbacks log](api-logs.md#postbacks).

You can send a postback through a proxy. Formats of the `proxy` field:

| Value | Description |
| --- | --- |
| `host:port` | Proxy without authentication. |
| `host:port:user:pass` | Proxy with a login and password. |
| `scheme://host:port` | Proxy with a protocol, for example `socks5`. |
| `scheme://user:pass@host:port` | Proxy with a protocol, login and password. |

<a id="telegram"></a>
### Telegram

Messages are sent by your own bot. Create it in [@BotFather](https://t.me/BotFather) and add it to the chat you need. To send messages, specify type `1` and fill in these fields:

| Field | Description |
| --- | --- |
| `url` | Bot token issued by BotFather. |
| `header` | ID of the chat, group or channel. |
| `post` | Message text. You can use macros and Markdown. |

<a id="auth"></a>
### Authorization before sending

Some services require you to get a token first. If you enable the `auth` parameter, the tracker sends a request to the `aurl` URL, takes the token from the response and substitutes it for the `{token}` macro in the main postback. For example, add the `Authorization: Bearer {token}` header in the `header` field.

In the `apath` field, specify the path to the token in the JSON response in dot notation, for example `data.access_token`. If you do not specify a path, the whole response is used as the token. If authorization fails, the postback is not sent.

<a id="record"></a>
## Postback data

The functions that get, create, edit and clone a postback return it with all its settings. The [postback list](#list) function returns only the main fields, from `id` to `auth`.

| Field | Description |
| --- | --- |
| `id` | Numeric postback ID. |
| `active` | Whether the postback is active: `1` - enabled, `0` - paused. |
| `name` | Postback name. |
| `type` | [Delivery type](#types): `0` - HTTP request, `1` - Telegram message. |
| `filter` | Code of the [tag](#tags) used to select leads, an empty string for all leads. |
| `value` | [Tag value](#when) for selection. |
| `global` | Fire when a lead is created or changed in any way, `0` or `1`. |
| `new` | Fire when a lead is created or returned to the "New" status, `0` or `1`. |
| `hold` | Fire when a lead is put on hold, `0` or `1`. |
| `approve` | Fire when a lead is approved, `0` or `1`. |
| `cancel` | Fire when a lead is cancelled, `0` or `1`. |
| `trash` | Fire when a lead is moved to trash, `0` or `1`. |
| `async` | Send the postback through the queue, `0` or `1`. |
| `nolog` | Do not record the delivery in the log, `0` or `1`. |
| `auth` | Send an [authorization request](#auth) before the postback, `0` or `1`. |
| `user` | ID of the user who owns the postback, `0` for a team or system postback. |
| `gang` | ID of the team that owns the postback, `0` for a user or system postback. |
| `goal` | List of [goals](#goals) (array): numbers as integers, codes as strings such as `=reg`. Empty for any leads. |
| `url` | Request URL. For Telegram, the bot token. |
| `post` | Request body. For Telegram, the message text. |
| `format` | [Request body format](#formats). |
| `header` | Request headers. For Telegram, the chat ID. |
| `proxy` | [Proxy](#send) to send the postback through. |
| `aurl` | URL of the authorization request. |
| `apost` | Body of the authorization request. |
| `aformat` | [Body format](#formats) of the authorization request. |
| `aheader` | Headers of the authorization request. |
| `apath` | Path to the token in the response. |
| `avalid` | How many minutes to keep using the received token. |

<a id="list"></a>
## p2b/list - Postback list

**Method**: GET, POST

- User: `https://domain.com/api/p2b/list.json?id={token}`
- Team: `https://domain.com/api/p2b/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/p2b/list.json?id={token}&scope=admin`

Returns the list of postbacks sorted by name.

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `search` | string | — | Words to search for in the postback name. |
| `filter` | string | — | Code of the [tag](#tags) that the postback uses to select leads. |
| `value` | string | — | Tag value in the postback settings. |
| `event` | int | — | Number of an [event](#events) selected in the postback. |
| `type` | int | — | [Delivery type](#types): `0` - HTTP request, `1` - Telegram message. |
| `page` | int | — | Page number, default `1`. |
| `show` | int | — | Postbacks per page, default `50`. Pass `0` to get all postbacks at once. |
| `user` | int | — | Administrator only: ID of the user who owns the postback. |
| `gang` | int | — | Administrator only: ID of the team that owns the postback. |

<a id="list-request"></a>
### Request

```bash
curl 'https://domain.com/api/p2b/list.json?id={token}' \
  --data-urlencode 'event=3'
```

<a id="list-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | The postbacks, keyed by numeric postback ID. The fields are described in [Postback data](#record). |
| `nav` | Pagination data, the fields are listed below. Not returned if `show` is `0`. |

Inside `nav`, the data is an object with these fields:

| Field | Description |
| --- | --- |
| `total` | Total number of postbacks found. |
| `page` | Number of the current page. |
| `pages` | Number of pages. |
| `show` | Postbacks per page. |

<a id="show"></a>
## p2b/show - Get a postback

**Method**: GET, POST

- User: `https://domain.com/api/p2b/show.json?id={token}`
- Team: `https://domain.com/api/p2b/show.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/p2b/show.json?id={token}&scope=admin`

Returns all settings of one postback.

<a id="show-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pb` | int | yes | Numeric postback ID. |
| `user` | int | — | Administrator only: ID of the user who owns the postback. |
| `gang` | int | — | Administrator only: ID of the team that owns the postback. |

<a id="show-request"></a>
### Request

```bash
curl 'https://domain.com/api/p2b/show.json?id={token}' \
  --data-urlencode 'pb=21'
```

<a id="show-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | [Postback data](#record). |

<a id="show-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The postback ID is missing. |
| `not-found` | There is no postback with this ID. |
| `access` | The postback belongs to another owner. |

<a id="add"></a>
## p2b/add - Create a postback

**Method**: GET, POST

- User: `https://domain.com/api/p2b/add.json?id={token}`
- Team: `https://domain.com/api/p2b/add.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/p2b/add.json?id={token}&scope=admin`

Creates a new postback and enables it right away. Remember to select at least one event, otherwise the postback will not fire.

<a id="add-params"></a>
### Parameters

**Sending**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | yes | Postback name. |
| `type` | int | — | [Delivery type](#types): `0` - HTTP request (default), `1` - Telegram message. |
| `url` | string | yes | Request URL. For Telegram, the bot token. |
| `post` | string | — | Request body. For Telegram, the message text, which is required. |
| `header` | string | — | Request headers, one per line. For Telegram, the chat ID, which is required. |
| `format` | int | — | [Request body format](#formats), default `0`. |
| `proxy` | string | — | [Proxy](#send) to send the postback through. |
| `async` | bool | — | Send the postback through the queue, default `1`. With `0`, it is sent immediately. |
| `nolog` | bool | — | Do not record the delivery in the log, default `0`. |

**Events**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `global` | bool | — | Fire when a lead is created or changed in any way, default `0`. |
| `new` | bool | — | Fire when a lead is created or returned to the "New" status, default `0`. |
| `hold` | bool | — | Fire when a lead is put on hold, default `0`. |
| `approve` | bool | — | Fire when a lead is approved, default `0`. |
| `cancel` | bool | — | Fire when a lead is cancelled, default `0`. |
| `trash` | bool | — | Fire when a lead is moved to trash, default `0`. |

**Lead selection**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `filter` | string | — | Code of the [tag](#tags) used to select leads. All leads by default. |
| `value` | string | — | [Tag value](#when) for selection. |
| `goal` | list | — | List of [goal](#goals) numbers or codes as an array or a comma-separated string. Any leads by default. To select only leads without a goal, pass an array: `goal[]=0`. |

**Authorization before sending**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `auth` | bool | — | Send an authorization request before the postback, default `0`. |
| `aurl` | string | — | URL of the authorization request. |
| `apost` | string | — | Body of the authorization request. |
| `aheader` | string | — | Headers of the authorization request, one per line. |
| `aformat` | int | — | [Body format](#formats) of the authorization request, default `0`. |
| `apath` | string | — | Path to the token in the JSON response in dot notation, for example `data.access_token`. |
| `avalid` | int | — | How many minutes to keep using the received token, default `60`. With `0`, a token is requested before every delivery. |

**Owner**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user to create the postback for. |
| `gang` | int | — | Administrator only: ID of the team to create the postback for. |

<a id="add-request"></a>
### Request

HTTP request

```bash
curl 'https://domain.com/api/p2b/add.json?id={token}' \
  --data-urlencode 'name=Approve to tracker' \
  --data-urlencode 'url=https://example.com/pb?click={click}&status={status}&payout={price}' \
  --data-urlencode 'approve=1' \
  --data-urlencode 'filter=utms' \
  --data-urlencode 'value=fb'
```

Telegram message

```bash
curl 'https://domain.com/api/p2b/add.json?id={token}' \
  --data-urlencode 'name=New lead to chat' \
  --data-urlencode 'type=1' \
  --data-urlencode 'url=123456:bot-token' \
  --data-urlencode 'header=-1001234567890' \
  --data-urlencode 'post=New lead #{id}: {flowname}, {geo}' \
  --data-urlencode 'new=1'
```

<a id="add-response"></a>
### Response

Returns the [data of the new postback](#record) in the same format as [Get a postback](#show).

<a id="add-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-name` | The postback name is missing. |  |
| `no-url` | The request URL or bot token is missing. |  |
| `no-post` | The message text for Telegram is missing. |  |
| `no-header` | The chat ID for Telegram is missing. |  |
| `bad-filter` | There is no tag with this code. | Choose a code from the list of [tags](#tags). |
| `bad-goal` | None of the goals sent fits the field (200 characters), so the list is not saved. | Send fewer goals. |
| `db` | A system database error occurred. |  |

<a id="edit"></a>
## p2b/edit - Edit a postback

**Method**: GET, POST

- User: `https://domain.com/api/p2b/edit.json?id={token}`
- Team: `https://domain.com/api/p2b/edit.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/p2b/edit.json?id={token}&scope=admin`

Changes the postback settings, pauses it or enables it again. Pass only the parameters you want to change: the others keep their values. To remove the selection by tag or goal, pass an empty string in `filter` or `goal`.

<a id="edit-params"></a>
### Parameters

**Postback and sending**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pb` | int | yes | Numeric postback ID. |
| `active` | bool | — | Enable the postback. With `0`, it is paused. |
| `name` | string | — | Postback name. |
| `type` | int | — | [Delivery type](#types): `0` - HTTP request, `1` - Telegram message. |
| `url` | string | — | Request URL. For Telegram, the bot token. |
| `post` | string | — | Request body. For Telegram, the message text. |
| `header` | string | — | Request headers, one per line. For Telegram, the chat ID. |
| `format` | int | — | [Request body format](#formats). |
| `proxy` | string | — | [Proxy](#send) to send the postback through. |
| `async` | bool | — | Send the postback through the queue. With `0`, it is sent immediately. |
| `nolog` | bool | — | Do not record the delivery in the log. |

**Events**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `global` | bool | — | Fire when a lead is created or changed in any way. |
| `new` | bool | — | Fire when a lead is created or returned to the "New" status. |
| `hold` | bool | — | Fire when a lead is put on hold. |
| `approve` | bool | — | Fire when a lead is approved. |
| `cancel` | bool | — | Fire when a lead is cancelled. |
| `trash` | bool | — | Fire when a lead is moved to trash. |

**Lead selection**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `filter` | string | — | Code of the [tag](#tags) used to select leads. |
| `value` | string | — | [Tag value](#when) for selection. |
| `goal` | list | — | List of [goal](#goals) numbers or codes as an array or a comma-separated string. To select only leads without a goal, pass an array: `goal[]=0`. |

**Authorization before sending**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `auth` | bool | — | Send an authorization request before the postback. |
| `aurl` | string | — | URL of the authorization request. |
| `apost` | string | — | Body of the authorization request. |
| `aheader` | string | — | Headers of the authorization request, one per line. |
| `aformat` | int | — | [Body format](#formats) of the authorization request. |
| `apath` | string | — | Path to the token in the JSON response in dot notation, for example `data.access_token`. |
| `avalid` | int | — | How many minutes to keep using the received token. With `0`, a token is requested before every delivery. |

**Owner**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user who owns the postback. |
| `gang` | int | — | Administrator only: ID of the team that owns the postback. |

<a id="edit-request"></a>
### Request

```bash
curl 'https://domain.com/api/p2b/edit.json?id={token}' \
  --data-urlencode 'pb=21' \
  --data-urlencode 'active=0'
```

<a id="edit-response"></a>
### Response

Returns the updated [postback data](#record) in the same format as [Get a postback](#show).

<a id="edit-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-id` | The postback ID is missing. |  |
| `not-found` | There is no postback with this ID. |  |
| `access` | The postback belongs to another owner. |  |
| `bad-filter` | There is no tag with this code. | Choose a code from the list of [tags](#tags). |
| `bad-goal` | None of the goals sent fits the field (200 characters), so the list is not saved. | Send fewer goals. |
| `db` | A system database error occurred. |  |

<a id="clone"></a>
## p2b/clone - Clone a postback

**Method**: GET, POST

- User: `https://domain.com/api/p2b/clone.json?id={token}`
- Team: `https://domain.com/api/p2b/clone.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/p2b/clone.json?id={token}&scope=admin`

Creates a copy of a postback with all its settings. The copy is enabled right away, even if the original postback is paused.

<a id="clone-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pb` | int | yes | Numeric ID of the original postback. |
| `name` | string | yes | Name of the copy. |
| `user` | int | — | Administrator only: ID of the user who owns the postback. |
| `gang` | int | — | Administrator only: ID of the team that owns the postback. |

<a id="clone-request"></a>
### Request

```bash
curl 'https://domain.com/api/p2b/clone.json?id={token}' \
  --data-urlencode 'pb=21' \
  --data-urlencode 'name=Approve to tracker 2'
```

<a id="clone-response"></a>
### Response

Returns the [data of the copy](#record) in the same format as [Get a postback](#show).

<a id="clone-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The ID of the original postback is missing. |
| `not-found` | There is no postback with this ID. |
| `access` | The postback belongs to another owner. |
| `no-name` | The name of the copy is missing. |
| `db` | A system database error occurred. |

<a id="del"></a>
## p2b/del - Delete a postback

**Method**: GET, POST

- User: `https://domain.com/api/p2b/del.json?id={token}`
- Team: `https://domain.com/api/p2b/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/p2b/del.json?id={token}&scope=admin`

Deletes a postback together with its deliveries still waiting in the queue. A deleted postback cannot be restored.

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pb` | int | yes | Numeric postback ID. |
| `user` | int | — | Administrator only: ID of the user who owns the postback. |
| `gang` | int | — | Administrator only: ID of the team that owns the postback. |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/p2b/del.json?id={token}' \
  --data-urlencode 'pb=21'
```

<a id="del-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 21
  }
}
```

| Field | Description |
| --- | --- |
| `data` | An object where `id` is the ID of the deleted postback. |

<a id="del-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The postback ID is missing. |
| `not-found` | There is no postback with this ID. |
| `access` | The postback belongs to another owner. |
| `db` | A system database error occurred. |

<a id="events"></a>
## p2b/events - Events

**Method**: GET, POST

**URL**: `https://domain.com/api/p2b/events.json?id={token}`

Returns the list of events with names in your interface language. To learn when each event fires, see [When it fires](#when).

<a id="events-response"></a>
### Response

```json
{
  "status": "ok",
  "data": [
    {
      "id": 0,
      "key": "global",
      "name": "Global"
    },
    {
      "id": 1,
      "key": "new",
      "name": "New"
    },
    {
      "id": 2,
      "key": "hold",
      "name": "Hold"
    },
    {
      "id": 3,
      "key": "approve",
      "name": "Approve"
    },
    {
      "id": 4,
      "key": "cancel",
      "name": "Cancel"
    },
    {
      "id": 5,
      "key": "trash",
      "name": "Trash"
    }
  ]
}
```

| Field | Description |
| --- | --- |
| `data` | Array of events, the fields are listed below. |

Inside `data`, each event is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Event number for the `event` parameter of the [postback list](#list). |
| `key` | Name of the parameter that selects the event in a postback. |
| `name` | Event name. |

<a id="tags"></a>
## p2b/tags - Tags

**Method**: GET, POST

**URL**: `https://domain.com/api/p2b/tags.json?id={token}`

Returns the lead fields that a postback can use to select leads. Pass the field code in the `filter` parameter.

<a id="tags-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | List of fields: the key is the field code, the value is its name in your interface language. |

<a id="goals"></a>
## p2b/goals - Goals

**Method**: GET, POST

- User: `https://domain.com/api/p2b/goals.json?id={token}`
- Team: `https://domain.com/api/p2b/goals.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/p2b/goals.json?id={token}&scope=admin`

Returns the enabled [goals](../docs/en/goal.md) for the `goal` parameter: numbers and names for a user, codes such as `=reg` and names for a team.

A team has no goals of its own, so you get the goals of the member in the `user` parameter, or your own without it.

<a id="goals-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Team and administrator only: ID of the user or team member whose goals you need. |
| `gang` | int | — | Administrator only: ID of the team, to get the goals by code, as for a team. |

<a id="goals-response"></a>
### Response

```json
{
  "status": "ok",
  "data": [
    "No goal",
    "Registration",
    "Deposit"
  ]
}
```

For a team

```json
{
  "status": "ok",
  "data": {
    "0": "No goal",
    "=reg": "Registration",
    "=dep": "Deposit"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Goal names keyed by goal number, `0` is a lead without a goal. If the enabled goals are not consecutive, you get an object instead of an array. For a team it is always an object keyed by goal code. |

<a id="formats"></a>
## p2b/formats - Body formats

**Method**: GET, POST

**URL**: `https://domain.com/api/p2b/formats.json?id={token}`

Returns the names of the formats you can send the request body in. Pass the format code in the `format` and `aformat` parameters:

| Value | Description |
| --- | --- |
| `0` | A `key=value&foo=bar` string, sent as `form-urlencoded` (default). |
| `1` | Field name and value separated by a space, one field per line, sent as `form-urlencoded`. |
| `2` | Field name and value separated by a space, one field per line, sent as `multipart/form-data`. |
| `3` | JSON, sent with the `Content-type: application/json` header. |

<a id="formats-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Array of names keyed by format code. |

<a id="types"></a>
## p2b/types - Delivery types

**Method**: GET, POST

**URL**: `https://domain.com/api/p2b/types.json?id={token}`

Returns the delivery types: `0` - HTTP request, `1` - Telegram message. Pass the type code in the `type` parameter.

<a id="types-response"></a>
### Response

```json
{
  "status": "ok",
  "data": [
    "PB",
    "TG"
  ]
}
```

| Field | Description |
| --- | --- |
| `data` | Array of short names keyed by type code. |

<a id="macros"></a>
## Macros

You can use macros in the URLs, body and headers of the postback and of the authorization request. All [flow postback macros](../docs/en/tags.md#macros) are supported, plus these:

| Value | Description |
| --- | --- |
| `{fid}` | Numeric flow ID. |
| `{flowname}` | Flow name. |
| `{url}` | Flow link. |
| `{wayname}` | Way name. |
| `{sitename}` | Site name. |
| `{siteurl}` | Site URL. |
| `{customer}` | **Customer** tag. |
| `{cost}` | Order amount of the lead (not the payout!). |
| `{costcur}` | Currency of the order amount. |
| `{gbraid}`, `{wbraid}`, `{ttclid}`, `{msclkid}`, `{yclid}` | Ad click ID, the same value as `{adid}`. |
| `{token}` | Token obtained during [authorization](#auth). |
