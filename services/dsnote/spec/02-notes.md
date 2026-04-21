# Notes: SYNO.NoteStation.Note

The primary note-content namespace. Supports creation, listing, content fetch, editing, version history, and encryption.

Global conventions (envelope, auth, error codes) live in [00-overview.md](00-overview.md).

Version flag constants (from `ApiNSNote.java`):
- `VERSION=1`
- `VERSION_4_ATTACH_SEARCH=4` — current; enables searching inside attachments.

Supported versions: `[1, 2, 3, 4]`.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 4 | List notes (by notebook, filter, or smart-notebook) |
| `get` | 4 | Fetch a note's content |
| `create` | 4 | Create a new note |
| `set` | 4 | Update a note |
| `delete` | 1 | Move to recycle / permanent delete |
| `copy` | 1 | Copy a note to another notebook |
| `restore` | 1 | Restore a note from the recycle |
| `download` | 1 | Download an attached file |
| `get_attachment_text` | 1 | Extract text content from an attachment |

## List Notes

> Paginated list of notes within a notebook, by filter, or by smart notebook.

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Note` method=`list` version=`4`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `filter` | JSON Object | no | Complex filter: keywords, `notebook_id`, tag IDs, date ranges, etc. |
| `smart_id` | String | no | Use a saved smart notebook instead of `filter`. |
| `perm_from` | String | no | Permission context — e.g. `"smart"` when listing via a smart notebook. |
| `offset` | Integer | no | Pagination offset. |
| `limit` | Integer | no | Page size. |

### Response

```json
{
  "success": true,
  "data": {
    "notes": [ /* NoteVo, ... */ ],
    "total": 84
  }
}
```

## Get Note Content

> Fetch a single note, optionally at a specific version.

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Note` method=`get` version=`4`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `object_id` | String | yes | Note ID. |
| `version` | String | no | Specific version identifier — omit for the current version. |

### Response — `NoteVo`

Fields (from `NoteVo.java:34–58`):

```jsonc
{
  "success": true,
  "data": {
    "object_id":  "note_abc123",
    "title":      "Project Plan",
    "brief":      "Milestones for Q2...",
    "content":    "<p>HTML body...</p>",
    "category":   "",
    "ctime":      1704300000,
    "mtime":      1704387654,
    "encrypt":    false,
    "ver":        4,
    "parent_id":  "notebook_xyz",
    "tag":        ["tag_1", "tag_2"],
    "attachment": { /* map of file_id -> AttachmentVo */ },
    "acl":        null,
    "owner":      "alice",
    "thumb":      null,
    "perm":       "rw",
    "latitude":   null,
    "longitude":  null,
    "location":   null,
    "link_id":    null,
    "recycle":    false,
    "source_url": null,
    "individual_joined": false,
    "individual_shared": false
  }
}
```

## Create Note

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Note` method=`create` version=`4`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `notebook_id` | String | yes | Target notebook. |
| `title` | String | yes | Note title. |
| `content` | String | yes | Note body. HTML or JSON (DS Note's rich text format). |
| `tag_ids` | JSON Array | no | Initial tags to apply. |
| `source_url` | String | no | URL the note was captured from (for web-clipper notes). |

### Response — `NoteVo`

Same shape as `get`.

## Update Note

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Note` method=`set` version=`4`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `object_id` | String | yes | Note ID. |
| | | | Plus any fields from `create`: `title`, `content`, `tag_ids`, `notebook_id` (to move), etc. |

## Delete / Copy / Restore

| Method | Ver | Parameters | Purpose |
| :--- | :---: | :--- | :--- |
| `delete` | 1 | `object_id` | Move to recycle. Repeat to permanently delete. |
| `copy` | 1 | `object_id`, `notebook_id` | Copy to another notebook. |
| `restore` | 1 | `object_id`, `version` (opt.) | Restore from recycle or revert to an older version. |

> **Move between notebooks** is performed via `set` with a changed `notebook_id` (the decompiled client has no `move` method on `SYNO.NoteStation.Note` — the earlier spec incorrectly listed one).

## Download Attachment

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Note` method=`download` version=`1`

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `object_id` | String | yes | Note containing the attachment. |
| `file_id` | String | yes | Attachment ID (key from `NoteVo.attachment`). |
| `format` | String | no | `"raw"` for the original file, else a derived format. |
| `thumb` | Boolean | no | Return a thumbnail instead of the full file. |

Response: streaming body.

## Get Attachment Text

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Note` method=`get_attachment_text` version=`1`

Extracts searchable text from a document attachment (used internally by the `VERSION_4_ATTACH_SEARCH` feature).

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `object_id` | String | yes | Parent note. |
| `file_id` | String | yes | Attachment. |

> **Source:** `ApiNSNote.java:39`.

---

## Version History

`SYNO.NoteStation.Note.Version` — historical revisions of a note.

| Method | Ver | Parameters | Purpose |
| :--- | :---: | :--- | :--- |
| `list` | 1 | `object_id` | List revisions. |
| `get` | 1 | `object_id`, `version` | Fetch a specific revision's content. |
| `restore` | 1 | `object_id`, `version` | Replace the current note with the older revision. |

> **Source:** `ApiNSNoteVersion.java:21–23`.

---

## Encryption

`SYNO.NoteStation.Note.Encrypt` — per-note encryption-token management. Encrypted notes require a password-derived token to unlock content.

| Method | Ver | Parameters | Purpose |
| :--- | :---: | :--- | :--- |
| `create` | 1 | `object_id`, `token` | Set/enable an encryption token on a note. |
| `check` | 1 | `object_id`, `token` | Verify a token without modifying state. |
| `delete` | 1 | `object_id`, `token` | Remove encryption from a note. |

> **Source:** `ApiNSNoteEncrypt.java:21–23`. Earlier drafts of this spec referenced a `delete_token` method, which does not exist — the decompiled enum only has `create`, `check`, `delete`.
