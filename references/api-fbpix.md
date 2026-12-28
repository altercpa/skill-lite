# Facebook pixel API

Facebook pixel functions control how events about your leads are sent to Facebook. These are the same [server pixels](../docs/en/fbpix.md) as on the "Facebook pixels" page in your account. The token, request format, errors and workspaces are described in [API interface](api.md).

> [!NOTE]
> **Add-on module.** These functions work only if the Facebook pixel module is installed on your tracker. Without it you get the `func` error.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Pixel list](#list) | Find pixels and see the result of the last delivery |
| [Get a pixel](#show) | Get all settings of one pixel |
| [Create a pixel](#add) | Add a pixel and choose the events to send |
| [Edit a pixel](#edit) | Change the settings of a pixel, pause or enable it |
| [Clone a pixel](#clone) | Create a pixel with the settings of an existing one |
| [Delete a pixel](#del) | Delete a pixel |
| [Facebook event list](#events) | Find out which events you can send |
| [Tag list](#tags) | Find out which tags a pixel can use to find its leads |
| [Goal list](#goals) | Find out the goal numbers and codes for lead selection |

<a id="rules"></a>
## Good to know

- Specify a pixel by its number in the `pb` field. This is the pixel's number in the tracker, not the Facebook Pixel ID.
- Each workspace works only with its own pixels: personal pixels are available at the user address, team pixels at the team address.
- In the administrator workspace, always specify the owner: a user in the `user` field or a team in the `gang` field, but not both at once. A pixel created without an owner sends nothing.
- The get, create, edit and clone functions return the access token of the pixel in plain text. Do not share such responses with anyone else.

<a id="about"></a>
## How a pixel works

A pixel monitors your leads and sends an event to Facebook when a new lead arrives or a lead is put on hold or approved. You choose a separate event for each of these statuses. The pixel does not report cancelled or trash leads.

- A pixel finds its leads by a tag: choose the tag in the `sub` field and specify its value in the `value` field. If you do not specify a value, the tag must contain the Facebook Pixel ID itself.
- A personal pixel works with your leads, a team pixel with the leads of all team members.
- A goal in the `goal` field is given as a number or a [code](../docs/en/goal.md#setup): `reg` and `=reg` are the same. A number is compared with the number of the lead's goal, a code with the code the lead's owner gave that goal. In a team pixel, use codes: the members may have different goals under the same number.
- If a lead matches several pixels, each of them sends the event.
- Leads without an ad click ID (`fbclid` and the like) are skipped. To send them too, enable the `noclick` parameter: the tracker generates a click ID for each such lead.
- The lead's name, email and phone are sent with the event in hashed form. You can turn this off with the `data` parameter.
- The `Purchase`, `StartTrial` and `Subscribe` events are sent with an amount: the lead price (payout), or `10` if there is none.

<a id="record"></a>
## Pixel data

The get, create, edit and clone functions return the whole pixel. The [pixel list](#list) function returns it without some of the fields.

| Field | Description |
| --- | --- |
| `id` | Pixel number in the tracker. |
| `active` | Whether the pixel is active: `1` - working, `0` - paused. |
| `status` | Result of the last delivery, the values are listed below. |
| `pixel` | Facebook Pixel ID. |
| `sub` | [Tag](#tags) that the pixel uses to find its leads. |
| `value` | Tag value. An empty string means that leads are found by the Facebook Pixel ID. |
| `new` | Event for a new lead, an empty string if not sent. |
| `hold` | Event for a lead on hold, an empty string if not sent. |
| `approve` | Event for an approved lead, an empty string if not sent. |
| `data` | Send hashed lead data. |
| `noclick` | Send leads without an ad click ID, using a generated one. |
| `proxy` | `true` if the pixel has its own proxy server, `false` if not. |
| `domain` | Page URL sent with the event. |
| `comment` | Comment that serves as the pixel name. |

Result of the last delivery `status`:

| Value | Description |
| --- | --- |
| `0` | Not checked yet: there have been no events |
| `1` | Works normally |
| `2` | Invalid parameters |
| `3` | Incorrect access token |
| `4` | Network problems |

These fields are returned only with the full pixel data:

| Field | Description |
| --- | --- |
| `user` | Owner ID, `0` if the pixel belongs to a team. |
| `gang` | Team ID, `0` if the pixel is personal. |
| `goal` | Array of the [goals](#goals) whose leads the pixel sends: numbers as integers, codes as strings such as `=reg`. An empty array means any leads. |
| `token` | Access token of the pixel for the Conversions API. |

<a id="macros"></a>
### Page URL macros

You can use macros in the page URL in `domain`, and the tracker replaces them with the lead's data:

| Value | Description |
| --- | --- |
| `{host}` | Domain the lead was sent from |
| `{utm_source}` | UTM Source tag |
| `{utm_campaign}` | UTM Campaign tag |
| `{utm_content}` | UTM Content tag |
| `{utm_term}` | UTM Term tag |
| `{utm_medium}` | UTM Medium tag |
| `{subid}` | SubID tag |
| `{customer}` | Customer tag |
| `{data1}` - `{data5}` | Custom lead data |

<a id="list"></a>
## fbpix/list - Pixel list

**Method**: GET, POST

- User: `https://domain.com/api/fbpix/list.json?id={token}`
- Team: `https://domain.com/api/fbpix/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/fbpix/list.json?id={token}&scope=admin`

Returns the list of pixels ordered by Facebook Pixel ID. Use it to monitor delivery: the `status` field of each pixel shows the result.

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pixel` | int | — | Facebook Pixel ID. |
| `sub` | string | — | [Tag](#tags) that the pixel uses to find its leads. |
| `value` | string | — | Tag value. |
| `status` | int | — | [Result of the last delivery](#record). |
| `page` | int | — | Page number, default `1`. |
| `show` | int | — | Pixels per page, default `50`. With `0`, the whole list is returned at once. |
| `user` | int | — | Administrator only: ID of the user whose personal pixels the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose pixels the function works with. |

<a id="list-request"></a>
### Request

```bash
curl 'https://domain.com/api/fbpix/list.json?id={token}' \
  --data-urlencode 'sub=utms' \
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
      "active": 1,
      "status": 0,
      "pixel": 1234567890123456,
      "sub": "utms",
      "value": "facebook",
      "new": "Lead",
      "hold": "AddToCart",
      "approve": "Purchase",
      "data": 1,
      "noclick": 0,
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

| Field | Description |
| --- | --- |
| `data` | The pixels, keyed by pixel number in the tracker. The fields are described in [Pixel data](#record). |
| `nav` | Pagination data, the fields are listed below. Not returned with `show=0`. |

Inside `nav`, the data is an object with these fields:

| Field | Description |
| --- | --- |
| `total` | Total number of pixels that match the request. |
| `page` | Page number. |
| `pages` | Number of pages. |
| `show` | Pixels per page. |

<a id="show"></a>
## fbpix/show - Get a pixel

**Method**: GET, POST

- User: `https://domain.com/api/fbpix/show.json?id={token}`
- Team: `https://domain.com/api/fbpix/show.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/fbpix/show.json?id={token}&scope=admin`

Returns all settings of one pixel, including the goals and the access token.

<a id="show-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pb` | int | yes | Pixel number in the tracker, the `id` field from the [pixel list](#list). |
| `user` | int | — | Administrator only: ID of the user whose personal pixels the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose pixels the function works with. |

<a id="show-request"></a>
### Request

```bash
curl 'https://domain.com/api/fbpix/show.json?id={token}' \
  --data-urlencode 'pb=12'
```

<a id="show-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12,
    "active": 1,
    "status": 0,
    "pixel": 1234567890123456,
    "sub": "utms",
    "value": "facebook",
    "new": "Lead",
    "hold": "AddToCart",
    "approve": "Purchase",
    "data": 1,
    "noclick": 0,
    "proxy": false,
    "domain": "https://{host}/thanks",
    "comment": "Offer 1",
    "user": 13,
    "gang": 0,
    "goal": [
      1,
      2
    ],
    "token": "PIXEL_TOKEN"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Pixel data, the fields are described in [Pixel data](#record). |

<a id="show-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The pixel number `pb` is missing. |
| `not-found` | There is no pixel with this number. |
| `access` | The pixel belongs to another owner. |

<a id="add"></a>
## fbpix/add - Create a pixel

**Method**: GET, POST

- User: `https://domain.com/api/fbpix/add.json?id={token}`
- Team: `https://domain.com/api/fbpix/add.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/fbpix/add.json?id={token}&scope=admin`

Creates a pixel and enables it right away. By default, the pixel sends only the `Lead` event when a new lead arrives. If you do not want to send it, pass an empty `new` field in [Edit a pixel](#edit) after you create the pixel.

<a id="add-params"></a>
### Parameters

**Pixel and tag**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pixel` | int | yes | Facebook Pixel ID. |
| `token` | string | yes | Access token of the pixel for the Conversions API. |
| `sub` | string | yes | [Tag](#tags) that the pixel uses to find its leads. |
| `value` | string | — | Tag value. Omit it if the tag contains the Facebook Pixel ID itself. |
| `comment` | string | — | Comment that serves as the pixel name. Aliases: name |

**Events and sending**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `new` | string | — | Event for a new lead from the [event list](#events), default `Lead`. |
| `hold` | string | — | Event for a lead on hold, not sent by default. |
| `approve` | string | — | Event for an approved lead, not sent by default. |
| `goal` | list | — | Numbers or codes of the [goals](#goals) whose leads to send, an array or a comma-separated list. Any leads by default. |
| `data` | bool | — | Send hashed lead data: name, email and phone, default `1`. |
| `noclick` | bool | — | Send leads without an ad click ID, using a generated one, default `0`. |
| `domain` | string | — | Page URL sent with the event. You can use [macros](#macros). |
| `proxy` | string | — | Proxy server for sending events: `proto://user:pass@host:port` or `host:port:user:pass`, the login and password are optional. By default, the tracker's proxy is used if one is set up. |

**Workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user whose personal pixels the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose pixels the function works with. |

<a id="add-request"></a>
### Request

```bash
curl 'https://domain.com/api/fbpix/add.json?id={token}' \
  --data-urlencode 'pixel=1234567890123456' \
  --data-urlencode 'token=PIXEL_TOKEN' \
  --data-urlencode 'sub=utms' \
  --data-urlencode 'value=facebook' \
  --data-urlencode 'hold=AddToCart' \
  --data-urlencode 'approve=Purchase' \
  --data-urlencode 'goal=1,2' \
  --data-urlencode 'domain=https://{host}/thanks' \
  --data-urlencode 'comment=Offer 1'
```

<a id="add-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12,
    "active": 1,
    "status": 0,
    "pixel": 1234567890123456,
    "sub": "utms",
    "value": "facebook",
    "new": "Lead",
    "hold": "AddToCart",
    "approve": "Purchase",
    "data": 1,
    "noclick": 0,
    "proxy": false,
    "domain": "https://{host}/thanks",
    "comment": "Offer 1",
    "user": 13,
    "gang": 0,
    "goal": [
      1,
      2
    ],
    "token": "PIXEL_TOKEN"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Data of the new pixel, the fields are described in [Pixel data](#record). |

<a id="add-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-pixel` | The Facebook Pixel ID is missing. |
| `no-token` | The access token is missing. |
| `no-sub` | The `sub` tag is missing. |
| `bad-sub` | The `sub` tag is not in the [tag list](#tags). |
| `bad-event` | The event for `new`, `hold` or `approve` is not in the [event list](#events). |

<a id="edit"></a>
## fbpix/edit - Edit a pixel

**Method**: GET, POST

- User: `https://domain.com/api/fbpix/edit.json?id={token}`
- Team: `https://domain.com/api/fbpix/edit.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/fbpix/edit.json?id={token}&scope=admin`

Changes the settings of a pixel, pauses it and enables it again. Parameters you do not pass keep their values. To disable an event, remove the selection by goal or remove the proxy server, pass an empty string in that field.

<a id="edit-params"></a>
### Parameters

**Pixel and tag**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pb` | int | yes | Pixel number in the tracker, the `id` field from the [pixel list](#list). |
| `active` | bool | — | Whether the pixel is active. With `0`, no events are sent. |
| `pixel` | int | — | Facebook Pixel ID. |
| `token` | string | — | Access token of the pixel for the Conversions API. |
| `sub` | string | — | [Tag](#tags) that the pixel uses to find its leads. |
| `value` | string | — | Tag value. With an empty string, leads are found by the Facebook Pixel ID. |
| `comment` | string | — | Comment that serves as the pixel name. Aliases: name |

**Events and sending**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `new` | string | — | Event for a new lead from the [event list](#events). |
| `hold` | string | — | Event for a lead on hold. |
| `approve` | string | — | Event for an approved lead. |
| `goal` | list | — | Numbers or codes of the [goals](#goals) whose leads to send, an array or a comma-separated list. |
| `data` | bool | — | Send hashed lead data: name, email and phone. |
| `noclick` | bool | — | Send leads without an ad click ID, using a generated one. |
| `domain` | string | — | Page URL sent with the event. You can use [macros](#macros). |
| `proxy` | string | — | Proxy server for sending events: `proto://user:pass@host:port` or `host:port:user:pass`, the login and password are optional. |

**Workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user whose personal pixels the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose pixels the function works with. |

<a id="edit-request"></a>
### Request

```bash
curl 'https://domain.com/api/fbpix/edit.json?id={token}' \
  --data-urlencode 'pb=12' \
  --data-urlencode 'active=0'
```

<a id="edit-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 12,
    "active": 0,
    "status": 0,
    "pixel": 1234567890123456,
    "sub": "utms",
    "value": "facebook",
    "new": "Lead",
    "hold": "AddToCart",
    "approve": "Purchase",
    "data": 1,
    "noclick": 0,
    "proxy": false,
    "domain": "https://{host}/thanks",
    "comment": "Offer 1",
    "user": 13,
    "gang": 0,
    "goal": [
      1,
      2
    ],
    "token": "PIXEL_TOKEN"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Pixel data after the change, the fields are described in [Pixel data](#record). |

<a id="edit-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The pixel number `pb` is missing. |
| `not-found` | There is no pixel with this number. |
| `access` | The pixel belongs to another owner. |
| `bad-sub` | The `sub` tag is not in the [tag list](#tags). |
| `bad-event` | The event for `new`, `hold` or `approve` is not in the [event list](#events). |

<a id="clone"></a>
## fbpix/clone - Clone a pixel

**Method**: GET, POST

- User: `https://domain.com/api/fbpix/clone.json?id={token}`
- Team: `https://domain.com/api/fbpix/clone.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/fbpix/clone.json?id={token}&scope=admin`

Creates a new pixel with the settings of an existing one. The new pixel is enabled right away, even if the original is paused.

> [!WARNING]
> **Important!** The copy finds leads by the same tag, so events will be sent twice. Change the tag or its value in the copy right away, or pause one of the pixels.

<a id="clone-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pb` | int | yes | Number of the pixel to copy. |
| `name` | string | yes | Name of the new pixel, saved in the `comment` field. |
| `user` | int | — | Administrator only: ID of the user whose personal pixels the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose pixels the function works with. |

<a id="clone-request"></a>
### Request

```bash
curl 'https://domain.com/api/fbpix/clone.json?id={token}' \
  --data-urlencode 'pb=12' \
  --data-urlencode 'name=Offer 2'
```

<a id="clone-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 13,
    "active": 1,
    "status": 0,
    "pixel": 1234567890123456,
    "sub": "utms",
    "value": "facebook",
    "new": "Lead",
    "hold": "AddToCart",
    "approve": "Purchase",
    "data": 1,
    "noclick": 0,
    "proxy": false,
    "domain": "https://{host}/thanks",
    "comment": "Offer 2",
    "user": 13,
    "gang": 0,
    "goal": [
      1,
      2
    ],
    "token": "PIXEL_TOKEN"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Data of the new pixel, the fields are described in [Pixel data](#record). |

<a id="clone-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The pixel number `pb` is missing. |
| `not-found` | There is no pixel with this number. |
| `access` | The pixel belongs to another owner. |
| `no-name` | The name of the new pixel is missing. |

<a id="del"></a>
## fbpix/del - Delete a pixel

**Method**: GET, POST

- User: `https://domain.com/api/fbpix/del.json?id={token}`
- Team: `https://domain.com/api/fbpix/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/fbpix/del.json?id={token}&scope=admin`

Deletes a pixel. A deleted pixel cannot be restored. To stop sending for a while, pause the pixel with [Edit a pixel](#edit).

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pb` | int | yes | Pixel number in the tracker, the `id` field from the [pixel list](#list). |
| `user` | int | — | Administrator only: ID of the user whose personal pixels the function works with. |
| `gang` | int | — | Administrator only: ID of the team whose pixels the function works with. |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/fbpix/del.json?id={token}' \
  --data-urlencode 'pb=12'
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
| `data` | An object with the number of the deleted pixel in the `id` field. |

<a id="del-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | The pixel number `pb` is missing. |
| `not-found` | There is no pixel with this number. |
| `access` | The pixel belongs to another owner. |

<a id="events"></a>
## fbpix/events - Facebook event list

**Method**: GET, POST

**URL**: `https://domain.com/api/fbpix/events.json?id={token}`

Returns the events you can use in the `new`, `hold` and `approve` fields. Specify the event name exactly as in the list, it is case-sensitive.

<a id="events-response"></a>
### Response

```json
{
  "status": "ok",
  "data": [
    "AddPaymentInfo",
    "AddToCart",
    "AddToWishlist",
    "CompleteRegistration",
    "Contact",
    "CustomizeProduct",
    "Donate",
    "FindLocation",
    "InitiateCheckout",
    "Lead",
    "Purchase",
    "Schedule",
    "Search",
    "StartTrial",
    "SubmitApplication",
    "Subscribe",
    "ViewContent"
  ]
}
```

| Field | Description |
| --- | --- |
| `data` | Array of event names. |

<a id="tags"></a>
## fbpix/tags - Tag list

**Method**: GET, POST

**URL**: `https://domain.com/api/fbpix/tags.json?id={token}`

Returns the tags and other lead fields that a pixel can use to find its leads. Pass the tag code in the `sub` field.

<a id="tags-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | List of tags: the key is the tag code for the `sub` field, the value is the name of the lead field. |

For the `flow_id` and `way_id` tags, pass the numeric ID of the [flow or way](api-flows.md) in the `value` field.

<a id="goals"></a>
## fbpix/goals - Goal list

**Method**: GET, POST

- User: `https://domain.com/api/fbpix/goals.json?id={token}`
- Team: `https://domain.com/api/fbpix/goals.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/fbpix/goals.json?id={token}&scope=admin`

Returns the enabled [goals](../docs/en/goal.md) for the `goal` field: numbers and names for a user, codes such as `=reg` and names for a team. The number `0` means leads without a goal. To send only these leads, pass an array with a single zero: `goal[]=0`, or `[0]` in JSON.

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
| `data` | Goal names in the order of their numbers, starting from `0`. If the numbers of the enabled goals are not consecutive, you get an object keyed by goal number. For a team it is always an object keyed by goal code, with `0` for leads without a goal. |
