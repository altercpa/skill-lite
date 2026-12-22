# Profile API

The profile API lets your code get a token by email and password, read and change the profile, issue a new API key and recover a password. The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="functions"></a>
## Functions

| Function | What it does | Token |
| --- | --- | --- |
| [`profile/login`](#login) | token by email and password | not needed |
| [`profile/info`](#info) | profile data | needed |
| [`profile/edit`](#edit) | profile changes | needed |
| [`profile/reset`](#reset) | new API key | needed |
| [`profile/recover`](#recover) | password recovery | not needed |

Functions with a token work with the account of its owner. The `scope` parameter has no effect on the functions of this page.

A user name is stored up to 50 characters, and the rest is cut off. HTML tags are removed from it, and quotes are stored as `&#39;` and `&#34;`. All characters except Latin letters, digits and `.` `_` `%` `+` `-` `@` are removed from an email.

> [!WARNING]
> **Important!** The `login`, `info` and `reset` functions return the API key. Keep their responses private and do not call these functions from code your page visitors can see.

<a id="login"></a>
## Token by email and password

**URL**: `https://domain.com/api/profile/login.json`

**Method**: POST. A request by the account cookie may also use GET.

Issues the API token for the email and password of an account: returns the user ID and API key that make it up. The request itself needs no token, and a passed one is ignored. Without email and password, the function answers for the user signed in to the account in this browser.

The parameters are read from the body of a POST request only, JSON included:

| Field | Description |
| --- | --- |
| `in_user` | Account email. Passed together with `in_pass`. |
| `in_pass` | Password. |
| `code2fa` | Six-digit code from the authenticator app. Needed if the account has two-factor authentication, ignored otherwise. Spaces are allowed, and leading zeros may be omitted. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `id` | Numeric user ID. |
| `api` | API key. The token for other requests is `{id}-{api}`. |
| `name` | User name. |
| `email` | User email. |
| `ban` | `true` if the account is banned, `false` otherwise. |

Error codes:

- `bad-auth` - there is neither a correct email and password nor a signed-in browser; `code2fa` is missing or wrong; password sign-in to the account is closed for a while after failed attempts. The response does not say which.

How the token is issued:

- The function opens no browser session: no cookie is sent. The password works for this request only, so pass the token from then on.
- A banned account gets `ok` with `ban` = `true`, while requests with its token get the `ban` error. An account that is not yet activated has `ban` = `false`, but requests with its token are refused too.
- If the browser has passed the password but not yet the code, the function returns `bad-auth`. With a correct `code2fa` this request succeeds, and the session keeps waiting for the code.

> [!NOTE]
> Several failed attempts in a row close password sign-in to the account for a while, even with correct data, and new attempts prolong the pause. Many failures from one network close password sign-in from it too. After `bad-auth`, do not repeat the request in a loop. Requests with a token are not affected.

**Request example:**

```bash
curl -X POST "https://domain.com/api/profile/login.json" \
  --data-urlencode "in_user=john@example.com" \
  --data-urlencode "in_pass=secret-pass" \
  -d "code2fa=123456"
```

**Successful response example:**

```json
{
    "status": "ok",
    "id": 123,
    "api": "3f6c0b1e9a7d4c52b8e1f04a6d9c2e71",
    "name": "John",
    "email": "john@example.com",
    "ban": false
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-auth"
}
```

<a id="info"></a>
## Profile data

**URL**: `https://domain.com/api/profile/info.json?id={token}`

**Method**: GET or POST.

Returns the profile of the token owner: name, email, account marks, contacts, team and time zones. The function has no parameters of its own.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `id` | Numeric user ID. |
| `api` | API key. |
| `name` | User name. |
| `email` | User email. |
| `access` | Rights and marks of the account, an object. |
| `info` | Creation time, time zone, language and avatar, an object. |
| `meta` | All stored profile settings, an object: contacts, `lang`, `skin`, `avatar` and internal settings of the interface and modules. Access keys of modules may be among them. An empty list if there are no settings. |
| `gang` | The team of the user, an object. |
| `contacts` | Contact fields set up on this tracker, a list. |
| `tz` | Time zones, an object. |

Fields of `access`:

| Field | Description |
| --- | --- |
| `level` | `1` - tracker administrator, `0` - ordinary user. |
| `vip` | `1` - VIP status, `0` otherwise. |
| `ban` | `1` - the account is banned, `0` otherwise. |
| `warn` | `1` - the account is marked as suspicious, `0` otherwise. |

Fields of `info`:

| Field | Description |
| --- | --- |
| `reg` | Account creation time in UNIX Timestamp format. |
| `tz` | Personal time zone, `false` if not set. |
| `lang` | Interface language code, `false` if not chosen. |
| `avatar` | Address of the 100×100 avatar, `false` if no avatar is uploaded. |

Fields of `gang`:

| Field | Description |
| --- | --- |
| `id` | Team ID, `0` if there is no team. |
| `name` | Team name, `false` without a team. |
| `admin` | `true` if the user is a team lead; `false` without a team. |
| `boss` | `true` if the user is the main team lead; `false` without a team. |
| `make` | `true` if teams can be created on this tracker. |

Fields of a `contacts` item:

| Field | Description |
| --- | --- |
| `code` | Field code: the key in `meta` and the parameter name in [Edit profile](#edit). |
| `name` | Field label in the interface language. |
| `icon` | Icon name, may contain extra CSS classes. `address-card` if no icon is set. |
| `type` | `0` - simple value, `1` - social profile, `2` - link, `3` - value with a label. |
| `url` | Link template where `%s` stands for the value, `false` if the field is not a link. |
| `reg` | `true` if the field is required. |

Fields of `tz`:

| Field | Description |
| --- | --- |
| `site` | Tracker time zone, always a valid identifier. |
| `user` | Personal time zone, `false` if not set. |
| `utz` | `true` if personal time zones are enabled on the tracker. |

Error codes:

- `key` - the token is wrong.
- `ban` - the account is banned or inactive.

**Request example:**

```bash
curl "https://domain.com/api/profile/info.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "id": 123,
    "api": "3f6c0b1e9a7d4c52b8e1f04a6d9c2e71",
    "name": "John",
    "email": "john@example.com",
    "access": {
        "level": 0,
        "vip": 0,
        "ban": 0,
        "warn": 0
    },
    "info": {
        "reg": 1760698500,
        "tz": false,
        "lang": "en",
        "avatar": false
    },
    "meta": {
        "lang": "en",
        "telegram": "john"
    },
    "gang": {
        "id": 0,
        "name": false,
        "admin": false,
        "boss": false,
        "make": true
    },
    "contacts": [
        {
            "code": "telegram",
            "name": "Telegram",
            "icon": "telegram",
            "type": 1,
            "url": "https://t.me/%s",
            "reg": false
        }
    ],
    "tz": {
        "site": "Europe/Moscow",
        "user": false,
        "utz": false
    }
}
```

<a id="edit"></a>
## Edit profile

**URL**: `https://domain.com/api/profile/edit.json?id={token}`

**Method**: GET or POST. An avatar file is accepted only in `multipart/form-data`.

Changes only the fields you pass and leaves the others as they are. Send the password and other data in the body of a POST request.

Request parameters:

| Field | Description |
| --- | --- |
| `name` | User name. An empty value gives the `info` error. |
| `email` | New email. Changed only if the address is valid and not used by another account, otherwise ignored without an error. |
| `pass` | New password. Changed only together with a matching `conf`, otherwise ignored without an error. |
| `conf` | The password again. |
| `tz` | Personal time zone, for example `Europe/Berlin`; an empty value removes it. Used only if personal time zones are enabled (`tz.utz` in [Profile data](#info)), otherwise ignored. |
| `lang` | Interface language code, for example `ru` or `en`; an empty value means the default language. |
| `skin` | Skin code; an empty value means the default skin. |
| contact code | A parameter named as a `code` from `contacts`, for example `telegram`. An empty value clears the field. A link to a social profile (type `1`) is stored as the user name only. |
| `unavatar` | `1` removes the avatar. |
| `avatar` | New avatar file: JPG, PNG, GIF or WEBP. Cropped to a square and saved as JPG. A file that cannot be processed is ignored without an error. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `data` | Accepted account fields: `name`, `tz` and `mail` (the new email). An empty list if there are none. |
| `meta` | Accepted settings: `lang`, `skin`, contact codes (`false` - the field is cleared), `avatar` (`true` - uploaded, `false` - removed). An empty list if there are none. |

A value appears in the response even if it did not change, but `mail` only when the address changes. To see whether a new email was accepted, check `data.mail`. The password is not returned: a request with only a password gets empty `data` and `meta`, although the password is saved.

A change of email or password ends the account sign-ins in browsers. The token keeps working.

Error codes:

- `info` - an empty name was passed; nothing is saved.
- `bad-tz` - unknown time zone; nothing is saved.
- `save` - the changes could not be saved.
- `key` - the token is wrong.
- `ban` - the account is banned or inactive.

**Request example:**

```bash
curl -X POST "https://domain.com/api/profile/edit.json?id={token}" \
  --data-urlencode "name=John Smith" \
  --data-urlencode "telegram=https://t.me/john" \
  -d "lang=en"
```

**Request example, avatar upload:**

```bash
curl -X POST "https://domain.com/api/profile/edit.json?id={token}" \
  -F "avatar=@photo.png"
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "name": "John Smith"
    },
    "meta": {
        "lang": "en",
        "telegram": "john"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "info"
}
```

<a id="reset"></a>
## New API key

**URL**: `https://domain.com/api/profile/reset.json?id={token}`

**Method**: GET or POST.

Issues a new API key for the token owner. The old key stops working at once. The function has no parameters of its own.

> [!WARNING]
> **Important!** After a reset, put the new token into your scripts and into postbacks that carry it in the address. Download the [filter files](../docs/en/code.md) for your sites again and check the site storage settings. Postbacks by the [postback key](api-tracker.md#postback) keep working.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |
| `id` | Numeric user ID. |
| `api` | New API key. |
| `token` | New token `{id}-{api}`, ready for the `id` parameter. |

Error codes:

- `save` - the new key could not be saved.
- `key` - the token is wrong.
- `ban` - the account is banned or inactive.

**Request example:**

```bash
curl "https://domain.com/api/profile/reset.json?id={token}"
```

**Successful response example:**

```json
{
    "status": "ok",
    "id": 123,
    "api": "9f1c2e7a4b6d4e0f8a3b5c7d9e1f2a4b",
    "token": "123-9f1c2e7a4b6d4e0f8a3b5c7d9e1f2a4b"
}
```

<a id="recover"></a>
## Password recovery

**URL**: `https://domain.com/api/profile/recover.json`

**Method**: GET or POST.

Sends the account email a message with a link that signs in without a password. The password itself does not change: follow the link and set a new one in the profile. With two-factor authentication, the code is still needed after the link.

Request parameters:

| Field | Description |
| --- | --- |
| `email` | Required. Account email. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`, see the list below. |

An `ok` response does not guarantee delivery: the function does not report a sending failure.

Error codes:

- `no-email` - the email is missing or invalid.
- `bad-email` - there is no account with this email.

**Request example:**

```bash
curl -X POST "https://domain.com/api/profile/recover.json" \
  --data-urlencode "email=john@example.com"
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
    "error": "bad-email"
}
```
