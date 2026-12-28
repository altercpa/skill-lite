# Sites API

The site storage functions let you upload sites, edit and download them, and work with single files. To learn how to set up the storage, read [Site storage](../docs/en/sites.md). To learn how to get a site ready for work, read [Preparing a site](../docs/en/prepare.md).

The token, request format, errors and workspaces are described in [API interface](api.md).

<a id="functions"></a>
## Functions

| Function | What it does |
| --- | --- |
| [Site list](#list) | Find sites and get their IDs |
| [Upload a site](#add) | Create a site from a ZIP archive, from a URL or empty |
| [Edit a site](#edit) | Change the name, type, access or files of a site |
| [Delete a site](#del) | Delete a site together with its files |
| [Download a site](#download) | Get all files of a site in one archive |
| [Site files](#manager) | List a folder, download, save or delete a single file |

<a id="rules"></a>
## Good to know

- Sites from the storage are used in [flow ways](api-flows.md) and in trafficback. To choose a site, set its numeric ID there.
- Site files are kept in the team storage if one is connected. Without it, personal sites are kept in the owner's personal storage or, if there is none, in the system storage, and team sites go straight to the system storage.
- The upload, edit and delete functions do not report errors of the storage itself. After an upload, check the site contents with [Site files](#manager).
- Only a team lead using the team address or an administrator can edit, delete or download a team site and work with its files. Team members use the sites available to them in their flows.

<a id="record"></a>
## Site data

The list, upload, edit and delete functions return a site with the same fields:

| Field | Description |
| --- | --- |
| `id` | Numeric site ID. In the [site list](#list) this field is called `uid`. |
| `user` | ID of the owner of a personal site, `0` for a team site. |
| `gang` | ID of the team that owns the site, `0` for a personal site. |
| `glue` | [Team site access](#glue), always `0` for a personal site. |
| `name` | Site name. |
| `type` | [Site type](#type). |
| `path` | Site folder in the storage. Add it to the storage address to open the site in a browser. |

<a id="list"></a>
## sites/list - Site list

**Method**: GET, POST

- User: `https://domain.com/api/sites/list.json?id={token}`
- Team: `https://domain.com/api/sites/list.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/sites/list.json?id={token}&scope=admin`

Returns the list of sites uploaded to the storage. Your personal list also includes the team sites assigned to you.

<a id="list-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | — | Numeric site ID. |
| `search` | string | — | Words that the site name must contain. |
| `type` | int | — | [Site type](#type). |
| `glue` | int | — | [Team site access](#glue). Used only when searching team sites. |
| `page` | int | — | Page number, default `1`. |
| `show` | int | — | Sites per page, default `0`: all sites at once. |
| `user` | int | — | Team and administrator only: ID of the user whose sites you need. In a team, these are the sites assigned to the member. |
| `gang` | int | — | Administrator only: ID of the team whose sites you need. |

<a id="list-request"></a>
### Request

```bash
curl 'https://domain.com/api/sites/list.json?id={token}' \
  --data-urlencode 'type=3' \
  --data-urlencode 'show=20'
```

<a id="list-response"></a>
### Response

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
      "glue": 7,
      "name": "Team landing",
      "type": 3,
      "path": "b8/0f9e8d7c6b5a"
    }
  }
}
```

| Field | Description |
| --- | --- |
| `total` | Total number of sites that match the request. |
| `page` | Page number. |
| `show` | Sites per page, `0` - all sites at once. |
| `data` | The sites, keyed by numeric site ID. The fields are listed in [Site data](#record), and the ID is in `uid`. |

<a id="add"></a>
## sites/add - Upload a site

**Method**: GET, POST

- User: `https://domain.com/api/sites/add.json?id={token}`
- Team: `https://domain.com/api/sites/add.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/sites/add.json?id={token}&scope=admin`

Creates a new site in the storage. You can pass the site contents in one of these ways:

- **ZIP archive** in the `archive` field. The archive root must contain an `index.php` or `index.html` file, which becomes the main page of the site.
- **URL of an existing site** in the `url` field. The storage downloads it in the background, for no longer than 10 minutes and no more than 100 MB.
- **No contents**. The storage creates an empty folder, and you can upload files to it over FTP or with [Site files](#manager).

> [!WARNING]
> **Important!** The server tries to download the entire site from the URL, not a single page. Do not pass URLs of large sites, such as news portals.

<a id="add-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `name` | string | yes | Site name. |
| `type` | int | — | [Site type](#type), default `0`. |
| `archive` | file | — | ZIP archive with the site files. |
| `url` | string | — | URL of the site to download. Used if no archive is passed. |
| `glue` | int | — | Team sites only: [access to the site](#glue), default `0`. |
| `user` | int | — | Administrator only: ID of the user who will own the site. |
| `gang` | int | — | Administrator only: ID of the team that will own the site. |

As an administrator, you must specify the site owner: a user in the `user` field or a team in the `gang` field.

<a id="add-request"></a>
### Request

```bash
curl 'https://domain.com/api/sites/add.json?id={token}' \
  --form-string 'name=Landing about insurance' \
  --form-string 'type=3' \
  -F 'archive=@site.zip'
```

<a id="add-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | [Data of the new site](#record). |

<a id="add-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `user-required` | The owner of the new site is missing. | Pass the owner's ID in the `user` or `gang` field. |
| `wrong-glue` | The user in the `glue` field is not a member of this team. |  |
| `add` | The site could not be created, most often because the name is empty. | Pass a name in the `name` field. |

<a id="edit"></a>
## sites/edit - Edit a site

**Method**: GET, POST

- User: `https://domain.com/api/sites/edit.json?id={token}`
- Team: `https://domain.com/api/sites/edit.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/sites/edit.json?id={token}&scope=admin`

Changes the name, type and access of a site, and can also update its files. Parameters you do not pass keep their values.

A new archive is unpacked over the old files: files with the same names are replaced, the rest stay.

> [!WARNING]
> **Important!** If you pass a URL in the `url` field, all current site files are deleted before the download. If you need them, [download the site](#download) first.

<a id="edit-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | yes | Numeric site ID. Aliases: sid |
| `name` | string | — | New site name. |
| `type` | int | — | New [site type](#type). |
| `archive` | file | — | ZIP archive with the new site files. |
| `url` | string | — | URL of the site to download instead of the current one. Used if no archive is passed. |
| `glue` | int | — | Team sites only: new [access to the site](#glue). |

<a id="edit-request"></a>
### Request

```bash
curl 'https://domain.com/api/sites/edit.json?id={token}' \
  --data-urlencode 'uid=42' \
  --data-urlencode 'name=Landing about insurance 2' \
  --data-urlencode 'type=4'
```

<a id="edit-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "id": 42,
    "user": 7,
    "gang": 0,
    "glue": 0,
    "name": "Landing about insurance 2",
    "type": 4,
    "path": "3f/a1b2c3d4e5f6"
  }
}
```

| Field | Description |
| --- | --- |
| `data` | [Site data](#record) after the change. |

<a id="edit-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-id` | The site ID is missing. |  |
| `bad-id` | There is no site with this ID. |  |
| `auth` | The site is not yours. | For a team site, use the team address. |
| `wrong-glue` | The user in the `glue` field is not a member of this team. |  |
| `edit` | The changes could not be saved. |  |

<a id="del"></a>
## sites/del - Delete a site

**Method**: GET, POST

- User: `https://domain.com/api/sites/del.json?id={token}`
- Team: `https://domain.com/api/sites/del.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/sites/del.json?id={token}&scope=admin`

Deletes a site together with all its files in the storage. A deleted site cannot be restored.

> [!WARNING]
> **Important!** A deleted site is not removed from flow settings automatically. Before you delete it, choose another site in the [ways and trafficback](api-flows.md) that use it.

<a id="del-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | yes | Numeric site ID. Aliases: sid |

<a id="del-request"></a>
### Request

```bash
curl 'https://domain.com/api/sites/del.json?id={token}' \
  --data-urlencode 'uid=42'
```

<a id="del-response"></a>
### Response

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

| Field | Description |
| --- | --- |
| `data` | [Data of the deleted site](#record). |

<a id="del-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-id` | The site ID is missing. |  |
| `bad-id` | There is no site with this ID. |  |
| `auth` | The site is not yours. | For a team site, use the team address. |
| `del` | The site could not be deleted. |  |

<a id="download"></a>
## sites/download - Download a site

**Method**: GET, POST

- User: `https://domain.com/api/sites/download.json?id={token}`
- Team: `https://domain.com/api/sites/download.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/sites/download.json?id={token}&scope=admin`

Downloads a ZIP archive with all the site files. To download a single file or folder, use [Site files](#manager).

<a id="download-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | yes | Numeric site ID. Aliases: sid |

<a id="download-request"></a>
### Request

```bash
curl -o site.zip 'https://domain.com/api/sites/download.json?id={token}' \
  --data-urlencode 'uid=42'
```

<a id="download-response"></a>
### Response

The function returns the `site.zip` file on success, or an object with an error code on failure.

<a id="download-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-id` | The site ID is missing. |  |
| `bad-id` | There is no site with this ID. |  |
| `auth` | The site is not yours. | For a team site, use the team address. |
| `download` | The archive could not be obtained from the storage. | Check that the storage is set up and available. |

<a id="manager"></a>
## sites/manager - Site files

**Method**: GET, POST

- User: `https://domain.com/api/sites/manager.json?id={token}`
- Team: `https://domain.com/api/sites/manager.json?id={token}&scope=gang`
- Administrator: `https://domain.com/api/sites/manager.json?id={token}&scope=admin`

Works with individual files and folders of a site: lists a folder and downloads, saves and deletes files. Specify the action in the `act` field and the path to a file or folder inside the site in the `file` field.

<a id="manager-params"></a>
### Parameters

| Parameter | Type | Req. | Description |
|---|---|---|---|
| `uid` | int | yes | Numeric site ID. Aliases: sid |
| `act` | string | yes | Action on a file or folder. |
| `file` | string | — | Path to a file or folder inside the site, for example `css/style.css`. Without it, `dir` and `get` work with the site root. The other actions require the path. |
| `code` | string | — | `put` only: the file text, sent by POST. |
| `upload` | file | — | `put` only: a file to upload, used instead of `code`. Suitable for images and large files. |
| `zip` | bool | — | `get` only: add the `.zip` extension to the archive name when you download a folder. |

Action on a file or folder `act`:

| Value | Description |
| --- | --- |
| `dir` | List a folder. |
| `get` | Download a file. A folder is downloaded as a ZIP archive. |
| `put` | Save a file with the text from `code` or the contents of `upload`. An existing file is replaced. |
| `add` | Create an empty file. |
| `mkd` | Create a folder. |
| `del` | Delete a file, or a folder with everything in it. |

A path may contain Latin letters, digits, dot, hyphen and underscore, with folders separated by `/`. The folder where you create a file or another folder must already exist. Create nested folders one at a time.

<a id="manager-request"></a>
### Request

Folder contents

```bash
curl 'https://domain.com/api/sites/manager.json?id={token}' \
  --data-urlencode 'uid=42' \
  --data-urlencode 'act=dir' \
  --data-urlencode 'file=css'
```

Save text to a file

```bash
curl 'https://domain.com/api/sites/manager.json?id={token}' \
  -H 'Content-Type: application/json' \
  --data-raw '{"uid": 42, "act": "put", "file": "js/app.js", "code": "console.log(\"hello\");"}'
```

<a id="manager-response"></a>
### Response

```json
{
  "status": "ok",
  "data": {
    "dir": [
      "fonts"
    ],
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

For the `dir` action, `data` contains:

| Field | Description |
| --- | --- |
| `dir` | Array of subfolder names. |
| `file` | Array of files, the fields are listed below. |

Inside `file`, each file is an object with these fields:

| Field | Description |
| --- | --- |
| `name` | File name. |
| `time` | File modification time as a Unix timestamp. |
| `size` | File size in bytes. |

Actions put, add, mkd and del

```json
{
  "status": "ok",
  "data": {
    "path": "js/app.js"
  }
}
```

For these actions, `data` contains:

| Field | Description |
| --- | --- |
| `path` | Path to the saved, created or deleted file or folder. |

The `get` action returns the file itself on success, or an object with an error code on failure.

<a id="manager-errors"></a>
### Errors

| Code | What happened | What to do |
|---|---|---|
| `no-id` | The site ID is missing. |  |
| `bad-id` | There is no site with this ID. |  |
| `auth` | The site is not yours. | For a team site, use the team address. |
| `no-act` | The action is missing. |  |
| `bad-act` | Invalid action. |  |
| `no-path` | The path to a file or folder is missing. |  |
| `bad-path` | Invalid path to a file or folder. |  |
| `no-data` | The contents of the file to save are missing. | Pass the text in the `code` field or a file in the `upload` field. |
| `bad-data` | The file was not uploaded, both `code` and `upload` are passed, or they are passed with an action other than `put`. |  |
| `no-file` | There is no file or folder at this path. |  |
| `is-file` | There is no folder at this path, so its contents cannot be listed. |  |
| `is-dir` | There is a folder at this path, so the file cannot be saved. |  |
| `exist` | A file or folder with this path already exists. |  |
| `no-access` | The storage has no permission to write or delete in this folder. |  |
| `bad-file` | The storage could not save the file. | Check that the folder for the file exists. |
| `no-upload`, `bad-upload` | The storage did not receive the file. | Check that the file size does not exceed the server limits. |
| `failed` | The file text could not be prepared for sending. |  |
| `storage` | The storage is not set up, not available or could not perform the action. | Check that the folder for the file exists and the storage is available. |

<a id="glue"></a>
## Team site access

The `glue` field determines which team members can use a team site in their flows:

| Value | Description |
| --- | --- |
| `0` | The site is hidden from members and available only to team leads (default). |
| `-1` | Public site for the whole team. |
| User ID | The site is assigned to one team member. |

<a id="type"></a>
## Site type

The `type` field determines where the site is offered for selection in the flow settings:

| Value | Description |
| --- | --- |
| `0` | No type: the site is offered everywhere (default). |
| `1` | White: only for trafficback. |
| `2` | Black: only for ways. |
| `3` | Landing: only for the second step. |
| `4` | Preland: only for the first step. |
