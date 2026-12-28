# Click API

Click API registers a visitor's click and tells the client file what to show. All flow links work through this interface, as does the client file, whether it is downloaded from a flow or placed in the [site storage](../docs/en/sites.md).

The ready-made client file calls these functions itself. This page is for you if you are writing your own client or connecting to the tracker in a non-standard way.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Register a click by flow code](#track-tds) | Register a click on a flow link and learn what to show the visitor |
| [Register a click by domain](#track-dom) | Register a visit to the home page of a parked domain |
| [Register a lead by pixel](#track-pxl) | Create or change a lead when the visitor opens a pixel |
| [Register an approved lead by pixel](#track-thx) | Create an approved lead when the visitor opens the `success` or `thanks` pixel |

<a id="rules"></a>
## Good to know

- The functions work without a token: the flow is identified by the request address.
- Data is accepted only in the body of a POST request in the `x-www-form-urlencoded` format. Parameters in the address and the JSON format are not supported.
- The response is always JSON with HTTP status 200, even in case of an error. Check the `status` field.
- The flow character code is the last part of the flow link and the `code` field in the [flows API](api-flows.md).

<a id="track-tds"></a>
## /track-tds/{flow} - Register a click by flow code

**Method**: POST

**URL**: `https://domain.com/track-tds/{flow}`

Registers a click in the flow with the character code `{flow}`. The tracker runs the visit through the filters, picks a way, records the click and returns an instruction: which address to show the visitor and which [method](#methods) to use.

The same address also accepts [second step](#second-step) visits and [events](#events).

<a id="track-tds-params"></a>
### Parameters

In the request body, pass the fields of the `$_SERVER` array received from the visitor, and add the visitor's cookies in the `cookie` field. We recommend sending all of the visitor's headers because the traffic filters use them. There is no need to send the fields that describe your own server, such as `SERVER_ADDR` and `SCRIPT_NAME`.

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `REMOTE_ADDR` | string | — | Visitor's IP address. |
| `HTTP_CF_CONNECTING_IPV6`, `HTTP_CF_CONNECTING_IP`, `HTTP_CLIENT_IP`, `HTTP_X_REAL_IP`, `HTTP_X_FORWARDED_FOR` | string | — | Visitor's IP address if your server is behind a proxy. A public address from these headers takes priority over `REMOTE_ADDR`. |
| `HTTP_USER_AGENT` | string | — | Visitor's User-Agent. The tracker uses it to detect the browser, operating system and device type. A visit without it is treated as a bot. |
| `HTTP_HOST` | string | — | Domain of the visit. |
| `HTTP_X_HOST`, `HTTP_X_FORWARDED_HOST` | string | — | Domain of the visit if your server is behind a proxy. Used instead of `HTTP_HOST`. |
| `QUERY_STRING` | string | — | The visitor's GET parameter string without the question mark, the parameters are described below. |
| `REQUEST_URI`, `HTTPS` | string | — | Address of the page the visitor opened. Needed to filter by words in the URL and for the path in the `{local}` macro. |
| `HTTP_ACCEPT_LANGUAGE` | string | — | Browser languages. Needed to filter by language. |
| `HTTP_REFERER`, `HTTP_VIA`, `HTTP_X_PURPOSE`, `HTTP_X_FB_HTTP_ENGINE` | string | — | Headers that help detect bots. |
| `cookie[<name>]` | string | — | Visitor's [cookies](#cookies). The tracker uses them to recognize a repeat visit and the way shown before. |

Inside `QUERY_STRING`, the tracker uses these parameters:

| Link parameter | Description |
| --- | --- |
| `utm_source` | **UTM Source** tag. |
| `utm_campaign` | **UTM Campaign** tag. |
| `utm_content` | **UTM Content** tag. |
| `utm_term` | **UTM Term** tag. |
| `utm_medium` | **UTM Medium** tag. |
| `subid` | **SubID** tag. |
| `customer` | **Customer** tag. |
| `data1`…`data5` or `d1`…`d5` | Custom data. |
| `fbclid`, `gclid`, `gbraid`, `wbraid`, `adclid`, `adsclid`, `rb_clickid`, `clid`, `ttclid`, `ttlid`, `twclid`, `msclkid`, `yclid`, `bbg`, `external_id`, `adid`, `unique_id`, `uid` | Ad network click ID. The first one found, in the order of this list, is saved. |
| `cpc` | Click price, up to 6 decimal places. |
| `cur` | Three-letter ISO code of the click price currency, `usd` by default. |
| `next` | Click ID to go to the [second step](#second-step). |
| `event`, `ev`, `ei`, `dup` | [Event](#events) parameters. |

<a id="track-tds-request"></a>
### Request

```bash
curl 'https://domain.com/track-tds/{flow}' \
  --data-urlencode 'REMOTE_ADDR=203.0.113.7' \
  --data-urlencode 'HTTP_HOST=site.example.com' \
  --data-urlencode 'HTTP_USER_AGENT=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36' \
  --data-urlencode 'HTTP_ACCEPT_LANGUAGE=en-US,en;q=0.9' \
  --data-urlencode 'QUERY_STRING=utm_source=facebook&utm_campaign=summer24&subid=s1' \
  --data-urlencode 'cookie[a1b2c3d4e5f6a7b8]=4217'
```

<a id="track-tds-response"></a>
### Response

```json
{
  "status": "ok",
  "uid": "a1b2c3d4e5f6a7b8",
  "way": 4217,
  "url": "https://offer.example.com/?click=9f3a7c1e5b2d4086&src=facebook",
  "method": "http302",
  "nocookie": false,
  "params": {
    "click": "9f3a7c1e5b2d4086",
    "flow": "a1b2c3d4e5f6a7b8",
    "way": 4217,
    "site": 0,
    "user": 15,
    "host": "site.example.com",
    "geo": "us",
    "query": "utm_source=facebook&utm_campaign=summer24&subid=s1",
    "next": "",
    "local": "",
    "direct": "",
    "adid": "",
    "data1": "",
    "data2": "",
    "data3": "",
    "data4": "",
    "data5": "",
    "subid": "s1",
    "customer": "",
    "utm_source": "facebook",
    "utm_campaign": "summer24",
    "utm_content": "",
    "utm_term": "",
    "utm_medium": "",
    "ed1": "",
    "ed2": "",
    "ed3": "",
    "ed4": "",
    "ed5": "",
    "esub": "y5d0c3a91e47b2f68a0d9e1c4b7a3f25z",
    "eutms": "y2b8e6f04a9d17c35e8b0a4d6c1f9e73z",
    "eutmc": "y7a1d9c52e08b4f36a5e2d8c0b9f4a61z",
    "eutmn": "",
    "eutmt": "",
    "eutmm": "",
    "eutmu": "",
    "hide1": "",
    "hide2": "",
    "hide3": "",
    "hide4": "",
    "hide5": "",
    "hide6": ""
  }
}
```

| Field | Description |
| --- | --- |
| `uid` | Flow character code. |
| `way` | Numeric ID of the selected way, `0` for the trafficback. If way rotation is on, a repeat visit returns a comma-separated string with the IDs of all the ways shown so far, the current one last. |
| `method` | [Display method](#methods) of the content. |
| `url` | Address to redirect to or to load the content from. The macros in it are already replaced. |
| `nocookie` | `true` if cookies should not be set. Depends on the "Additional headers and cookie" setting of the flow. |
| `params` | Object with the [macros](#macros) to replace in the content. |

If a visit does not pass the filters, the function returns the same successful response, but with `0` in the `way` field and the trafficback address. The "Storing clicks" setting of the flow determines whether such a click is recorded. The visitor goes to the trafficback in these cases:

- The visit fails a check turned on in the [filtering settings](../docs/en/filter.md) of the flow: bots, country, browser language, blacklists or ad network click ID.
- The filter campaign attached to the flow rejects the visit.
- None of the enabled ways matches the visitor because of its settings or cap.

<a id="track-tds-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-id` | No flow character code is specified. |
| `bad-id` | The flow character code is invalid. |
| `bad-flow` | No flow with this code was found. |
| `no-ways` | The flow has no ways. |
| `no-data` | The request body is empty or is not form-encoded. |
| `db` | A system error occurred while working with the database. |

<a id="track-dom"></a>
## /track-dom/{domain} - Register a click by domain

**Method**: POST

**URL**: `https://domain.com/track-dom/{domain}`

Registers a click in the flow that the [domain](../docs/en/domain.md#glue) `{domain}` is linked to. Use it when the visitor opens the home page of a parked domain and the address contains no flow character code. Specify the domain exactly as it appears in the list of parked domains.

The function also returns the domain's [confirmation files](api-domains.md#confirm). If `REQUEST_URI` names a file at the domain root, for example `/name.txt`, no click is recorded, and the response contains the contents of the file.

<a id="track-dom-params"></a>
### Parameters

The function accepts the same fields as [Register a click by flow code](#track-tds-params). Only the page address field has a different purpose:

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `REQUEST_URI` | string | — | Page address: `/` to register a click, or a file name at the domain root to get a confirmation file. |

<a id="track-dom-request"></a>
### Request

Confirmation file

```bash
curl 'https://domain.com/track-dom/{domain}' \
  --data-urlencode 'REQUEST_URI=/google1234567890.html'
```

<a id="track-dom-response"></a>
### Response

For a click, the response is the same as for [Register a click by flow code](#track-tds-response). A request for a confirmation file returns its contents:

```json
{
  "status": "ok",
  "method": "raw",
  "data": "google-site-verification: google1234567890.html",
  "type": "text/html"
}
```

If the domain has no such file, the response is an instruction to show a 404 error:

File not found

```json
{
  "status": "ok",
  "method": "error",
  "url": 404
}
```

| Field | Description |
| --- | --- |
| `method` | Display method: `raw` - output the file contents, `error` - show an error page. |
| `data` | File contents. |
| `type` | Content type for the `Content-type` header, determined by the file extension. |
| `url` | HTTP error code. |

<a id="track-dom-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-domain` | No domain is specified. |
| `bad-path` | The page address in the `REQUEST_URI` field is invalid: the file must be at the domain root. |
| `bad-id` | The domain is not found or is not linked to a flow. |
| `bad-flow` | The flow the domain is linked to is not found. |
| `no-ways` | The flow has no ways. |
| `no-data` | The request body is empty or is not form-encoded. |
| `db` | A system error occurred while working with the database. |

<a id="track-pxl"></a>
## /track-pxl/{flow} - Register a lead by pixel

**Method**: POST

**URL**: `https://domain.com/track-pxl/{flow}`

Creates or changes a lead for the click saved in the visitor's cookies. [Tracking via pixels](../docs/en/pixel.md) is based on this function: the client file calls it when the visitor opens the address `/{flow}/pixel.gif`, `/{flow}/pixel.png` or `/{flow}/pixel.json`. The pixel must be turned on in the flow settings.

<a id="track-pxl-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `cookie[<name>]` | string | yes | Visitor's cookies. The click ID is taken from the [cookie](#cookies) named `x{flow}`. |
| `get` | string | — | The pixel's GET parameter string, for example: `status=approve&goal=dep` |

In the `get` field, you can pass these [postback](api-tracker.md#postback) parameters: `uid`, `status`, `goal`, `price`, `currency`, `convert`, `name`, `phone`, `email`, `comment`, `meta`, `utm_source`, `utm_campaign`, `utm_content`, `utm_term`, `utm_medium`, `subid`, `customer`, `way`, `site`, `ip`, `geo`, `ua`, `stn`, `sth`, `sta`, `stc`, `stt`, `adid`, `data1` and `data2`.

<a id="track-pxl-request"></a>
### Request

```bash
curl 'https://domain.com/track-pxl/{flow}' \
  --data-urlencode 'cookie[xa1b2c3d4e5f6a7b8]=9f3a7c1e5b2d4086' \
  --data-urlencode 'get=status=approve&goal=dep'
```

<a id="track-pxl-response"></a>
### Response

```json
{
  "status": "ok",
  "id": 1972,
  "create": true,
  "stage": "approve"
}
```

| Field | Description |
| --- | --- |
| `id` | Numeric lead ID. |
| `create` | `true` if a new lead was created, `false` if an existing one was changed. |
| `stage` | [Lead status](api.md#statuses). |

For the image and JSON, the client file sets the HTTP status based on this response: 200 on success, 404 for the `no-id`, `bad-id` and `disabled` errors, 418 for the other errors.

<a id="track-pxl-errors"></a>
### Errors

Besides the errors listed here, the function can return the errors of the [postback](api-tracker.md#postback).

| Code | What happened | What to do |
|---|---|---|
| `no-id` | No flow character code is specified. |  |
| `bad-id` | The flow character code is invalid. |  |
| `disabled` | The flow is not found, or its pixel is turned off. | Turn on tracking via pixels in the flow settings. |
| `no-click` | The visitor's cookies contain no click ID. |  |
| `bad-click` | No click with this ID was found. |  |
| `no-changes` | No changes were needed, the lead is already in the required state. |  |

<a id="track-thx"></a>
## /track-thx/{flow} - Register an approved lead by pixel

**Method**: POST

**URL**: `https://domain.com/track-thx/{flow}`

Works like [Register a lead by pixel](#track-pxl) and takes the same parameters, but by default creates a lead in the `approve` status. The client file calls it for the addresses `/{flow}/success.gif` and `/{flow}/thanks.gif`, and for their `png` and `json` variants.

<a id="track-thx-response"></a>
### Response

The response and errors are the same as for [Register a lead by pixel](#track-pxl-response).

<a id="second-step"></a>
## Second step

The second step is used for the "prelanding - landing" pair: the visitor goes on to the landing page without a new click being created. To open the second step, send an ordinary request [by flow code](#track-tds) or [by domain](#track-dom) and pass the `next` parameter with the click ID in `QUERY_STRING`. The `{next}` and `{local}` [macros](#macros) contain a ready-made link with this parameter.

The tracker runs the visit through the filters again, marks the move to the second step on the click and returns the address and method from the second step settings. The response is the same as on the first step, but without the `way` field. If the click is not found or belongs to another flow, the visitor goes to the trafficback.

<a id="events"></a>
## Events

An event is a small mark on a click, for example a page view or a scroll. For how to turn events on and where to see their statistics, see [Events](../docs/en/event.md). To record an event, send a request [by flow code](#track-tds) or [by domain](#track-dom) and pass these parameters in `QUERY_STRING`:

| Link parameter | Description |
| --- | --- |
| `event` | Click ID, a required parameter. |
| `ev` | Character code of the event. |
| `ei` | Numeric ID of the event, can be passed instead of `ev`. |
| `dup` | Allow the same event to be recorded again for this click. Pass `1`. |

> [!WARNING]
> **Important!** Always pass `event` together with `ev` or `ei`. Without them the request is treated as an ordinary visit, and the tracker records a new click. With the ID of a click that is not stored (it starts with `x`), or with `bot`, the request returns the `bad-click` error and does nothing else.

Example of the `QUERY_STRING` field:

```
event=9f3a7c1e5b2d4086&ev=pageview
```

On success, the response is an instruction to show a pixel. Inside `params`, `id` is the number of the recorded event and `type` is its numeric event ID:

```json
{
    "status": "ok",
    "method": "gif",
    "params": {
        "id": 5821,
        "type": 1
    }
}
```

Event error codes:

| Code | Description |
| --- | --- |
| `bad-click` | No click with this ID was found. |
| `bad-flow` | The click belongs to another flow. |
| `bad-event` | No event with this ID was found, or it is turned off. |
| `duplicate` | This event has already been recorded for this click. |
| `db` | A system error occurred while working with the database. |

<a id="methods"></a>
## Display methods

The `method` field defines how to show the visitor the content at `url`. Read more in [Processing methods](../docs/en/method.md).

| Value | Description |
| --- | --- |
| `http302` | Redirect to the link with HTTP status 302. |
| `http301` | Redirect to the link with HTTP status 301. The browser remembers the redirect. |
| `redirect` | Redirect through a separate page with an HTML tag. |
| `jsgo` | Redirect through an empty page with a script. |
| `iframe` | Show the link in a full-screen IFrame. |
| `proxy` | Load the content at the link and show it, with the macros replaced and the `base` tag added for resource paths. |
| `curl` | Load the content at the link and show it, with the macros replaced. Resource paths are not changed. |
| `local` | Show a local PHP or HTML file. Its relative path is in `url`. |
| `site` | Show a site from the storage. |
| `error` | Show an error page. The HTTP error code is in `url`. If it is not there, the code is chosen based on the visitor's IP address. |
| `blank` | Show an empty page with HTTP status 200. |
| `gif` | Show a transparent 1×1 image. Comes in response to an [event](#events). |
| `raw` | Output the `data` field with the type from the `type` field. Comes in response to a [confirmation file](#track-dom) request. |

<a id="macros"></a>
## Macros

The `params` object contains the macro values. The tracker replaces the macros in `url` itself, but the client must replace them in the page content: this applies to the `proxy`, `curl`, `local` and `site` methods.

| Macro | Description |
| --- | --- |
| `{click}` | Click ID. Starts with `x` if click storing is off, and equals `bot` for the trafficback. |
| `{flow}` | Flow character code. |
| `{way}` | Numeric way ID, `0` for the trafficback. |
| `{site}` | Numeric site ID, `0` if no site is used. |
| `{user}` | ID of the flow owner. |
| `{geo}` | Two-letter ISO code of the click country in lowercase, or `false` if the country is not determined. |
| `{host}` | Domain of the visit. |
| `{query}` | The visitor's GET parameter string. |
| `{next}` | Full link to the [second step](#second-step) with the domain and flow. Filled in if the way has a second step set up. |
| `{local}` | Link to the [second step](#second-step) without the domain: the path from the `REQUEST_URI` field of the request and the parameter string, e.g. `/promo/go.php?next=...`. Without `REQUEST_URI`, and also inside `url` and `{direct}`, just `?next=...`. It goes into a page on its own, with nothing in front. |
| `{direct}` | Direct second step link that does not go through the tracker. |
| `{adid}` | Ad network click ID. |
| `{data1}`…`{data5}` | Custom data. |
| `{subid}` | SubID tag. |
| `{customer}` | Customer tag. |
| `{utm_source}` | UTM Source tag. |
| `{utm_campaign}` | UTM Campaign tag. |
| `{utm_content}` | UTM Content tag. |
| `{utm_term}` | UTM Term tag. |
| `{utm_medium}` | UTM Medium tag. |
| `{esub}` | Encrypted SubID tag. |
| `{eutms}` | Encrypted UTM Source tag. |
| `{eutmc}` | Encrypted UTM Campaign tag. |
| `{eutmn}` | Encrypted UTM Content tag. |
| `{eutmt}` | Encrypted UTM Term tag. |
| `{eutmm}` | Encrypted UTM Medium tag. |
| `{eutmu}` | Encrypted Customer tag. |
| `{ed1}`…`{ed5}` | Encrypted custom data. |
| `{hide1}`…`{hide6}` | Hidden data of the way or, if it is not filled in, of the flow. |

You can show part of the text depending on whether a macro is filled in. Text between `{if-subid}` and `{/if-subid}` stays only if the SubID tag is filled in, and text between `{not-subid}` and `{/not-subid}` only if it is empty. All other macros work the same way. An example for a link:

```url
https://offer.example.com/?click={click}{if-subid}&sub={subid}{/if-subid}
```

<a id="cookies"></a>
## Cookies

After a successful response, the client must save two cookies for the visitor, unless the `nocookie` field is `true`. Here `{flow}` is the flow character code from the `uid` field.

| Cookie name | Value | Lifetime |
| --- | --- | --- |
| `{flow}` | The `way` field of the response. Not saved for the trafficback. | 1 day |
| `x{flow}` | The `{click}` macro: click ID. | 30 days |

Save the cookies for the domain of the visit with the `SameSite=None; Secure` attributes. On the next visit, send them back to the tracker in the `cookie` field:

- The first cookie brings the visitor back to the same way or, if rotation is on, shows them a new one.
- The second cookie lets the [pixel](#track-pxl) find the visitor's click.
- A click from a visitor who has either of these cookies is not counted as unique.
