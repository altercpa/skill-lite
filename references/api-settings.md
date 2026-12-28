# Settings API

Settings functions cover the state of your account and the tracker settings: site storage, domain notifications, goals and events. The token, request format, errors and workspaces are described on the [API interface](api.md) page.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Account status](#status) | Check the token, get the postback key and the flow limit |
| [Tracker settings](#config) | Get the settings of the storage, notifications, goals and events |
| [Change settings](#reconf) | Change these settings |

<a id="status"></a>
## tracker/status - Account status

**Method**: GET, POST

**URL**: `https://domain.com/api/tracker/status.json?id={token}`

Returns the state of your account in the tracker and the postback key. This is a quick way to check your token. The function has no additional parameters.

<a id="status-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Account data. Its fields are described below. |

The `data` field is an object with these fields:

| Field | Description |
| --- | --- |
| `user` | Your user ID. |
| `create` | `true` if you can create new flows, `false` if your subscription has expired or you have reached the flow limit. |
| `allow` | `true` if you may use the tracker and the API, `false` if not. |
| `avail` | Maximum number of flows, `0` - no limit. |
| `exist` | Number of flows that count against the limit. On a team plan, the flows of the whole team count. On trackers without paid plans, the value is always `0`. |
| `token` | Postback key for the [postback](api-tracker.md#postback) address. |
| `postback` | Ready-made postback address with your key. Add the parameters you need. |

<a id="config"></a>
## tracker/config - Tracker settings

**Method**: GET, POST

- User: `https://domain.com/api/tracker/config.json?id={token}`
- Team: `https://domain.com/api/tracker/config.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/tracker/config.json?id={token}&scope=admin`

Returns the tracker settings: site storage, domain notifications, goals and events. A team has its own storage and notification settings, but each user sets up their own goals and events.

<a id="config-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user whose settings you need. |
| `gang` | int | — | Administrator only: ID of the team whose settings you need. |

In the administrator workspace (`scope=admin`), pass exactly one of these parameters. In the team workspace (`scope=gang`), do not pass `user`: the function works only with the settings of the team itself, not of its members.

<a id="config-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Tracker settings. Their fields are described below. |

The `data` field is an object with these fields:

| Field | Description |
| --- | --- |
| `user` | ID of the user who owns the settings, or `0` for team settings. |
| `gang` | ID of the team that owns the settings, or `0` for user settings. |
| `storage` | Use the [local site storage](../docs/en/sites.md). |
| `domain` | Main domain of the storage. |
| `control` | Storage control address: the IP or domain of the server with the protocol, for example `http://203.0.113.10/`. |
| `key` | Storage control key. |
| `ips` | IP addresses for domain parking, for example when you work through a proxy or PrivateFlare. |
| `pf` | Sync parked domains with PrivateFlare. |
| `pfkey` | PrivateFlare API key. |
| `pfnodes` | Get the IP addresses of the parking nodes automatically. |
| `pfcache` | PrivateFlare caching mode: `0` - off, `1` - only static files without parameters (default), `2` - advanced, with parameters. |
| `pfimgcv` | Convert images to WEBP. |
| `pfminif` | Minify resources automatically. |
| `pfhttps` | Redirect to HTTPS automatically. |
| `domem` | Report domain status changes by email. |
| `domeme` | Send the list of expiring domains by email every night. |
| `domtg` | Report domain status changes in Telegram. |
| `domtge` | Report expiring domains in Telegram. |
| `domtgk` | Token of the bot that sends notifications to Telegram. |
| `domtgc` | ID of the Telegram chat that receives the notifications. |
| `g1a`…`g5a` | Whether the [goal](../docs/en/goal.md) with this number, from 1 to 5, is used. |
| `g1c`…`g5c` | Goal code for the `goal` parameter of the [postback](api-tracker.md#postback). |
| `g1n`…`g5n` | Goal name. |
| `e1a`…`e5a` | Whether the [event](../docs/en/event.md) with this number, from 1 to 5, is used. |
| `e1c`…`e5c` | Event code. |
| `e1n`…`e5n` | Event name. |

The PrivateFlare fields are present only if the tracker administrator lets users set up PrivateFlare themselves.

<a id="config-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `scope` | A team lead passed the `user` parameter in the team workspace, or an administrator specified neither a user nor a team, or both at once. |  |
| `not-found` | No user or team with this ID was found. |  |
| `payment-required` | Your subscription has expired. | Renew your subscription. |

<a id="reconf"></a>
## tracker/reconf - Change settings

**Method**: GET, POST

- User: `https://domain.com/api/tracker/reconf.json?id={token}`
- Team: `https://domain.com/api/tracker/reconf.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/tracker/reconf.json?id={token}&scope=admin`

Changes the [tracker settings](#config). Pass at least one field. The other settings stay unchanged.

<a id="reconf-params"></a>
### Parameters

**Site storage**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `storage` | bool | — | Use the [local site storage](../docs/en/sites.md). |
| `domain` | string | — | Main domain of the storage. |
| `control` | string | — | Storage control address: the IP or domain of the server with the protocol, for example `http://203.0.113.10/`. |
| `key` | string | — | Storage control key. |
| `ips` | string | — | IP addresses for domain parking, for example when you work through a proxy or PrivateFlare. |

**PrivateFlare**

Available only if the tracker administrator lets users set up PrivateFlare themselves.

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `pf` | bool | — | Sync parked domains with PrivateFlare. |
| `pfkey` | string | — | PrivateFlare API key. |
| `pfnodes` | bool | — | Get the IP addresses of the parking nodes automatically. |
| `pfcache` | int | — | PrivateFlare caching mode: `0` - off, `1` - only static files without parameters (default), `2` - advanced, with parameters. |
| `pfimgcv` | bool | — | Convert images to WEBP. |
| `pfminif` | bool | — | Minify resources automatically. |
| `pfhttps` | bool | — | Redirect to HTTPS automatically. |

**Domain notifications**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `domem` | bool | — | Report domain status changes by email. |
| `domeme` | bool | — | Send the list of expiring domains by email every night. |
| `domtg` | bool | — | Report domain status changes in Telegram. |
| `domtge` | bool | — | Report expiring domains in Telegram. |
| `domtgk` | string | — | Token of the bot that sends notifications to Telegram. |
| `domtgc` | string | — | ID of the Telegram chat that receives the notifications. |

**Goals and events**

Available in user settings only: teams do not have these fields.

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `g1a`, `g2a`, `g3a`, `g4a`, `g5a` | bool | — | Use the [goal](../docs/en/goal.md) with this number. |
| `g1c`, `g2c`, `g3c`, `g4c`, `g5c` | string | — | Goal code: Latin letters, digits and the characters `-`, `_`, `.`. |
| `g1n`, `g2n`, `g3n`, `g4n`, `g5n` | string | — | Goal name. |
| `e1a`, `e2a`, `e3a`, `e4a`, `e5a` | bool | — | Use the [event](../docs/en/event.md) with this number. |
| `e1c`, `e2c`, `e3c`, `e4c`, `e5c` | string | — | Event code: Latin letters, digits and the characters `-`, `_`, `.`. |
| `e1n`, `e2n`, `e3n`, `e4n`, `e5n` | string | — | Event name. |

**Workspace**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | — | Administrator only: ID of the user whose settings you change. |
| `gang` | int | — | Administrator only: ID of the team whose settings you change. |

In the administrator workspace (`scope=admin`), pass exactly one of these parameters. In the team workspace (`scope=gang`), do not pass `user`: the function works only with the settings of the team itself, not of its members.

<a id="reconf-request"></a>
### Request

```bash
curl 'https://domain.com/api/tracker/reconf.json?id={token}' \
  --data-urlencode 'domem=1' \
  --data-urlencode 'g1a=1' \
  --data-urlencode 'g1c=reg'
```

<a id="reconf-response"></a>
### Response

Returns all the settings after the change, in the same form as [Tracker settings](#config).

Duplicate goal code

```json
{
  "status": "error",
  "error": "duplicate-goal",
  "slots": [
    1,
    2
  ]
}
```

| Field | Description |
| --- | --- |
| `slots` | Numbers of the two goals or events with the same code. |

<a id="reconf-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-params` | No settings field was passed. |  |
| `bad-control` | The storage control address is wrong. |  |
| `bad-pfcache` | The PrivateFlare caching mode is wrong. |  |
| `duplicate-goal` | Another goal already has this code, even if that goal is turned off. |  |
| `duplicate-event` | Another event that is turned on already has this code. |  |
| `scope` | A team lead passed the `user` parameter in the team workspace, or an administrator specified neither a user nor a team, or both at once. |  |
| `not-found` | No user or team with this ID was found. |  |
| `payment-required` | Your subscription has expired. | Renew your subscription. |
