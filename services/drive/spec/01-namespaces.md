# File Operations: SYNO.SynologyDrive.Files

The `SYNO.SynologyDrive.Files` namespace is the primary interface for file and folder CRUD, upload, download, search, and metadata-label management. Every method runs against `POST /webapi/entry.cgi` with `api=SYNO.SynologyDrive.Files`.

Global conventions (envelope, auth, common error codes) live in [00-overview.md](00-overview.md).

**Version column in the catalog table:**
- An integer means the Android client pins `Math.min(<n>, api.getMaxVersion())` at the call site.
- `negotiated` means the client does not pin a version and relies on `SYNO.API.Info` advertising a single usable version.

| Method | Ver | Purpose | Source |
| :--- | :---: | :--- | :--- |
| `list` | 5 | List directory contents | `ApiSynoDriveFiles.java:259` |
| `get` | 5 | Fetch metadata for one file/folder | `ApiSynoDriveFiles.java:227` |
| `create` | negotiated | Create file/folder | `ApiSynoDriveFiles.java:590–606` |
| `update` | negotiated | Rename/move/modify properties | `ApiSynoDriveFiles.java:240` |
| `delete` | negotiated | Delete (trash or permanent) | `ApiSynoDriveFiles.java:608` |
| `copy` | negotiated | Cross-directory copy | `ApiSynoDriveFiles.java:580` |
| `move` | negotiated | Cross-directory move | `ApiSynoDriveFiles.java:558` |
| `upload` | 8 | Multipart upload | `ApiSynoDriveFiles.java:474–534` |
| `download` | 7 | Download file (supports multi-file zip) | `ApiSynoDriveFiles.java:389` |
| `search` | 4 | Keyword + filter search | `ApiSynoDriveFiles.java:725–797` |
| `count_files` | 11 | Recursive size/count query | `ApiSynoDriveFiles.java:918` |
| `star` | negotiated | Favorites toggle | `ApiSynoDriveFiles.java:551` |
| `label` | negotiated | Apply/remove labels on multiple files | `ApiSynoDriveFiles.java:615–633` |
| `request_access` | negotiated | Request access to a restricted file | `ApiSynoDriveFiles.java:635` |

Detail sections below cover the most commonly-used methods with full templates. Remaining methods have compact entries at the bottom.

---

## Create File or Folder

> Create a new empty file or folder at the given path.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Files` method=`create` version=`negotiated`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `path` | String | yes | Absolute path, e.g. `/MyDrive/new-folder`. |
| `type` | String | yes | `"file"` or `"folder"`. |
| `conflict_action` | String | no | How to handle a name collision: `"version"` (keep old as a revision), `"autorename"` (append a suffix), `"stop"` (fail). |
| `mute` | Boolean | no | Suppress client-side notifications. |

### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.SynologyDrive.Files' \
  --data-urlencode 'method=create' \
  --data-urlencode 'version=5' \
  --data-urlencode 'path=/MyDrive/new-folder' \
  --data-urlencode 'type=folder' \
  --data-urlencode 'conflict_action=autorename'
```

### Response — `FileGetResponseVo` (wraps `FileInfoVo`)

```json
{
  "success": true,
  "data": {
    "name": "new-folder",
    "path": "/MyDrive/new-folder",
    "file_id": "842312_687123",
    "type": "dir",
    "modified_time": 1704387654,
    "size": 0,
    "starred": false
  }
}
```

Additional `FileInfoVo` fields seen in client usage: `owner`, `permission`, `properties`, `revision`, `content_type`, `sync_id`. See `FileInfoVo.java:11–49` for the full shape.

> **Source:** `ApiSynoDriveFiles.java:590–606` `setAsCreateFolder()`. Response from `FileGetResponseVo` extends `BasicResponseVo`.

## Upload File

> Upload a file's bytes. Request is multipart; the routing params are form fields, and the file bytes are a separate multipart part.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Files` method=`upload` version=`8` (pinned)

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `path` | String | yes | Destination path **including the target filename**, e.g. `/MyDrive/report.pdf`. |
| `type` | String | yes | `"file"`. |
| `conflict_action` | String | no | `"version"`, `"autorename"`, or `"stop"`. |
| `modified_time` | Long | no | Epoch seconds to set on the uploaded file. |
| `mute` | Boolean | no | Suppress notifications. |
| `sharing_token` | String | no | When uploading into a shared folder via a sharing link. |
| *(file content)* | binary | yes | A multipart part containing the file bytes. |

### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  -F 'api=SYNO.SynologyDrive.Files' \
  -F 'method=upload' \
  -F 'version=8' \
  -F 'path=/MyDrive/report.pdf' \
  -F 'type=file' \
  -F 'conflict_action=autorename' \
  -F "file=@./report.pdf"
```

### Response — `FileGetResponseVo`

Returns `FileInfoVo` for the uploaded file (same shape as `create`).

> **Source:** `ApiSynoDriveFiles.java:474–534` `setAsUpload()`. Version pinned at `ApiSynoDriveFiles.java:488`.

## Search Files

> Server-side search across the user's accessible Drive content.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Files` method=`search` version=`4` (pinned)

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `keyword` | String | no | Search text (filename + content). |
| `location` | String | no | Scope: `MyDrive`, a team-folder path, or a specific folder path. |
| `file_type` | String | no | Filter: `image`, `document`, `music`, `video`, or additional client values at `ApiSynoDriveFiles.java:120–133`. |
| `owner` | String | no | Restrict to files owned by a specific user ID. |
| `labels` | JSON Array | no | Require files to have all of the listed labels. |
| `min_size` / `max_size` | Long | no | Byte-size bounds. |
| `start_date` / `end_date` | Long | no | Modified-time range, epoch seconds. |
| `time` | String | no | Relative time filter (e.g., recent ranges). |
| `offset` | Integer | no | Pagination offset. |
| `limit` | Integer | no | Page size. |

### Response — `FileListResponseVo`

```json
{
  "success": true,
  "data": {
    "items": [ /* FileInfoVo, ... */ ],
    "total": 42
  }
}
```

> **Source:** `ApiSynoDriveFiles.java:725–797` `setAsListSearch()`. Filter-key constants at `:120–133`.

## Metadata Labeling

> Apply or remove one or more labels on a batch of files in a single call.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Files` method=`label` version=`negotiated`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `files` | JSON Array | yes | Array of `{"path": "..."}` objects. Every entry must name an existing file/folder. |
| `labels` | JSON Array | yes | Array of `{"action": "add"\|"delete", "label_id": <Long>}` objects applied to every file in `files`. |

### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.SynologyDrive.Files' \
  --data-urlencode 'method=label' \
  --data-urlencode 'version=1' \
  --data-urlencode 'files=[{"path":"/MyDrive/spec.pdf"}]' \
  --data-urlencode 'labels=[{"action":"add","label_id":17}]'
```

### Response — `BasicResponseVo`

```json
{ "success": true }
```

> **Source:** `ApiSynoDriveFiles.java:615–633` `setAsLabelFiles()`.

---

## Compact entries

The remaining `Files` methods follow the same envelope and routing conventions. Detailed parameter pages can be added once live traffic is captured; the shapes below are extracted directly from the Retrofit interface.

### List

`method=list` version=`5`. Sort/filter directory contents. Parameters include `path`, `offset`, `limit`, `sort_by`, `sort_direction`. Response: `FileListResponseVo`. Source: `ApiSynoDriveFiles.java:259`.

### Get

`method=get` version=`5`. Fetch metadata for one file by `path` or `file_id`. Response: `FileGetResponseVo`. Source: `ApiSynoDriveFiles.java:227`.

### Update

`method=update` version=`negotiated`. Rename or alter file properties. Parameters include `path` (source), `new_name`, property fields. Source: `ApiSynoDriveFiles.java:240`.

### Delete

`method=delete` version=`negotiated`. Trash or permanently delete. Parameters: `files` (JSON array of paths), `permanent` (Boolean). Source: `ApiSynoDriveFiles.java:608`.

### Copy / Move

`method=copy` or `method=move` version=`negotiated`. Cross-directory operations. Parameters: `files` (JSON array), `to_parent_folder_path`, `conflict_action`. Response: `AsyncTaskResponseVo` (returns `async_task_id` for long-running operations). Source: `ApiSynoDriveFiles.java:580` / `:558`.

### Download

`method=download` version=`7` (pinned). Stream one or more files; multiple files are zipped. Parameters: `files` (JSON array), `archive_name`. Response: streaming body (not JSON). Source: `ApiSynoDriveFiles.java:389`.

### count_files

`method=count_files` version=`11` (pinned). Recursive size + count. Parameter: `path`. Source: `ApiSynoDriveFiles.java:918`.

### Star

`method=star` version=`negotiated`. Toggle favorite. Parameter: `files` (JSON array). Source: `ApiSynoDriveFiles.java:551`.

### request_access

`method=request_access` version=`negotiated`. Request access to a restricted file, e.g., a link recipient requesting edit access. Source: `ApiSynoDriveFiles.java:635`.
