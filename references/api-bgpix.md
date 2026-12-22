# BIGO pixel API

The BIGO pixel API manages the rules by which the tracker sends conversion events about your leads to BIGO Ads. Such a rule is called a server pixel. The token, request format, errors and workspaces are described in [API interface](api.md).

> [!NOTE]
> **Add-on module.** This API exists only on trackers with the BIGO pixel module installed. Without the module, `bgpix` calls return the `func` error with HTTP status 500.

In the web interface the same pixels are on the "BIGO pixels" page.

<a id="requests"></a>
## Requests and responses

Function address: `https://domain.com/api/bgpix/{function}.json?id={token}`. All functions accept GET and POST. You name a pixel in the `pb` parameter: it is the `id` field of its record. The `id` parameter of the address is taken by your token.

| Function | What it does |
| --- | --- |
| [list](#list) | Pixels of the current workspace. |
| [show](#show) | One pixel. |
| [add](#add) | Create a pixel. |
| [edit](#edit) | Change, pause or resume a pixel. |
| [clone](#clone) | Copy a pixel. |
| [del](#del) | Delete a pixel. |
| [events](#events) | BIGO events. |
| [tags](#tags) | Lead fields a pixel can select leads by. |
| [goals](#goals) | Goals for the `goal` parameter. |

<a id="about"></a>
## How a pixel works

A personal pixel is checked against your leads, a team pixel against the leads of all team members. BIGO takes events without an access token: a pixel needs only the BIGO Pixel ID.

- The pixel fires for a lead whose tag `sub` equals `value`. If `value` is empty, the tag must equal the BIGO Pixel ID. The match is exact.
- The event in `new` is sent when a lead appears or returns to the "New" status, those in `hold` and `approve` when the lead moves to hold and approval. An empty event is not sent. Cancellation and trash send nothing.
- Every matching pixel sends. Two pixels with the same condition send the event twice.
- A paused pixel and a pixel with an empty BIGO Pixel ID send nothing.
- If `goal` lists goals, the pixel fires only for leads of these goals.
- A lead without the click ID of the ad network is not sent. BIGO passes its click ID in `bbg`: add `bbg=__BBG__` to your link in BIGO Ads.
- Keep click parameters of other networks, such as `fbclid`, out of that link. The tracker keeps one click ID, and theirs takes priority over `bbg`.
- The amount of the event is the order amount of the lead (`cost`), else its price (`price`), else `10`. It goes in its own currency and in USD. Without an exchange rate in the tracker the USD amount is left out.
- The name, phone and email of the lead are not sent.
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
| `status` | Result of the last sending: `0` - not checked yet, `1` - works normally, `2` - invalid parameters, `3` - pixel not found, `4` - network problems, `5` - invalid click ID. |
| `pixel` | BIGO Pixel ID, a string. |
| `sub` | Tag: code of a lead field, see [Tags](#tags). |
| `value` | Value of the tag; empty - the BIGO Pixel ID. |
| `new` | Event code for a new lead; empty - not sent. |
| `hold` | Event code for hold; empty - not sent. |
| `approve` | Event code for approval; empty - not sent. |
| `proxy` | `true` if the pixel has its own proxy. The proxy address itself is never returned. |
| `domain` | Page address sent with the event (`url`); empty - none is sent. |
| `comment` | Comment, it serves as the name of the pixel. |

The `show`, `add`, `edit` and `clone` functions return the full record: the short one and three more fields.

| Field | Description |
| --- | --- |
| `user` | ID of the owner user, `0` for a team pixel. |
| `gang` | ID of the owner team, `0` for a personal pixel. |
| `goal` | List of [goal](../docs/en/goal.md) numbers, `0` - leads without a goal. An empty list - any goal. |

<a id="macros"></a>
### Page address macros

In `domain` you can insert data of the lead: `{host}` (the domain), `{utm_source}`, `{utm_campaign}`, `{utm_content}`, `{utm_term}`, `{utm_medium}`, `{subid}`, `{customer}` and `{data1}` - `{data5}`.

<a id="list"></a>
## Pixel list

**User URL**: `https://domain.com/api/bgpix/list.json?id={token}`

**Team URL**: `https://domain.com/api/bgpix/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/bgpix/list.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the pixels of the workspace, ordered by BIGO Pixel ID ascending.

Request parameters:

| Field | Description |
| --- | --- |
| `pixel` | Only pixels with this BIGO Pixel ID. |
| `sub` | Only pixels with this tag. |
| `value` | Only pixels with this tag value. |
| `status` | Only pixels with this sending result, `0` to `5`. |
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
curl "https://domain.com/api/bgpix/list.json?id={token}&sub=utms&show=10"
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
            "pixel": "123456789012345678",
            "sub": "utms",
            "value": "bigo",
            "new": "form",
            "hold": "",
            "approve": "ec_purchase",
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

**User URL**: `https://domain.com/api/bgpix/show.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/bgpix/show.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/bgpix/show.json?id={token}&pb={pb}&scope=admin&user={user}`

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
curl "https://domain.com/api/bgpix/show.json?id={token}&pb=12"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12,
        "active": 1,
        "status": 0,
        "pixel": "123456789012345678",
        "sub": "utms",
        "value": "bigo",
        "new": "form",
        "hold": "",
        "approve": "ec_purchase",
        "proxy": false,
        "domain": "https://{host}/thanks",
        "comment": "Offer 1",
        "user": 13,
        "gang": 0,
        "goal": [1, 2]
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

**User URL**: `https://domain.com/api/bgpix/add.json?id={token}`

**Team URL**: `https://domain.com/api/bgpix/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/bgpix/add.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Creates a pixel in the workspace. A new pixel is always switched on: `active` is ignored here.

Request parameters:

| Field | Description |
| --- | --- |
| `pixel` | Required. BIGO Pixel ID. It is stored as a string of up to 30 characters, the rest is cut off. The value is not checked. |
| `sub` | Required. Tag: a code from the [tags](#tags) function. |
| `value` | Value of the tag. Empty - the tag must equal the BIGO Pixel ID. |
| `new` | Event for a new lead: a code from [events](#events). Default: `form`, also when the value is empty. |
| `hold` | Event for hold. Empty - do not send. |
| `approve` | Event for approval. Empty - do not send. |
| `goal` | Goal numbers: `1,2` or a `goal[]` array. Empty - any goal. |
| `proxy` | Proxy of this pixel: `proto://user:pass@host:port`, `host:port` or `host:port:user:pass`. The form with a scheme and no login does not work. The value is not checked. Without its own proxy the common proxy of the module or the tracker is used, if one is set. |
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

Error codes: `scope`, `no-pixel`, `no-sub`, `bad-sub`, `bad-event`, `db`, see [Errors](#errors).

**Request example:**

```bash
curl "https://domain.com/api/bgpix/add.json?id={token}" \
  -d "pixel=123456789012345678" \
  -d "sub=utms" \
  -d "value=bigo" \
  -d "approve=ec_purchase"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 12,
        "active": 1,
        "status": 0,
        "pixel": "123456789012345678",
        "sub": "utms",
        "value": "bigo",
        "new": "form",
        "hold": "",
        "approve": "ec_purchase",
        "proxy": false,
        "domain": "",
        "comment": "",
        "user": 13,
        "gang": 0,
        "goal": []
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

**User URL**: `https://domain.com/api/bgpix/edit.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/bgpix/edit.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/bgpix/edit.json?id={token}&pb={pb}&scope=admin&user={user}`

**Method**: GET or POST.

Changes only the fields you pass. The same function pauses and resumes a pixel.

Request parameters:

| Field | Description |
| --- | --- |
| `pb` | Required. Number of the pixel in the tracker. |
| `active` | `0` - pause, `1` - switch on. |
| `pixel`, `sub`, `value`, `new`, `hold`, `approve`, `goal`, `proxy`, `domain`, `comment` | As in [Create a pixel](#add). |

Differences from creating:

- An empty string clears `value`, `new`, `hold`, `approve`, `goal`, `proxy`, `domain` and `comment`. This is how you switch off the event for a new lead: on creation an empty `new` becomes `form`.
- An empty `pixel` is saved too, and the pixel stops working.
- An empty `sub` gives `bad-sub`.
- Of `comment` and `name`, `name` is taken.

You cannot change `status` or the owner. `status` updates at the next sending. On error nothing is saved. If you pass none of the fields from the table, the pixel stays as it is.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Full record](#record) of the pixel after the change. |

Error codes: `scope`, `no-id`, `not-found`, `access`, `bad-sub`, `bad-event`, `db`, see [Errors](#errors).

**Request example, pause:**

```bash
curl "https://domain.com/api/bgpix/edit.json?id={token}&pb=12" -d "active=0"
```

<a id="clone"></a>
## Clone a pixel

**User URL**: `https://domain.com/api/bgpix/clone.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/bgpix/clone.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/bgpix/clone.json?id={token}&pb={pb}&scope=admin&user={user}`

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
curl "https://domain.com/api/bgpix/clone.json?id={token}&pb=12" -d "name=Offer 2"
```

<a id="del"></a>
## Delete a pixel

**User URL**: `https://domain.com/api/bgpix/del.json?id={token}&pb={pb}`

**Team URL**: `https://domain.com/api/bgpix/del.json?id={token}&pb={pb}&scope=gang`

**Admin URL**: `https://domain.com/api/bgpix/del.json?id={token}&pb={pb}&scope=admin&user={user}`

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
curl "https://domain.com/api/bgpix/del.json?id={token}&pb=12"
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
## BIGO events

**URL**: `https://domain.com/api/bgpix/events.json?id={token}`

**Method**: GET or POST.

Returns the events that `new`, `hold` and `approve` accept: the code and the BIGO name of each. Pass the code, not the name. Letter case does not matter, the code is stored in lower case. The list is the same for everyone, `scope` is ignored.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `data` | An object: event code - event name. |

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "page_view": "Page View",
        "button": "Button Click",
        "consult": "Online Consultation",
        "ec_register": "User Registration",
        "ec_detail_view": "Product Detail Page Browse",
        "ec_add_cart": "Add to Cart",
        "ec_order": "Place an Order",
        "ec_purchase": "Complete Payment",
        "ad_watch": "Ad Watch",
        "form_button": "Button Click (Form)",
        "form_detail": "Detail Page Browse (Form)",
        "form": "Form Submission",
        "phone_button": "Button Click (Consultation)",
        "phone_detail": "Detail Page Browse (Consultation)",
        "phone_consult": "Phone Consultation",
        "app_button": "Button Click (App Download)",
        "app_detail": "Details Page Browse (App Download)",
        "app_download": "Download Button Click"
    }
}
```

<a id="tags"></a>
## Tags

**URL**: `https://domain.com/api/bgpix/tags.json?id={token}`

**Method**: GET or POST.

Returns the lead fields you can pass in `sub`. Letter case does not matter. `scope` is ignored.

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

**User URL**: `https://domain.com/api/bgpix/goals.json?id={token}`

**Team URL**: `https://domain.com/api/bgpix/goals.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/bgpix/goals.json?id={token}&scope=admin&user={user}`

**Method**: GET or POST.

Returns the numbers and names of your [goals](../docs/en/goal.md) for the `goal` parameter. Only switched-on goals are listed. Number `0` means leads without a goal.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | An object: goal number - name. With no goals it is `{}`. |

A team has no goals of its own: with `scope=gang` and with `scope=admin` plus `gang` you always get `{}`. A team pixel still accepts goal numbers in `goal`.

Error codes: `scope`, see [Errors](#errors).

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "0": "No goal",
        "1": "Registration",
        "2": "Deposit"
    }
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
| `bad-sub` | The `sub` tag is not in the [tags](#tags) list. |
| `bad-event` | The value of `new`, `hold` or `approve` is not a code from the [events](#events) list. |
| `no-name` | No name is passed to `clone`. |
| `db` | A database error. |
