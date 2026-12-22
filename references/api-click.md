# Click API

Click API is the low-level tracker interface that registers a click and tells the client file what to show to the visitor. Every flow link works through it. The client file, downloaded from a flow or already kept in your [site storage](../docs/en/sites.md), collects the visitor's request data and sends it to the tracker. The tracker applies the filters and the TDS logic, records the click and answers with a JSON instruction: where to get the content and which [method](../docs/en/method.md) to show it with.

These functions live outside `/api` and need no token. The client file calls them on its own; this page is for those who write their own client or connect to the tracker in a non-standard way. The common rules of the [API interface](api.md) do not apply here: a request is a `POST` with a form-encoded body, and every response, errors included, comes with HTTP status 200 and a JSON body. Check the `status` field for the result.

<a id="track-tds"></a>
## Register a click by flow code

**URL**: `https://domain.com/track-tds/{flow}`

**Method**: POST (`application/x-www-form-urlencoded`)

Registers a click by the flow code `{flow}`: the `code` field in the [flows API](api-flows.md) and the last part of the flow link. The request carries the visitor's request data. The tracker picks a flow way, or the trafficback if the visit is filtered out, records the click and returns the display instruction.

The tracker reads only the POST body: it ignores the query string of the address itself and treats a body that is not form-encoded, such as JSON, as empty. The body carries the visitor's request variables, each as a separate field under its usual name: `REMOTE_ADDR`, `HTTP_USER_AGENT`, `QUERY_STRING` and so on. The `cookie` field is added to them. The client file sends all variables except those that describe its own server (`SERVER_ADDR`, `SERVER_NAME`, `SCRIPT_NAME` and the like). Your client should do the same, because the filters read other headers too.

Body fields the tracker reads:

| Field | Description |
| --- | --- |
| `cookie` | The visitor's cookies as an array: `cookie[name]=value`. The cookie named after the flow code holds the way shown before, the `x{flow}` cookie holds the previous click, see [Cookies](#cookies). If the visitor has either of them, the click is not counted as unique. |
| `QUERY_STRING` | The GET parameters of the visitor's request, without `?`. The tracker takes labels, IDs and control parameters from it, see below. |
| `HTTP_USER_AGENT` | The visitor's User-Agent, used to detect the browser, OS and device type. A request without it, or from a known bot, counts as a bot. |
| `HTTP_HOST` | The domain where the click happened, the `{host}` macro. If `HTTP_X_HOST` or `HTTP_X_FORWARDED_HOST` is present, the domain comes from it; `HTTP_X_HOST` is checked first. |
| `REMOTE_ADDR` and IP headers | The visitor's IP is the first public address among `HTTP_CF_CONNECTING_IPV6`, `HTTP_CF_CONNECTING_IP`, `HTTP_CLIENT_IP`, `HTTP_X_REAL_IP` and `HTTP_X_FORWARDED_FOR`. From the list in `HTTP_X_FORWARDED_FOR`, the first public address is taken too. Private addresses in the headers are skipped; if there is no public one, `REMOTE_ADDR` is used. |
| `HTTP_REFERER` | The referrer. If it contains `toloka`, `adheart`, `yandex-team.ru`, `modadvert`, `syndication.exoclick` or `admin.exoclick`, the request counts as a bot. |
| `HTTP_X_PURPOSE`, `HTTP_X_FB_HTTP_ENGINE`, `HTTP_VIA` | Signs of preview and translation robots. The request counts as a bot if they hold `preview`, `liger` or `translate.google.com` respectively. |
| `HTTP_ACCEPT_LANGUAGE` | Browser languages. The language filter compares them with the allowed countries; without this header the check fails. |
| `REQUEST_URI`, `HTTPS` | The address of the visited page. The tracker checks it for the URL words a way can require or forbid. |

Parameters in `QUERY_STRING` (`?param=value`):

| Parameter | Description |
| --- | --- |
| `next` | The click code from the first step. With it, the request is handled as the [second step](#second-step). |
| `event`, `ev`, `ei`, `dup` | With these, the request registers an [event](#events) instead of a click. |
| `utm_source` | UTM Source label. |
| `utm_campaign` | UTM Campaign label. |
| `utm_content` | UTM Content label. |
| `utm_term` | UTM Term label. |
| `utm_medium` | UTM Medium label. |
| `subid` | Sub ID label. |
| `customer` | Customer label. The name `utm_user` is accepted too; if both are given, `utm_user` wins. |
| `data1`..`data5` | Custom data fields. The names `d1`..`d5` are accepted too; if both are given, `dataN` wins. |
| `fbclid`, `gclid`, `gbraid`, `wbraid`, `adclid`, `adsclid`, `rb_clickid`, `clid`, `ttclid`, `ttlid`, `twclid`, `msclkid`, `yclid`, `bbg`, `external_id`, `adid`, `unique_id`, `uid` | Ad network click ID. The tracker saves the first of these parameters present, in the order of this list, as `adid`. |
| `cpc` | Click price. |
| `cur` | Currency of the click price. Default: `usd`. |

Any other parameter stays in the `{query}` macro and is passed on to the address of a site from the storage.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `uid` | Flow code. |
| `way` | Numeric ID of the chosen way, `0` for the trafficback. If the rotor is on and the cookie already holds ways shown before, this is a comma-separated string of their IDs, the new one last. A successful second-step response has no such field. |
| `method` | How to show the content, see [Display methods](#methods). |
| `url` | Address to redirect to or load the content from, macros already replaced. Empty if the way has no address; `method` is then `error`, unless the way's method is `blank`. |
| `nocookie` | `true` means the client sets no cookies. Taken from the flow setting "Additional headers and cookie". |
| `params` | Object with the macros for the address and the content, see [Macros](#macros). |

Error codes, in the order they are checked:

- `no-id` - no flow code in the address.
- `bad-id` - the code does not decode into a flow number.
- `bad-flow` - no flow with this code.
- `no-ways` - the flow has no ways at all.
- `no-data` - the POST body is empty or not form-encoded.
- `db` - the click could not be recorded.

A visit that fails the flow filters is not an error. The response looks as usual: `way` is `0`, and `method` and `url` come from the flow's trafficback, a site from the storage or a link. If there is neither, `method` is `error`. The tracker records such a click too. A visit goes to the trafficback if:

- it is a bot;
- its IP or User-Agent is in the blacklists;
- its country is not allowed, or the browser language does not match it;
- the flow filter blocks it;
- the flow requires an ad network click ID and there is none;
- no way suits the visitor: all ways are off, or none fits by country, device, time or limit.

See [Traffic filtering](../docs/en/filter.md) and [Working with flows](../docs/en/flows.md) for details.

**Request example:**

```bash
curl -X POST "https://domain.com/track-tds/a1b2c3d4e5f6a7b8" \
  --data-urlencode "REMOTE_ADDR=203.0.113.7" \
  --data-urlencode "HTTP_HOST=site.example.com" \
  --data-urlencode "HTTP_USER_AGENT=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36" \
  --data-urlencode "HTTP_ACCEPT_LANGUAGE=en-US,en;q=0.9" \
  --data-urlencode "QUERY_STRING=utm_source=facebook&utm_campaign=summer24&subid=s1" \
  --data-urlencode "cookie[a1b2c3d4e5f6a7b8]=4217"
```

**Successful response example** for a way with the address `https://offer.example.com/?click={click}&src={utm_source}`:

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

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-flow"
}
```

<a id="track-dom"></a>
## Register a click by domain

**URL**: `https://domain.com/track-dom/{domain}`

**Method**: POST (`application/x-www-form-urlencoded`)

Works like `track-tds`, but takes the domain `{domain}` instead of the flow code and uses the flow this domain is linked to, see [Domain parking](../docs/en/domain.md) and [Link Domain to Flow](api-domains.md#glue). The domain must match the name in the list of parked domains; case does not matter. A name with `www.` or a port is a different name. The client of a parked domain calls this function when the visit address has no flow code.

The body, the `QUERY_STRING` parameters, the response, the second step and the events are the same as for `track-tds`. Only the errors differ: an unknown domain, or one not linked to a flow, gives `bad-id`, and there are two more codes:

- `no-domain` - no domain in the address.
- `bad-path` - the path in `REQUEST_URI` is not allowed, see below.

**Confirmation files.** If `REQUEST_URI` holds a one-segment path, that is, a file name at the domain root (`/name.txt`), the tracker records no click. Instead it returns the domain's [confirmation file](api-domains.md#confirm) with this name.

The response comes with the `raw` method: the content is in `data`, its type in `type`:

- `text/html` for `htm` and `html`;
- `text/javascript` for `js`;
- `application/json` for `json`;
- `text/css` for `css`;
- `text/plain` for everything else.

If the domain has no such file, the response is `{"status": "ok", "method": "error", "url": 404}`. A path of two or more segments, or with a trailing slash, gives `bad-path`. A path of a single `/`, with or without a query string, is a normal click.

**Request example:**

```bash
curl -X POST "https://domain.com/track-dom/site.example.com" \
  --data-urlencode "REMOTE_ADDR=203.0.113.7" \
  --data-urlencode "HTTP_HOST=site.example.com" \
  --data-urlencode "HTTP_USER_AGENT=Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0 Safari/537.36" \
  --data-urlencode "REQUEST_URI=/google1234567890.html"
```

**Successful response example** for a file request (the response to a click is the same as for `track-tds`):

```json
{
    "status": "ok",
    "method": "raw",
    "data": "google-site-verification: google1234567890.html",
    "type": "text/html"
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-path"
}
```

<a id="second-step"></a>
## Second step

If `QUERY_STRING` of a request to `track-tds` or `track-dom` has the `next` parameter with a click code, this is not a new click but the second step of the "pre-landing → landing" scheme. The click code is the value of the `click` macro from the first-step response. The `{next}` and `{local}` macros give a ready link with it, see [Macros](#macros). How to set up the ways is described in [Working with flows](../docs/en/flows.md).

1. The tracker applies the flow filters again.
2. It finds the click by the code in `next` and checks that the click belongs to this flow.
3. It takes the second-step settings from the click's way: the address or the site, and the method.
4. It marks the second-step transition and the site shown in the click.
5. It returns the second-step method and address.

The response has the same fields as on the first step, except `way`, and `params` has no `user`. If the code does not decode, the click is not found, belongs to another flow or its way is deleted, you get the flow's trafficback, not an error code. The `db` error means the click could not be updated. A click that is not stored (see the `click` macro) has no record in the tracker, but its code holds the way, so the second step works for it too.

<a id="events"></a>
## Events

An event is a small mark on a click, such as a page view or a scroll, see [Events](../docs/en/event.md). Send it as a request to `track-tds` or `track-dom` with these parameters in `QUERY_STRING`:

| Parameter | Description |
| --- | --- |
| `event`* | Code of the click the event belongs to: the value of the `click` macro. |
| `ev`* | Character code of the event. Required if `ei` is not given. |
| `ei`* | Numeric ID of the event. Required if `ev` is not given. |
| `dup` | Any non-empty value allows one more event of the same type for this click. |

Events are handled before the filters. If `event` is missing, neither `ev` nor `ei` is given, or `event` is not a click code, the request counts as an ordinary visit and the tracker records a new click.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `method` | Always `gif`: the client shows a 1×1 image. |
| `params` | Object: `id` is the number of the recorded event, `type` is its type. |

Error codes:

- `bad-click` - no click with this code.
- `bad-flow` - the click belongs to another flow.
- `bad-event` - the event is not given, not enabled or unknown.
- `duplicate` - the click already has an event of this type and `dup` is not set.
- `db` - the event could not be recorded.

**Request example** (the `QUERY_STRING` field of the body):

```
event=9f3a7c1e5b2d4086&ev=pageview
```

**Successful response example:**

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

**Error response example:**

```json
{
    "status": "error",
    "error": "duplicate"
}
```

<a id="methods"></a>
## Display methods

The `method` field tells the client file how to show the content at `url`. Each method is described in detail in [Traffic processing methods](../docs/en/method.md).

| Value | Name | Description |
| --- | --- | --- |
| `http302` | 302 redirect | Ordinary temporary redirect with the `302 Found` header. |
| `http301` | 301 redirect | Permanent redirect with the `301 Moved Permanently` header. Browsers cache it. |
| `redirect` | Meta redirect | A page with a loading bar that redirects the visitor with an HTML tag after one second. |
| `jsgo` | JS redirect | An empty page that redirects the visitor with `location.replace()` 500 ms after loading. |
| `iframe` | IFrame | Full-screen iframe with the target site. |
| `proxy` | Curl with rebase | The client loads the content itself, replaces the macros in it and adds the `base` tag to the HTML so that resource paths keep working. |
| `curl` | Curl without rebase | The same, but paths are left as they are, so all resource paths must be absolute. |
| `local` | Local file | `url` is a relative path to a PHP or HTML file on the server with the client file. The file is run, and its output is shown with the macros replaced. |
| `site` | Site from storage | Shows `index.html` or `index.php` of the site from the storage, with the macros replaced and the `base` tag added. If the site is not on the server with the client file, the content is loaded as in `proxy`. |
| `error` | Error page | HTTP error page with the code from `url`. If `url` is empty or the client does not know the code, the code is chosen by the visitor's IP. |
| `blank` | Blank page | Empty `200 OK` response with no content. |
| `gif` | Pixel | A 1×1 GIF image. Only in the response to an [event](#events). |
| `raw` | Raw data | The response body comes from the `data` field, the content type from the `type` field. Only in the `track-dom` response to a file request. |

<a id="macros"></a>
## Macros

The `params` field holds the values the client puts in place of the macros when it loads or runs the content itself: with the `proxy`, `curl`, `local` and `site` methods. In `url` the tracker has already replaced the macros. The full list of macros with explanations is in [Macros in the link](../docs/en/flows.md#macros).

| Macro | Value |
| --- | --- |
| `{click}` | Click code. If the click is not stored (the flow setting "Storing clicks"), this is the way code starting with `x`, or `bot` for a trafficback that is not stored. |
| `{flow}` | Flow code. |
| `{way}` | Numeric ID of the way, `0` for the trafficback. |
| `{site}` | Numeric ID of the way's site, `0` if there is none. |
| `{user}` | ID of the flow owner. Not present in the second-step response. |
| `{geo}` | ISO country code of the click, lower case; `false` if the country is not determined. |
| `{host}` | Domain where the click happened. |
| `{query}` | GET parameter string of the visitor's request. |
| `{next}` | Full second-step link, with the domain and the flow code. Filled only if the way has second-step settings. |
| `{local}` | Relative second-step link, the query string only. Filled only if the way has second-step settings. |
| `{direct}` | Direct second-step link, bypassing the tracker redirect. Filled only if the way has second-step settings. |
| `{adid}` | Ad network click ID, see the parameters above. |
| `{data1}`..`{data5}` | Custom data fields. |
| `{subid}` | SubID label. |
| `{customer}` | Customer label. |
| `{utm_source}` | UTM Source label. |
| `{utm_campaign}` | UTM Campaign label. |
| `{utm_content}` | UTM Content label. |
| `{utm_term}` | UTM Term label. |
| `{utm_medium}` | UTM Medium label. |
| `{esub}` | Encrypted SubID label. |
| `{eutms}` | Encrypted UTM Source label. |
| `{eutmc}` | Encrypted UTM Campaign label. |
| `{eutmn}` | Encrypted UTM Content label. |
| `{eutmt}` | Encrypted UTM Term label. |
| `{eutmm}` | Encrypted UTM Medium label. |
| `{eutmu}` | Encrypted Customer label. |
| `{ed1}`..`{ed5}` | Encrypted custom data fields. |
| `{hide1}`..`{hide6}` | Hidden data fields of the way, or of the flow if the way has none. |

An empty macro is replaced with an empty string. Text between `{if-name}` and `{/if-name}` stays only if the `name` macro is not empty, and text between `{not-name}` and `{/not-name}` only if it is empty. For example: `{if-subid}&sub={subid}{/if-subid}`. This works both in `url` and in the content.

<a id="cookies"></a>
## Cookies

After a successful response the client file sets two cookies on the visit domain, unless `nocookie` is `true`:

| Cookie name | Value | Lifetime |
| --- | --- | --- |
| `{flow}` | The `way` field of the response: the way ID, or the IDs of the ways shown by the rotor. Not set if `way` is empty, that is, for the trafficback. | 86 400 s (1 day) |
| `x{flow}` | The `click` macro, that is, the click code. | 2 592 000 s (30 days) |

Here `{flow}` is the flow code. The domain is taken from `HTTP_X_HOST`, `HTTP_X_FORWARDED_HOST` or `HTTP_HOST`, in this order. Both cookies are set with `SameSite=None; Secure`.

On the next visit the client sends them back in the `cookie` field:

- The rotor reads the first one to show a new way each time. Without the rotor, the visitor gets the same way while the cookie lives.
- The second one marks a returning visitor, whose click is not unique. The pixel functions read it too.

<a id="track-pxl"></a>
## Register a lead by pixel

**URL**: `https://domain.com/track-pxl/{flow}` and `https://domain.com/track-thx/{flow}`

**Method**: POST (`application/x-www-form-urlencoded`)

These functions serve the pixels from [Tracking via pixels](../docs/en/pixel.md). For requests to `/{flow}/pixel.gif`, `/{flow}/success.json` and the like, the client file calls one of them and then shows an image or JSON. The path `pixel` calls `track-pxl`, the paths `success` and `thanks` call `track-thx`. The extension `.gif`, `.png` or `.json` sets the response format; without one you get a GIF. `track-pxl` registers a lead for the visitor's click, and `track-thx` does the same with the `approve` status. The pixel must be enabled in the flow settings.

The body has two fields:

| Field | Description |
| --- | --- |
| `cookie` | The visitor's cookies. The tracker takes the click code from the `x{flow}` cookie. |
| `get` | Query string of the pixel request, for example `status=approve&goal=dep`. |

From `get` the tracker takes the [postback](api-tracker.md#postback) parameters: `uid`, `status`, `goal`, `price`, `currency`, `convert`, `name`, `phone`, `email`, `comment`, `meta`, `utm_source`, `utm_campaign`, `utm_content`, `utm_term`, `utm_medium`, `subid`, `customer`, `way`, `site`, `ip`, `geo`, `ua`, `stn`, `sth`, `sta`, `stc`, `stt`, `adid`, `data1` and `data2`.

The function returns the same response as the postback function: `status` is `ok` or `error`. Errors of the pixel itself:

- `no-id` - no flow code in the address.
- `bad-id` - the code does not decode into a flow number.
- `disabled` - the pixel is not enabled in the flow, or there is no such flow.
- `no-click` - no click code in the cookies.
- `bad-click` - the click code is wrong.

Any other error comes from the postback. The client file turns the response into the HTTP status of the image: 200 on success, 404 for `no-id`, `bad-id` and `disabled`, 418 for other errors.

**Request example:**

```bash
curl -X POST "https://domain.com/track-pxl/a1b2c3d4e5f6a7b8" \
  --data-urlencode "cookie[xa1b2c3d4e5f6a7b8]=9f3a7c1e5b2d4086" \
  --data-urlencode "get=status=approve&goal=dep"
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-click"
}
```
