# Logs API

The logs API gives read access to two tracker logs: the log of incoming API requests and the log of outgoing postbacks. Entries come in pages, newest first. The functions do not depend on your plan: they never return `unpaid`. The token, request format, errors and workspaces are described in [API interface](api.md).

In the interface, the logs are in the "Logs" section. The "Outgoing postbacks" subsection shows the outgoing postbacks log, see [Postbacks log](../docs/en/tags.md#log). The "Incoming postbacks" subsection shows the postbacks from the API requests log, see [Postbacks log](../docs/en/postback.md#log).

Whose entries you get depends on the workspace:

- `user` (default) - your own entries.
- `team` or `gang` - entries of all members of your team. The `user` parameter narrows the list to one member.
- `admin` or `sys` - entries of all users. The `user` parameter selects one user, `gang` selects all members of one team.

<a id="requests"></a>
## API requests log

**User URL**: `https://domain.com/api/logs/requests.json?id={token}`

**Team URL**: `https://domain.com/api/logs/requests.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/logs/requests.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the log of incoming API requests to any application and function, not only postbacks. To have requests logged, the administrator turns on API request logging on the "API requests" page of the "Control" section. Entries are kept for a limited time, 15 days by default.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |
| `user` | With `scope=gang`, a team member ID; with `scope=admin`, a user ID. |
| `gang` | With `scope=admin`, a team ID: entries of all its members. Ignored when `user` is set. |
| `from` | Start date in `YYYY-MM-DD` format, from 00:00:00 inclusive. |
| `to` | End date in `YYYY-MM-DD` format, until 23:59:59 inclusive. |
| `site` | Numeric site ID. |
| `click` | Click ID, for example `ca1337`. A numeric click ID works too. |
| `lead` | Numeric lead ID. |
| `flow` | Flow character code, for example `ef1c`, or the numeric flow ID. |
| `err` | Result filter, see below. |
| `page` | Page number, starting from `1`. Default: `1`. |
| `show` | Entries per page, `1` to `1000`. A value outside this range is clamped to the nearest bound. Default: `30`. |

Values of `err`:

- `-1` - only requests that finished without an error.
- `-2` - only requests that finished with any error.
- any other value - only requests with this exact error code, for example `bad-click`.

The `site`, `click`, `lead` and `flow` filters find requests that carried these IDs, such as postbacks. Other requests have these fields empty. So a `click` or `flow` value that is not a valid ID selects exactly the requests that carried no such ID.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `total` | Total number of entries matching the filters. |
| `page` | Current page number. |
| `show` | Entries per page. |
| `data` | Entries of the page, newest first, keyed by entry ID. An empty list if nothing is found. The entry fields are described below. |

Error codes:

- `scope` - the workspace is not available to you: with `scope=gang` you are not a team lead or have no team, with `scope=admin` you are not an administrator. The same error comes if, with `scope=gang`, `user` names someone outside your team.
- `key` - the token is wrong.
- `ban` - the account is banned or inactive.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Numeric entry ID. |
| `user` | ID of the user who made the request. |
| `time` | Request time in UNIX Timestamp format. |
| `app` | Called application. |
| `func` | Called function. |
| `ok` | `true` if the response had no error, `false` otherwise. |
| `error` | Error code from the response, `false` if there was none. |
| `get` | GET parameters of the request, an object. |
| `post` | POST parameters of the request, an object; an empty list if there were none. |
| `files` | Information about uploaded files; an empty list if there were none. |
| `result` | The response to the request: an object for a JSON response, a string for a text one. |
| `stage` | Lead stage from the response to a postback, `false` if the response has none. |
| `ip` | Client IP address, `false` if unknown. |
| `geo` | Country code, two lower-case letters. `zz` - country not determined, `false` - unknown. |
| `ua` | Client User Agent, `false` if unknown. |
| `os` | Client operating system name, `false` if unknown. |
| `browser` | Client browser name, `false` if unknown. |
| `site` | Numeric site ID, `0` if the request had none. |
| `click` | Click ID, `false` if the request had none. |
| `lead` | Numeric lead ID, `0` if the request had none. |
| `flow` | Flow character code, `false` if the request had none. |

> [!NOTE]
> Each entry holds the whole response to the logged request, so a page can be large. Keep `show` small and narrow the list with filters. If your JSON parser sorts the keys of `data`, restore the order of entries by `id`.

**Request example:**

```bash
curl "https://domain.com/api/logs/requests.json?id={token}&click=ca1337&show=10"
```

**Successful response example:**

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

**Error response example:**

```json
{
    "status": "error",
    "error": "scope"
}
```

<a id="postbacks"></a>
## Outgoing postbacks log

**User URL**: `https://domain.com/api/logs/postbacks.json?id={token}`

**Team URL**: `https://domain.com/api/logs/postbacks.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/logs/postbacks.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the log of outgoing postbacks: requests the tracker sent to external addresses when a lead was created or its status changed, see [Available events](../docs/en/tags.md#postback). Entries are kept for a limited time, 90 days by default.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang`/`team` or `admin`/`sys`, see [Workspaces and permissions](api.md#scope). |
| `user` | With `scope=gang`, a team member ID; with `scope=admin`, a user ID. |
| `gang` | With `scope=admin`, a team ID: entries of all its members. Ignored when `user` is set. |
| `from` | Start date in `YYYY-MM-DD` format, from 00:00:00 inclusive. |
| `to` | End date in `YYYY-MM-DD` format, until 23:59:59 inclusive. |
| `lead` | Numeric lead ID. |
| `site` | Numeric site ID. |
| `event` | Postback event, see below. |
| `flow` | Flow character code, for example `ef1c`. An invalid value is ignored, a numeric ID included. |
| `click` | Click ID, for example `ca1337`. An invalid value is ignored, a numeric ID included. |
| `page` | Page number, starting from `1`. Default: `1`. |
| `show` | Entries per page, `1` to `1000`. A value outside this range is clamped to the nearest bound. Default: `30`. |

Values of `event`:

- `1` - Global.
- `2` - New.
- `3` - Hold.
- `4` - Approve.
- `5` - Cancel.
- `6` - Trash.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `total` | Total number of entries matching the filters. |
| `page` | Current page number. |
| `show` | Entries per page. |
| `data` | Entries of the page, newest first, keyed by entry ID. An empty list if nothing is found. The entry fields are described below. |

Error codes:

- `scope` - the workspace is not available to you: with `scope=gang` you are not a team lead or have no team, with `scope=admin` you are not an administrator. The same error comes if, with `scope=gang`, `user` names someone outside your team.
- `key` - the token is wrong.
- `ban` - the account is banned or inactive.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Numeric entry ID. |
| `user` | ID of the lead owner. |
| `time` | Time the postback was sent, in UNIX Timestamp format. |
| `flow` | Flow character code, `false` if there is none. |
| `click` | Click ID, `false` if there is none. |
| `lead` | Numeric lead ID. |
| `site` | Numeric site ID. |
| `event` | Postback event, see above. |
| `eventname` | Event name in your interface language, `false` if unknown. |
| `url` | Address the postback was sent to. |
| `post` | Request body as it was sent: an object for form fields and JSON, a string otherwise, see [POST request](../docs/en/tags.md#post). `false` if there was no body. |
| `header` | Additional request headers, one per line; `false` if there were none. |
| `result` | Remote server response: an object if it is JSON, a string otherwise. |
| `code` | HTTP status of the remote server response; `0` if there was no response. |
| `ok` | `true` if the status is from `200` to `399`, `false` otherwise. |
| `timer` | Request duration in seconds. |
| `json` | `true` if the request body was sent as JSON. |

**Request example:**

```bash
curl "https://domain.com/api/logs/postbacks.json?id={token}&click=ca1337&event=4"
```

**Successful response example:**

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

**Error response example:**

```json
{
    "status": "error",
    "error": "scope"
}
```
