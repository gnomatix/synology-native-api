# DS Note: Complete API Reference

Exhaustive inventory of every verified endpoint. See [00-overview.md](00-overview.md) for global conventions.

## SYNO.NoteStation.Info

Detail: [01-namespaces.md](01-namespaces.md#info).

| Method | Max Ver | Purpose |
| :--- | :---: | :--- |
| `get` | 3 | Server capabilities and quota |

Version flags: `VERSION=1`, `VERSION_2_ALLOW_SHARE=2`, `VERSION_3_PRECISE_SEARCH=3`.

## SYNO.NoteStation.Notebook

Detail: [01-namespaces.md](01-namespaces.md#notebooks).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 1 | List notebooks |
| `get` | 1 | Get single notebook |
| `create` | 1 | Create notebook |
| `set` | 1 | Update notebook |
| `delete` | 1 | Delete notebook |

Supported: `[1, 2]`. `VERSION_2_STACK=2` adds a `stack` field on the response.

## SYNO.NoteStation.Note

Detail: [02-notes.md](02-notes.md).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 4 | List notes |
| `get` | 4 | Fetch note (and content) |
| `create` | 4 | Create note |
| `set` | 4 | Update note (also used to move: change `notebook_id`) |
| `delete` | 1 | Delete or recycle |
| `copy` | 1 | Copy to another notebook |
| `restore` | 1 | Restore from recycle / revert version |
| `download` | 1 | Download attachment |
| `get_attachment_text` | 1 | Extract searchable text from attachment |

Supported: `[1, 2, 3, 4]`. `VERSION_4_ATTACH_SEARCH=4` (current).

## SYNO.NoteStation.Note.Version

Detail: [02-notes.md](02-notes.md#version-history).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 1 | List revisions |
| `get` | 1 | Fetch revision content |
| `restore` | 1 | Revert to older revision |

## SYNO.NoteStation.Note.Encrypt

Detail: [02-notes.md](02-notes.md#encryption). **Actual methods are `create`/`check`/`delete` — not `delete_token` as earlier documentation claimed.**

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `create` | 1 | Set encryption token |
| `check` | 1 | Verify token |
| `delete` | 1 | Remove encryption |

## SYNO.NoteStation.Todo

Detail: [01-namespaces.md](01-namespaces.md#todos).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 2 | List tasks (with filter) |
| `get` | 2 | Get single task |
| `create` | 2 | Create task |
| `set` | 2 | Update task(s) — supports batch via `object_id` array |
| `delete` | 2 | Delete task(s) |

`VERSION_2_SUBTASK=2` enables `parent_id` subtask hierarchy.

## SYNO.NoteStation.Tag

Detail: [01-namespaces.md](01-namespaces.md#tags).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 2 | List tags |
| `set` | 2 | Create/update tag |
| `delete` | 2 | Delete tag |

## SYNO.NoteStation.Smart

Detail: [01-namespaces.md](01-namespaces.md#smart-notebooks).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 1 | List smart notebooks |
| `get` | 1 | Get smart notebook |
| `create` | 1 | Create smart notebook |
| `set` | 1 | Update smart notebook |
| `delete` | 1 | Delete smart notebook |

Exact `filter` shape is **UNVERIFIED** — confirm via live traffic.

## SYNO.NoteStation.Share.Priv

Detail: [01-namespaces.md](01-namespaces.md#sharing).

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 2 | List per-user/group shares on a note |

`VERSION_2_GROUP=2` adds group-share support.

> `SYNO.NoteStation.Share` (without `.Priv`) is **not** a separate namespace — earlier documentation listed it in error. Only `SYNO.NoteStation.Share.Priv` is in the decompiled client.
