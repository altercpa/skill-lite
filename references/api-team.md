# Team API

The team API lets you create an affiliate team, join one, and manage its members and settings. It does what the "Team" section of your account does, see the [Teamwork](../docs/en/team.md) guide. The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="common"></a>
## General rules

The functions work with the team of the user whose token is in the request. Only [Join a team](#join) takes a team ID. These functions need no `scope` parameter.

All team leads have the same rights: each can change the settings, appoint and remove team leads, and delete the team. Through the API, the main team lead (the `boss` field) can be neither removed from the team nor stripped of the role.

The tracker administrator can hide a team. Then you cannot leave it or manage it: the functions return `hidden`.

Other functions of the `gangs` section handle the team's leads, clicks, statistics, spend and postback, see [Tracker statistics API](api-stats.md) and [Tracker integration API](api-tracker.md).

| Function | Who calls it | What it does |
| --- | --- | --- |
| [info](#info) | any user | The card of your team. |
| [make](#make) | a user without a team | Create a team. |
| [join](#join) | a user without a team | Join a team with its join key. |
| [leave](#leave) | a member, not a team lead | Leave the team. |
| [edit](#edit) | team lead | Change the settings and the list of team leads. |
| [kick](#kick) | team lead | Remove a member. |
| [reset](#reset) | team lead | Issue a new join key. |
| [del](#del) | team lead | Delete the team. |

<a id="card"></a>
## Team card

[Get the team](#info), [Create a team](#make), [Join a team](#join), [Change the settings](#edit) and [Remove a member](#kick) return the team card in `data`:

| Field | Description |
| --- | --- |
| `id` | Team ID. |
| `name` | Name. Quotes in it come as the HTML entities `&#34;` and `&#39;`. |
| `boss` | ID of the main team lead. In a new team it is the creator. For a team the administrator created, it is one of the appointed team leads, or `0` if there are none. |
| `admin` | `true` if you are a team lead. |
| `hide` | `true` if the administrator hid the team. |
| `home` | `true` if every member sees the team page with its description. |
| `users` | `true` if every member sees the list of members. |
| `stats` | `true` if every member sees the team statistics. |
| `filter` | `true` if every member has access to the team blacklists. |
| `descr` | Team description in HTML. Only when the team page is open to you. |
| `members` | Members in alphabetical order. Only when the team page is open to you and you are a team lead or `users` is `true`. |
| `key` | Join key. Team leads only. |
| `url` | Join link. A user opens it in a browser and clicks "Join now". Team leads only. |

The team page is open to you if the team is not hidden and you are a team lead or `home` is `true`. Otherwise the card holds only the fields from `id` to `filter`.

Fields of a `members` item:

| Field | Description |
| --- | --- |
| `id` | User ID. |
| `name` | Name. |
| `mail` | E-mail. |
| `admin` | `true` for a team lead. Only if you are a team lead. |
| `boss` | `true` for the main team lead. Only if you are a team lead. |
| `ban` | `true` if the account is banned. Only if you are a team lead. |
| `inactive` | `true` if the account is inactive. Only if you are a team lead. |

<a id="info"></a>
## Get the team

**URL**: `https://domain.com/api/gangs/info.json?id={token}`

**Method**: GET or POST.

Returns the card of your team. It takes no parameters.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Team card](#card). If you have no team, it holds only `id`, which is `0`, and `make`: whether users may create teams themselves. |

**Request example:**

```bash
curl "https://domain.com/api/gangs/info.json?id={token}"
```

**Successful response example:**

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

**Successful response example, you have no team:**

```json
{
    "status": "ok",
    "data": {
        "id": 0,
        "make": true
    }
}
```

<a id="make"></a>
## Create a team

**URL**: `https://domain.com/api/gangs/make.json?id={token}`

**Method**: GET or POST.

Creates a team. You become its main team lead and only member. The `home`, `users` and `filter` settings start on, `stats` starts off.

Request parameters:

| Field | Description |
| --- | --- |
| `name`* | Required. Team name, `1` to `100` characters. HTML tags and leading and trailing spaces are removed. Each quote becomes an HTML entity and counts as 5 characters. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Card](#card) of the new team. |

Error codes:

- `exists` - you already have a team.
- `hidden` - users may not create teams on this tracker; [Get the team](#info) then returns `make` = `false`.
- `bad-name` - the name is empty or longer than 100 characters.
- `db` - a database error.

**Request example:**

```bash
curl -X POST "https://domain.com/api/gangs/make.json?id={token}" \
  --data-urlencode "name=Night shift"
```

**Successful response example:**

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
        "descr": "",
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

**Error response example:**

```json
{
    "status": "error",
    "error": "exists"
}
```

<a id="join"></a>
## Join a team

**URL**: `https://domain.com/api/gangs/join.json?id={token}`

**Method**: GET or POST.

Adds you to a team by its ID and join key. The join link holds both values: it ends with `/gang-join/{gang}/{key}`. From then on the team leads see your clicks and leads, see [How to join a team?](../docs/en/team.md#join).

Request parameters:

| Field | Description |
| --- | --- |
| `gang`* | Required. Team ID. |
| `key`* | Required. Join key, letter case does not matter. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | [Card](#card) of the team. If its page is closed to you, only the fields from `id` to `filter`. |

> [!WARNING]
> **Important!** Join only a team you trust: you cannot always leave it yourself, see [Leave the team](#leave).

Error codes:

- `exists` - you already have a team.
- `no-gang` - there is no team with this ID.
- `bad-key` - the key is empty or wrong.
- `db` - a database error.

**Request example:**

```bash
curl -X POST "https://domain.com/api/gangs/join.json?id={token}" \
  -d "gang=3" \
  -d "key=3f9c1a7b5d2e48069b1c4a8e7f0d2c6a"
```

**Successful response example:**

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

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-key"
}
```

<a id="leave"></a>
## Leave the team

**URL**: `https://domain.com/api/gangs/leave.json?id={token}`

**Method**: GET or POST.

Takes you out of the team. It takes no parameters. Clicks and leads you got while in the team stay available to its team leads, see [Creating an arbitration team](../docs/en/team.md#create).

Only a member who is not a team lead can leave, and only while `home` is `true` and the team is not hidden. The main team lead can only [delete the team](#del). Other team leads must first lose the role, see [Change the settings](#edit).

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |

Error codes:

- `no-gang` - you have no team.
- `hidden` - the team is hidden.
- `access` - the team has `home` off and you are not a team lead.
- `admin` - you are a team lead.
- `db` - a database error.

**Request example:**

```bash
curl -X POST "https://domain.com/api/gangs/leave.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok"
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "admin"
}
```

<a id="edit"></a>
## Change the settings

**URL**: `https://domain.com/api/gangs/edit.json?id={token}`

**Method**: GET or POST.

Changes the team settings; team leads only. Only the parameters you send change, and at least one is required. If any of them fails validation, nothing changes.

Request parameters:

| Field | Description |
| --- | --- |
| `name` | New name, under the same rules as in [Create a team](#make). |
| `descr` | Team description, HTML. An empty string deletes it. Markup with no text, images, audio or video is also saved as empty. |
| `home` | Open the team page with its description to every member. Without this, a member cannot [leave](#leave) either. |
| `users` | Open the list of members to every member. |
| `stats` | Open the team statistics in the account to every member. The team API functions stay available to team leads only. |
| `filter` | Open the [team blacklists](../docs/en/team.md#blacklist) to every member. Ignored if filtering is switched off on the tracker. |
| `admin` | New list of team leads: member IDs as an `admin[]` array or comma-separated. The main team lead and you always stay; others not listed lose the role. An empty value leaves only you and the main one. Non-numeric items are skipped. |

The flags `home`, `users`, `stats` and `filter` are turned off by an empty string, `0`, `false`, `no` or `off`. Any other value turns a flag on.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Updated [team card](#card). |

Error codes:

- `no-gang` - you have no team.
- `access` - you are not a team lead.
- `hidden` - the team is hidden.
- `bad-name` - the name is empty or longer than 100 characters.
- `no-member` - `admin` names someone outside your team.
- `too-many` - too many team leads: their comma-separated IDs take more than 250 characters.
- `no-data` - there is nothing to change.
- `db` - a database error.

**Request example:**

```bash
curl -X POST "https://domain.com/api/gangs/edit.json?id={token}" \
  -d "stats=1" \
  -d "admin=12,15"
```

**Request example, JSON:**

```bash
curl -X POST "https://domain.com/api/gangs/edit.json?id={token}" \
  -H "Content-Type: application/json" \
  -d '{"home":true,"users":false,"admin":[12]}'
```

**Successful response example:**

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
        "stats": true,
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
            },
            {
                "id": 12,
                "name": "Boris",
                "mail": "boris@example.com",
                "admin": true,
                "boss": false,
                "ban": false,
                "inactive": false
            }
        ],
        "key": "3f9c1a7b5d2e48069b1c4a8e7f0d2c6a",
        "url": "https://domain.com/gang-join/3/3f9c1a7b5d2e48069b1c4a8e7f0d2c6a"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-member"
}
```

<a id="kick"></a>
## Remove a member

**URL**: `https://domain.com/api/gangs/kick.json?id={token}&user={user_id}`

**Method**: GET or POST.

Removes a member from the team; team leads only. A removed team lead loses the role. Clicks and leads the member got while in the team stay available to its team leads.

Request parameters:

| Field | Description |
| --- | --- |
| `user`* | Required. ID of a member of your team. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | Updated [team card](#card). |

Error codes:

- `no-gang` - you have no team.
- `access` - you are not a team lead.
- `hidden` - the team is hidden.
- `no-member` - `user` is missing or is not a member of your team.
- `self` - you cannot remove yourself.
- `boss` - the main team lead cannot be removed.
- `db` - a database error.

**Request example:**

```bash
curl -X POST "https://domain.com/api/gangs/kick.json?id={token}&user=12"
```

**Successful response example:**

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

**Error response example:**

```json
{
    "status": "error",
    "error": "boss"
}
```

<a id="reset"></a>
## New join key

**URL**: `https://domain.com/api/gangs/reset.json?id={token}`

**Method**: GET or POST.

Issues a new join key; team leads only. The old key and link stop working. The members stay in the team. It takes no parameters.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | An object with the new `key` and `url`. |

> [!NOTE]
> Anyone who has the link or the key can join the team. If they reached the wrong person, issue new ones.

Error codes:

- `no-gang` - you have no team.
- `access` - you are not a team lead.
- `hidden` - the team is hidden.
- `db` - a database error.

**Request example:**

```bash
curl -X POST "https://domain.com/api/gangs/reset.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "key": "b7e2d9046a1f4c3e8d5a0f9c2b6e1a47",
        "url": "https://domain.com/gang-join/3/b7e2d9046a1f4c3e8d5a0f9c2b6e1a47"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "access"
}
```

<a id="del"></a>
## Delete the team

**URL**: `https://domain.com/api/gangs/del.json?id={token}`

**Method**: GET or POST.

Deletes the team; any team lead can do it. All members are left without a team. It takes no parameters.

> [!WARNING]
> **Important!** A deleted team cannot be restored. The team's parked domains, team sites and team storage settings are deleted with it. Flows linked to those domains lose the link.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |

Error codes:

- `no-gang` - you have no team.
- `access` - you are not a team lead.
- `hidden` - the team is hidden.
- `db` - a database error.

**Request example:**

```bash
curl -X POST "https://domain.com/api/gangs/del.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok"
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "access"
}
```
