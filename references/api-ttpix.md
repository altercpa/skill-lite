# TikTok pixel API

The TikTok pixel API manages the rules by which the tracker sends conversion events about your leads to TikTok. Such a rule is called a server pixel. The token, request format, errors and workspaces are described in [API interface](api.md).

> [!NOTE]
> **Add-on module.** This API exists only on trackers with the TikTok pixel module installed. Without the module, `ttpix` calls return the `func` error with HTTP status 500.

In the web interface the same pixels are on the "TikTok pixels" page.

<a id="requests"></a>
## Requests and responses

Function address: `https://domain.com/api/ttpix/{function}.json?id={token}`. All functions accept GET and POST. You name a pixel in the `pb` parameter: it is the `id` field of its record. The `id` parameter of the address is taken by your token.

| Function | What it does |
| --- | --- |
| [list](#list) | Pixels of the current workspace. |
| [show](#show) | One pixel with its access token. |
| [add](#add) | Create a pixel. |
| [edit](#edit) | Change, pause or resume a pixel. |
| [clone](#clone) | Copy a pixel. |
| [del](#del) | Delete a pixel. |
| [events](#events) | Names of TikTok events. |
| [tags](#tags) | Lead fields a pixel can select leads by. |
| [goals](#goals) | Goals for the `goal` parameter. |

<a id="about"></a>
## How a pixel works

A personal pixel is checked against your leads, a team pixel against the leads of all team members.

- The pixel fires for a lead whose tag `sub` equals `value`. If `value` is empty, the tag must equal the TikTok pixel code. The match is exact.
- The event in `new` is sent when a lead appears or returns to the "New" status, those in `hold` and `approve` when the lead moves to hold and approval. An empty event is not sent. Cancellation and trash send nothing.
- Every matching pixel sends. Two pixels with the same condition send the event twice.
- A paused pixel and a pixel with an empty access token send nothing.
- If `goal` lists goals, the pixel fires only for leads of these goals.
- The click ID of the ad network, if the lead has one, goes in `ttclid`. A lead without it is sent too.
- The hashed email and phone of the lead go with the event, if it has them.
- The result of the last sending is written to `status`.

Changes made through the API apply at once.

<a id="scopes"></a>
## Workspaces and owners

A pixel belongs to a user or to a team. The `scope` parameter defines whose pixels a function sees, see [Workspaces and permissions](api.md#scope).

| `scope` | Pixels |
| --- | --- |
| `user` | Your personal pixels. Default. |
| `gang` or `team` | Pixels of your team, team leads only. The `user` parameter does not change which pixels you get, but a user outside the team gives the `scope` error. |
| `admin` or `sys` | Administrators only: pixels of one owner, given in `user` or `gang`. |

A function does not work with another owner's pixel and returns `access`. This applies to administrators too: in `show`, `edit`, `clone` and `del`, name the owner of the pixel.

> [!WARNING]
> **Important!** With `scope=admin` always pass exactly one of `user` and `gang`. Without them `add` creates a pixel that belongs to nobody and sends nothing, and `list` shows only such pixels. With both you get a pixel that is unavailable in the personal and team workspaces.

<a id="record"></a>
## Pixel record

The `list` function returns the short record:

| Field | Description |
| --- | --- |
| `id` | Number of the pixel in the tracker. Pass it in `pb`. |
| `active` | `1` - the pixel works, `0` - paused. |
| `status` | Result of the last sending: `0` - not checked yet, `1` - works normally, `2` - invalid parameters, `3` - incorrect access token, `4` - network problems. |
| `pixel` | TikTok pixel code (Pixel ID), a string. |
| `sub` | Tag: code of a lead field, see [Tags](#tags). |
| `value` | Value of the tag; empty - the TikTok pixel code. |
| `new` | Event for a new lead; empty - not sent. |
| `hold` | Event for hold; empty - not sent. |
| `approve` | Event for approval; empty - not sent. |
| `proxy` | `true` if the pixel has its own proxy. The proxy address itself is never returned. |
| `domain` | Page address sent with the event (`page.url`); empty - none is sent. |
| `comment` | Comment, it serves as the name of the pixel. |

The `show`, `add`, `edit` and `clone` functions return the full record: the short one and four more fields.

| Field | Description |
| --- | --- |
| `user` | ID of the owner user, `0` for a team pixel. |
| `gang` | ID of the owner team, `0` for a personal pixel. |
| `goal` | List of [goal](../docs/en/goal.md) numbers, `0` - leads without a goal. An empty list - any goal. |
| `token` | Access token of the pixel for the Events API. |

> [!WARNING]
> **Important!** The full record holds the access token of the pixel in plain text. Do not show such responses to strangers.

<a id="proxy"></a>
### Proxy forms

- URL: `proto://user:pass@host:port`. The protocol is `http` (default), `https`, `socks`, `socks4`, `socks4a`, `socks5` or `socks5h`; login and password are optional.
- Short: `host:port` or `host:port:user:pass`.

<a id="macros"></a>
### Page address macros

In `domain` you can insert data of the lead: `{host}` (the domain), `{utm_source}`, `{utm_campaign}`, `{utm_content}`, `{utm_term}`, `{utm_medium}`, `{subid}`, `{customer}` and `{data1}` - `{data5}`.

<a id="list"></a>
## Pixel list

**User URL**: `https://domain.com/api/ttpix/list.json?id={token}`

**Team URL**: `https://domain.com/api/ttpix/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/ttpix/list.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the pixels of the workspace, ordered by TikTok pixel code ascending.

Request parameters:

| Field | Description |
| --- | --- |
| `pixel` | Only pixels with this TikTok pixel code. |
| `sub` | Only pixels with this tag. |
| `value` | Only pixels with this tag value. |
| `status` | Only pixels with this sending result, `0` to `4`. |
| `page` | Page number, starting from `1`. Default: `1`. |
| `show` | Pixels per page, `0` for all at once, without the `nav` field. Default: `50`. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Short records](#record) keyed by the number of the pixel in the tracker. An empty list `[]` if nothing is found. |
| `nav` | Pagination: `total`, `page`, `pages`, `show`. |

Error codes: `scope`, see [Errors](#errors).

**Request example:**

```bash
curl "https://domain.com/api/ttpix/list.json?id={token}&sub=utms&show=10"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "12": {
            "id": 12,
            "active": 1,
            "status": 0,
            "pixel": "CSAMPLE0000000000000",
            "sub": "utms",
            "value": "tiktok",
            "new": "Lead",
            "hold": "AddToCart",
            "approve": "Purchase",
            "proxy": false,
            "domain": "https://{host}/thanks",
            "comment": "Offer 1"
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

<a id="show"></a>
## Get a pixel

**User URL**: `https://domain.com/api/ttpix/show.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/ttpix/show.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/ttpix/show.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the full record of one pixel.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. Number of the pixel in the tracker. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#record) of the pixel. |

Error codes: `scope`, `no-id`, `not-found`, `access`, see [Errors](#errors).

**Request example:**

```bash
curl "https://domain.com/api/ttpix/show.json?id={token}&pb=12"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12,
        "active": 1,
        "status": 0,
        "pixel": "CSAMPLE0000000000000",
        "sub": "utms",
        "value": "tiktok",
        "new": "Lead",
        "hold": "AddToCart",
        "approve": "Purchase",
        "proxy": false,
        "domain": "https://{host}/thanks",
        "comment": "Offer 1",
        "user": 13,
        "gang": 0,
        "goal": [1, 2],
        "token": "PIXEL_TOKEN"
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
## Create a pixel

**User URL**: `https://domain.com/api/ttpix/add.json?id={token}`

**Team URL**: `https://domain.com/api/ttpix/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/ttpix/add.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Creates a pixel in the workspace. A new pixel is always switched on.

Request parameters:

| Field | Description |
| --- | --- |
| `pixel` | Required. TikTok pixel code (Pixel ID). |
| `sub` | Required. Tag: a code from the [tags](#tags) function. |
| `token` | Required. Access token of the pixel for the Events API. |
| `value` | Value of the tag. Empty - the tag must equal the pixel code. |
| `new` | Event for a new lead, from [events](#events). Default: `Lead`, also when the value is empty. |
| `hold` | Event for hold. Empty - do not send. |
| `approve` | Event for approval. Empty - do not send. |
| `goal` | Goal numbers: `1,2` or a `goal[]` array. Empty - any goal. |
| `proxy` | Proxy of this pixel in one of the [two forms](#proxy), otherwise the `bad-proxy` error. Without its own proxy the common proxy of the module or the tracker is used, if one is set. |
| `domain` | Page address for the event, with [macros](#macros). |
| `comment` | Comment, the name of the pixel. `name` works too; if you pass both, `comment` is taken. |

A single `goal=0` counts as empty. To select only leads without a goal, pass `goal[]=0`, or `[0]` in JSON.

HTML tags are cut from strings, and quotation marks are stored as the codes `&#34;` and `&#39;`.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#record) of the new pixel. |

Error codes: `scope`, `no-pixel`, `no-sub`, `no-token`, `bad-sub`, `bad-event`, `bad-proxy`, `db`, see [Errors](#errors).

**Request example:**

```bash
curl "https://domain.com/api/ttpix/add.json?id={token}" \
  -d "pixel=CSAMPLE0000000000000" \
  -d "token=PIXEL_TOKEN" \
  -d "sub=utms" \
  -d "value=tiktok" \
  -d "hold=AddToCart" \
  -d "approve=Purchase"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12,
        "active": 1,
        "status": 0,
        "pixel": "CSAMPLE0000000000000",
        "sub": "utms",
        "value": "tiktok",
        "new": "Lead",
        "hold": "AddToCart",
        "approve": "Purchase",
        "proxy": false,
        "domain": "",
        "comment": "",
        "user": 13,
        "gang": 0,
        "goal": [],
        "token": "PIXEL_TOKEN"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-event"
}
```

<a id="edit"></a>
## Edit a pixel

**User URL**: `https://domain.com/api/ttpix/edit.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/ttpix/edit.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/ttpix/edit.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Changes only the fields you pass. The same function pauses and resumes a pixel.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. Number of the pixel in the tracker. |
| `active` | `0` - pause, `1` - switch on. |
| `pixel`, `sub`, `token`, `value`, `new`, `hold`, `approve`, `goal`, `proxy`, `domain`, `comment` | As in [Create a pixel](#add). |

Differences from creating:

- An empty string clears `value`, `new`, `hold`, `approve`, `goal`, `proxy`, `domain` and `comment`.
- An empty `pixel` or `token` is saved too, and the pixel stops working.
- An empty `sub` gives `bad-sub`.
- Of `comment` and `name`, `name` is taken.
- A `proxy` equal to the saved one is not checked.

You cannot change `status` or the owner. `status` updates at the next sending. On error nothing is saved. If you pass none of the fields from the table, the pixel stays as it is.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#record) of the pixel after the change. |

Error codes: `scope`, `no-id`, `not-found`, `access`, `bad-sub`, `bad-event`, `bad-proxy`, `db`, see [Errors](#errors).

**Request example, pause:**

```bash
curl "https://domain.com/api/ttpix/edit.json?id={token}&pb=12" -d "active=0"
```

<a id="clone"></a>
## Clone a pixel

**User URL**: `https://domain.com/api/ttpix/clone.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/ttpix/clone.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/ttpix/clone.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Creates a copy of a pixel in the same workspace under a new name. The copy is switched on even if the original is paused, and its `status` is `0`.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. Number of the pixel to copy. |
| `name` | Required. Name of the copy, written to `comment`. The value `0` counts as empty. |

> [!WARNING]
> **Important!** The copy has the same condition as the original. While both are switched on and the condition is unchanged, the event is sent twice.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#record) of the copy. |

Error codes: `scope`, `no-id`, `not-found`, `access`, `no-name`, `db`, see [Errors](#errors).

**Request example:**

```bash
curl "https://domain.com/api/ttpix/clone.json?id={token}&pb=12" -d "name=Offer 2"
```

<a id="del"></a>
## Delete a pixel

**User URL**: `https://domain.com/api/ttpix/del.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/ttpix/del.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/ttpix/del.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Deletes a pixel.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. Number of the pixel in the tracker. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | An object with the `id` of the deleted pixel. |

Error codes: `scope`, `no-id`, `not-found`, `access`, `db`, see [Errors](#errors).

**Request example:**

```bash
curl "https://domain.com/api/ttpix/del.json?id={token}&pb=12"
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

<a id="events"></a>
## TikTok events

**URL**: `https://domain.com/api/ttpix/events.json?id={token}`

**Method**: GET or POST.

Returns the event names that `new`, `hold` and `approve` accept. Letter case matters. The list is the same for everyone, `scope` is ignored. The last four are old TikTok event names; use `Purchase` and `Lead` instead of `CompletePayment` and `SubmitForm`.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `data` | List of event names. |

**Successful response example:**

```json
{
    "status": "ok",
    "data": [
        "Lead", "Purchase", "ViewContent", "AddToCart", "AddToWishlist",
        "InitiateCheckout", "AddPaymentInfo", "CompleteRegistration", "Contact",
        "Subscribe", "StartTrial", "Download", "Search", "Pageview", "Schedule",
        "SubmitApplication", "CustomizeProduct", "ApplicationApproval", "FindLocation",
        "CompletePayment", "SubmitForm", "PlaceAnOrder", "ClickButton"
    ]
}
```

<a id="tags"></a>
## Tags

**URL**: `https://domain.com/api/ttpix/tags.json?id={token}`

**Method**: GET or POST.

Returns the lead fields you can pass in `sub`. `scope` is ignored.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `data` | An object: tag code - field name. |

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "utms": "utm_source",
        "utmc": "utm_campaign",
        "utmn": "utm_content",
        "utmt": "utm_term",
        "utmm": "utm_medium",
        "utmd": "domain",
        "subid": "subid",
        "lead_data1": "data1",
        "lead_data2": "data2",
        "lead_data3": "data3",
        "lead_data4": "data4",
        "lead_data5": "data5",
        "flow_id": "flow",
        "way_id": "way"
    }
}
```

For `flow_id` and `way_id`, put the numeric flow ID or way ID in `value`, not the character code, see [Flows and ways API](api-flows.md).

<a id="goals"></a>
## Goals

**User URL**: `https://domain.com/api/ttpix/goals.json?id={token}`

**Team URL**: `https://domain.com/api/ttpix/goals.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/ttpix/goals.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the numbers and names of your [goals](../docs/en/goal.md) for the `goal` parameter. Number `0` means leads without a goal.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Names by goal number. |

If the switched-on goals go in a row starting from the first one, `data` comes as a list: the position in it is the goal number. Otherwise it is an object with the numbers as keys. With no goals you get `[]`.

A team has no goals of its own: with `scope=gang` and with `scope=admin` plus `gang` you always get `[]`. A team pixel still accepts goal numbers in `goal`.

Error codes: `scope`, see [Errors](#errors).

**Successful response example:**

```json
{
    "status": "ok",
    "data": ["No goal", "Registration", "Deposit"]
}
```

<a id="errors"></a>
## Errors

The codes shared by the whole API and their HTTP statuses are described in [Errors](api.md#errors). The codes of the functions on this page:

| Code | When it is returned |
| --- | --- |
| `scope` | The workspace is not available to you. |
| `no-id` | `pb` is missing or is not a number. |
| `not-found` | There is no pixel with this number. |
| `access` | The pixel belongs to another owner. |
| `no-pixel` | `pixel` is missing, empty or `0`. |
| `no-sub` | `sub` is missing or empty. |
| `no-token` | `token` is missing or empty. |
| `bad-sub` | The `sub` tag is not in the [tags](#tags) list. |
| `bad-event` | The value of `new`, `hold` or `approve` is not in the [events](#events) list. |
| `bad-proxy` | The `proxy` value matches neither of the [proxy forms](#proxy). |
| `no-name` | No name is passed to `clone`. |
| `db` | A database error. |
