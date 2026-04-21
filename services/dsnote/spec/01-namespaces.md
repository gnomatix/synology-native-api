# DS Note: Non-Note Namespaces

Covers the service-level, organizational, and task-management namespaces. Note CRUD (which is the largest namespace) is in [02-notes.md](02-notes.md).

Global conventions (envelope, auth, error codes) live in [00-overview.md](00-overview.md).

---

## Info

`SYNO.NoteStation.Info` — server-level metadata and capability discovery.

### Get Server Info

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Info` method=`get` version=`3`

Version flag constants:
- `VERSION=1`
- `VERSION_2_ALLOW_SHARE=2` — share-link support
- `VERSION_3_PRECISE_SEARCH=3` — current

#### Response — `InfoVo` wrapping standard BasicVo

Returns server capabilities, feature flags, storage quota, and other global state. Exact field list not fully extracted from the Android Vo; confirm live.

> **Source:** `ApiNSInfo.java:17–20, 25`. Supported versions: `[1, 2, 3]`.

---

## Notebooks

`SYNO.NoteStation.Notebook` — the container hierarchy for notes.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 1 | List accessible notebooks |
| `get` | 1 | Fetch one notebook |
| `create` | 1 | Create a new notebook |
| `set` | 1 | Update notebook metadata |
| `delete` | 1 | Delete a notebook |

> **Version 2 exists** in source (`VERSION_2_STACK=2` at `ApiNSNotebook.java:16`) and adds a `stack` field on `NotebookVo`, but the current client primarily uses v1. The `stack` field appears in the v1 response on DSMs that support it.

### Create Notebook

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Notebook` method=`create` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | String | yes | Notebook display name. |
| `category` | String | no | Optional category tag. |

#### Response — `NotebookVo` (extends `BasicVo`)

```json
{
  "success": true,
  "data": {
    "object_id": "notebook_abc123",
    "title": "Research Notes",
    "category": "",
    "ctime": 1704387654,
    "mtime": 1704387654,
    "ver": 1,
    "acl": null,
    "owner": "alice",
    "items": [],
    "archive": false,
    "stack": null
  }
}
```

Additional fields: `link_id` (for shared notebooks), `preset`, `individual_shared`. See `NotebookVo.java:14–27`.

> **Source:** `ApiNSNotebook.java:20` `create`. Response shape from `NotebookVo.java`.

### Other Notebook Methods

- `list` — returns `{ notebooks: [NotebookVo, ...] }`.
- `get` — parameter `object_id`; returns a single `NotebookVo`.
- `set` — parameters `object_id`, `title`, `category`; updates metadata.
- `delete` — parameter `object_id`; moves notebook (and its notes) to the recycle.

> **Source:** `ApiNSNotebook.java:19–23`.

---

## Todos

`SYNO.NoteStation.Todo` — DS Note's first-class task engine. Supports priorities, due dates, reminders, and **subtask hierarchies** (via `parent_id`).

All Todo methods run at version `2` (`VERSION_2_SUBTASK` — required for subtask support).

### Create Todo

> Create a task. `parent_id` turns it into a subtask.

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Todo` method=`create` version=`2`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | String | yes | Task description. |
| `done` | Boolean | no | Completion state. |
| `priority` | Integer | no | `0` none, `1` low, `2` medium, `3` high. |
| `due_date` | Long | no | Epoch seconds. |
| `reminder_offset` | Long | no | Reminder offset relative to `due_date`, in seconds. |
| `note_id` | String | no | Associate with a note. |
| `parent_id` | String | no | Parent task ID — makes this a subtask. |
| `star` | Boolean | no | Starred/favorite flag. |
| `comment` | String | no | Free-form notes on the task. |

#### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.NoteStation.Todo' \
  --data-urlencode 'method=create' \
  --data-urlencode 'version=2' \
  --data-urlencode 'title=Ship docs' \
  --data-urlencode 'priority=3' \
  --data-urlencode 'due_date=1735689600'
```

#### Response — `TodoVo` (extends `BasicVo`)

```json
{
  "success": true,
  "data": {
    "object_id": "todo_12345",
    "title": "Ship docs",
    "done": false,
    "priority": 3,
    "due_date": 1735689600,
    "reminder_offset": 0,
    "note_id": "",
    "parent_id": "",
    "star": false,
    "comment": ""
  }
}
```

> **Source:** `ApiNSTodo.java:20`. Response from `TodoVo.java:12–21`.

### Update Todos (batch)

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Todo` method=`set` version=`2`

Accepts `object_id` as a JSON array to update many tasks at once:

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `object_id` | JSON Array | yes | Array of task IDs. |
| `done` | Boolean | no | Set completion status for all listed tasks. |
| `star` | Boolean | no | Set starred status. |
| `priority`, `due_date`, `reminder_offset`, `title`, `comment`, `parent_id`, `note_id` | various | no | Any field from `create` can be updated; applies to every listed task. |

> **Source:** `ApiNSTodo.java:22`.

### Other Todo Methods

- `list` (v2) — parameter `filter` (stringified JSON). Returns `{todos: [TodoVo, ...]}`.
- `get` (v2) — parameter `object_id`. Returns one `TodoVo`.
- `delete` (v2) — parameter `object_id` (can be a JSON array for batch delete).

> **Source:** `ApiNSTodo.java:19, 21, 23`.

---

## Tags

`SYNO.NoteStation.Tag` — per-note tags for organization.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 2 | List all tags |
| `set` | 2 | Create or update a tag |
| `delete` | 2 | Remove a tag |

Parameters vary per method; common fields are `object_id` (tag ID) and `title` (display name).

> **Source:** `ApiNSTag.java:17–19`. Supported versions: `[1, 2]`. `VERSION_2=2`.

---

## Smart Notebooks

`SYNO.NoteStation.Smart` — saved-search notebooks that dynamically list matching notes.

| Method | Ver | Purpose |
| :--- | :---: | :--- |
| `list` | 1 | List smart notebooks |
| `get` | 1 | Fetch one smart notebook |
| `create` | 1 | Define a new smart notebook (saved search) |
| `set` | 1 | Update smart notebook criteria |
| `delete` | 1 | Remove smart notebook |

A smart notebook is defined by a filter expression — the exact shape of the `filter` parameter is not fully extracted. Confirm via live traffic.

> **Source:** `ApiNSSmart.java:23–27`.

---

## Sharing

`SYNO.NoteStation.Share.Priv` — per-user share permissions on individual notes.

### List Shares

`POST /webapi/entry.cgi` — `SYNO.NoteStation.Share.Priv` method=`list` version=`2`

Version flag constants:
- `VERSION=1`
- `VERSION_2_GROUP=2` — adds support for group shares (current)

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `object_id` | String | yes | Target note's ID. |

#### Response

Returns the list of users/groups the note is shared with and their permission levels.

> **Source:** `ApiNSSharePriv.java:15`.
