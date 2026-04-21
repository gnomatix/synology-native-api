# Note Management: SYNO.NoteStation.Note

## Overview
Management of individual note entities, including creation, retrieval, and versioning.

## 1. List Notes
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.NoteStation.Note`
*   **Method**: `list`
*   **Version**: `4`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `filter` | JSON Object | Complex filters (keywords, notebook_id, tags). |
| `smart_id` | String | ID of a smart notebook to filter by. |
| `perm_from` | String | Permission context (e.g., `"smart"`). |

## 2. Get Note Content
*   **Method**: `get` | **Version**: `4`
- `object_id`: (String) ID of the note.
- `version`: (String) Optional version ID.

## 3. Create Note
*   **Method**: `create` | **Version**: `4`
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `notebook_id` | String | Target notebook. |
| `title` | String | Note title. |
| `content` | String | Note body (HTML or JSON). |
| `tag_ids` | JSON Array | Initial tags to apply. |

## 4. Update Note
*   **Method**: `set` | **Version**: `4`
- `object_id`: (String) Note ID.
- Supports all parameters from `create`.

## 5. Copy/Move Note
*   **Method**: `copy` / `move` | **Version**: `1`
- `object_id`: (String) Source note.
- `notebook_id`: (String) Destination notebook.

## 6. Version History
- `SYNO.NoteStation.Note.Version` (v1): `list`, `restore`.
