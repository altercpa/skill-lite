# Tracker integration API

Integration functions connect the tracker to third-party services: they take in conversions and expenses and hand out reference lists and settings. The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="postback"></a>
## Postback

**URL**: `https://domain.com/postbacks/{key}?click={click}`

**User API URL**: `https://domain.com/api/tracker/postback.json?id={token}&click={click}`

**Team API URL**: `https://domain.com/api/gangs/postback.json?id={token}&click={click}`

Creates a new lead or updates an existing one. This is the main function of the tracker. There are two ways to find the lead:

- **By click**, the main way: the `click` parameter. The lead gets the data of the click. Use this way whenever you can.
- **By flow**, the fallback: the `flow` and `subid` parameters. The lead gets the data of the flow, and `subid` tells one lead from another. Use it where there is no click or link to follow, for example when integrating an app.

If the click, or the `flow` and `subid` pair, already has a lead, the function updates it; otherwise it creates a new one. With the `create` parameter a new lead is always created. Pass the parameters by GET or by POST (`form-urlencoded` or JSON). If a parameter comes in both, the POST value wins.

A new lead and a changed lead fire the outgoing postbacks set up in the flow, see [Available events](../docs/en/tags.md#postback).

The `{key}` address takes the same parameters but needs no token. The [Account status](#status) function returns your key. The "Postbacks" button on the flows page shows the addresses with your key and with the team key. The team address is open to the team lead only and works with the clicks and flows of all team members. To set up postbacks, see [Integration and postbacks](../docs/en/postback.md).

Request parameters:

| Field | Description |
| --- | --- |
| `click` | Click ID. A click that is not stored has an ID starting with `x`: pass `uid` or `subid` with it, or you get `bad-click`. Such a lead gets the data of the flow and the way, not of a click. |
| `flow` | Flow character code. Required if `click` is not given: the lead is then looked up by the flow and `subid` (or `uid`). |
| `uid` | Lead ID on the advertiser's side. If a click has several leads, it picks the right one. If `subid` is not given, the flow's lead is also looked up by it. A `uid` that no lead of the click has creates one more lead. |
| `status` | Lead status. Best sent as `new`, `hold`, `approve`, `cancel` or `trash`. Other words are recognized automatically, and you can define your own with the `stn`, `sth`, `sta`, `stc` and `stt` parameters. An unrecognized status leaves the status of an existing lead as it is. |
| `goal` | Code of a [goal](../docs/en/goal.md) from the tracker settings. An unknown code removes the goal from the lead. |
| `create` | `1` - create a new lead on every postback. |
| `price` | Lead price (your commission). |
| `addprice` | Amount to add to the current lead price. |
| `currency` | ISO code of the price currency, three letters. Default: `usd`. |
| `convert` | ISO code of the currency to convert the price to. By default the price is not converted. If a code is unknown (here or in `currency`), the price and its currency stay as in the request, with no conversion. |
| `cost` | Amount of the lead's order. Not to be confused with your commission. |
| `addcost` | Amount to add to the current order amount. |
| `costcur` | ISO code of the order currency, three letters. Default: `usd`. |
| `costconv` | ISO code of the currency to convert the order amount to. By default it is not converted. Only `usd` gives a correct amount: with another code it is converted to US dollars but saved under that code. When `addcost` updates an existing lead, `costconv` works only together with `convert`. |
| `name` | Customer's name. |
| `phone` | Customer's phone. Only the digits are kept; the number is not checked. |
| `email` | Customer's email. Saved as is, without checks. |
| `comment` | Comment on the lead. |
| `meta[xxx]` | Custom lead field named `xxx`. When a lead is updated, new fields are added to the old ones and fields with the same name are replaced. In JSON, pass the fields as the `meta` object. |
| `utm_source` | **UTM Source** tag to use instead of the click's one. |
| `utm_campaign` | **UTM Campaign** tag to use instead of the click's one. |
| `utm_content` | **UTM Content** tag to use instead of the click's one. |
| `utm_term` | **UTM Term** tag to use instead of the click's one. |
| `utm_medium` | **UTM Medium** tag to use instead of the click's one. |
| `subid` | **SubID** tag to use instead of the click's one. |
| `customer` | **Customer** tag, for example a player or buyer ID. |
| `domain` | Domain to use instead of the click's one. |
| `adid` | Ad click ID to use instead of the click's one. |
| `data1` | **Data 1** field to use instead of the click's one. |
| `data2` | **Data 2** field to use instead of the click's one. |
| `data3` | **Data 3** field to use instead of the click's one. |
| `data4` | **Data 4** field to use instead of the click's one. |
| `data5` | **Data 5** field to use instead of the click's one. |
| `stn` | Status or comma-separated list of statuses that mean a **new** lead. |
| `sth` | Status or comma-separated list of statuses that mean a lead on **hold**. |
| `sta` | Status or comma-separated list of statuses that mean an **approved** lead. |
| `stc` | Status or comma-separated list of statuses that mean a **cancelled** lead. |
| `stt` | Status or comma-separated list of statuses that mean **trash**. |
| `ip` | Lead IP address. Default: the click's IP. Used only when the lead is created. |
| `geo` | Lead country code, ISO, two letters. Default: the click's country; without a click it is determined by `ip`. |
| `ua` | Lead User-Agent, used to detect the OS and browser. Default: the click's User-Agent. Used only when the lead is created. |
| `way` | Numeric ID of the flow way. Used when a lead is created without a click. |
| `site` | Numeric ID of the site. Used when a lead is created without a click. |

> [!WARNING]
> **Important!** The `new` status does not return an existing lead to "new". To do that, also pass the status string in the `stn` parameter, for example `status=new&stn=new`. The `hold` status is a deferred approval, not a waiting state, see [Working with non-standard statuses](../docs/en/postback.md#statuses).

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `id` | Numeric ID of the lead created or updated. |
| `create` | `true` if a new lead was created, `false` if an existing one was updated. |
| `stage` | Current lead status: `new`, `hold`, `approve`, `cancel`, `trash`. |

Error codes:

- `access` - the click or flow is not yours.
- `bad-click` - no click with this ID. Also returned when no click is given and the lookup by flow lacks `flow` together with `subid` or `uid`.
- `bad-flow` - no flow with this code.
- `db` - database error.
- `no-changes` - nothing to change, the lead is already in that state.
- `no-click` - neither a click ID nor a flow is given.

The team address also returns `no-gang` if you have no team, and `access` if you are not its team lead. The `{key}` address answers an unknown key with `wrong-code` and gives the reason in the `info` field: `empty` - the key is not recognized, `bad-user` or `bad-gang` - no user or team has this key. Other codes are described in [Errors](api.md#errors).

**Request example, by click ID:**

```bash
curl "https://domain.com/api/tracker/postback.json?id={token}&click=ca1337&status=approve&price=12.5&currency=usd"
```

**Request example, by flow:**

```bash
curl "https://domain.com/api/tracker/postback.json?id={token}" \
  -H "Content-Type: application/json" \
  -d '{"flow": "ef1c", "subid": "order-1001", "status": "hold", "name": "John"}'
```

**Request example, by key:**

```bash
curl "https://domain.com/postbacks/{key}?click=ca1337&status=approve&price=12.5"
```

**Successful response example:**

```json
{
    "status": "ok",
    "id": 1337,
    "create": true,
    "stage": "new"
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-changes"
}
```

<a id="spend"></a>
## Spend import

**User URL**: `https://domain.com/api/tracker/spend.json?id={token}`

**Team URL**: `https://domain.com/api/gangs/spend.json?id={token}`

**Method**: GET or POST.

Sets the click price for the traffic that matches your conditions. ROI is calculated from these prices. A request needs a price (`cpc`, `cost` or `zero`) and at least one condition: dates, flow, way, country, domain or tags. The `valid`, `unique` and `filter` parameters do not count as conditions.

The price goes to every click that matches all the conditions at once. A `cost` amount is split equally between those clicks.

A user changes the prices of their own clicks only. The team address or `scope=gang` changes the clicks of the whole team, and the `user` parameter narrows the request to one member. A system administrator with `scope=admin` changes the clicks of any user, and `user` and `gang` narrow the choice.

> [!WARNING]
> **Important!** The `flow` and `way` parameters take a comma-separated list, for example `flow=ef1c,ab2d`. An array such as `flow[]=ef1c` is not supported: the condition is ignored, and the price goes to more clicks than you meant, up to all your clicks. Old prices cannot be restored, so check the conditions before you send.
>
> An empty or unreadable value, such as `geo=` or `from=abc`, does not narrow the clicks either. With no other working condition, the price goes to every click of the user or team the request works on. A mistyped flow code is dropped when there are other conditions; without them you get the `empty` error.

Request parameters:

| Field | Description |
| --- | --- |
| `cost` | Total amount for all the clicks of the period. Split equally between the matching clicks. |
| `cpc` | Price of one click. |
| `zero` | `1` - reset the price of the matching clicks to zero. Pass it instead of `cpc` and `cost`. |
| `from` | Start of the period: `YYYY-MM-DD`, Unix Timestamp or another common date and time format, for example `2026-11-24 15:30:00`. |
| `to` | End of the period, in the same formats as `from`. |
| `flow` | Flow character code. Several codes are separated by commas. |
| `way` | Numeric ID of the flow way. Several IDs are separated by commas. |
| `currency` | ISO code of the click price currency, three letters. The names `curr` and `cur` are accepted too. Default: `usd`. |
| `geo` | Click country code, ISO, two letters. |
| `domain` | Domain the click came to. |
| `utm_source` | **UTM Source** tag of the click. |
| `utm_campaign` | **UTM Campaign** tag of the click. |
| `utm_content` | **UTM Content** tag of the click. |
| `utm_term` | **UTM Term** tag of the click. |
| `utm_medium` | **UTM Medium** tag of the click. |
| `subid` | **SubID** tag of the click. |
| `customer` | **Customer** tag of the click. |
| `valid` | Price only the target clicks that passed the filter. |
| `unique` | Price only unique clicks. |
| `filter` | Price only the clicks with this filter result, `1` to `7`, see [Click list](api-stats.md#clicks). `0` does not filter: for target clicks use `valid`. |
| `scope` | Workspace: `user` (default), `gang` or `team`, `admin`, see [Workspaces and permissions](api.md#scope). |
| `user` | User ID. In the team workspace it narrows the request to one member, in the `admin` workspace to one user. A system administrator may pass `user` without `scope` too: an ID picks that user, while `any`, `0` or an empty value means every user. |
| `wm` | Team member ID. The same as `user`, but takes priority over it. Team workspace only. |
| `gang` | Team ID in the `admin` workspace. Without `scope`, a team lead may pass `gang=1` to change the clicks of the team. |
| `batch` | Array of entries, each with its own price and conditions, see the example below. Accepted in a POST request only. |

To set several prices in one request, put them into the `batch` array and send it by POST, for example:

```json
{
    "batch": [
        {
            "flow": "face",
            "cost": 1984,
            "currency": "usd"
        },
        {
            "from": "2020-04-04 00:00:00",
            "to": "2020-04-07 23:59:59",
            "cpc": 1.337,
            "currency": "eur"
        }
    ]
}
```

A batch entry without a price or without conditions is skipped. If every entry is skipped, the function returns the `empty` error. Parameters from the address and from the request body are not merged here: they are two separate entries, as in a batch. So pass a price and all its conditions together, either in the address or in the body.

The workspace and the `user`, `gang` and `wm` parameters apply to the whole request: they are not read from batch entries.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `ok` | How many prices were set. A request without a batch sets one price, so you usually get `ok=1`. In a batch, each entry counts. A `cpc` or `zero` price counts as set even if no clicks match. |
| `bad` | How many prices were not set. For example, a `cost` amount that matched no clicks. |

Error codes:

- `empty` - no price or no condition given.
- `scope` - the workspace is not available to you. For example, `admin` for a non-administrator, `gang` for someone who is not a team lead, or `user` with an ID from outside your team.

The team address also returns `no-gang` if you have no team, and `access` if you are not its team lead. Other codes are described in [Errors](api.md#errors).

**Request example:**

```bash
curl "https://domain.com/api/tracker/spend.json?id={token}&flow=ef1c&from=2026-11-01&to=2026-11-07&cost=250&currency=usd"
```

**Request example, batch:**

```bash
curl "https://domain.com/api/tracker/spend.json?id={token}" \
  -H "Content-Type: application/json" \
  -d '{"batch": [{"flow": "ef1c", "cpc": 0.05}, {"flow": "ab2d", "cost": 120, "currency": "eur"}]}'
```

**Successful response example:**

```json
{
    "status": "ok",
    "ok": 1,
    "bad": 0
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "empty"
}
```

<a id="templates"></a>
## Postback templates

**URL**: `https://domain.com/api/tracker/templates.json?id={token}`

Returns the list of **postback templates**: presets for affiliate networks. Each preset holds an offer link template and ready-made postback strings that the affiliate network uses to call your tracker, one string per conversion event. These are the same presets as in the "Network template" list of the flow editor. The function takes no parameters.

The list holds the built-in templates, which come from the AlterCPA network, and your own ones from the system settings, section "Affiliate networks". They have the same fields; your own templates are numbered above `10000`. A change to your own templates shows up in the list within 10 minutes.

The function returns:

| Field | Description |
| --- | --- |
| `status` | Always `ok`. |
| `data` | Templates keyed by numeric template ID. |

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `name` | Affiliate network name. |
| `url` | Offer link template. Macros: `{url}` - the main link, `{qa}` - `?` or `&`, whichever the link needs, `{click}` - the click ID. Example: `{url}{qa}subid={click}`. |
| `param` | Parameter that carries the click ID to the affiliate network and back in its postback. In the `pb*` strings it appears in curly brackets, for example `{subid}`. Not every template has it. |
| `pb` | Query string of the **global** postback. |
| `pbr` | Query string of the **registration** postback. |
| `pbd` | Query string of the **deposit** postback. |
| `pbs` | Query string of the **RevShare payment** postback. |
| `pbn` | Query string of the **new lead** postback. |
| `pbh` | Query string of the **hold** postback. |
| `pba` | Query string of the **approval** postback. |
| `pbc` | Query string of the **decline** postback. |
| `pbt` | Query string of the **trash** postback. |

Each `pb*` value is a query string without the leading `?`. To get the full URL for the affiliate network, append it to the postback address `https://domain.com/postbacks/{key}?`. Macros in curly brackets, such as `{revenue}` or `{status}`, are filled in by the affiliate network itself. A template has only the fields it needs: a simple one may have just `pb`. The postback parameters are described in [Postback](#postback).

**Request example:**

```bash
curl "https://domain.com/api/tracker/templates.json?id={token}"
```

**Successful response example:**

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

<a id="networks"></a>
## Traffic sources

**URL**: `https://domain.com/api/tracker/networks.json?id={token}`

Returns the list of **traffic sources**, that is, ad networks. A source preset fills in a flow's UTM, SubID and data tags and its default click price and currency. It also holds the outgoing postback URLs that the tracker calls on the ad network whenever a lead status changes. These are the same presets you choose from as the traffic source in the flow editor, see [Automatic setup by template](../docs/en/tags.md#auto). The function takes no parameters.

The list holds the built-in sources, which come from the AlterCPA network, and your own ones from the system settings, section "Ad networks". They have the same fields; your own sources are numbered above `10000`. A change to your own sources shows up in the list within 10 minutes.

The function returns:

| Field | Description |
| --- | --- |
| `status` | Always `ok`. |
| `data` | Traffic sources keyed by numeric source ID. |

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `name` | Traffic source name. |
| `utms` | **UTM Source** tag template. |
| `utmc` | **UTM Campaign** tag template. |
| `utmn` | **UTM Content** tag template. |
| `utmt` | **UTM Term** tag template. |
| `utmm` | **UTM Medium** tag template. |
| `subid` | **SubID** tag template. |
| `data1`–`data5` | Templates of the custom data fields. |
| `hide1`–`hide6` | Templates of the hidden data fields. |
| `cpc` | Default click price: a number or an ad network macro that fills in the price. |
| `cur` | Default click price currency. `usd` if the field is absent. |
| `pbglobal` | **Global** outgoing postback URL. |
| `pbnew` | Postback URL for a **new** lead. |
| `pbhold` | Postback URL for **hold**. |
| `pbapprove` | Postback URL for **approval**. |
| `pbcancel` | Postback URL for **decline**. |
| `pbtrash` | Postback URL for **trash**. |
| `param` | Array of the field names the flow editor asks you for when you choose the source. In the templates they appear as `[[NAME]]`. Empty if there is nothing to ask. |

Value templates may hold ad network macros, and the outgoing postback URLs hold tracker macros such as `{subid}`, `{price}` and `{status}`. The full list is in [Available macros](../docs/en/tags.md#macros). The `[[NAME]]` fields are filled in when the source is applied to a flow. The response has only the fields set up for the source.

**Request example:**

```bash
curl "https://domain.com/api/tracker/networks.json?id={token}"
```

**Successful response example:**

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
            "param": ["PIXEL"]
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

<a id="status"></a>
## Account status

**URL**: `https://domain.com/api/tracker/status.json?id={token}`

Shows the state of your tracker account and your postback key. Handy for a quick token check: a valid token gets `ok`. The function takes no parameters and has no team address.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Account data, see below. |

Fields of `data`:

| Field | Description |
| --- | --- |
| `user` | Your user ID. |
| `create` | Whether you can create new flows: `true` if your subscription is active and the flow limit is not used up. |
| `allow` | Whether you may use the tracker and the API. |
| `avail` | Flow limit, `0` - no limit. |
| `exist` | How many flows count against the limit: yours or, on a team plan, the whole team's. Always `0` on servers without paid plans. |
| `token` | Postback key for the address `https://domain.com/postbacks/{key}`. |
| `postback` | Ready postback address with your key. Append parameters to it. |

Error codes:

- `ban` - the account is blocked.

Other codes are described in [Errors](api.md#errors).

**Request example:**

```bash
curl "https://domain.com/api/tracker/status.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "user": 123,
        "create": true,
        "allow": true,
        "avail": 0,
        "exist": 12,
        "token": "666c93ba7cebe113",
        "postback": "https://domain.com/postbacks/666c93ba7cebe113"
    }
}
```

<a id="config"></a>
## Tracker settings

**User URL**: `https://domain.com/api/tracker/config.json?id={token}`

**Team URL**: `https://domain.com/api/tracker/config.json?id={token}&scope=gang`

Returns the tracker settings: site storage, domain notifications, goals and events. To change them, use [Change settings](#reconf). By default you get the settings of your account. With `scope=gang` the team lead gets the team settings, which have no goals or events. A system administrator with `scope=admin` passes exactly one of the `user` or `gang` parameters. More: [Workspaces and permissions](api.md#scope).

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The settings, see below. |

`data` names the owner of the settings: a user ID in `user` or a team ID in `gang`, and the other of the two is `0`. The rest are the settings themselves:

| Field | Description |
| --- | --- |
| `storage` | Site storage is set up and on. More: [Local sites storage](../docs/en/sites.md). |
| `domain` | Main domain of the storage. |
| `control` | Storage control URL: the server's IP or domain, with the protocol at the start and a slash at the end. |
| `key` | Storage control key. |
| `ips` | IP addresses for domain parking, for example when you work through a proxy or PrivateFlare. |
| `pf` | Parked domain sync with PrivateFlare is on. |
| `pfkey` | PrivateFlare API key. |
| `pfnodes` | Fetch the IP addresses of the parking nodes automatically. |
| `pfcache` | PrivateFlare caching mode: `0` - off, `1` - default, static files without a query only, `2` - advanced, with a query. |
| `pfimgcv` | Convert images to WEBP. |
| `pfminif` | Minify resources automatically. |
| `pfhttps` | Redirect to HTTPS automatically. |
| `domem` | Email you when a domain changes status. |
| `domeme` | Email you a list of expiring domains every night. |
| `domtg` | Message you in Telegram when a domain changes status. |
| `domtge` | Message you in Telegram about expiring domains. |
| `domtgk` | Token of the bot that sends the Telegram notifications. |
| `domtgc` | ID of the Telegram chat that gets the notifications. |
| `g1a`–`g5a` | Goal 1–5 is on. More: [Goal settings](../docs/en/goal.md). |
| `g1c`–`g5c` | Code of goal 1–5. The `goal` parameter of the [postback](#postback) takes it. |
| `g1n`–`g5n` | Name of goal 1–5. |
| `e1a`–`e5a` | Event 1–5 is on. More: [Event settings](../docs/en/event.md). |
| `e1c`–`e5c` | Code of event 1–5. |
| `e1n`–`e5n` | Name of event 1–5. |

The `pf*` fields are present only if the server lets users set up PrivateFlare themselves. Goal and event fields exist only in user settings. The `key`, `pfkey` and `domtgk` values come in full, not masked.

Error codes:

- `scope` - the workspace is not available to you. Also returned when `scope=admin` comes without exactly one of `user` and `gang`, or `scope=gang` comes with `user`.
- `not-found` - no user or team with this ID.
- `payment-required` - the tracker is not available to you. Happens on servers with paid plans.

Other codes are described in [Errors](api.md#errors).

**Request example:**

```bash
curl "https://domain.com/api/tracker/config.json?id={token}"
```

**Successful response example** (shortened: the response has all five goals and five events):

```json
{
    "status": "ok",
    "data": {
        "user": 123,
        "gang": 0,
        "storage": true,
        "domain": "storage.example.com",
        "control": "http://203.0.113.10/",
        "key": "123-abdce",
        "ips": "203.0.113.10",
        "pf": false,
        "pfkey": "",
        "pfnodes": false,
        "pfcache": 1,
        "pfimgcv": false,
        "pfminif": false,
        "pfhttps": false,
        "domem": true,
        "domeme": false,
        "domtg": false,
        "domtge": false,
        "domtgk": "",
        "domtgc": "",
        "g1a": true,
        "g1c": "reg",
        "g1n": "Registration",
        "g2a": false,
        "g2c": "dep",
        "g2n": "Deposit",
        "e1a": true,
        "e1c": "pageview",
        "e1n": "Page View",
        "e2a": false,
        "e2c": "scroll",
        "e2n": "Scroll"
    }
}
```

<a id="reconf"></a>
## Change settings

**User URL**: `https://domain.com/api/tracker/reconf.json?id={token}`

**Team URL**: `https://domain.com/api/tracker/reconf.json?id={token}&scope=gang`

**Method**: GET or POST.

Changes the tracker settings that [Tracker settings](#config) returns. Only the fields you pass change; the rest stay as they were. The `scope`, `user` and `gang` parameters work as in the `config` function. Send `key`, `pfkey` and `domtgk` in the POST body, not in the address.

Unknown fields are ignored, and so are goal and event fields for a team. A request that returns an error changes nothing.

Request parameters:

| Field | Description |
| --- | --- |
| `storage` | Site storage is on. A flag. |
| `domain` | Main domain of the storage. |
| `control` | Storage control URL. |
| `key` | Storage control key. Send it in the POST body. |
| `ips` | IP addresses for domain parking. |
| `pf` | Parked domain sync with PrivateFlare is on. A flag. |
| `pfkey` | PrivateFlare API key. Send it in the POST body. |
| `pfnodes` | Fetch the IP addresses of the parking nodes automatically. A flag. |
| `pfcache` | PrivateFlare caching mode, `0` to `2`. |
| `pfimgcv` | Convert images to WEBP. A flag. |
| `pfminif` | Minify resources automatically. A flag. |
| `pfhttps` | Redirect to HTTPS automatically. A flag. |
| `domem` | Email on a domain status change. A flag. |
| `domeme` | Nightly email with the expiring domains. A flag. |
| `domtg` | Telegram message on a domain status change. A flag. |
| `domtge` | Telegram message about expiring domains. A flag. |
| `domtgk` | Token of the Telegram bot that sends the notifications. Send it in the POST body. |
| `domtgc` | ID of the Telegram chat for the notifications. |
| `g1a`–`g5a` | Goal 1–5 is on. A flag. User settings only. |
| `g1c`–`g5c` | Code of goal 1–5. User settings only. |
| `g1n`–`g5n` | Name of goal 1–5. User settings only. |
| `e1a`–`e5a` | Event 1–5 is on. A flag. User settings only. |
| `e1c`–`e5c` | Code of event 1–5. User settings only. |
| `e1n`–`e5n` | Name of event 1–5. User settings only. |

All of them are optional, but pass at least one. The `pf*` parameters are accepted only if the server lets users set up PrivateFlare themselves.

Value rules:

- flags (`storage`, `pf`, `domem`, `g1a` and others) - `1` or `0`. Any other non-empty value switches the flag on, even `false`. In JSON, `false` switches it off;
- `domain` - a domain. The value is reduced to lowercase Latin letters, digits and the `-`, `_`, `.` characters: Cyrillic is transliterated and spaces become `-`;
- `control` - the storage control URL. An empty value clears it, and an invalid URL gives the `bad-control` error;
- `pfcache` - a number from `0` to `2`, otherwise the `bad-pfcache` error;
- goal and event codes (`g1c`, `e1c` and others) are reduced the same way as `domain`. Goal codes must be unique, switched-off goals included. Event codes must be unique among switched-on events. Otherwise you get the `duplicate-goal` or `duplicate-event` error. Empty goal codes are not compared, but two switched-on events with an empty code count as duplicates. A duplicate is checked only when the request changes one of the two slots.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | All the settings after the change, as `config` returns them. |
| `slots` | Numbers of the two slots with the same code, only with the `duplicate-goal` and `duplicate-event` errors. |

Error codes:

- `no-params` - no setting field passed.
- `bad-control` - invalid URL in the `control` field.
- `bad-pfcache` - the `pfcache` value is outside `0` to `2`.
- `duplicate-goal` - two goals have the same code, their numbers are in the `slots` field.
- `duplicate-event` - two events have the same code, their numbers are in the `slots` field.
- `scope` - the workspace is not available to you. Also returned when `scope=admin` comes without exactly one of `user` and `gang`, or `scope=gang` comes with `user`.
- `not-found` - no user or team with this ID.
- `payment-required` - the tracker is not available to you. Happens on servers with paid plans.

Other codes are described in [Errors](api.md#errors).

**Request example:**

```bash
curl "https://domain.com/api/tracker/reconf.json?id={token}" \
  -d "domem=1" -d "g1c=reg" -d "g1a=1"
```

**Successful response example** (shortened: `data` holds all the settings, as in the `config` response):

```json
{
    "status": "ok",
    "data": {
        "user": 123,
        "gang": 0,
        "storage": true,
        "domem": true,
        "g1a": true,
        "g1c": "reg"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "duplicate-goal",
    "slots": [1, 2]
}
```
