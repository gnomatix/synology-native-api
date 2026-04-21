# Sharing, Advanced Sharing, Team Folders

Drive exposes three related namespaces for permission management:

- **`SYNO.SynologyDrive.Sharing`** — basic per-item ACL and sharing-link creation.
- **`SYNO.SynologyDrive.AdvanceSharing`** — fine-grained public-link control (expiration, password, role).
- **`SYNO.SynologyDrive.TeamFolders`** — organization-level shared roots.

Global conventions (envelope, auth, common error codes) live in [00-overview.md](00-overview.md).

---

## SYNO.SynologyDrive.Sharing

### create_link

> Create a sharing link for a file or folder.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Sharing` method=`create_link` version=`negotiated`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `path` | String | yes | Target file/folder. |

#### Response — `SharingCreateLinkResponseVo`

Returns the created link with its URL and link metadata.

> **Source:** `ApiSynoDriveSharing.java:48` `setAsCeateLink()` (method name `create_link` is the wire protocol; the Java method name preserves an upstream typo — do not "fix" it in client code that matches by method identity).

### update

> Update permissions on a file or folder (add/remove members, change roles).

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Sharing` method=`update` version=`negotiated`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `path` | String | yes | Target file/folder. |
| `permissions` | JSON Array | yes | Array of `{action, member, role}` objects — `action` is `"add"`/`"remove"`/`"update"`, `member` is the user/group identifier, `role` is the permission level. |

#### Response — `BasicResponseVo`

> **Source:** `ApiSynoDriveSharing.java:78` `setAsUpdate()`.

### invite / list

Methods `invite` and `list` are declared in the source enum but their implementations aren't visible in the decompiled Retrofit interface. Parameters and response shapes are **UNVERIFIED**.

> **Source:** `ApiSynoDriveSharing.java:49` / `:50`.

---

## SYNO.SynologyDrive.AdvanceSharing

Public-link-style sharing with fine-grained controls.

### create

> Create an advanced (public-link) share for a file or folder.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.AdvanceSharing` method=`create` version=`negotiated`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `path` | String | yes | File or folder to share. |

#### Response — `AdvSharingGetResponseVo`

Contains the sharing-link URL and initial settings.

> **Source:** `ApiSynoDriveAdvanceSharing.java:63–70`.

### get

`method=get` — fetch current share settings for a path.

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `path` | String | yes | File or folder. |

Response: `AdvSharingGetResponseVo`. Source: `ApiSynoDriveAdvanceSharing.java:54–61`.

### update

> Modify an existing share's settings.

`method=update` version=`negotiated`

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `path` | String | yes | Path of the shared resource. |
| `sharing_link` | String | yes | The link identifier to update. |
| `due_date` | Long | no | Expiration timestamp (epoch seconds). |
| `role` | String | no | Permission level for link recipients. |
| `protect_password` | String | no | Password-protect the link. |

Response: `AdvSharingGetResponseVo`. Source: `ApiSynoDriveAdvanceSharing.java:82–94`.

### delete

`method=delete`. Parameters: `path`, `sharing_link`. Response: `BasicResponseVo`. Source: `ApiSynoDriveAdvanceSharing.java:72–80`.

---

## SYNO.SynologyDrive.TeamFolders

### list

> List accessible team folders for the authenticated user.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.TeamFolders` method=`list` version=`negotiated`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `sort_by` | String | no | `name`, `mtime`, `atime`, `type`, `owner_name`, or `size` (see `ApiSynoDriveTeamFolders.java:19–24, 59–77`). |
| `sort_direction` | String | no | `asc` or `desc`. |

#### Response — `TeamFolderListResponseVo`

Returns the list of team folders the user has access to, with their metadata.

> **Source:** `ApiSynoDriveTeamFolders.java:47–51` `setAsList()`.
