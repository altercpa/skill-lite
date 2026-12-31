# Profile API

Profile functions let you get your API token and manage your [account data](../docs/en/profile.md). The token, request format, errors and workspaces are described on the [API interface](api.md) page.

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Token by email and password](#login) | Get the API token using the account email and password |
| [Profile data](#info) | Get the name, contacts, team and account settings |
| [Edit profile](#edit) | Change the name, email, password, contacts and avatar |
| [New API key](#reset) | Replace the token with a new one |
| [Password recovery](#recover) | Email a link to restore access |

<a id="login"></a>
## profile/login - Token by email and password

**Method**: POST

**URL**: `https://domain.com/api/profile/login.json`

Issues the API token for the email and password of an account. Join the `id` and `api` fields of the response with a hyphen to get the token for other requests.

After several failed attempts, getting a token by password is blocked for a while, even with the correct credentials. If you get an error, check your credentials and do not repeat the request in a loop.

<a id="login-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `in_user` | string | yes | Account email. |
| `in_pass` | string | yes | Account password. |
| `code2fa` | string | — | Six-digit code from the authenticator app. Pass it if the account has two-factor authentication turned on. |

<a id="login-request"></a>
### Request

```bash
curl 'https://domain.com/api/profile/login.json' \
  --data-urlencode 'in_user=john@example.com' \
  --data-urlencode 'in_pass=secret-pass' \
  --data-urlencode 'code2fa=123456'
```

<a id="login-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `id` | Numeric user ID. |
| `api` | API key. |
| `name` | User name. |
| `email` | User email. |
| `ban` | `true` if the account is blocked, `false` if not. The token of a blocked account does not work. |

<a id="login-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `bad-auth` | The email, password or authenticator code is wrong, or getting a token is temporarily blocked after failed attempts. | Check your credentials and repeat the request later. |

<a id="info"></a>
## profile/info - Profile data

**Method**: GET, POST

**URL**: `https://domain.com/api/profile/info.json?id={token}`

Returns the data of your profile: name, email, contacts, team and settings.

<a id="info-request"></a>
### Request

```bash
curl 'https://domain.com/api/profile/info.json?id={token}'
```

<a id="info-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `id` | Numeric user ID. |
| `api` | API key. |
| `name` | User name. |
| `email` | User email. |
| `access` | Account rights and flags. The fields are described below. |
| `info` | General information about the account. Its fields are described below. |
| `meta` | Saved contacts and profile settings. Contacts are listed under the codes from the `contacts` field. |
| `gang` | Your team. Its fields are described below. |
| `contacts` | List of contacts you can fill in on this tracker. Their fields are described below. |
| `tz` | Time zones. Their fields are described below. |

The `access` field is an object with these fields:

| Field | Description |
| --- | --- |
| `level` | Access level: `0` - user, `1` - tracker administrator. |
| `vip` | VIP user flag, 0 or 1. |
| `ban` | Blocked account flag, 0 or 1. |
| `warn` | Suspicious account flag, 0 or 1. |

The `info` field is an object with these fields:

| Field | Description |
| --- | --- |
| `reg` | Account creation time as a Unix timestamp. |
| `tz` | Personal time zone, or `false` if it is not set. |
| `lang` | Interface language code, or `false` if it is not selected. |
| `avatar` | Avatar link, or `false` if no avatar is uploaded. |

The `gang` field is an object with these fields:

| Field | Description |
| --- | --- |
| `id` | Team ID, `0` - you are not in a team. |
| `name` | Team name, or `false` if you are not in a team. |
| `admin` | `true` if you are a team lead, `false` if not. |
| `boss` | A technical flag kept for convenience and compatibility: `true` if the ID in the team's [`boss` field](api-team.md#record) is yours, `false` if not. It has no meaning for rights or work. |
| `make` | Whether users may [create teams](api-team.md#make) on this tracker. |

In the `contacts` field, each contact is an object with these fields:

| Field | Description |
| --- | --- |
| `code` | Contact code. It is the key in the `meta` field and the parameter name in [Edit profile](#edit). |
| `name` | Contact name. |
| `icon` | Icon name. |
| `type` | Contact type (see the table below). |
| `url` | Link template for the contact, where `%s` is replaced with the value, or `false` if there is no link. |
| `reg` | `true` if the contact is required, `false` if not. |

Contact type `type`:

| Value | Description |
| --- | --- |
| `0` | Plain value. |
| `1` | Profile in a social network or messenger. |
| `2` | Link. |
| `3` | Value with a label. |

The `tz` field is an object with these fields:

| Field | Description |
| --- | --- |
| `site` | Tracker time zone. |
| `user` | Personal time zone, or `false` if it is not set. |
| `utz` | Whether personal time zones are allowed on the tracker. |

<a id="edit"></a>
## profile/edit - Edit profile

**Method**: GET, POST

**URL**: `https://domain.com/api/profile/edit.json?id={token}`

Changes the data of your profile. Parameters you do not pass keep their values. After changing the email or password, you need to sign in to your account again, but the token keeps working.

<a id="edit-params"></a>
### Parameters

**Account**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | — | User name, up to 50 characters. |
| `email` | string | — | New email. The email does not change if another account already uses this address. |
| `pass` | string | — | New password. Pass it together with `conf`. |
| `conf` | string | — | New password again. If the two do not match, the old password remains in effect. |

**Settings and contacts**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `lang` | string | — | Interface language code, for example `ru` or `en`. |
| `skin` | string | — | Interface appearance code. |
| `tz` | string | — | Personal time zone, for example `Europe/Berlin`. Works if personal time zones are allowed on the tracker. |
| `telegram` | string | — | Telegram contact. Pass other contacts the same way, using the codes from the `contacts` field of the [profile data](#info). |

**Avatar**

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `avatar` | file | — | File of the new avatar in JPG, PNG, GIF or WEBP format. |
| `unavatar` | bool | — | Delete the current avatar. |

To clear a contact, the personal time zone, the language or the appearance, pass an empty value.

<a id="edit-request"></a>
### Request

Name, language and contact

```bash
curl 'https://domain.com/api/profile/edit.json?id={token}' \
  --data-urlencode 'name=John Smith' \
  --data-urlencode 'lang=en' \
  --data-urlencode 'telegram=https://t.me/john'
```

Avatar upload

```bash
curl 'https://domain.com/api/profile/edit.json?id={token}' \
  -F 'avatar=@photo.png'
```

<a id="edit-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | Accepted account data: name (`name`), time zone (`tz`) and new email (`mail`). If there is no `mail` field, the email has not changed. |
| `meta` | Accepted settings: language (`lang`), appearance (`skin`), contacts under their codes, and `avatar`: `true` - the avatar is uploaded, `false` - deleted. |

The response does not include the new password.

<a id="edit-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `info` | The user name is empty. |  |
| `bad-tz` | The time zone is wrong. | Pass a zone name, for example `Europe/Berlin`. |
| `save` | The changes could not be saved. | Repeat the request later. |

<a id="reset"></a>
## profile/reset - New API key

**Method**: GET, POST

**URL**: `https://domain.com/api/profile/reset.json?id={token}`

Creates a new API key and returns the complete token.

> [!WARNING]
> **Important!** The old token stops working immediately. Replace it in your scripts and in any postbacks that contain it, download the [filter files](../docs/en/code.md#download) again and [set up the site storage](../docs/en/sites.md#change) on your server again. Postbacks that use the [postback key](api-tracker.md#postback) keep working.

<a id="reset-request"></a>
### Request

```bash
curl 'https://domain.com/api/profile/reset.json?id={token}'
```

<a id="reset-response"></a>
### Response

```json
{
  "status": "ok",
  "id": 123,
  "api": "9f1c2e7a4b6d4e0f8a3b5c7d9e1f2a4b",
  "token": "123-9f1c2e7a4b6d4e0f8a3b5c7d9e1f2a4b"
}
```

| Field | Description |
| --- | --- |
| `id` | Numeric user ID. |
| `api` | New API key. |
| `token` | New API token, ready for the `id` parameter. |

<a id="reset-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `save` | The new key could not be saved. | Repeat the request later. |

<a id="recover"></a>
## profile/recover - Password recovery

**Method**: GET, POST

**URL**: `https://domain.com/api/profile/recover.json`

Sends a link that signs you in without a password to the account email. The current password does not change: follow the link and set a new one in your profile. If two-factor authentication is turned on, you will need to enter the code after following the link.

<a id="recover-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `email` | string | yes | Account email. |

<a id="recover-request"></a>
### Request

```bash
curl 'https://domain.com/api/profile/recover.json' \
  --data-urlencode 'email=john@example.com'
```

<a id="recover-response"></a>
### Response

```json
{
  "status": "ok"
}
```

<a id="recover-errors"></a>
### Errors

| Code | What happened |
|---|---|
| `no-email` | The email is missing or its format is wrong. |
| `bad-email` | No account with this email was found. |
