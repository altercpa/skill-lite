# Teams API Reference (`gangs` — team management)

The `gangs` app manages the caller's **own team** (a "gang" in the API): read the team card, create a team, join or leave one, change its settings, remove a member, issue a new invitation key, delete the team. It is the team screen of the web interface as an API.

Eight functions: `info`, `make`, `join`, `leave`, `edit`, `kick`, `reset`, `del`. The same app also holds the older team-scope **wrappers** of the tracker functions (`gangs/postback`, `stats`, `leads`, `lead`, `clicks`, `spend`) — those are documented in `references/tracker.md`, section 10, and keep their old reply shape. Everything below concerns the eight team functions only.

Base URL: `api/gangs/{func}.json?id={token}`

## Common rules

- **Whose team.** Every function works on the team of the **caller** (with the admin `uu` override: the user acted for). **No function takes a team ID, except `join`** — the one way into a team. A user without a team gets `no-gang`; a teamlead of team A can never write to team B. `scope`, `user` and `gang` do **not** select a team here (the only `user` is `kick`'s member ID, and `gang` is `join`'s team ID).
- **Request.** GET and POST (form or JSON) are merged; use POST for everything that changes data.
- **Billing.** No plan check: none of these functions answers `unpaid` or `payment-required`.
- **Reply.** `{"status":"ok","data":{…}}` — the payload is in `data`. `leave` and `del` have no payload: `{"status":"ok"}`. Errors are `{"status":"error","error":"<code>"}`; the codes and their HTTP statuses are in the table [Errors](#errors).
- **Order of checks.** For the admin writes (`edit`, `kick`, `reset`, `del`): `no-gang`, `access`, `hidden`, then the parameters. For `leave`: `no-gang`, `hidden`, `access`, `admin`. A refused request changes nothing.
- **Roles.** The *boss* is the team's founder; a *teamlead* (admin) is the boss or a member promoted by `edit`; the rest are plain members. The boss is never changed through the API.

## The team card

`info`, `make`, `join`, `edit` and `kick` answer with the card, flat in `data`.

| Field | Description |
|---|---|
| `id` | Team ID (`make` returns the new one). |
| `name` | Team name. |
| `boss` | User ID of the boss. |
| `admin` | `true` if the caller is a teamlead. |
| `hide` | `true` if staff hid the team page. A hidden team refuses every admin write and `leave` (`hidden`). |
| `home` | `true` if every member may see the team page with its description. |
| `users` | `true` if every member may see the list of members. |
| `stats` | `true` if the team statistics are shared with every member. |
| `filter` | `true` if the shared team filter blacklists are on. |
| `descr` | Description, HTML as stored (treat as untrusted). Present only when the page is open to the caller. |
| `members` | Array of members, ordered by name. Present when the page is open and the caller is a teamlead or `users` is on. |
| `key` | Invitation key. Teamlead only, page open. |
| `url` | Invitation link a person opens to join. Teamlead only, page open. |

The page is **open** to the caller when the team is not hidden and the caller is a teamlead or `home` is on. When it is closed, `info` returns only the first nine fields (`id` … `filter`) — a minimal card; `join` does the same when the page is closed to the new member.

Member row: `id`, `name`, `mail`; for a teamlead caller also `admin` (is a teamlead), `boss`, `ban`, `inactive` (booleans).

Caller without a team: `info` answers `data` = `{"id":0,"make":true|false}` — `make` tells whether the installation lets users create teams.

---

### gangs/info — Read the team

```
GET api/gangs/info.json?id={token}
```

No parameters. Open to any authenticated user.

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
            { "id": 7, "name": "Anna", "mail": "anna@example.com", "admin": true, "boss": true, "ban": false, "inactive": false }
        ],
        "key": "a1b2c3d4e5",
        "url": "https://tracker.example/gang-join/3/a1b2c3d4e5"
    }
}
```

No team: `{"status":"ok","data":{"id":0,"make":true}}`.

---

### gangs/make — Create a team

```
POST api/gangs/make.json?id={token}
```

For a user **without a team**. The creator becomes the boss and the only member; `home`, `users` and `filter` start on.

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | yes | Team name, 1–100 characters. |

**Response:** the card (`data.id` is the new team ID).

**Errors:** `exists` (the caller already has a team), `hidden` (team creation is switched off on this tracker), `bad-name` (empty or over 100 characters), `db`.

---

### gangs/join — Join a team

```
POST api/gangs/join.json?id={token}
```

For a user **without a team**. The team ID and its invitation key (from the teamlead's `info`/`reset`, or from the invitation link) are the only way in.

| Name | Type | Required | Description |
|---|---|---|---|
| `gang` | int | yes | Team ID. |
| `key` | string | yes | Invitation key. Compared case-insensitively; an empty key never matches. |

**Response:** the card of the joined team — the minimal one when the team page is closed to the joiner (see *The team card*).

**Errors:** `exists` (the caller already has a team), `no-gang` (no such team), `bad-key` (wrong or empty key), `db`.

**Note:** there is no throttle on `join`: an unknown team (`no-gang`) is told apart from a wrong key (`bad-key`).

---

### gangs/leave — Leave the team

```
POST api/gangs/leave.json?id={token}
```

No parameters. For a **plain member** only, and only while the team page is open to him: refused when the team is hidden (`hidden`) or when the caller is not a teamlead and `home` is off (`access`). A teamlead cannot leave (`admin`).

**Response:** `{"status":"ok"}`

**Errors:** `no-gang`, `hidden`, `access`, `admin`, `db`.

---

### gangs/edit — Change the team settings

```
POST api/gangs/edit.json?id={token}
```

Teamlead only. **Partial update**: only the fields sent change, and everything is validated first and written in one step. At least one recognised field is required.

| Name | Type | Required | Description |
|---|---|---|---|
| `name` | string | no | New name, 1–100 characters. |
| `descr` | string | no | New description (HTML). |
| `home` | flag | no | Show every member the team page. |
| `users` | flag | no | Show every member the list of members. |
| `stats` | flag | no | Share the team statistics with every member. |
| `filter` | flag | no | Enable the shared team filter blacklists. Ignored on trackers where filtering is hidden. |
| `admin` | array or comma list | no | Replaces the list of **other** teamleads (member IDs). The boss and the caller always stay teamleads. Non-numeric items are ignored. Not sent = unchanged. |

A flag is **off** for `''`, `0`, `false`, `no`, `off` (any case) and **on** for any other value.

**Response:** the card, fresh.

**Errors:** `no-gang`, `access`, `hidden`, `bad-name`, `no-member` (an `admin` ID that is not a member of the team), `too-many` (the teamlead list is too long to store, about 250 characters), `no-data` (nothing to change), `db`.

**Note:** the boss never changes through `edit`.

---

### gangs/kick — Remove a member

```
POST api/gangs/kick.json?id={token}&user={member_id}
```

Teamlead only. Takes a member out of the team. A removed teamlead loses the teamlead role first, so he is a plain member if he joins again.

| Name | Type | Required | Description |
|---|---|---|---|
| `user` | int | yes | ID of the member to remove. |

**Response:** the card of the team, fresh.

**Errors:** `no-gang`, `access`, `hidden`, `no-member` (`user` missing or not in this team), `self` (the caller), `boss` (the boss cannot be removed), `db`.

---

### gangs/reset — New invitation key

```
POST api/gangs/reset.json?id={token}
```

Teamlead only; no parameters. Issues a new invitation key — the old key and link stop working.

**Response:** `data` = `{key, url}`.

```json
{
    "status": "ok",
    "data": {
        "key": "f6e5d4c3b2",
        "url": "https://tracker.example/gang-join/3/f6e5d4c3b2"
    }
}
```

**Errors:** `no-gang`, `access`, `hidden`, `db`.

---

### gangs/del — Delete the team

```
POST api/gangs/del.json?id={token}
```

Teamlead only; no parameters. Deletes the team and releases every member (they are left without a team).

**Response:** `{"status":"ok"}`

**Errors:** `no-gang`, `access`, `hidden`, `db`.

---

## Errors

Every error is HTTP 400 unless the table says otherwise. The framework codes (`key`, `ban`, …) from `SKILL.md` apply before these.

| `error` | HTTP | When |
|---|---|---|
| `no-gang` | 400 | The caller has no team; `join`: no such team. |
| `access` | 403 | Not a teamlead of the caller's team; `leave`: not a teamlead and the team's `home` is off. |
| `hidden` | 400 | `make`: team creation is switched off; admin writes and `leave`: the team is hidden. |
| `exists` | 400 | `make`, `join`: the caller already has a team. |
| `bad-key` | 400 | `join`: wrong or empty key. |
| `admin` | 400 | `leave` by a teamlead. |
| `bad-name` | 400 | `make`, `edit`: empty or over 100 characters. |
| `no-data` | 400 | `edit` with nothing to change. |
| `no-member` | 400 | `kick`: `user` missing or not in this team; `edit`: an `admin` ID that is not a member. |
| `self`, `boss` | 400 | `kick` of the caller, of the boss. |
| `too-many` | 400 | `edit`: the teamlead list is too long to store. |
| `db` | 500 | A write failed. |

## Notes

- A user whose team no longer exists is treated as having no team.
- The team actions are written to the administrator's log under the owner of the API key (with `uu`, the staff account).
- With request logging on, replies are stored in the API-request journal (`logs/requests`), so the invitation key and the member list are in it.
