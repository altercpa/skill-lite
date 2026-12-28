# API interface

The filter and tracker API lets your code check visits, manage traffic and get statistics. To get your API token, open your profile page. Requests have the same rights as your account. This page walks you through your first request and covers the rules shared by all functions.

<a id="start"></a>
## First request

All you need to check your access to the API is a browser.

1. **Find your token**

    Open your profile and copy the value of the "API token" field in the "API-interface" block.

2. **Build the address**

    The flow list is a good first request because it needs no parameters. Pass the token in the `id` parameter:

    ```url
    https://domain.com/api/flows/list.json?id={token}
    ```

3. **Open the address in a browser**

    You will see the list of your flows in JSON format. The response below is shortened, and all flow fields are described on the [Flows and ways API](api-flows.md) page:

    ```json
    {
        "status": "ok",
        "total": 8,
        "page": 1,
        "show": 100,
        "data": {
            "6": { "id": 6, "name": "Meow", "code": "c01f67d14b7639af" },
            "3": { "id": 3, "name": "Cat Food PRO", "code": "667c93ba7cebe102" }
        }
    }
    ```

If you have no flows yet, the `data` field is empty. If you get the `key` error instead of the list, check that you copied the whole token. Other codes are described in [Errors](#errors).

<a id="token"></a>
## Token

The token is your user ID and API key joined by a hyphen, for example `123-abdce`. Pass it in the address of every request in the `id` parameter: `?id={token}`. Only the functions that [issue a token by email and password](api-profile.md#login) and [recover a password](api-profile.md#recover) work without a token.

To change the token, click "Generate new API token" below the token field in your profile or call the [API key reset](api-profile.md#reset) function. The old token stops working immediately. Replace it in your scripts and in any postbacks that contain it, download the [filter files](../docs/en/code.md#download) again and [set up the site storage](../docs/en/sites.md#change) on your server again.

> [!WARNING]
> **Important!** The token gives access to all the data of your account. Do not publish it and do not put it in the code of pages that visitors can see.

<a id="urls"></a>
## Request URL

The address of a function consists of the API section, the function name and the response format:

```url
https://domain.com/api/{app}/{function}.json?id={token}
```

| Section | Described in |
| --- | --- |
| `filter` | [Filter campaigns API](api-campaigns.md), [Visit check API](api-filter.md) |
| `blacklist` | [Blacklists API](api-blacklist.md) |
| `tracker` | [Postbacks API](api-tracker.md), [Traffic statistics API](api-stats.md), [Ad spend import API](api-adv.md#spend), [Settings API](api-settings.md) |
| `flows` | [Flows and ways API](api-flows.md) |
| `domains` | [Domains API](api-domains.md) |
| `sites` | [Sites API](api-sites.md) |
| `adv` | [Ad spend import API](api-adv.md) |
| `logs` | [Logs API](api-logs.md) |
| `gangs` | [Team API](api-team.md), as well as the team's postbacks, ad spend and statistics |
| `profile` | [Profile API](api-profile.md) |
| `fbpix`, `ttpix`, `bgpix`, `gclid`, `p2b` | [Add-on modules](#modules) |

<a id="request"></a>
## Sending a request

The standard request format is GET or a plain POST (`form-urlencoded`). GET is more convenient for reading data, and we recommend POST for sending it. If you send JSON, do not forget the `Content-Type: application/json` header. Files are sent as `multipart/form-data`.

Always put the token and the `scope` parameter in the address. Other parameters can go in the address or in the request body. If a parameter is passed in both, the value from the body is used.

**POST request with form parameters:**

```bash
curl "https://domain.com/api/flows/list.json?id={token}" \
  -d "page=1" \
  -d "show=10"
```

**The same request in JSON:**

```bash
curl "https://domain.com/api/flows/list.json?id={token}" \
  -H "Content-Type: application/json" \
  -d '{"page":1,"show":10}'
```

Placeholders to replace with your own values are shown in curly brackets:

| Value | Description |
| --- | --- |
| `{token}` | Your API token from your profile, for example `123-abdce`. |
| `{key}` | Your postback key, for example `666c93ba7cebe113`. This is not the API key. You can find it in the links that the "Postbacks" button on the Flows page opens, and in the response of the [Account status](api-settings.md#status) function. In the [visit check](api-filter.md#check) address, `{user}` and `{key}` are the two parts of your token. |
| `{flow}` | Flow character code from the list, for example `ef1c`. |
| `{click}` | Click ID from the tracker, for example `ca1337`. |

**Important!** Leave out the curly brackets in links and data: enter only the values themselves!

<a id="tag"></a>
### Request tag

You can tag an API request or a postback with the `z` parameter in the address, for example `&z=meow-landing`. The tag is saved in the [API request log](api-logs.md#requests) along with the other parameters and helps you tell apart requests from different scripts and sites that use the same token.

<a id="limits"></a>
## Limits

There is no limit on the number of requests. To make your scripts faster:

- Request long lists page by page with the `page` and `show` parameters.
- Limit the period in requests for statistics, leads and clicks.
- Get new lead statuses from [outgoing postbacks](../docs/en/tags.md#postback) instead of constantly polling the leads list.

<a id="response"></a>
## Response format

The result is JSON in UTF-8. To get the same JSON indented for easier reading, use the `jsone` extension in the address instead of `json`.

A function returns an object. The `status` field contains `ok` on success and `error` on failure, and the `error` field contains the error code. The other fields are described on the function page. Some functions return data without the `status` field or return a file, and their descriptions say so.

You can also see the result in the HTTP status and the response headers: `X-API-Status` repeats the `status` field, and `X-API-Error` contains the error code. For example, this is the response to a request with a wrong token:

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json; charset=utf-8
X-API-Status: error
X-API-Error: key

{"status":"error","error":"key"}
```

The visit check and the Click API always answer with HTTP status 200, so check their `status` field.

<a id="errors"></a>
## Errors

These error codes are common to all functions:

| HTTP | Code | What happened | What to do |
| --- | --- | --- | --- |
| 400 | `request` | The address has no section or function name. | Check the [request URL](#urls). |
| 400 | `scope` | The specified workspace or user is not available to you. | Check the `scope` and `user` parameters, see [Workspaces](#scope). |
| 400 | `limit`, `limit-reached` | The allowed number of objects or the file size is exceeded. | Delete the objects you do not need or make the file smaller. |
| 401 | `key` | The token is missing or wrong. | Copy the token from your profile again. |
| 401 | `auth` | You have no access to the object. | Check the object ID and the workspace. |
| 402 | `unpaid` | Your subscription has expired. | Renew your subscription. |
| 403 | `ban` | Your account is blocked or not activated. | Contact the tracker administrator. |
| 403 | `access` | You do not have permission for the object or action. | Check the object ID and your permissions in the team. |
| 404 | `not-found`, `no-id`, `bad-id`, `no-click`, `bad-click`, `no-flow`, `bad-flow` | The object ID is missing or the object is not found. | Check the ID. |
| 418 | `bot` | A link preview bot of Telegram, Skype or Twitter opened the link, and the function did not run. | Do not send links with a token in messengers. |
| 500 | `func` | There is no function with this name. | Check the section and the function name. For an add-on module, check whether it is installed on your tracker. |
| 500 | `db` | A system error occurred while working with the database. | Repeat the request later. |

Other codes are described on the function pages. They are returned with HTTP status 400. The exceptions are `empty` and `bad-status`, which come with status 404, and `wrong-code` in a [postback](api-tracker.md#postback), which comes with status 200.

<a id="scope"></a>
## Workspaces and permissions

Functions can work with your own data, your team's data or the data of the whole tracker. The `scope` parameter in the request URL selects the workspace:

| `scope` | What the function works with | Who can use it |
| --- | --- | --- |
| `user` | Your own data, the default. | All users |
| `gang` | Data of your team. | Team leads |
| `admin` | Data of all tracker users. | Administrators |

If a function works in several workspaces, its page gives the address for each of them, and the caption above the address names the workspace. To work at the team level, use the team address with the token of any team lead. For ad spend and statistics, this is a separate address in the `gangs` section, and it needs no `scope` parameter. To receive team postbacks, use the [team key](api-tracker.md#postback). No token is needed.

In the team workspace, the `user` parameter narrows the request to one member. In the administrator workspace, you can specify a user in the `user` parameter or a team in the `gang` parameter. Not every function has these parameters, so check its description. Read more about teams on the [Teamwork](../docs/en/team.md) page.

**Important!** A mistyped `scope` value does not cause an error: the function simply works with your own data.

<a id="values"></a>
## Reference values

<a id="statuses"></a>
### Lead statuses

| Status | Meaning |
| --- | --- |
| `new` | New lead, no decision has been made on it yet. |
| `hold` | On hold: the lead is approved but not paid yet. This is not a waiting status. |
| `approve` | Approved lead. |
| `cancel` | Cancelled lead. |
| `trash` | Trash: a lead with wrong data, a duplicate or a test. |

These statuses appear in the lead data, and we recommend passing them [in a postback](api-tracker.md#postback). The tracker recognizes the statuses of your affiliate network automatically, and you can map any custom ones yourself, see [Working with custom statuses](../docs/en/postback.md#statuses).

<a id="formats"></a>
### Value formats

| Value | Format |
| --- | --- |
| Date | `YYYY-MM-DD`, for example `2026-12-23`. |
| Time | Unix timestamp, for example `1796889625`. |
| Country | Two-letter ISO code in lowercase, for example `ru`. The code `zz` means that the country is unknown. |
| Currency | Three-letter ISO code in lowercase, for example `usd`. |
| Switch | `1` - on, `0` - off. |

If a function uses another format, its description says so.

<a id="pages"></a>
## Where to go next

<a id="tracking"></a>
### Tracking and flows

| Page | What it is for |
| --- | --- |
| [Postbacks API](api-tracker.md) | Send postbacks and get templates of affiliate and ad networks. |
| [Flows and ways API](api-flows.md) | Create and set up flows and ways. |
| [Sites API](api-sites.md) | Upload, change and download local sites. |
| [Domains API](api-domains.md) | Park domains and link them to flows. |
| [Click API](api-click.md) | Register clicks and events with the client script. |

<a id="statistics"></a>
### Statistics

| Page | What it is for |
| --- | --- |
| [Traffic statistics API](api-stats.md) | Get leads, clicks and statistics on them. |
| [Ad spend import API](api-adv.md) | Import ad spend and set up its automatic import from ad networks. |
| [Logs API](api-logs.md) | View the logs of API requests and outgoing postbacks. |

<a id="filters"></a>
### Traffic filters

| Page | What it is for |
| --- | --- |
| [Filter campaigns API](api-campaigns.md) | Create and set up filter campaigns, download the filter file. |
| [Visit check API](api-filter.md) | Check visits, view the visit log and statistics, block IP addresses and headers. |
| [Blacklists API](api-blacklist.md) | Block IP addresses, subnets and headers. |

<a id="modules"></a>
### Add-on modules

These modules may not be installed on your tracker:

| Page | What it is for |
| --- | --- |
| [Facebook pixel API](api-fbpix.md) | Send conversion events to Facebook. |
| [TikTok pixel API](api-ttpix.md) | Send conversion events to TikTok. |
| [BIGO pixel API](api-bgpix.md) | Send conversion events to BIGO Ads. |
| [Google conversions API](api-gclid.md) | Export offline conversions for Google Ads. |
| [Postbacks 2.0 API](api-p2b.md) | Send HTTP requests and Telegram messages on lead events. |

<a id="system"></a>
### System

| Page | What it is for |
| --- | --- |
| [Profile API](api-profile.md) | Get a token, change the profile, reset the API key. |
| [Team API](api-team.md) | Create a team, manage its settings and members. |
| [Settings API](api-settings.md) | Check the account status, get and change the tracker settings. |
