# Team API

The team functions let you create an affiliate team, join one, and manage its members and settings. To learn how teams work, read [Teamwork](../docs/en/team.md).

The token, request format, errors and workspaces are described on the [API interface](api.md) page.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Get the team](#info) | Get the team settings, the member list and the join link |
| [Create a team](#make) | Create your own team and become its team lead |
| [Join a team](#join) | Join a team with its join key |
| [Leave the team](#leave) | Stop being a member of the team |
| [Change the settings](#edit) | Set the team's name, description, member access and list of team leads |
| [Remove a member](#kick) | Remove a member from the team |
| [New join key](#reset) | Replace the join link |
| [Delete the team](#del) | Delete the team together with its sites and domains |

<a id="rules"></a>
## Good to know

- The functions always work with the team you are in. You need to specify a team ID only when you [join](#join) one.
- All team leads have equal rights to manage the team, including the right to take the role away from other team leads and to remove them from the team.
- From the moment a member joins the team, their clicks and leads are available to the team leads. All the traffic they sent while in the team remains available even after they leave.
- The tracker administrator can hide a team. You cannot manage or leave such a team: the functions return the `hidden` error.
- The team's leads, clicks and statistics are described on the [Traffic statistics API](api-stats.md) page, its postback on the [Postbacks API](api-tracker.md#postback) page, and its ad spend on the [Ad spend import API](api-adv.md#spend) page.

<a id="record"></a>
## Team data

The functions that get, create or join a team, change its settings or remove a member return the team card in the `data` field:

| Field | Description |
| --- | --- |
| `id` | Team ID. |
| `name` | Team name. |
| `boss` | A technical ID of one of the team leads, kept for convenience and compatibility, `0` if there is none. It has no meaning for rights or work. |
| `admin` | `true` if you are a team lead, `false` if not. |
| `hide` | `true` if the administrator has hidden the team, `false` if not. |
| `home` | Show members the team main page. |
| `users` | Show members the member list. |
| `stats` | Give members shared access to the team statistics. |
| `filter` | Give members shared access to the [team blacklists](../docs/en/team.md#blacklist). |
| `descr` | Team description in HTML. |
| `members` | Array of members, the fields are described below. |
| `key` | Join key. Team leads only. |
| `url` | Join link to send to a future member. Team leads only. |

Team leads get the full card. Other members get the `descr` field if the `home` setting is on, and the `members` field if both `home` and `users` are on. The card of a hidden team contains only the fields from `id` to `filter`.

Each member in the `members` field is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | User ID. |
| `name` | User name. |
| `mail` | User email. |
| `admin` | Whether the member is a team lead. Team leads only. |
| `boss` | A technical flag kept for convenience and compatibility: `true` for the member whose ID is in the team's `boss` field. It has no meaning for rights or work. Team leads only. |
| `ban` | Whether the member's account is blocked. Team leads only. |
| `inactive` | `true` if the member's account is not activated, `false` if it is. Team leads only. |

<a id="info"></a>
## gangs/info - Get the team

**Method**: GET, POST

**URL**: `https://domain.com/api/gangs/info.json?id={token}`

Returns the card of your team. If you are not in a team, the function tells you whether you can create one.

<a id="info-request"></a>
### Request

```bash
curl 'https://domain.com/api/gangs/info.json?id={token}'
```

<a id="info-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 3,
    "name": "Night shift",
    "boss": 7,
    "admin": true,
    "hide": false,
    "home": true,
    "users": true,
    "stats": false,
    "filter": true,
    "descr": "<p>Our team</p>",
    "members": [
      {
        "id": 7,
        "name": "Anna",
        "mail": "anna@example.com",
        "admin": true,
        "boss": true,
        "ban": false,
        "inactive": false
      }
    ],
    "key": "3f9c1a7b5d2e48069b1c4a8e7f0d2c6a",
    "url": "https://domain.com/gang-join/3/3f9c1a7b5d2e48069b1c4a8e7f0d2c6a"
  }
}
```

You are not in a team

```json
{
  "status": "ok",
  "data": {
    "id": 0,
    "make": true
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Team data](#record). If you are not in a team, it contains only the `id` and `make` fields. |

If you are not in a team, the `data` field contains:

| Field | Description |
| --- | --- |
| `id` | Always `0`. |
| `make` | Whether users are allowed to create teams on this tracker. |

<a id="make"></a>
## gangs/make - Create a team

**Method**: GET, POST

**URL**: `https://domain.com/api/gangs/make.json?id={token}`

Creates a new team and makes you its team lead. Members of a new team can see the main page, the member list and the blacklists right away, but not the statistics. You can change this in the [settings](#edit).

<a id="make-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | yes | Team name, up to 100 characters. |

<a id="make-request"></a>
### Request

```bash
curl 'https://domain.com/api/gangs/make.json?id={token}' \
  --data-urlencode 'name=Night shift'
```

<a id="make-response"></a>
### Response

Returns the card of the new team in the same form as [Get the team](#info).

<a id="make-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `exists` | You are already in a team. | Leave your current team first. |
| `hidden` | Users are not allowed to create teams on this tracker. | Contact the tracker administrator. |
| `bad-name` | The team name is missing or too long. |  |

<a id="join"></a>
## gangs/join - Join a team

**Method**: GET, POST

**URL**: `https://domain.com/api/gangs/join.json?id={token}`

Adds you to a team by its ID and join key. You can find both in the join link your team lead sent you: it ends with `/gang-join/{gang}/{key}`.

> [!WARNING]
> **Important!** From the moment you join, all your clicks and leads are available to the team leads. You [cannot always](#leave) leave the team on your own.

<a id="join-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `gang` | int | yes | Team ID. |
| `key` | string | yes | Join key. |

<a id="join-request"></a>
### Request

```bash
curl 'https://domain.com/api/gangs/join.json?id={token}' \
  --data-urlencode 'gang=3' \
  --data-urlencode 'key=3f9c1a7b5d2e48069b1c4a8e7f0d2c6a'
```

<a id="join-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 3,
    "name": "Night shift",
    "boss": 7,
    "admin": false,
    "hide": false,
    "home": true,
    "users": true,
    "stats": false,
    "filter": true,
    "descr": "<p>Our team</p>",
    "members": [
      {
        "id": 7,
        "name": "Anna",
        "mail": "anna@example.com"
      },
      {
        "id": 12,
        "name": "Boris",
        "mail": "boris@example.com"
      }
    ]
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Team data](#record) available to a member. |

<a id="join-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `exists` | You are already in a team. | Leave your current team first. |
| `no-gang` | No team with this ID was found. |  |
| `bad-key` | The join key is missing or incorrect. | Ask your team lead for a new link. |

<a id="leave"></a>
## gangs/leave - Leave the team

**Method**: GET, POST

**URL**: `https://domain.com/api/gangs/leave.json?id={token}`

Removes you from the team. Only regular members can leave on their own, and only if the team's `home` setting is on. A team lead must first be [removed from the role](#edit) by another team lead. If you are the only team lead, first [appoint](#edit) another one or [delete the team](#del).

<a id="leave-request"></a>
### Request

```bash
curl 'https://domain.com/api/gangs/leave.json?id={token}'
```

<a id="leave-response"></a>
### Response

```json
{
  "status": "ok"
}
```

<a id="leave-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-gang` | You are not in a team. |  |
| `hidden` | The tracker administrator has hidden the team. | Contact the tracker administrator. |
| `access` | The `home` setting is turned off in the team. | Ask a team lead to remove you from the team. |
| `admin` | You are a team lead. | Ask another team lead to take the role away from you. If you are the only one, appoint another first. |

<a id="edit"></a>
## gangs/edit - Change the settings

**Method**: GET, POST

**URL**: `https://domain.com/api/gangs/edit.json?id={token}`

Changes the team settings. Available to team leads only. Parameters you do not pass keep their values.

> [!WARNING]
> **Important!** The `admin` parameter replaces the whole list of team leads. To appoint another one, list them together with all the current team leads, otherwise the current ones lose their rights.

<a id="edit-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | — | Team name, up to 100 characters. |
| `descr` | string | — | Team description in HTML. Text formatting, lists, tables, links, images and YouTube, Vimeo and Dailymotion videos are kept, everything else is removed. An empty value deletes the description. |
| `home` | bool | — | Show members the team main page. If this is off, members cannot [leave the team](#leave) on their own. |
| `users` | bool | — | Show members the member list. |
| `stats` | bool | — | Let all members see the team statistics in their account. |
| `filter` | bool | — | Let all members use the [team blacklists](../docs/en/team.md#blacklist). |
| `admin` | list | — | List of team lead IDs, passed as an array or a comma-separated string, for example `12,15`. You always stay a team lead, so an empty value leaves you as the only one. |

<a id="edit-request"></a>
### Request

```bash
curl 'https://domain.com/api/gangs/edit.json?id={token}' \
  --data-urlencode 'stats=1' \
  --data-urlencode 'admin=12,15'
```

<a id="edit-response"></a>
### Response

Returns the updated team card in the same form as [Get the team](#info).

<a id="edit-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-gang` | You are not in a team. |  |
| `access` | You are not a team lead. |  |
| `hidden` | The tracker administrator has hidden the team. | Contact the tracker administrator. |
| `bad-name` | The team name is empty or too long. |  |
| `no-member` | One of the users in the `admin` list is not in your team. |  |
| `too-many` | Too many team leads are listed. | Shorten the `admin` list. |
| `no-data` | No parameters to change were passed. |  |

<a id="kick"></a>
## gangs/kick - Remove a member

**Method**: GET, POST

**URL**: `https://domain.com/api/gangs/kick.json?id={token}`

Removes a member from the team. Available to team leads only. If the member was a team lead, they lose that role as well. The clicks and leads the member received while in the team remain available to the team leads.

<a id="kick-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `user` | int | yes | ID of a team member. |

<a id="kick-request"></a>
### Request

```bash
curl 'https://domain.com/api/gangs/kick.json?id={token}' \
  --data-urlencode 'user=12'
```

<a id="kick-response"></a>
### Response

Returns the updated team card in the same form as [Get the team](#info).

<a id="kick-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-gang` | You are not in a team. |  |
| `access` | You are not a team lead. |  |
| `hidden` | The tracker administrator has hidden the team. | Contact the tracker administrator. |
| `no-member` | No member is specified, or the user is not in your team. |  |
| `self` | You cannot remove yourself from the team. |  |

<a id="reset"></a>
## gangs/reset - New join key

**Method**: GET, POST

**URL**: `https://domain.com/api/gangs/reset.json?id={token}`

Creates a new join key. Available to team leads only. Links sent earlier stop working, but the members stay in the team. Use this function if the link has fallen into the wrong hands: any user of the tracker can join the team with it.

<a id="reset-request"></a>
### Request

```bash
curl 'https://domain.com/api/gangs/reset.json?id={token}'
```

<a id="reset-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "key": "b7e2d9046a1f4c3e8d5a0f9c2b6e1a47",
    "url": "https://domain.com/gang-join/3/b7e2d9046a1f4c3e8d5a0f9c2b6e1a47"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | New join key and link, the fields are described below. |

The `data` field is an object with these fields:

| Field | Description |
| --- | --- |
| `key` | New join key. |
| `url` | New join link. |

<a id="reset-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-gang` | You are not in a team. |  |
| `access` | You are not a team lead. |  |
| `hidden` | The tracker administrator has hidden the team. | Contact the tracker administrator. |

<a id="del"></a>
## gangs/del - Delete the team

**Method**: GET, POST

**URL**: `https://domain.com/api/gangs/del.json?id={token}`

Deletes your team. Available to any of its team leads. All members are left without a team.

> [!WARNING]
> **Important!** A deleted team cannot be restored. Its shared parked domains, shared sites and team storage settings are deleted with it. Flows that used these domains are unlinked from them.

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/gangs/del.json?id={token}'
```

<a id="del-response"></a>
### Response

```json
{
  "status": "ok"
}
```

<a id="del-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-gang` | You are not in a team. |  |
| `access` | You are not a team lead. |  |
| `hidden` | The tracker administrator has hidden the team. | Contact the tracker administrator. |
