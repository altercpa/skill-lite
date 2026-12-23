# Domains API

The domain functions let you park domains in the tracker, check their status, attach them to flows and place confirmation files on them. To learn how to park a domain and set up its DNS zone, read [Domain parking](../docs/en/domain.md).

The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Domain list](#list) | Find domains and see their status and registration dates |
| [Add a domain](#add) | Park a new domain |
| [Check a domain](#check) | Check right now whether a domain is parked |
| [Delete a domain](#del) | Delete a domain from the tracker |
| [Attach a domain to a flow](#glue) | Open a flow on the main page of a domain |
| [List confirmation files](#files) | Get the files of a domain and their contents |
| [Create a confirmation file](#confirm) | Place `ads.txt` or a verification file on a domain |
| [Change a confirmation file](#change) | Change the name or contents of a file |
| [Delete a confirmation file](#remove) | Delete one file of a domain |
| [DNS records for a domain](#dns) | Find out which IP addresses to park domains on |

<a id="rules"></a>
## Good to know

- You can specify a domain by its numeric ID in the `uid` field or by its name in the `url` field. A confirmation file can be specified only by its numeric ID in the `fid` field.
- You can pass a domain name with the protocol and path: the tracker removes them itself. The `www` subdomain is not used and is removed as well.
- Domains with national characters are stored in two forms: `bücher.example` in the `url` field and `xn--bcher-kva.example` in the `addr` field.
- A domain belongs to either a user or a team. The team address gives access only to team domains, not to the personal domains of members.

<a id="domain"></a>
## Domain data

The list and check functions return a domain with the same fields:

| Field | Description |
| --- | --- |
| `uid` | Numeric domain ID. |
| `url` | Domain name. |
| `addr` | Domain name in punycode. |
| `ip` | IP address from which the domain responded to the last successful check. An empty string if there has been no such check yet. |
| `user` | ID of the domain owner, `0` for a team domain. |
| `gang` | ID of the team that owns the domain, `0` for a personal domain. |
| `flow` | Numeric ID of the attached flow, `0` if no flow is attached. |
| `status` | Numeric [domain status](#statuses). |
| `stage` | [Domain status](#statuses) as a word. |
| `time` | Time when the domain was added, as a Unix timestamp. |
| `created` | Domain registration date as a number in `YYYYMMDD` format, `0` if unknown. |
| `expires` | Registration expiry date in the same format, `0` if unknown. Some domain zones do not disclose it. |
| `isok` | Registration state: `0` - no information, `1` - the domain is delegated, `2` - there are problems. |

<a id="record"></a>
## Confirmation file data

A confirmation file is a small text file that the tracker serves at the root of a domain, for example `https://promo.example.com/ads.txt`. Ad networks and search engines use it to verify that the domain is yours. The file functions return these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric file ID. |
| `dom` | Numeric domain ID. |
| `user` | ID of the file owner, `0` for a team file. |
| `gang` | ID of the team that owns the file, `0` for a personal file. |
| `name` | File name. |
| `data` | File contents. Not returned when you delete the file. |

<a id="list"></a>
## domains/list - Domain list

**Method**: GET, POST

- User: `https://domain.com/api/domains/list.json?id={token}`
- Team: `https://domain.com/api/domains/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/list.json?id={token}&scope=admin`

Returns the list of parked domains with their statuses, registration dates and attached flows.

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Numeric domain ID. |
| `url` | string | — | Domain name or part of it. |
| `addr` | string | — | Domain name in punycode, or part of it. |
| `ip` | string | — | IP address from which the domain responded to the last successful check. |
| `status` | int | — | Numeric [domain status](#statuses). |
| `flow` | string | — | Character code of the attached flow. |
| `fid` | int | — | Numeric ID of the attached flow, `0` - domains without a flow. |
| `page` | int | — | Page number, default `1`. |
| `show` | int | — | Domains per page, default `0`: all domains at once. |
| `user` | int | — | Administrator only: ID of the user whose domains you need. |
| `gang` | int | — | Administrator only: ID of the team whose domains you need. |

In the team workspace, do not pass `user`: a team domain belongs to the whole team, so the list for a single member is always empty.

<a id="list-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/list.json?id={token}' \
  --data-urlencode 'status=2' \
  --data-urlencode 'show=20'
```

<a id="list-response"></a>
### Response

```json
{
  "status": "ok",
  "total": 1,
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
    }
  }
}
```

| Field | Description |
| --- | --- |
| `total` | Total number of domains that match the request. |
| `page` | Page number. |
| `show` | Domains per page, `0` - all domains at once. |
| `data` | The domains, keyed by numeric domain ID. The fields are listed in [Domain data](#domain). |

<a id="add"></a>
## domains/add - Add a domain

**Method**: GET, POST

- User: `https://domain.com/api/domains/add.json?id={token}`
- Team: `https://domain.com/api/domains/add.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/add.json?id={token}&scope=admin`

Adds a new domain to the tracker. To make the domain work, set up its DNS zone at your registrar. To get the records you need, use [DNS records for a domain](#dns). The tracker checks the domain automatically, but you can also run a [check](#check) yourself.

<a id="add-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `url` | string | yes | Domain name. |
| `user` | int | — | Administrator only: ID of the user who will own the domain. |
| `gang` | int | — | Administrator only: ID of the team that will own the domain. |

As an administrator, you must specify the domain owner: a user in the `user` field or a team in the `gang` field.

<a id="add-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/add.json?id={token}' \
  --data-urlencode 'url=landing.example.net'
```

<a id="add-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Data of the new domain, the fields are listed below. |

Inside `data`, the domain is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric domain ID. |
| `user` | ID of the domain owner, `0` for a team domain. |
| `gang` | ID of the team that owns the domain, `0` for a personal domain. |
| `url` | Domain name. |
| `addr` | Domain name in punycode. |

<a id="add-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-user` | The owner of the new domain is missing. | Pass the owner's ID in the `user` or `gang` field. |
| `no-url` | The domain name is missing. |  |
| `bad-url` | Invalid domain name. |  |
| `bad-domain` | This name cannot be parked: it is an IP address, the tracker's system domain or a name with invalid characters. |  |
| `duplicate` | This domain has already been added to the tracker by you or another user. |  |

<a id="check"></a>
## domains/check - Check a domain

**Method**: GET, POST

- User: `https://domain.com/api/domains/check.json?id={token}`
- Team: `https://domain.com/api/domains/check.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/check.json?id={token}&scope=admin`

Checks whether the domain is connected to the tracker and returns its updated data. Pass the domain in the `uid` or `url` field. If the domain does not respond, the check can take up to a minute, so allow for this in your script settings.

The tracker checks all domains automatically every few hours. Do not check the same domain more often than once every 15 minutes.

<a id="check-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Numeric domain ID. |
| `url` | string | — | Domain name, used instead of `uid`. Aliases: domain |

<a id="check-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/check.json?id={token}' \
  --data-urlencode 'uid=42'
```

<a id="check-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | [Domain data](#domain) after the check. The check result is in the `status` and `stage` fields. |

<a id="check-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `not-found` | The domain is missing from the request, does not exist or is not yours. |

<a id="del"></a>
## domains/del - Delete a domain

**Method**: GET, POST

- User: `https://domain.com/api/domains/del.json?id={token}`
- Team: `https://domain.com/api/domains/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/del.json?id={token}&scope=admin`

Deletes a domain from the tracker together with all its confirmation files. Pass the domain in the `uid` or `url` field. Flows that had this domain selected in their settings switch to the tracker's system domain.

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Numeric domain ID. |
| `url` | string | — | Domain name, used instead of `uid`. Aliases: domain |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/del.json?id={token}' \
  --data-urlencode 'url=landing.example.net'
```

<a id="del-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Data of the deleted domain, with the same fields as when you [add a domain](#add-response). |

<a id="del-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `not-found` | The domain is missing from the request, does not exist or is not yours. |
| `bad-domain` | The domain could not be deleted. |

<a id="glue"></a>
## domains/glue - Attach a domain to a flow

**Method**: GET, POST

- User: `https://domain.com/api/domains/glue.json?id={token}`
- Team: `https://domain.com/api/domains/glue.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/glue.json?id={token}&scope=admin`

Attaches a flow to the main page of a domain. Pass the domain in the `uid` or `url` field, and the flow in the `flow` or `fid` field. You can attach the same flow to any number of domains, but each domain can have only one flow.

A personal domain can be attached only to its owner's flow, a team domain only to flows of that team's members. To detach a domain, pass `fid` with the value `0`.

> [!WARNING]
> **Important!** If you do not pass a flow or its character code contains a mistake, the domain is detached from its current flow. Check the `flow` field in the response.

<a id="glue-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Numeric domain ID. |
| `url` | string | — | Domain name, used instead of `uid`. Aliases: domain |
| `flow` | string | — | Flow character code. |
| `fid` | int | — | Numeric flow ID, used instead of `flow`. |

<a id="glue-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/glue.json?id={token}' \
  --data-urlencode 'uid=42' \
  --data-urlencode 'flow=1a2b3c4d5e6f7a8b'
```

<a id="glue-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Data of the domain with the attached flow, the fields are listed below. |

Inside `data`, the domain is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Numeric domain ID. |
| `user` | ID of the domain owner, `0` for a team domain. |
| `gang` | ID of the team that owns the domain, `0` for a personal domain. |
| `url` | Domain name. |
| `addr` | Domain name in punycode. |
| `flow` | Numeric ID of the attached flow, `0` if the domain is detached. |
| `code` | Character code of the attached flow, `false` if the domain is detached. |

<a id="glue-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `not-found` | The domain is missing from the request, does not exist or is not yours. |
| `glue` | The flow does not exist or does not belong to the domain owner. |

<a id="files"></a>
## domains/files - List confirmation files

**Method**: GET, POST

- User: `https://domain.com/api/domains/files.json?id={token}`
- Team: `https://domain.com/api/domains/files.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/files.json?id={token}&scope=admin`

Returns all confirmation files of a domain with their contents. Pass the domain in the `uid` or `url` field.

<a id="files-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Numeric domain ID. |
| `url` | string | — | Domain name, used instead of `uid`. Aliases: domain |

<a id="files-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/files.json?id={token}' \
  --data-urlencode 'uid=42'
```

<a id="files-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `total` | Number of files on the domain. |
| `data` | The files, keyed by numeric file ID. The fields are listed in [Confirmation file data](#record). |

<a id="files-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `not-found` | The domain is missing from the request, does not exist or is not yours. |

<a id="confirm"></a>
## domains/confirm - Create a confirmation file

**Method**: GET, POST

- User: `https://domain.com/api/domains/confirm.json?id={token}`
- Team: `https://domain.com/api/domains/confirm.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/confirm.json?id={token}&scope=admin`

Creates a confirmation file at the root of a domain. Pass the domain in the `uid` or `url` field. If a file with this name already exists, its contents are replaced.

<a id="confirm-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Numeric domain ID. |
| `url` | string | — | Domain name, used instead of `uid`. Aliases: domain |
| `name` | string | yes | File name, for example `ads.txt`, up to 100 characters. |
| `data` | string | — | File contents, up to 3500 bytes. |

A file name may contain Latin letters, digits, dot, hyphen and underscore. Allowed extensions: `txt`, `html`, `htm`, `js`, `json`, `css`, `xml` and `csv`.

> [!WARNING]
> **Important!** Contents longer than 3500 bytes are cut off without an error message. If you place a large `ads.txt`, compare the `data` field in the response with your file.

<a id="confirm-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/confirm.json?id={token}' \
  --data-urlencode 'uid=42' \
  --data-urlencode 'name=ads.txt' \
  --data-urlencode 'data=google.com, pub-0000000000000000, DIRECT'
```

<a id="confirm-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | [Confirmation file data](#record) after saving. |

<a id="confirm-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `not-found` | The domain is missing from the request, does not exist or is not yours. |
| `no-name` | The file name is missing. |
| `bad-file` | Invalid file name or extension, or the domain already has this file with the same contents. |

<a id="change"></a>
## domains/change - Change a confirmation file

**Method**: GET, POST

- User: `https://domain.com/api/domains/change.json?id={token}`
- Team: `https://domain.com/api/domains/change.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/change.json?id={token}&scope=admin`

Changes the name and contents of an existing confirmation file. You do not need to specify the domain: the file ID from the [list of files](#files) is enough. If you change only the contents, pass the current file name in the `name` field.

> [!WARNING]
> **Important!** Always pass the contents in the `data` field, even if you change only the name. Without it the file becomes empty.

<a id="change-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `fid` | int | yes | Numeric file ID. Aliases: file |
| `name` | string | yes | New file name, with the same rules as when you [create a file](#confirm-params). |
| `data` | string | — | New file contents, up to 3500 bytes. |

<a id="change-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/change.json?id={token}' \
  --data-urlencode 'fid=7' \
  --data-urlencode 'name=ads.txt' \
  --data-urlencode 'data=google.com, pub-1111111111111111, DIRECT'
```

<a id="change-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | [Confirmation file data](#record) after the change. |

<a id="change-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `not-found` | The file is missing from the request, does not exist or is not yours. |
| `no-name` | The file name is missing. |
| `bad-file` | Invalid file name or extension, or the domain already has another file with this name. |

<a id="remove"></a>
## domains/remove - Delete a confirmation file

**Method**: GET, POST

- User: `https://domain.com/api/domains/remove.json?id={token}`
- Team: `https://domain.com/api/domains/remove.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/remove.json?id={token}&scope=admin`

Deletes one confirmation file. The domain and its other files do not change.

<a id="remove-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `fid` | int | yes | Numeric file ID. Aliases: file |

<a id="remove-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/remove.json?id={token}' \
  --data-urlencode 'fid=8'
```

<a id="remove-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | [Data of the deleted file](#record) without its contents. |

<a id="remove-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `not-found` | The file is missing from the request, does not exist or is not yours. |
| `bad-file` | The file could not be deleted. |

<a id="dns"></a>
## domains/dns - DNS records for a domain

**Method**: GET, POST

- User: `https://domain.com/api/domains/dns.json?id={token}`
- Team: `https://domain.com/api/domains/dns.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/domains/dns.json?id={token}&scope=admin`

Returns the parking IP addresses and the DNS records to create for a domain at your registrar or in CloudFlare. The records are the same for all your domains, so you do not need to specify a domain.

The addresses depend on [where you park your domains](../docs/en/domain.md#ip): the site storage, PrivateFlare nodes or the central tracker server. Team settings take priority over your personal ones.

<a id="dns-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user whose records you need. Always pass it in the administrator workspace. |

<a id="dns-request"></a>
### Request

```bash
curl 'https://domain.com/api/domains/dns.json?id={token}'
```

<a id="dns-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "ips": [
      "203.0.113.10",
      "2001:db8::10"
    ],
    "records": [
      {
        "name": "@",
        "type": "A",
        "value": "203.0.113.10"
      },
      {
        "name": "@",
        "type": "AAAA",
        "value": "2001:db8::10"
      }
    ]
  }
}
```

| Field | Description |
| --- | --- |
| `data` | Parking addresses and records, the fields are listed below. |

Inside `data`, there are these fields:

| Field | Description |
| --- | --- |
| `ips` | Array of all IP addresses you can park domains on. |
| `records` | Array of DNS records, the fields are listed below. If there are several addresses, a record gets a random one of them. |

Inside `records`, each DNS record is an object with these fields:

| Field | Description |
| --- | --- |
| `name` | Record name: `@` is the domain root. For a subdomain, put its name there instead. |
| `type` | Record type: `A` for an IPv4 address, `AAAA` for an IPv6 address. |
| `value` | IP address the record must point to. |

<a id="dns-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-user` | The user whose records you need is missing. | Pass their ID in the `user` field. |

<a id="statuses"></a>
## Domain statuses

The `status` field contains the numeric domain status, and the `stage` field contains the same status as a word:

| Value | Description |
| --- | --- |
| `0` or `wait` | Waiting: the domain has been added but not checked yet. |
| `1` or `active` | Working: the domain is connected and works over HTTP. |
| `2` or `ok` | OK + SSL: the domain is connected and has an SSL certificate. |
| `3` or `error` | Error: the domain does not respond to the check. If it does not start working within 15 days, the tracker deletes it. |
| `4` or `wrong` | Wrong! The domain responds from a different IP address than during the previous check, for example after a move to another server. This is a normal working status. |

The `status` parameter of the [domain list](#list) accepts only numeric values.
