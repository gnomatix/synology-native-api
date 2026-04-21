# Synology DS Note: Full Implementation Reference

## 1. Note Operations (`SYNO.NoteStation.Note`)
**Endpoint**: `/webapi/entry.cgi`

- `list` (v4): `filter` (JSON), `smart_id`, `perm_from`, `offset`, `limit`.
- `get` (v4): `object_id`, `version`. Returns HTML content.
- `create` (v4): `notebook_id`, `title`, `content`, `tag_ids` (JSON array).
- `set` (v4): `object_id`, `title`, `content`, `tag_ids`.
- `delete` (v1): `object_id`.
- `copy` (v1) / `move` (v1): `object_id`, `notebook_id`.
- `restore` (v1): `object_id`, `version`.
- `download` (v1): `object_id`, `file_id`, `format="raw"`, `thumb=true`.

## 2. Notebooks & Shelves (`SYNO.NoteStation.Notebook`)
- `list` (v1): Retrieve hierarchy.
- `create` (v1): `name`, `shelf_id` (optional).
- `set` (v1): `object_id`, `name`.
- `delete` (v1): `object_id`.

## 3. Todo / Task Engine (`SYNO.NoteStation.Todo`)
**Endpoint**: `/webapi/entry.cgi`

- `create` (v2): `title`, `done`, `priority`, `due_date`, `reminder_offset`, `note_id`, `parent_id`, `star`, `comment`.
- `set` (v2): `object_id` (JSON array), `done`, `priority`, `star`, etc.
- `list` (v2): `filter` (JSON).
- `list_count` (v1): Retrieve status summaries.

## 4. Search & Discovery
- `SYNO.NoteStation.Info` (v3): `get`.
- `SYNO.NoteStation.Smart` (v1): `list`, `create`, `delete`.
- `SYNO.NoteStation.Tag` (v2): `list`, `create`, `delete`.

## 5. Security & Collaboration
- `SYNO.NoteStation.Note.Encrypt` (v1): `delete_token` (`object_id`, `token`).
- `SYNO.NoteStation.Share` (v1): Permissions.
- `SYNO.NoteStation.Share.Priv` (v2): `list`.
