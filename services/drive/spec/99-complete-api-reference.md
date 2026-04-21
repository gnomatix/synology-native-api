# Synology Drive: Complete API Reference

Exhaustive inventory of every verified endpoint. Each entry links to its detailed page. See [00-overview.md](00-overview.md) for global conventions.

## SYNO.SynologyDrive.Files

Endpoint: `/webapi/entry.cgi`. Detail: [01-namespaces.md](01-namespaces.md).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 5 | List directory contents |
| `get` | 5 | Fetch single file/folder metadata |
| `create` | negotiated | Create file or folder |
| `update` | negotiated | Rename/move/modify properties |
| `delete` | negotiated | Trash or permanent delete |
| `copy` | negotiated | Cross-directory copy (async) |
| `move` | negotiated | Cross-directory move (async) |
| `upload` | 8 | Multipart upload |
| `download` | 7 | Download (supports zip of multiple files) |
| `search` | 4 | Keyword + filter search |
| `count_files` | 11 | Recursive count/size |
| `star` | negotiated | Favorites toggle |
| `label` | negotiated | Batch label apply/remove |
| `request_access` | negotiated | Request access to a restricted file |

## SYNO.SynologyDrive.Sharing

Detail: [02-sharing.md](02-sharing.md#synosynologydrivesharing).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `create_link` | negotiated | Create a sharing link (wire method — Java method has an upstream typo) |
| `update` | negotiated | Modify ACLs |
| `invite` | negotiated | **UNVERIFIED** — declared but implementation not in cached Retrofit |
| `list` | negotiated | **UNVERIFIED** — declared but implementation not in cached Retrofit |

## SYNO.SynologyDrive.AdvanceSharing

Detail: [02-sharing.md](02-sharing.md#synosynologydriveadvancesharing).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `create` | negotiated | Create advanced (public-link) share |
| `get` | negotiated | Read share settings |
| `update` | negotiated | Change expiration/password/role |
| `delete` | negotiated | Revoke share |

## SYNO.SynologyDrive.TeamFolders

Detail: [02-sharing.md](02-sharing.md#synosynologydriveteamfolders).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | negotiated | List accessible team folders |

## SYNO.SynologyDrive.Revisions

Detail: [03-revisions-notifications.md](03-revisions-notifications.md#synosynologydriverevisions).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `restore` | negotiated | Restore an older revision (async) |
| `download` | 2 | Download a specific revision |

## SYNO.SynologyDrive.Notifications

Detail: [03-revisions-notifications.md](03-revisions-notifications.md#synosynologydrivenotifications).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | negotiated | Paginated notifications |
| `create` | negotiated | Internal: create notification |
| `delete` | 2 | Dismiss |

## SYNO.SynologyDrive.Profiles

Detail: [03-revisions-notifications.md](03-revisions-notifications.md#synosynologydriveprofiles).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `get_sync_profiles` | 2 | Retrieve desktop-sync profile config |
