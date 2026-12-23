# Logs API

The log functions show which API requests the tracker received and which postbacks it sent. In your account, the "Logs" section shows the postbacks from these logs: [incoming postbacks](../docs/en/postback.md#log) and [outgoing postbacks](../docs/en/tags.md#log).

The token, request format, errors and workspaces are described on the [API interface](api.md) page.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [API request log](#requests) | View API requests and the postbacks the tracker received |
| [Outgoing postbacks log](#postbacks) | Check which postbacks the tracker sent and what the recipient replied |

<a id="requests"></a>
## logs/requests - API request log

**Method**: GET, POST

- User: `https://domain.com/api/logs/requests.json?id={token}`
- Team: `https://domain.com/api/logs/requests.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/logs/requests.json?id={token}&scope=admin`

The function returns the log of API requests, including the postbacks that the tracker received. Entries are listed from newest to oldest. Each entry contains the full response to the request, so avoid requesting too many entries at once.

The tracker administrator turns on request logging on the "API requests" page of the "Control" section. Entries are kept for 15 days by default.

<a id="requests-params"></a>
### Parameters

**Period and result**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `from` | date | — | Start date of the period in the `YYYY-MM-DD` format and the tracker time zone. |
| `to` | date | — | End date of the period in the `YYYY-MM-DD` format and the tracker time zone. |
| `err` | string | — | Request result. |

Request result `err`:

| Value | Description |
| --- | --- |
| `-1` | Requests completed without errors. |
| `-2` | Requests that ended with any error. |
| Error code | Requests that ended with this error, for example `bad-click`. |

**Lead, click, flow and site**

These parameters find the requests that contained the given ID, for example all postbacks for one click.

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `click` | string | — | Click ID or numeric click ID. |
| `lead` | int | — | Numeric lead ID. |
| `flow` | string | — | Flow character code or numeric flow ID. |
| `site` | int | — | Numeric site ID. |

**Pages and workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `show` | int | — | Number of entries per page, from 1 to 1000, `30` by default. |
| `page` | int | — | Page number, `1` by default. |
| `user` | int | — | Team and administrator only: ID of the user whose requests you need. |
| `gang` | int | — | Administrator only: ID of the team whose members' requests you need. |

<a id="requests-request"></a>
### Request

```bash
curl 'https://domain.com/api/logs/requests.json?id={token}' \
  --data-urlencode 'click=ca1337' \
  --data-urlencode 'show=10'
```

<a id="requests-response"></a>
### Response

```json
{
  "status": "ok",
  "total": 1,
  "page": 1,
  "show": 10,
  "data": {
    "1042": {
      "id": 1042,
      "user": 13,
      "time": 1760698500,
      "app": "tracker",
      "func": "postback",
      "ok": true,
      "error": false,
      "get": {
        "id": "123-abdce",
        "click": "ca1337",
        "status": "approve"
      },
      "post": [],
      "files": [],
      "result": {
        "status": "ok",
        "id": 77,
        "create": false,
        "stage": "approve"
      },
      "stage": "approve",
      "ip": "203.0.113.7",
      "geo": "de",
      "ua": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0 Safari/537.36",
      "os": "Linux",
      "browser": "Chrome",
      "site": 0,
      "click": "ca1337",
      "lead": 77,
      "flow": "ef1c"
    }
  }
}
```

| Field | Description |
| --- | --- |
| `total` | Total number of entries that match the request. |
| `page` | Page number. |
| `show` | Number of entries per page. |
| `data` | List of entries, the key is the entry ID. The fields are described below. |

Inside `data`, each entry is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric entry ID. |
| `user` | ID of the user who made the request. |
| `time` | Time of the request as a Unix timestamp. |
| `app` | API section, for example `tracker`. |
| `func` | Function name, for example `postback`. |
| `ok` | `true` if the request completed without errors, `false` if it ended with an error. |
| `error` | Error code, or `false` if there was no error. |
| `get` | Parameters from the request address. |
| `post` | Parameters from the request body. |
| `files` | Information about the uploaded files. |
| `result` | Response to the request: an object or a string. |
| `stage` | [Lead status](api.md#statuses) after the postback was processed, or `false` if the response has none. |
| `ip` | IP address the request came from. |
| `geo` | Two-letter ISO code of the country, `zz` - country not determined. |
| `ua` | User Agent of the sender. |
| `os` | Operating system name, `Other` - system not recognized, `false` - User Agent unknown. |
| `browser` | Browser name, `Other` - browser not recognized, `false` - User Agent unknown. |
| `site` | Numeric site ID, `0` - not given. |
| `click` | Click ID, or `false` if not given. |
| `lead` | Numeric lead ID, `0` - not given. |
| `flow` | Flow character code, or `false` if not given. |

<a id="postbacks"></a>
## logs/postbacks - Outgoing postbacks log

**Method**: GET, POST

- User: `https://domain.com/api/logs/postbacks.json?id={token}`
- Team: `https://domain.com/api/logs/postbacks.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/logs/postbacks.json?id={token}&scope=admin`

The function returns the log of postbacks that the tracker sent [on lead events](../docs/en/tags.md#postback), together with the replies of the recipients. Entries are listed from newest to oldest. They are kept for 90 days by default.

<a id="postbacks-params"></a>
### Parameters

**Period and event**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `from` | date | — | Start date of the period in the `YYYY-MM-DD` format and the tracker time zone. |
| `to` | date | — | End date of the period in the `YYYY-MM-DD` format and the tracker time zone. |
| `event` | int | — | Postback event. |

Postback event `event`:

| Value | Description |
| --- | --- |
| `1` | Global postback: any lead change. |
| `2` | New lead. |
| `3` | Lead put on hold. |
| `4` | Lead approved. |
| `5` | Lead cancelled. |
| `6` | Lead marked as trash. |

**Lead, click, flow and site**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `lead` | int | — | Numeric lead ID. |
| `click` | string | — | Click ID. |
| `flow` | string | — | Flow character code. |
| `site` | int | — | Numeric site ID. |

**Pages and workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `show` | int | — | Number of entries per page, from 1 to 1000, `30` by default. |
| `page` | int | — | Page number, `1` by default. |
| `user` | int | — | Team and administrator only: ID of the user whose postbacks you need. |
| `gang` | int | — | Administrator only: ID of the team whose members' postbacks you need. |

<a id="postbacks-request"></a>
### Request

```bash
curl 'https://domain.com/api/logs/postbacks.json?id={token}' \
  --data-urlencode 'click=ca1337' \
  --data-urlencode 'event=4'
```

<a id="postbacks-response"></a>
### Response

```json
{
  "status": "ok",
  "total": 1,
  "page": 1,
  "show": 30,
  "data": {
    "518": {
      "id": 518,
      "user": 13,
      "time": 1760698510,
      "flow": "ef1c",
      "click": "ca1337",
      "lead": 77,
      "site": 0,
      "event": 4,
      "eventname": "Approve",
      "url": "https://example.com/pb?click=ca1337&status=approve",
      "post": false,
      "header": false,
      "result": "OK",
      "code": 200,
      "ok": true,
      "timer": 0.412,
      "json": false
    }
  }
}
```

| Field | Description |
| --- | --- |
| `total` | Total number of entries that match the request. |
| `page` | Page number. |
| `show` | Number of entries per page. |
| `data` | List of entries, the key is the entry ID. The fields are described below. |

Inside `data`, each entry is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric entry ID. |
| `user` | ID of the user who owns the lead. |
| `time` | Time when the postback was sent, as a Unix timestamp. |
| `flow` | Flow character code, or `false` if there is none. |
| `click` | Click ID, or `false` if there is none. |
| `lead` | Numeric lead ID. |
| `site` | Numeric site ID, `0` - no site. |
| `event` | Postback event (see the table of events in the parameters). |
| `eventname` | Event name in the language set in the profile of the token owner, or `false` if it is unavailable. |
| `url` | Link the postback was sent to. |
| `post` | Data of the [POST request](../docs/en/tags.md#post): an object or a string, `false` - the postback was sent without it. |
| `header` | Additional request headers, one per line, or `false` if there were none. |
| `result` | Reply of the recipient: an object if the server answered in JSON format, otherwise a string. |
| `code` | HTTP status of the reply, `0` - the server did not answer. |
| `ok` | `true` if the HTTP status is from 200 to 399, `false` otherwise. |
| `timer` | Request duration in seconds. |
| `json` | `true` if the data was sent in JSON format, `false` otherwise. |
