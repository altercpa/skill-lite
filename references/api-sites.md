# Site storage API

The site storage API lets you upload sites to your [storage](../docs/en/sites.md), edit and delete them, download them as an archive and work with their files. Sites from the storage are chosen in [flow ways](api-flows.md) and in trafficback. How to prepare a site for the tracker is described in the guide: [Site storage](../docs/en/sites.md#sites).

The token, request format, errors and workspaces are described in [API interface](api.md). Send files (`archive`, `upload`) as `multipart/form-data`. The `download` function and the `get` action of the `manager` function return a file instead of JSON on success.

<a id="about"></a>
## How sites work

The tracker keeps the list of sites, and their files live on the storage server. The files go to the site owner's storage: the team storage if one is connected, otherwise the personal one, otherwise the system one. Storage setup is described in [Storage settings](../docs/en/sites.md#setup) and [Site storage in a team](../docs/en/team.md#sites).

The site record and its files change independently. If the storage is not set up or is unavailable, the `add`, `edit` and `del` functions still change the record and answer `ok`, even though the files never appeared on disk or were never removed. These functions do not pass on the storage's answer, so after an upload check the site with [Site files](#manager) or open it at the address from the `path` field.

Every site gets a `path` of the form `{2hex}/{enc-id}`, which is its folder on the storage. The site address is the storage address plus this path.

<a id="scopes"></a>
## Workspaces and permissions

The workspace decides which sites a function works with:

| Workspace | Description |
| --- | --- |
| `scope=user` | The default. Your personal sites. The list also includes team sites assigned to you (see [Visibility marker](#glue)), but you can edit, delete, download them or work with their files only in the `gang` workspace. |
| `scope=gang` | Alias: `team`. Your team's sites. Available only to the team lead; anyone else gets the `scope` error. New sites are created as team sites. |
| `scope=admin` | Aliases: `sys`, `system`, `all`. Administrators only. The `user` and `gang` parameters choose the owner: in the [list](#list) they narrow the selection, and without them the function returns all sites. An administrator can edit, delete and download any site. |

In the `user` and `gang` workspaces the functions work only if access to the tracker is paid, otherwise they return the `unpaid` error. The `admin` workspace skips the payment check.

<a id="glue"></a>
### Visibility marker

A team site belongs to the team, and the `glue` field shows which members can use it:

- `0` - the site is hidden from the team, only the team lead sees it. This is the default for a new team site.
- `-1` - a public site, available to all team members.
- greater than `0` - the ID of a team member: the site is assigned to them and available only to them and the team lead.

For a personal site `glue` is always `0`. The marker can point only to a member of the site's team; any other ID causes the `wrong-glue` error.

<a id="type"></a>
### Site type

The `type` field decides where the site is offered when you pick a site in a flow:

- `0` - no type, the site is offered everywhere. The default.
- `1` - a white site, for trafficback only.
- `2` - a black site, for ways only.
- `3` - a landing, for the second step only.
- `4` - a prelanding, for the first step only.

<a id="list"></a>
## Site list

**URL**: `https://domain.com/api/sites/list.json?id={token}`

**Team URL**: `https://domain.com/api/sites/list.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/sites/list.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns the sites of the chosen workspace. Filters combine with "and", and with no filters the function returns all sites of the workspace.

Request parameters:

| Field | Description |
| --- | --- |
| `scope` | Workspace: `user` (default), `gang` (`team`) or `admin`, see [Workspaces and permissions](#scopes). |
| `user` | In the `gang` workspace, the ID of a member of your team: the function returns only the sites assigned to them. A member of another team causes the `scope` error. In the `admin` workspace, a user ID: the function returns their personal sites and the team sites assigned to them. |
| `gang` | The `admin` workspace only: a team ID, the function returns that team's sites. |
| `uid` | A site ID, to get only that site. |
| `glue` | Visibility marker of a team site: `0`, `-1` or a member ID, see [Visibility marker](#glue). Use it with `scope=gang` or with the `gang` parameter. |
| `type` | Site type, see [Site type](#type). The value `0` selects sites without a type. |
| `search` | Case-insensitive search by name. The text is split into words at spaces. A site matches if its name contains all the words, even as parts of words. |
| `page` | Page number, starting from `1`. Default: `1`. |
| `show` | Sites per page. Default: `0`, all sites at once, without pagination. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `total` | How many sites match the filters in total. |
| `page` | Current page number. |
| `show` | Page size, `0` without pagination. |
| `data` | The sites, keyed by site ID. If there are no sites, an empty array comes back. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - access to the tracker is not paid, see [Workspaces and permissions](#scopes).

Fields of a `data` item:

| Field | Description |
| --- | --- |
| `uid` | Site ID. |
| `user` | Owner ID of a personal site, `0` for a team site. |
| `gang` | Team ID of a team site, `0` for a personal site. |
| `glue` | Visibility marker of a team site, see [Visibility marker](#glue). `0` for a personal site. |
| `name` | Site name. |
| `type` | Site type, see [Site type](#type). |
| `path` | Site folder on the storage. |

**Request example:**

```bash
curl 'https://domain.com/api/sites/list.json?id={token}&type=3&show=20'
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
            "user": 7,
            "gang": 0,
            "glue": 0,
            "name": "Landing about insurance",
            "type": 3,
            "path": "3f/a1b2c3d4e5f6"
        },
        "43": {
            "uid": 43,
            "user": 0,
            "gang": 3,
            "glue": -1,
            "name": "Team landing",
            "type": 3,
            "path": "b8/0f9e8d7c6b5a"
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
## Upload a site

**URL**: `https://domain.com/api/sites/add.json?id={token}`

**Team URL**: `https://domain.com/api/sites/add.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/sites/add.json?id={token}&scope=admin`

**Method**: POST. Send an archive as `multipart/form-data`; without an archive GET works too.

Creates a site in the storage. What goes into it depends on the parameters:

- with `archive`, the storage unpacks the ZIP archive into the site folder;
- with `url` and no archive, the storage downloads the site from the link;
- with neither, you get an empty folder: put files there with [Site files](#manager) or over FTP.

The main file in the root of the archive must be named `index.php` or `index.html`, see [Preparing websites](../docs/en/sites.md#sites).

A site from a link is downloaded in the background, with no notification. The storage downloads the whole site, not one page: up to 100 MB and for no longer than 10 minutes, see [Downloading sites](../docs/en/sites.md#mirror). An invalid `url` is ignored.

Request parameters:

| Field | Description |
| --- | --- |
| `name`* | Required. Site name, spaces at the edges are trimmed. HTML tags are removed, and quotation marks are stored as the codes `&#34;` and `&#39;`. An empty name causes the `add` error. |
| `scope` | Workspace: `user` (default), `gang` (`team`) or `admin`, see [Workspaces and permissions](#scopes). |
| `type` | Site type, see [Site type](#type). Default: `0`. |
| `glue` | Visibility marker of a team site, see [Visibility marker](#glue). Works in the `gang` workspace and in the `admin` workspace with the `gang` parameter. A positive value must be the ID of a member of that team, otherwise you get `wrong-glue`. Default: `0`. |
| `user` | The `admin` workspace without `gang` only: ID of the user who owns the new site. |
| `gang` | The `admin` workspace only: ID of the team that owns the new site. |
| `archive` | ZIP archive of the site, a `multipart/form-data` field. Put the files in the root of the archive. If the whole site sits in one folder, we take the files out of it. Service folders and files in the root, such as `__MACOSX`, `.git` or `.DS_Store`, are dropped. |
| `url` | Address the storage downloads the site from. Ignored if `archive` is sent. |

In the `user` workspace a site is always created as personal, even if you are a team lead. To create a team site, use `scope=gang`.

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The new site with the fields `id`, `user`, `gang`, `glue`, `name`, `type` and `path`, as in the [site list](#list). Here the site ID comes in the `id` field. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - access to the tracker is not paid, see [Workspaces and permissions](#scopes).
- `user-required` - in the `admin` workspace neither `user` nor `gang` is sent.
- `wrong-glue` - `glue` is greater than 0 but is not the ID of a member of the chosen team.
- `add` - the site was not created: an empty name or a database error.

**Request example:**

```bash
curl -X POST 'https://domain.com/api/sites/add.json?id={token}' \
    -F 'name=Landing about insurance' \
    -F 'type=3' \
    -F 'archive=@site.zip'
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 42,
        "user": 7,
        "gang": 0,
        "glue": 0,
        "name": "Landing about insurance",
        "type": 3,
        "path": "3f/a1b2c3d4e5f6"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "add"
}
```

<a id="edit"></a>
## Edit a site

**URL**: `https://domain.com/api/sites/edit.json?id={token}`

**Team URL**: `https://domain.com/api/sites/edit.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/sites/edit.json?id={token}&scope=admin`

**Method**: POST. Send an archive as `multipart/form-data`; without an archive GET works too.

Changes the name, type and visibility marker of a site and can replace its files. Only the parameters you send are changed. A request with just `uid` answers `ok` and changes nothing. Without `archive` and `url` the storage is not touched, only the site record is updated. The owner of a personal site cannot be changed.

Request parameters:

| Field | Description |
| --- | --- |
| `uid`* | Required. Site ID, also accepted as `sid`. |
| `scope` | Workspace: `user` (default), `gang` (`team`) or `admin`, see [Workspaces and permissions](#scopes). |
| `name` | New name, cleaned as in [Upload a site](#add). If it is missing or empty, the name stays the same. |
| `type` | New site type, see [Site type](#type). If it is missing, the type stays the same. |
| `glue` | New visibility marker of a team site, see [Visibility marker](#glue). Changed only if the parameter is in the request. Ignored for personal sites. A positive value must be the ID of a member of the site's team, otherwise you get `wrong-glue`. |
| `archive` | New ZIP archive, a `multipart/form-data` field, prepared as in [Upload a site](#add). It is unpacked into the site folder over the old files: files with the same names are replaced, the rest stay. |
| `url` | New address to download from. The site folder is emptied first, then the site is downloaded in the background on the same terms as in [Upload a site](#add). Ignored if `archive` is sent. |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The site after the change, with the same fields as in the [Upload a site](#add) response. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - access to the tracker is not paid, see [Workspaces and permissions](#scopes).
- `no-id` - no site ID sent, neither `uid` nor `sid`.
- `bad-id` - there is no site with this ID.
- `auth` - no rights to the site: in the `user` workspace it belongs to someone else or to a team, in the `gang` workspace it is personal or belongs to another team.
- `wrong-glue` - `glue` is greater than 0 but is not the ID of a member of the site's team.
- `edit` - the changes were not saved: a database error, or the site has no owner.

**Request example:**

```bash
curl 'https://domain.com/api/sites/edit.json?id={token}&scope=gang&uid=43&name=Team%20landing%202&glue=-1'
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 43,
        "user": 0,
        "gang": 3,
        "glue": -1,
        "name": "Team landing 2",
        "type": 3,
        "path": "b8/0f9e8d7c6b5a"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "bad-id"
}
```

<a id="del"></a>
## Delete a site

**URL**: `https://domain.com/api/sites/del.json?id={token}`

**Team URL**: `https://domain.com/api/sites/del.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/sites/del.json?id={token}&scope=admin`

**Method**: GET or POST.

Deletes the site record and its folder on the storage with all files. Flow ways and trafficback settings that use this site do not change and keep pointing to the deleted ID. So before deleting, replace the site in those [flows](api-flows.md).

Request parameters:

| Field | Description |
| --- | --- |
| `uid`* | Required. Site ID, also accepted as `sid`. |
| `scope` | Workspace: `user` (default), `gang` (`team`) or `admin`, see [Workspaces and permissions](#scopes). |

The function returns:

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The deleted site, with the same fields as in the [Upload a site](#add) response. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - access to the tracker is not paid, see [Workspaces and permissions](#scopes).
- `no-id` - no site ID sent, neither `uid` nor `sid`.
- `bad-id` - there is no site with this ID.
- `auth` - no rights to the site: in the `user` workspace it belongs to someone else or to a team, in the `gang` workspace it is personal or belongs to another team.
- `del` - the site was not deleted: a database error, or the site has no owner.

**Request example:**

```bash
curl 'https://domain.com/api/sites/del.json?id={token}&uid=42'
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "id": 42,
        "user": 7,
        "gang": 0,
        "glue": 0,
        "name": "Landing about insurance",
        "type": 3,
        "path": "3f/a1b2c3d4e5f6"
    }
}
```

**Error response example:**

```json
{
    "status": "error",
    "error": "auth"
}
```

<a id="download"></a>
## Download a site

**URL**: `https://domain.com/api/sites/download.json?id={token}`

**Team URL**: `https://domain.com/api/sites/download.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/sites/download.json?id={token}&scope=admin`

**Method**: GET or POST.

Returns a ZIP archive with all the site's files. On success the response is the archive itself, not JSON: code 200 with the headers `Content-Type: application/octet-stream` and `Content-Disposition: attachment; filename=site.zip`. On failure you get the usual JSON. To download a single file or folder, use [Site files](#manager) with the `get` action.

Request parameters:

| Field | Description |
| --- | --- |
| `uid`* | Required. Site ID, also accepted as `sid`. |
| `scope` | Workspace: `user` (default), `gang` (`team`) or `admin`, see [Workspaces and permissions](#scopes). |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - access to the tracker is not paid, see [Workspaces and permissions](#scopes).
- `no-id` - no site ID sent, neither `uid` nor `sid`.
- `bad-id` - there is no site with this ID.
- `auth` - no rights to the site: in the `user` workspace it belongs to someone else or to a team, in the `gang` workspace it is personal or belongs to another team. Never returned in the `admin` workspace.
- `download` - the archive could not be obtained: the storage is not set up or is unavailable, or the archive was not created.

**Request example:**

```bash
curl -o site.zip 'https://domain.com/api/sites/download.json?id={token}&uid=42'
```

**Error response example:**

```json
{
    "status": "error",
    "error": "download"
}
```

<a id="manager"></a>
## Site files

**URL**: `https://domain.com/api/sites/manager.json?id={token}`

**Team URL**: `https://domain.com/api/sites/manager.json?id={token}&scope=gang`

**Admin URL**: `https://domain.com/api/sites/manager.json?id={token}&scope=admin`

**Method**: GET or POST, the `put` action needs POST.

A file manager for the site: lists folders, returns and saves files, creates and deletes files and folders. The `act` parameter picks the action, and `file` sets the path inside the site.

Do not send a parameter named `action`: a POST request with it loses its whole body.

Request parameters:

| Field | Description |
| --- | --- |
| `uid`* | Required. Site ID, also accepted as `sid`. |
| `act`* | Required. Action: `dir`, `get`, `put`, `add`, `mkd` or `del`, see below. |
| `scope` | Workspace: `user` (default), `gang` (`team`) or `admin`, see [Workspaces and permissions](#scopes). |
| `file` | Path to a file or folder inside the site, for example `index.html` or `css/style.css`. The path may contain Latin letters, digits, dot, hyphen and underscore, with folders separated by `/`. Not allowed: `/` at the start or end, spaces, empty parts and `..`. The path is up to 1024 characters, each name up to 255. An empty value or `.` means the site root, which only `dir` and `get` accept. A `.` part inside the path and the path `0` are refused too. The path is used as given, letter case included. |
| `code` | `put` only: the file text. Send it in the POST body, as a form or JSON; it is not read from the query string. An empty string makes an empty file. |
| `upload` | `put` only: a file, a `multipart/form-data` field. Use it instead of `code` for binary and large files. The name of the uploaded file is ignored: `file` sets the path. |
| `zip` | `get` of a folder only: any value adds `.zip` to the file name in the response header. For the site root `.zip` is always added. |

Actions:

- `dir` - lists a folder. `data` holds the `dir` array with the names of subfolders and the `file` array with files. Each file has the fields `name`, `time` and `size`: name, modification time as Unix time, and size in bytes. If the path is not a folder or does not exist, you get `is-file`.
- `get` - returns a file. On success the response is the file itself, not JSON, with the headers `Content-Type: application/octet-stream` and `Content-Disposition: attachment; filename="<name>"`. For a folder or the site root the response is a ZIP archive of its contents, with paths in the archive relative to that folder. If the path does not exist, you get `no-file`.
- `put` - saves a file with the text from `code` or the contents of `upload`, creating a new file or replacing an existing one. Send exactly one of the two. The target folder must exist, and if `file` points to a folder, you get `is-dir`. `data` holds `path`, the path of the saved file.
- `add` - creates an empty file. If the path is taken, you get `exist`. `data` holds `path`.
- `mkd` - creates a folder. The parent folder must exist, so create nested folders one at a time. If the path is taken, you get `exist`. `data` holds `path`.
- `del` - deletes a file, or a folder with everything in it. If the path does not exist, you get `no-file`. `data` holds `path`.

Send `code` and `upload` only with the `put` action, otherwise you get `bad-data`.

If the folder is missing, `put`, `add` and `mkd` create nothing. They answer `storage` or `bad-file`, and `add` and `mkd` sometimes even `ok`, so check the result with `dir`.

The function returns (a successful `get` returns a file instead):

| Field | Description |
| --- | --- |
| `status` | `ok` on success, `error` on failure. |
| `error` | Error code, only when `status` is `error`. |
| `data` | The result of the action, see above. |

Error codes:

- `scope` - the workspace is not available to you.
- `unpaid` - access to the tracker is not paid, see [Workspaces and permissions](#scopes).
- `no-id` - no site ID sent, neither `uid` nor `sid`.
- `bad-id` - there is no site with this ID.
- `auth` - no rights to the site: in the `user` workspace it belongs to someone else or to a team, in the `gang` workspace it is personal or belongs to another team. Never returned in the `admin` workspace.
- `no-act` - `act` is not sent.
- `bad-act` - unknown action.
- `bad-path` - the path breaks the rules given for the `file` parameter.
- `no-path` - `file` is not sent for `put`, `add`, `mkd` or `del`.
- `no-data` - neither `code` nor `upload` is sent for `put`.
- `bad-data` - both `code` and `upload` are sent for `put`, or one of them is sent with another action. A failed file upload, for example of a file that is too large, gets the same answer.
- `failed` - the server could not prepare the text from `code` for sending.
- `storage` - the storage is not set up, is unavailable or gave an unexpected answer.
- `no-file` - there is no file or folder at this path.
- `is-file` - for `dir`: the path is not a folder or does not exist.
- `is-dir` - for `put`: the path points to a folder.
- `exist` - for `add` and `mkd`: the path is already taken.
- `no-access` - the storage did not allow writing or deleting in this folder.
- `bad-file` - the storage could not save the file.
- `no-upload`, `bad-upload` - for `put`: the storage did not receive the file, for example because it is larger than the storage server accepts.

**Request example, a folder list:**

```bash
curl 'https://domain.com/api/sites/manager.json?id={token}&uid=42&act=dir&file=css'
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "dir": [],
        "file": [
            {
                "name": "style.css",
                "time": 1767225600,
                "size": 15
            }
        ]
    }
}
```

**Request example, saving text to a file:**

```bash
curl -X POST 'https://domain.com/api/sites/manager.json?id={token}&uid=42&act=put&file=js/app.js' \
    --data-urlencode 'code=console.log("hello");'
```

**Successful response example:**

```json
{
    "status": "ok",
    "data": {
        "path": "js/app.js"
    }
}
```

**Request example, downloading a file:**

```bash
curl -o index.html 'https://domain.com/api/sites/manager.json?id={token}&uid=42&act=get&file=index.html'
```

**Error response example:**

```json
{
    "status": "error",
    "error": "no-file"
}
```
