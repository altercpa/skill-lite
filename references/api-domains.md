# Domains API

The domains API parks your domains in the tracker: you list, add and delete them, check their status, attach them to flows and find out which DNS records a domain needs. It also handles the confirmation files the tracker serves at the root of a domain: `ads.txt` and the files search engines and ad networks request to make sure the domain is yours.

The functions do the same as the domains section of your account. What parking is, how to set up the DNS zone and what the statuses mean is explained in [Domain parking](../docs/en/domain.md). A parked domain can be used in the links of a [flow](api-flows.md) and attached to a flow, so that its main page opens that flow, see [Binding a domain to a flow](../docs/en/domain.md#glue).

The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="scopes"></a>
## Workspaces and owners

A domain belongs either to one user or to a team: a personal domain or a team domain. A team domain is shared by all members of the team. The `scope` parameter selects whose domains a function works with.

| Workspace | Description |
| --- | --- |
| `scope=user` | Default, also for any unknown value. Your personal domains; new domains are created as yours. |
| `scope=gang` | Alias: `team`. Team leads only. The team domains of your team; members' personal domains are not available here. New domains and files are created as team ones. |
| `scope=admin` | Aliases: `sys`, `system`, `all`. Administrators only. The domains of every owner. |

Two more parameters go with the workspace:

| Field | Description |
| --- | --- |
| `user` | For `scope=admin`: ID of the owner user. In the [domains list](#list) it is a filter, when [adding a domain](#add) it is the owner of the new domain, in the [DNS records](#dns) it is the user whose parking addresses you want. For `scope=gang` it is not needed. If passed, it must be a member of your team, otherwise you get the `scope` error. The [domains list](#list) then finds nothing, since team domains have no owner user. |
| `gang` | For `scope=admin`: ID of the owner team. In the [domains list](#list) it is a filter, when [adding a domain](#add) it is the owner of the new domain. If both `gang` and `user` are passed, [add](#add) creates a team domain and the [list](#list) finds nothing: a domain has only one owner. |

A confirmation file has the same owner as its domain. If a domain or a file is not available in your workspace, the function answers `not-found`, as if it did not exist. Only the [domains list](#list), [adding a domain](#add) and the [DNS records](#dns) return the `scope` error.

<a id="ident"></a>
## Identifying a domain

[check](#check), [del](#del), [glue](#glue), [files](#files) and [confirm](#confirm) work with one domain. Pass it in one of these fields:

- `uid` - the numeric domain ID from the [domains list](#list);
- `url` - the domain name;
- `domain` - the same as `url`.

The name is read only when `uid` is empty, and `url` is read before `domain`. The name is cleaned as when [adding a domain](#add): the protocol, the path and a leading `www.` are dropped, and case does not matter. An IDN name may be written in Unicode or in punycode. If none of the three fields points to a domain, the function answers `not-found`.

<a id="statuses"></a>
## Domain statuses

`status` is the result of the tracker's last check of the domain, and `stage` is the same in words. The tracker rechecks every domain on its own every few hours; [Check a domain](#check) does it right away.

| Status | Stage | Name in the account | Meaning |
| --- | --- | --- | --- |
| `0` | `wait` | Waiting | The domain is added but not checked yet. |
| `1` | `active` | Working | The check passed over HTTP. |
| `2` | `ok` | OK + SSL | The check passed over HTTPS: the domain has an SSL certificate. |
| `3` | `error` | Error | The domain does not answer the check. The tracker deletes a domain that stays in this status for 15 days. |
| `4` | `wrong` | Wrong! | The domain answers, but from a different address than at the previous check, for example after moving to another server. This is a working status, like `1` and `2`. |

<a id="list"></a>
## Domains list

**User URL**: `https://domain.com/api/domains/list.json?id={token}`

**Team URL**: `https://domain.com/api/domains/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/list.json?id={token}&scope=admin`

Returns the domains of the request's [workspace](#scopes), with filters and pages. Filters combine: a domain is listed only if it matches all of them. In the `admin` workspace, payment for access is not checked.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |
| `user` | For `scope=admin`: only the personal domains of this user. |
| `gang` | For `scope=admin`: only the domains of this team. |
| `flow` | Flow character code, the `code` field in the [flows API](api-flows.md) responses: only the domains attached to this flow. A code that cannot be decoded is ignored. |
| `fid` | Numeric flow ID, the same filter. `0` lists the domains attached to no flow. |
| `url` | Part of the domain name as shown in the account. Unicode for an IDN name. |
| `addr` | Part of the name in punycode. |
| `ip` | IP address: only the domains that answered the last check from this address. An invalid address is ignored. |
| `status` | Domain status, see [Domain statuses](#statuses). |
| `uid` | ID of one domain. |
| `page` | Page number, starting from 1. Default: 1. |
| `show` | Domains per page. Default: 0, all the domains found in one response. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `total` | Number of domains found, across all pages. |
| `page` | Current page. |
| `show` | Page size. |
| `data` | The domains found, keyed by numeric domain ID. An empty array `[]` if nothing is found. |

Error codes:

- `scope` - the workspace is not available to you: you are not a team lead (`scope=gang`) or not an administrator (`scope=admin`), your account is blocked, or for `scope=gang` the `user` is not on your team.
- `unpaid` - access to the tracker is not paid for. Checked in the `user` and `gang` workspaces on servers with paid access.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `uid` | Numeric domain ID. |
| `url` | Domain name as shown in the account. Unicode for an IDN name. |
| `addr` | The name in punycode. |
| `ip` | IP address the domain answered the last check from, that is, the address it points to. An empty string until the first successful check. |
| `user` | ID of the owner user; `0` for a team domain. |
| `gang` | ID of the owner team; `0` for a personal domain. |
| `flow` | Numeric ID of the attached flow; `0` if no flow is attached. |
| `status` | Domain status, see [Domain statuses](#statuses). |
| `stage` | The status in words: `wait`, `active`, `ok`, `error`, `wrong`. |
| `time` | When the domain was added, Unix time. |
| `created` | Registration date of the domain in `Ymd` format, for example `20230914`. `0` if unknown. |
| `expires` | Registration expiry date in `Ymd` format. `0` if unknown: some zones do not disclose it. |
| `isok` | Registration state: `0` - no data, `1` - the domain is delegated, `2` - there are problems. |

**Request example:**

```bash
curl "https://domain.com/api/domains/list.json?id={token}&show=20"
```

**Successful response example:**

```json
{
    "status": "ok",
    "total": 2,
    "page": 1,
    "show": 20,
    "data": {
        "42": {
            "uid": 42,
            "url": "promo.example.com",
            "addr": "promo.example.com",
            "ip": "203.0.113.10",
            "user": 7,
            "gang": 0,
            "flow": 18,
            "status": 2,
            "stage": "ok",
            "time": 1764000000,
            "created": 20230914,
            "expires": 20270914,
            "isok": 1
        },
        "57": {
            "uid": 57,
            "url": "shop.example.org",
            "addr": "shop.example.org",
            "ip": "",
            "user": 7,
            "gang": 0,
            "flow": 0,
            "status": 0,
            "stage": "wait",
            "time": 1795000000,
            "created": 0,
            "expires": 0,
            "isok": 0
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

<a id="add"></a>
## Add a domain

**User URL**: `https://domain.com/api/domains/add.json?id={token}`

**Team URL**: `https://domain.com/api/domains/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/add.json?id={token}&scope=admin`

Adds one domain. You may pass the name with a protocol, a path or a `www.` prefix, for example `https://www.landing.example.net/`: the tracker cleans it up. A Unicode name is stored in two forms: the readable one in `url` and punycode in `addr`. For example, `bücher.example` becomes `xn--bcher-kva.example`.

A new domain gets status `0` (Waiting). The tracker checks it on its own soon, or you can run a [check](#check) right away. To find out which DNS records the domain needs, call [DNS records for a domain](#dns); the whole procedure is in [Domain parking](../docs/en/domain.md#parking).

Request parameters:

| Field | Description |
| --- | --- |
| `url`* | Required. Domain name. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |
| `user` | For `scope=admin`: ID of the user who will own the domain. This workspace needs `user` or `gang`. |
| `gang` | For `scope=admin`: ID of the team that will own the domain. If `user` is passed too, the team gets the domain. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The created domain, fields below. |

Error codes:

- `scope` - the workspace is not available to you: you are not a team lead (`scope=gang`) or not an administrator (`scope=admin`), or your account is blocked.
- `unpaid` - access to the tracker is not paid for. Checked in the `user` and `gang` workspaces on servers with paid access.
- `no-user` - for `scope=admin`, neither `user` nor `gang` is passed. This is checked before `url`.
- `no-url` - `url` is missing or empty.
- `bad-url` - nothing is left of the name after cleaning, for example if it was only spaces or dots.
- `duplicate` - a domain with this name is already in the tracker, under any user or team.
- `bad-domain` - the name is rejected: it is an IP address, the tracker's system domain, or a name with characters a host name cannot have, such as spaces or underscores. The same error is returned on a database failure.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Numeric ID of the created domain. |
| `user` | ID of the owner user; `0` for a team domain. |
| `gang` | ID of the owner team; `0` for a personal domain. |
| `url` | Readable domain name. |
| `addr` | The name in punycode. |

**Request example:**

```bash
curl -d "url=https://www.landing.example.net/" "https://domain.com/api/domains/add.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 58,
        "user": 7,
        "gang": 0,
        "url": "landing.example.net",
        "addr": "landing.example.net"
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

<a id="check"></a>
## Check a domain

**User URL**: `https://domain.com/api/domains/check.json?id={token}`

**Team URL**: `https://domain.com/api/domains/check.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/check.json?id={token}&scope=admin`

Checks a domain right away and returns its fresh data. The tracker requests the domain over HTTPS, then over HTTP, and if the check passes, also updates its registration dates. The response comes when the check is over. For a domain that does not answer this can take up to a minute, so allow for it in your request timeout. This check sends no notification about a status change. As with the check button in the account, do not check the same domain more than once every 15 minutes.

Pass the domain in `uid`, `url` or `domain`, see [Identifying a domain](#ident).

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Domain ID. |
| `url` | Domain name. Read if `uid` is not passed. |
| `domain` | The same as `url`. Read if neither `uid` nor `url` is passed. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The domain after the check, with the same fields as in the [domains list](#list). |

Error codes:

- `not-found` - the domain does not exist, is not specified, or is not available in your workspace.

**Request example:**

```bash
curl "https://domain.com/api/domains/check.json?id={token}&uid=42"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "uid": 42,
        "url": "promo.example.com",
        "addr": "promo.example.com",
        "ip": "203.0.113.10",
        "user": 7,
        "gang": 0,
        "flow": 18,
        "status": 2,
        "stage": "ok",
        "time": 1764000000,
        "created": 20230914,
        "expires": 20270914,
        "isok": 1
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

<a id="del"></a>
## Delete a domain

**User URL**: `https://domain.com/api/domains/del.json?id={token}`

**Team URL**: `https://domain.com/api/domains/del.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/del.json?id={token}&scope=admin`

Deletes a domain together with all its confirmation files. Flows that used it as their link domain lose that setting and fall back to the tracker's system domain.

Pass the domain in `uid`, `url` or `domain`, see [Identifying a domain](#ident). In the `gang` workspace you can delete only the team domains of your team.

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Domain ID. |
| `url` | Domain name. Read if `uid` is not passed. |
| `domain` | The same as `url`. Read if neither `uid` nor `url` is passed. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The deleted domain, fields below. |

Error codes:

- `not-found` - the domain does not exist, is not specified, or is not available in your workspace.
- `bad-domain` - the domain could not be deleted.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Numeric ID of the deleted domain. |
| `user` | ID of the owner user; `0` for a team domain. |
| `gang` | ID of the owner team; `0` for a personal domain. |
| `url` | Readable domain name. |
| `addr` | The name in punycode. |

**Request example:**

```bash
curl "https://domain.com/api/domains/del.json?id={token}&url=landing.example.net"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 58,
        "user": 7,
        "gang": 0,
        "url": "landing.example.net",
        "addr": "landing.example.net"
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

<a id="glue"></a>
## Attach a domain to a flow

**User URL**: `https://domain.com/api/domains/glue.json?id={token}`

**Team URL**: `https://domain.com/api/domains/glue.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/glue.json?id={token}&scope=admin`

Attaches a domain to a flow, so that the domain's main page opens that flow, or detaches it. A flow can have any number of domains, but a domain has only one flow: a new attachment replaces the old one. For how this looks in the account, see [Binding a domain to a flow](../docs/en/domain.md#glue).

Pass the flow as a character code in `flow` or as a numeric ID in `fid`. `fid` is read when `flow` is empty or cannot be decoded. If neither field gives a flow, the domain is detached: this happens when nothing is passed, when `flow=0`, or when the code cannot be decoded and there is no `fid`.

The flow must belong to the domain's owner: a personal domain takes a flow of the same user, a team domain a flow of the same team. The `admin` workspace follows the same rule and compares with the domain's owner. Otherwise the function returns the `glue` error.

Pass the domain in `uid`, `url` or `domain`, see [Identifying a domain](#ident).

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Domain ID. |
| `url` | Domain name. Read if `uid` is not passed. |
| `domain` | The same as `url`. Read if neither `uid` nor `url` is passed. |
| `flow` | Flow character code, the `code` field in the [flows API](api-flows.md) responses. |
| `fid` | Numeric flow ID. Read if `flow` is not passed or cannot be decoded. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The domain after attaching, fields below. |

Error codes:

- `not-found` - the domain does not exist, is not specified, or is not available in your workspace.
- `glue` - the flow does not exist or belongs to another owner.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Numeric domain ID. |
| `user` | ID of the owner user; `0` for a team domain. |
| `gang` | ID of the owner team; `0` for a personal domain. |
| `url` | Domain name. |
| `addr` | The name in punycode. |
| `flow` | Numeric ID of the attached flow; `0` if the domain is detached. |
| `code` | Flow character code; `false` if the domain is detached. |

**Request example:**

```bash
curl "https://domain.com/api/domains/glue.json?id={token}&uid=42&flow=1a2b3c4d5e6f7a8b"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 42,
        "user": 7,
        "gang": 0,
        "url": "promo.example.com",
        "addr": "promo.example.com",
        "flow": 18,
        "code": "1a2b3c4d5e6f7a8b"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "glue"
}
```

<a id="files"></a>
## List confirmation files

**User URL**: `https://domain.com/api/domains/files.json?id={token}`

**Team URL**: `https://domain.com/api/domains/files.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/files.json?id={token}&scope=admin`

Returns all the confirmation files of a domain with their content. A confirmation file is a small text file the tracker itself serves at the root of a domain, for example `https://promo.example.com/ads.txt`, so the domain needs no web server for it. The files are sorted by name, and the list is never split into pages.

Pass the domain in `uid`, `url` or `domain`, see [Identifying a domain](#ident).

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Domain ID. |
| `url` | Domain name. Read if `uid` is not passed. |
| `domain` | The same as `url`. Read if neither `uid` nor `url` is passed. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `total` | Number of files the domain has. |
| `data` | The files, keyed by numeric file ID. An empty array `[]` if the domain has no files. |

Error codes:

- `not-found` - the domain does not exist, is not specified, or is not available in your workspace.

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `id` | Numeric file ID. |
| `dom` | Numeric domain ID. |
| `user` | ID of the owner user; `0` for a team file. |
| `gang` | ID of the owner team; `0` for a personal file. |
| `name` | File name at the domain root, for example `ads.txt`. |
| `data` | File content. |

**Request example:**

```bash
curl "https://domain.com/api/domains/files.json?id={token}&uid=42"
```

**Successful response example:**

```json
{
    "status": "ok",
    "total": 2,
    "data": {
        "7": {
            "id": 7,
            "dom": 42,
            "user": 7,
            "gang": 0,
            "name": "ads.txt",
            "data": "google.com, pub-0000000000000000, DIRECT"
        },
        "8": {
            "id": 8,
            "dom": 42,
            "user": 7,
            "gang": 0,
            "name": "google1234567890.html",
            "data": "google-site-verification: google1234567890.html"
        }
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

<a id="confirm"></a>
## Create a confirmation file

**User URL**: `https://domain.com/api/domains/confirm.json?id={token}`

**Team URL**: `https://domain.com/api/domains/confirm.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/confirm.json?id={token}&scope=admin`

Creates a confirmation file at the root of a domain. If a file with this name already exists, there is no error: its content is replaced. The tracker serves the file on every request to the domain whose path equals the file name, for example `https://promo.example.com/ads.txt`, whether or not the domain is attached to a flow.

The content type of the response depends on the extension:

- `html` and `htm` - `text/html`;
- `js` - `text/javascript`;
- `json` - `application/json`;
- `css` - `text/css`;
- anything else - `text/plain`.

Pass the domain in `uid`, `url` or `domain`, see [Identifying a domain](#ident).

Request parameters:

| Field | Description |
| --- | --- |
| `uid` | Domain ID. |
| `url` | Domain name. Read if `uid` is not passed. |
| `domain` | The same as `url`. Read if neither `uid` nor `url` is passed. |
| `name`* | Required. File name, for example `ads.txt` or `google123.html`. |
| `data` | File content. Without it an empty file is created. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |

Before saving, `name` and `data` are cleaned:

- `name` loses every character except Latin letters, digits, `.`, `_` and `-`, and `.`, `-`, `_` are trimmed from both ends. There are no folders: the file always sits at the domain root.
- The extension, the part after the last dot, must be `txt`, `js`, `json`, `htm`, `html`, `css`, `xml` or `csv`, in any case. Otherwise, or if nothing is left of the name, you get the `bad-file` error.
- A name longer than 100 characters is cut, extension and all, so keep it within 100.
- `data` loses leading and trailing spaces and line breaks and is silently cut to 3500 bytes.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The created or updated file, fields below. |

Error codes:

- `not-found` - the domain does not exist, is not specified, or is not available in your workspace.
- `no-name` - `name` is missing or empty. This is checked before the name is cleaned.
- `bad-file` - after cleaning, the name or the extension is not acceptable, or the file could not be saved.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Numeric file ID. |
| `dom` | Numeric domain ID. |
| `user` | ID of the owner user; `0` for a team file. |
| `gang` | ID of the owner team; `0` for a personal file. |
| `name` | File name at the domain root. |
| `data` | File content as saved, that is, after cleaning (see above). |

**Request example:**

```bash
curl -d "name=ads.txt" --data-urlencode "data=google.com, pub-0000000000000000, DIRECT" "https://domain.com/api/domains/confirm.json?id={token}&uid=42"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 7,
        "dom": 42,
        "user": 7,
        "gang": 0,
        "name": "ads.txt",
        "data": "google.com, pub-0000000000000000, DIRECT"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-file"
}
```

<a id="change"></a>
## Change a confirmation file

**User URL**: `https://domain.com/api/domains/change.json?id={token}`

**Team URL**: `https://domain.com/api/domains/change.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/change.json?id={token}&scope=admin`

Renames a confirmation file, replaces its content, or both. Unlike [Create a confirmation file](#confirm), it only updates an existing file: if the new `name` is taken by another file of the same domain, it returns the `bad-file` error. To change only the content, pass the current name.

Pass the file by its numeric ID from [List confirmation files](#files) or [Create a confirmation file](#confirm): in `fid`, or in `file` if `fid` is not passed at all. No domain is needed; there is no `uid`, `url` or `domain` here.

Request parameters:

| Field | Description |
| --- | --- |
| `fid` | File ID. |
| `file` | The same as `fid`. Read only if `fid` is not passed. |
| `name`* | Required. New file name. |
| `data` | New file content. Always pass it: without `data` the file becomes empty. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |

`name` and `data` follow the same rules as in [Create a confirmation file](#confirm).

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The updated file, fields below. |

Error codes:

- `not-found` - the file does not exist, no ID is passed, or the file is not available in your workspace.
- `no-name` - `name` is missing or empty.
- `bad-file` - the name or the extension is not acceptable, the name is taken by another file of the same domain, or the file could not be saved.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Numeric file ID. |
| `dom` | Numeric domain ID. |
| `user` | ID of the owner user; `0` for a team file. |
| `gang` | ID of the owner team; `0` for a personal file. |
| `name` | File name at the domain root. |
| `data` | File content. |

**Request example:**

```bash
curl -d "fid=7" -d "name=ads.txt" --data-urlencode "data=google.com, pub-1111111111111111, DIRECT" "https://domain.com/api/domains/change.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 7,
        "dom": 42,
        "user": 7,
        "gang": 0,
        "name": "ads.txt",
        "data": "google.com, pub-1111111111111111, DIRECT"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-file"
}
```

<a id="remove"></a>
## Remove a confirmation file

**User URL**: `https://domain.com/api/domains/remove.json?id={token}`

**Team URL**: `https://domain.com/api/domains/remove.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/remove.json?id={token}&scope=admin`

Deletes one confirmation file; the domain and its other files stay. To delete a domain with all its files, call [Delete a domain](#del).

Pass the file by its numeric ID, as in [Change a confirmation file](#change): in `fid`, or in `file` if `fid` is not passed at all.

Request parameters:

| Field | Description |
| --- | --- |
| `fid` | File ID. |
| `file` | The same as `fid`. Read only if `fid` is not passed. |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The deleted file, fields below. |

Error codes:

- `not-found` - the file does not exist, no ID is passed, or the file is not available in your workspace.
- `bad-file` - the file could not be deleted.

Fields of `data`:

| Field | Description |
| --- | --- |
| `id` | Numeric file ID. |
| `dom` | Numeric domain ID. |
| `user` | ID of the owner user; `0` for a team file. |
| `gang` | ID of the owner team; `0` for a personal file. |
| `name` | File name at the domain root. |

The content of the deleted file is not returned: unlike the other file functions, `data` has no `data` field.

**Request example:**

```bash
curl "https://domain.com/api/domains/remove.json?id={token}&fid=8"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 8,
        "dom": 42,
        "user": 7,
        "gang": 0,
        "name": "google1234567890.html"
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

<a id="dns"></a>
## DNS records for a domain

**User URL**: `https://domain.com/api/domains/dns.json?id={token}`

**Team URL**: `https://domain.com/api/domains/dns.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/domains/dns.json?id={token}&scope=admin`

Returns the parking IP addresses and the DNS records to create at your registrar so that a domain points to the tracker. The function only reads: no domain is added or changed.

The addresses depend on where you park your domains, see [Where to park?](../docs/en/domain.md#ip). The first that exists is used: your team's storage or PrivateFlare, then your personal one, then the tracker's central server. For `scope=gang`, the settings of your own account are used.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang` or `admin`, see [Workspaces and owners](#scopes). |
| `user` | For `scope=admin`: required, ID of the user whose parking addresses you want. For `scope=gang` it is not needed. If passed, it must be a member of your team, otherwise you get the `scope` error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Parking addresses and DNS records, fields below. |

Error codes:

- `scope` - the workspace is not available to you: you are not a team lead (`scope=gang`) or not an administrator (`scope=admin`), your account is blocked, or for `scope=gang` the `user` is not on your team.
- `no-user` - `scope=admin` without `user`.

Fields of `data`:

| Field | Description |
| --- | --- |
| `ips` | Parking IP addresses, IPv4 and IPv6, as a list of strings. An empty list if there are none. |
| `records` | DNS records to create, fields below. An empty list if there are no addresses. At most one `A` and one `AAAA` record: if there are several addresses of one kind, each call returns a random one. |

Fields of a `records` item:

| Field | Description |
| --- | --- |
| `name` | Record name, always `@`, the domain root. |
| `type` | Record type: `A` for an IPv4 address, `AAAA` for an IPv6 address. |
| `value` | IP address the record points to. |

**Request example:**

```bash
curl "https://domain.com/api/domains/dns.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "ips": ["203.0.113.10", "2001:db8::10"],
        "records": [
            { "name": "@", "type": "A", "value": "203.0.113.10" },
            { "name": "@", "type": "AAAA", "value": "2001:db8::10" }
        ]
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
