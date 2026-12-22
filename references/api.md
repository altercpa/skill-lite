# API interface

The filter and tracker API lets your code check visits, manage traffic and get statistics. It also manages filter campaigns, blacklists, flows and ways, domains, the site storage, expense import, the team and the profile. This page covers the rules shared by all functions: the token, addresses, the request and response format, errors and permissions; the functions themselves are described on [separate pages](#pages).

<a id="notation"></a>
## Notation

Values you substitute are shown in curly brackets:

- `{token}` - your token from your profile, for example `123-abdce`.
- `{key}` - your postback key, for example `666c93ba7cebe113`. It is not the API key and is the same for all your flows. The "Postbacks" button on the Flows page and the [Account status](api-tracker.md#status) function show it.
- `{flow}` - the flow character code from the flow list, for example `ef1c`.
- `{click}` - the click ID from the tracker, for example `ca1337`.

> [!WARNING]
> **Important!** Do not type the curly brackets: put only the values themselves into links and data.

<a id="token"></a>
## Token

Your token is shown on your profile page. It is your user ID and your API key joined by a hyphen, for example `123-abdce`. Pass the token with every API request in one of two ways:

- in the request URL, in the `id` parameter: `?id={token}`;
- in the body of a POST request, in the `authid` field.

If the request body is JSON, put the token in the URL: it is not read from a JSON body.

Only the functions whose pages say so work without a token, for example issuing a token by email and password and recovering a password in the [Profile API](api-profile.md#functions).

> [!WARNING]
> Anyone with the token can work with all the data of your account on your behalf. Do not publish it and do not put it into the code of pages your visitors can see.

<a id="sign"></a>
### Request signature

Instead of the API key, the token can carry a request signature: `{user}-{sign}`. Here `{user}` is your user ID and `{sign}` is the HMAC-SHA1 of the POST body as a `form-urlencoded` string, signed with your API key. For a request without a body, the signature is calculated from an empty string. A PHP example:

```php
// $user is your user number, $key is your API key
$body = http_build_query( [ 'show' => 1, 'page' => 1 ] );
$sign = hash_hmac( 'sha1', $body, $key );
$curl = curl_init( 'https://domain.com/api/flows/list.json?id=' . $user . '-' . $sign );
curl_setopt( $curl, CURLOPT_POST, true );
curl_setopt( $curl, CURLOPT_POSTFIELDS, $body );
curl_setopt( $curl, CURLOPT_RETURNTRANSFER, true );
$result = curl_exec( $curl );
curl_close( $curl );
```

Pass a signed token in the address, in the `id` parameter: an `authid` field would itself be part of the signed body. The server does not check the signature against the body as it arrived. It encodes the received POST parameters again, the way PHP's `http_build_query` does, and signs that string. So build the body the same way:

- Latin letters, digits, `-`, `_` and `.` stay as they are;
- a space is `+`, everything else is `%XX` with upper-case letters, brackets included: `data%5B0%5D=1`;
- with a JSON body, sign the same parameters in this form: `true` is `1`, `false` and `null` are empty values.

A value with a quote (`'` or `"`) or a backslash fails the signature check: send such a request with the API key.

<a id="urls"></a>
## Request URLs

API functions are called at this address:

```
https://domain.com/api/{app}/{function}.json?id={token}
```

| Part of the address | Meaning |
| --- | --- |
| `https://domain.com/api` | the API address of your server |
| `{app}` | the API section: `filter`, `blacklist`, `tracker`, `flows`, `domains`, `sites`, `adv`, `logs` or `profile`; the `gangs` section holds [team management](api-team.md) and the team variants of the tracker functions; add-on modules use `fbpix`, `ttpix`, `bgpix`, `gclid` and `p2b` |
| `{function}` | the function name, for example `list` |
| `json` | the response format, see [Response](#response) |
| `id={token}` | your token, see [Token](#token) |

The page of each function gives its full address. If the function also works for a team, the team address is given next to it. Usually it is the same address with the `scope=gang` parameter (see [Workspaces and permissions](#scope)); for the tracker functions it is the address in the `gangs` section, for example `https://domain.com/api/gangs/stats.json?id={token}`.

Three kinds of requests do not go through `/api`:

| Address | Purpose |
| --- | --- |
| `https://domain.com/fltr/{user}-{key}-{id}` | the visit check by the filter: `{user}-{key}` is your token and `{id}` is the filter campaign ID; see [Filtering API](api-filter.md) |
| `https://domain.com/postbacks/{key}?click={click}` | receiving a postback by the postback key; see [Tracker integration API](api-tracker.md) |
| `https://domain.com/track-tds/{flow}` | click registration by the client script, no token needed; see [Click API](api-click.md) |

<a id="request"></a>
## Request

Requests go over HTTP, as GET or as a plain POST with a `form-urlencoded` body. You can also send the body as JSON; then add the `Content-type: application/json` header. Functions that take a file expect it in a `multipart/form-data` body.

Parameters go in the query string or in the body of a POST request. If a parameter is in both, the body value wins. The exception is `scope`: pass it in the URL only, see [Workspaces and permissions](#scope). The page of each function says which parameters are required.

The visit check and the Click API work differently: they read only the POST body. They ignore parameters in the URL and treat a JSON body as empty.

Do not name a parameter `action` in any request to the server, the addresses outside `/api` included: the name is taken by the protection against request forgery. If it is in the URL or in a form body and the `Referer` header does not point to the tracker itself, the server drops the whole POST body, `authid` included. A JSON body is not dropped.

There is no limit on the number of requests.

**GET request:**

```bash
curl "https://domain.com/api/flows/list.json?id={token}&show=1"
```

**POST request in JSON, team workspace:**

```bash
curl -X POST "https://domain.com/api/flows/list.json?id={token}&scope=gang" \
  -H "Content-Type: application/json" \
  -d '{"show":1}'
```

<a id="response"></a>
## Response

The function returns a JSON object with these fields:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure |
| `error` | Error code, only when `status` is `error`; see [Errors](#errors) |

The other fields depend on the function and are described on its page. Some functions return a plain list or a file instead of an object; their pages say so.

A successful response comes with HTTP status 200, an error with the status that matches its code, see [Errors](#errors). The `X-API-Status` and `X-API-Error` response headers repeat the `status` and `error` fields.

The visit check and Click API always answer with status 200, even on failure: read the result from the `status` and `error` fields. A postback by key answers with the same statuses as the API, except that the `wrong-code` error comes with status 200.

The response format is chosen by the extension in the function address:

| Extension | Response |
| --- | --- |
| `json` | compact JSON in UTF-8; the same format when no extension is given |
| `jsone` | the same JSON with indents, easy to read by eye |
| `text` | a query string such as `status=ok&total=2&...`; nested arrays are written as `data[1][id]=1` |
| `serial` | the array in PHP serialized form |
| `raw` | only for functions that return a file: for example, `flows/file.raw` returns the file as an attachment. An error in this format has no JSON body: read its code from the `X-API-Error` header and the HTTP status |

`json` and `jsone` responses come with the `Content-Type: application/json; charset=utf-8` header, `text` and `serial` responses with `text/plain; charset=utf-8`.

**Error response example** - the token is missing or wrong, HTTP status 401:

```json
{
    "status": "error",
    "error": "key"
}
```

<a id="errors"></a>
## Errors

On failure `status` is `error` and the `error` field holds the reason code. The codes shared by all functions and their HTTP statuses:

| HTTP | `error` code | When it is returned |
| --- | --- | --- |
| 400 | `request` | the address has no section or function name |
| 400 | `scope` | the `scope` workspace is not available to you, see [Workspaces and permissions](#scope) |
| 400 | `limit`, `limit-reached` | the limit on the number of objects or on the file size is exceeded |
| 401 | `key` | the token is missing or wrong |
| 401 | `auth` | you have no rights to the function or the object; the function page says whether it returns `auth` or `access` |
| 402 | `unpaid` | the function is unavailable until the plan is paid; only on servers with paid plans |
| 403 | `ban` | your account is blocked or inactive |
| 403 | `access` | you have no rights to the object, for example to another user's campaign or integration |
| 404 | `not-found`, `no-id`, `bad-id`, `no-click`, `bad-click`, `no-flow`, `bad-flow` | the object is not found or its ID is missing |
| 418 | `bot` | the request came from a link preview bot: the User-Agent contains `SkypeUriPreview`, `TelegramBot` or `TwitterBot` |
| 500 | `func` | there is no such function, including when the API section name is wrong |
| 500 | `db` | a database error on the server |

Other codes, such as `no-site` or `bad-list`, come with HTTP status 400, except `empty` and `bad-status`, which come with 404. The function pages explain what each code means.

<a id="scope"></a>
## Workspaces and permissions

Most functions work in one of three workspaces: the user's, the team's or the administrator's. The workspace is chosen with the `scope` parameter in the request URL. It is not read from the POST body, JSON included.

| `scope` | Description |
| --- | --- |
| `user` | work as yourself, available to all users. The default. Any unknown value also means `user`, so watch for typos |
| `team` or `gang` | work as your team, available to team leads only |
| `admin` | work as the tracker administrator, available to administrators only; aliases `sys`, `system` and `all` |

If the workspace is not available to you, the function usually returns the `scope` error. This happens for `team` when you have no team or are not its team lead, and for `admin` when you are not an administrator. Exceptions are noted on the function pages.

In the team workspace, the `user` parameter narrows a request to one member; if that user is not in your team, you get the `scope` error. In the administrator workspace, `user` picks one user and `gang` picks one team. The function pages say which functions accept these parameters. More about teams: [Teamwork](../docs/en/team.md); to manage a team from code, see the [Team API](api-team.md).

> [!NOTE]
> The tracker functions work both for a user and for a team. For your own work, call the user URL; for team work, call the team URL with the token of any of the team leads. Addresses in the `gangs` section need no `scope` parameter.

<a id="pages"></a>
## Reference pages

| Page | What is inside |
| --- | --- |
| [Filtering API](api-filter.md) | the visit check, filter campaigns, the visit log and statistics, blocking IPs and headers |
| [Tracker integration API](api-tracker.md) | sending a postback, expense import, postback templates, traffic sources |
| [Tracker statistics API](api-stats.md) | the list and details of leads, click statistics, the list of clicks |
| [Blacklists API](api-blacklist.md) | lists of blocked IPs, networks and headers, their entries, import and export |
| [Click API](api-click.md) | click registration by the client script, by flow code or by domain |
| [Site storage API](api-sites.md) | listing, uploading, editing, deleting and downloading local sites |
| [Domains API](api-domains.md) | parked domains, linking to flows, confirmation files, DNS records |
| [Flows and ways API](api-flows.md) | flows and ways: list, create, clone, edit, delete, caps, the client file |
| [Ad spend import API](api-adv.md) | integrations that load expenses from ad networks automatically |
| [Logs API](api-logs.md) | the API request log and the outgoing postback log |
| [Team API](api-team.md) | creating a team, joining and leaving, settings, members, the join link |
| [Profile API](api-profile.md) | a token by email and password, the profile and the API key, password recovery |
| [Facebook pixel API](api-fbpix.md) | add-on module: sending conversion events about your leads to Facebook |
| [TikTok pixel API](api-ttpix.md) | add-on module: sending conversion events about your leads to TikTok |
| [BIGO pixel API](api-bgpix.md) | add-on module: sending conversion events about your leads to BIGO Ads |
| [Google conversions API](api-gclid.md) | add-on module: offline conversion exports for Google Ads |
| [Postbacks 2.0 API](api-p2b.md) | add-on module: HTTP requests and Telegram messages on lead events |
