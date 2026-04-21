# Revisions, Notifications, Profiles

Three support namespaces covering file version history, the user's notification feed, and sync-profile configuration.

Global conventions (envelope, auth, common error codes) live in [00-overview.md](00-overview.md).

---

## SYNO.SynologyDrive.Revisions

File revision history and restoration. Drive stores file versions when `conflict_action=version` is used on upload/create, and exposes them through this namespace.

### restore

> Restore an older revision of a file. Runs as an asynchronous task.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Revisions` method=`restore` version=`negotiated`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `files` | JSON Array | yes | Array of `{"path": "...", "version_id": "..."}` objects. |
| `conflict_action` | String | hardcoded | Sent as `"autorename"` by the official client. |

#### Response — `AsyncTaskResponseVo`

```json
{
  "success": true,
  "data": { "async_task_id": "task_17043876542000001" }
}
```

Poll task status via the shared async-task API.

> **Source:** `ApiSynoDriveRevisions.java:60–70` `setAsRestore()`.

### download

> Download a specific historical revision of a file (optionally as a zip of multiple revisions).

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Revisions` method=`download` version=`2` (pinned)

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `files` | JSON Array | yes | Array of `{"path": "...", "version_id": "..."}`. |
| `force_download` | Boolean | yes | Force a download disposition (rather than inline). |
| `download_type` | String | yes | Client-specific; see source. |
| `archive_name` | String | no | Override the zip filename when downloading multiple revisions. |

#### Response

Streaming body (not JSON).

> **Source:** `ApiSynoDriveRevisions.java:78–99` `setAsDownload()`. Version pinned at line 83.

---

## SYNO.SynologyDrive.Notifications

The user's in-app notification feed.

### list

> Retrieve paginated notifications.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Notifications` method=`list` version=`negotiated`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `offset` | Integer | no | Pagination offset. |
| `limit` | Integer | no | Page size. |

#### Response — `NotificationListResponseVo`

```json
{
  "success": true,
  "data": {
    "items": [ /* NotificationVo, ... */ ],
    "total": 17
  }
}
```

> **Source:** `ApiSynoDriveNotifications.java:45–50`.

### create

> Create a notification entry (used by internal client operations, rarely needed by third-party integrations).

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Notifications` method=`create` version=`negotiated`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `type` | String | yes | Notification type discriminator. |
| `content` | String | yes | Stringified JSON of the notification payload (generated from `NotificationTaskContent` in the client). |

> **Source:** `ApiSynoDriveNotifications.java:52–57`.

### delete

> Dismiss a notification.

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Notifications` method=`delete` version=`2` (pinned)

Parameters: notification identifier (exact field name **UNVERIFIED** — pin via live traffic).

> **Source:** `ApiSynoDriveNotifications.java:59–68`.

---

## SYNO.SynologyDrive.Profiles

User sync-profile configuration. Typically used by the desktop sync client; third-party integrations rarely need it.

### get_sync_profiles

`POST /webapi/entry.cgi` — `SYNO.SynologyDrive.Profiles` method=`get_sync_profiles` version=`2` (pinned)

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `parameter` | JSON Object | no | Nested `{"path": "..."}` — restrict the profile lookup to a specific path. |

#### Response — `ProfilesResponseVo`

Contains a list of `ProfileVo` entries describing the user's active sync profiles.

> **Source:** `ApiSynoDriveProfiles.java:73–88` `setAsGetSync()`. Version pinned at line 93.
