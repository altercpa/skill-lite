# Postbacks API

Integration functions connect third-party services and pass conversion data. The token, request format, errors and workspaces are described on the [API interface](api.md) page.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Postback](#postback) | Create a lead, change its status, price and other data |
| [Postback by token](#postback-token) | Do the same using an address with the API token, not recommended |
| [Postback templates](#templates) | Get ready-made settings of affiliate networks |
| [Traffic sources](#networks) | Get ready-made settings of ad networks |

<a id="postback"></a>
## /postbacks/{key} - Postback

**Method**: GET, POST

**URL**: `https://domain.com/postbacks/{key}`

The main function for working with the tracker: it creates a new lead or changes the status and other data of an existing one by the click ID or flow code you send. No token is needed: the address contains the postback key, which can only be used to send postbacks, so you can give this link to an affiliate network.

The "Postbacks" button on the Flows page shows the links with your key and with the team key. You can also get your own key from the [Account status](api-settings.md#status) function. With your key, the postback works with your own clicks and flows. With the team key, it works with the clicks and flows of all team members. There are two ways to call it:

- **The standard way**: with the `click` parameter. The lead data comes from the click. This is the default and the recommended approach.
- **The fallback way**: with the `flow` and `subid` parameters. The lead data comes from the flow, and `subid` identifies each unique request. Use it when there is no click and no link to follow, for example when integrating an app.

When a lead is created or changed, the tracker sends the [outgoing postbacks](../docs/en/tags.md#postback) set up in the flow.

Use this function to [set up postbacks](../docs/en/postback.md#manual) in affiliate networks. For example, this link approves a lead:

```url
https://domain.com/postbacks/{key}?click={click}&status=approve&price=12.5
```

> [!WARNING]
> **Important!** The `hold` status is a deferred approval, [not a waiting status](../docs/en/postback.md#statuses). To return an existing lead to the `new` status, pass the `stn` parameter along with it: `status=new&stn=new`.

<a id="postback-params"></a>
### Parameters

**Finding the lead**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `click` | string | — | Click ID. If it starts with `x`, also pass `uid` or `subid`. |
| `flow` | string | — | Flow character code. Required if `click` is not specified. |
| `subid` | string | — | Unique lead ID when you use `flow`. With `click`, the **SubID** tag to use instead of the one from the click. |
| `uid` | string | — | Unique lead ID on the advertiser's side. It lets you create several leads from one click and can replace `subid` when you use `flow`. |
| `create` | bool | — | Create a new lead every time a postback is received. Pass `1`. |

**Status and goal**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `status` | string | — | [Lead status](api.md#statuses), ideally `new`, `hold`, `approve`, `cancel` or `trash`. Most affiliate network statuses are recognized automatically. |
| `goal` | string | — | [Goal](../docs/en/goal.md) code. An unknown code removes the goal from the lead. |
| `stn` | string | — | Status or comma-separated list of statuses that mean a **new** lead. |
| `sth` | string | — | Status or comma-separated list of statuses that mean a lead on **hold**. |
| `sta` | string | — | Status or comma-separated list of statuses that mean an **approved** lead. |
| `stc` | string | — | Status or comma-separated list of statuses that mean a **cancelled** lead. |
| `stt` | string | — | Status or comma-separated list of statuses that mean **trash**. |

**Price and order amount**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `price` | float | — | Lead price (payout). |
| `addprice` | float | — | Amount to add to the current lead price, in the currency set in `currency`. If the resulting currency is different, the old price is converted into it before the amount is added. |
| `currency` | string | — | Three-letter ISO code of the lead currency, `usd` by default. An existing lead keeps its currency. |
| `convert` | string | — | ISO code of the currency to convert the payout into, not used by default. |
| `cost` | float | — | Order amount of the lead (not the payout!). |
| `addcost` | float | — | Amount to add to the current order amount of the lead, in the currency set in `costcur`. If the resulting currency is different, the old order amount is converted into it before the new one is added. |
| `costcur` | string | — | Three-letter ISO code of the order currency, `usd` by default. An existing lead keeps its order currency. |
| `costconv` | string | — | ISO code of the currency to convert the order amount into, not used by default. |

**Customer data**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | — | Customer's name. |
| `phone` | string | — | Customer's phone number, only the digits are saved (no validation). |
| `email` | string | — | Customer's email (no validation or correction). |
| `comment` | string | — | Any comment on the lead. |
| `meta[<name>]` | string | — | Custom lead field named `<name>`. In JSON, pass the fields as the `meta` object. |
| `ip` | string | — | Lead IP address, taken from the click by default. Used only when the lead is created. |
| `geo` | string | — | Two-letter ISO code of the lead country. By default it is taken from the click or determined by `ip`. |
| `ua` | string | — | User-Agent of the lead, used to detect the OS and browser, taken from the click by default. Used only when the lead is created. |

**Tags**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `utm_source` | string | — | **UTM Source** tag to use instead of the one from the click. |
| `utm_campaign` | string | — | **UTM Campaign** tag to use instead of the one from the click. |
| `utm_content` | string | — | **UTM Content** tag to use instead of the one from the click. |
| `utm_term` | string | — | **UTM Term** tag to use instead of the one from the click. |
| `utm_medium` | string | — | **UTM Medium** tag to use instead of the one from the click. |
| `customer` | string | — | **Customer** tag to use instead of the one from the click, for example a player ID. |
| `domain` | string | — | Domain to use instead of the one from the click. |
| `adid` | string | — | Ad click ID to use instead of the one from the click. |
| `data1` … `data5` | string | — | Custom data to use instead of the data from the click. |
| `way` | int | — | Numeric way ID. Used only when a lead is created without a click. |
| `site` | int | — | Numeric site ID. Used only when a lead is created without a click. |

<a id="postback-request"></a>
### Request

By click

```bash
curl 'https://domain.com/postbacks/{key}' \
  --data-urlencode 'click=ca1337' \
  --data-urlencode 'status=approve' \
  --data-urlencode 'price=12.5' \
  --data-urlencode 'currency=usd'
```

By flow

```bash
curl 'https://domain.com/postbacks/{key}' \
  -H 'Content-Type: application/json' \
  --data-raw '{"flow": "ef1c", "subid": "order-1001", "status": "hold", "name": "Ivan"}'
```

<a id="postback-response"></a>
### Response

```json
{
  "status": "ok",
  "id": 1337,
  "create": true,
  "stage": "new"
}
```

| Field | Description |
| --- | --- |
| `id` | Numeric ID of the lead the function worked with. |
| `create` | `true` if a new lead was created, `false` if an existing one was changed. |
| `stage` | Current [status](api.md#statuses) of the lead: `new`, `hold`, `approve`, `cancel`, `trash`. |

Unknown key

```json
{
  "status": "error",
  "error": "wrong-code",
  "info": "empty"
}
```

If the key is unknown, one more field gives the reason:

| Field | Description |
| --- | --- |
| `info` | Reason for the error: `empty` - the key is not recognized, `bad-user` - the user is not found, `bad-gang` - the team is not found. |

<a id="postback-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-click` | Neither a click ID nor a flow code is specified. |  |
| `bad-click` | No click with this ID was found, the flow code is wrong, or `flow` is passed without `subid` or `uid`. |  |
| `bad-flow` | No flow with this code was found. |  |
| `access` | The click or flow does not belong to you or, with the team key, to your team members. |  |
| `no-changes` | No changes were needed, the lead is already in the required state. |  |
| `wrong-code` | The postback key is unknown. This response comes with HTTP status 200. | Copy the postback link from your account again. |
| `db` | A system error occurred while working with the database. | Repeat the request later. |

<a id="postback-token"></a>
## tracker/postback - Postback by token

**Method**: GET, POST

- User: `https://domain.com/api/tracker/postback.json?id={token}`
- Team: `https://domain.com/api/gangs/postback.json?id={token}`

Works just like [Postback](#postback) and takes the same parameters, but requires an API token instead of the postback key. We do not recommend using it: the token opens the entire API of your account, so anyone who receives such a link, for example an affiliate network, gets access to all your data. Besides, links with the token stop working after an [API key reset](api-profile.md#reset), while links with the postback key keep working.

The team address is available to team leads only and works with the clicks and flows of all members.

<a id="postback-token-response"></a>
### Response

On success the function returns the same fields as [Postback](#postback).

<a id="postback-token-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-gang` | You called the team address, but you are not in a team. |
| `access` | You called the team address, but you are not a team lead. |

<a id="templates"></a>
## tracker/templates - Postback templates

**Method**: GET, POST

**URL**: `https://domain.com/api/tracker/templates.json?id={token}`

Returns the list of integration templates for affiliate networks: the offer link and ready-made postback strings. The same templates are available in the ["Integration"](../docs/en/postback.md#integration) block of the flow settings.

The list includes the built-in templates and the tracker's custom templates, which the administrator adds in the "Affiliate networks" section of the system settings. Custom templates have IDs above `10000`, and changes to them appear in the list within 10 minutes.

<a id="templates-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "12": {
      "name": "Example Network",
      "url": "{url}{qa}clickid={click}",
      "param": "clickid",
      "pb": "click={clickid}&uid={trans_id}&price={revenue}&status={status}"
    },
    "20": {
      "name": "Example Casino",
      "url": "{url}{qa}sub1={click}",
      "pbr": "click={sub1}&uid={id}&price={amount}&status=new",
      "pbd": "click={sub1}&uid={id}&price={amount}&status=approve"
    },
    "10001": {
      "name": "My own network",
      "url": "{url}{qa}subid={click}",
      "param": "subid",
      "pb": "click={subid}&status={stage}"
    }
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Templates keyed by numeric template ID. The fields are described below. |

Inside `data`, each template is an object. It contains only the fields that are filled in for the template:

| Field | Description |
| --- | --- |
| `name` | Affiliate network name. |
| `url` | Offer link template with macros: `{url}` - the main link, `{qa}` - the `?` or `&` character, depending on the link, `{click}` - the click ID. |
| `param` | Parameter that carries the click ID to the affiliate network and back in its postback. |
| `pb` | **Global** postback string. |
| `pbr` | **Registration** postback string. |
| `pbd` | **Deposit** postback string. |
| `pbs` | **RevShare payment** postback string. |
| `pbn` | **New lead** postback string. |
| `pbh` | **Hold** postback string. |
| `pba` | **Approval** postback string. |
| `pbc` | **Cancellation** postback string. |
| `pbt` | **Trash** postback string. |

To get a ready-made link for an affiliate network, append the postback string to the address `https://domain.com/postbacks/{key}?`. The macros in curly brackets, such as `{revenue}`, are filled in by the affiliate network itself.

<a id="networks"></a>
## tracker/networks - Traffic sources

**Method**: GET, POST

**URL**: `https://domain.com/api/tracker/networks.json?id={token}`

Returns the list of templates for ad networks: tags, click price and outgoing postbacks. The same templates are available in the flow settings under the "Setup traffic source" button, see [Automatic setup by template](../docs/en/tags.md#auto).

The list includes the built-in sources and the tracker's custom sources, which the administrator adds in the "Ad networks" section of the system settings. Custom sources have IDs above `10000`, and changes to them appear in the list within 10 minutes.

<a id="networks-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "5": {
      "name": "Example Ads",
      "utms": "{campaign_id}",
      "subid": "{click_id}",
      "cpc": "{cost}",
      "pbglobal": "https://ads.example.com/postback?click={subid}&value={price}&event={status}",
      "param": []
    },
    "7": {
      "name": "Example Pixel Network",
      "subid": "{clickid}",
      "pbnew": "https://pixel.example.com/event?pixel=[[PIXEL]]&click={subid}&type=lead",
      "pbapprove": "https://pixel.example.com/event?pixel=[[PIXEL]]&click={subid}&type=sale&value={price}",
      "param": [
        "PIXEL"
      ]
    },
    "10001": {
      "name": "My own source",
      "cpc": "0.1",
      "cur": "usd",
      "param": []
    }
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Traffic sources keyed by numeric source ID. The fields are described below. |

Inside `data`, each source is an object. It contains only the fields that are filled in for the source:

| Field | Description |
| --- | --- |
| `name` | Traffic source name. |
| `utms` | Value of the **UTM Source** tag. |
| `utmc` | Value of the **UTM Campaign** tag. |
| `utmn` | Value of the **UTM Content** tag. |
| `utmt` | Value of the **UTM Term** tag. |
| `utmm` | Value of the **UTM Medium** tag. |
| `subid` | Value of the **SubID** tag. |
| `data1`…`data5` | Custom data. |
| `hide1`…`hide6` | Hidden data that does not appear in the link. |
| `cpc` | Click price: a number or an ad network macro. |
| `cur` | Currency of the click price, `usd` by default. |
| `pbglobal` | **Global** postback URL. |
| `pbnew` | Postback URL for a **new lead**. |
| `pbhold` | Postback URL for **hold**. |
| `pbapprove` | Postback URL for **approval**. |
| `pbcancel` | Postback URL for **cancellation**. |
| `pbtrash` | Postback URL for **trash**. |
| `param` | Array with the names of the parameters you need to fill in yourself, for example a token or a pixel ID. In the template, they look like `[[PIXEL]]`. |

The tags use ad network macros, and the postback URLs use [tracker macros](../docs/en/tags.md#macros).
