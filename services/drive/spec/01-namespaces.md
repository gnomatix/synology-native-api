# File Management & Labels: SYNO.SynologyDrive

## 1. File Operations (Files)
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.SynologyDrive.Files`

### Create Folder (Version 8)
*   **Method**: `create`
*   **Parameters**:
    - `path`: (String) Full destination path (e.g., `"/MyDrive/Research"`).
    - `type`: (String) Set to `"folder"`.
    - `conflict_action`: (String) `"autorename"`, `"overwrite"`, or `"stop"`.
    - `mute`: (Boolean) Suppress notifications if true.

### List Files (Version 5)
*   **Method**: `list`
*   **Parameters**:
    - `path`: (String) Parent folder path.
    - `offset`: (Integer) For pagination.
    - `limit`: (Integer) Page size.
    - `sort_by`: (String) `"name"`, `"size"`, `"modified_time"`, `"type"`.
    - `sort_direction`: (String) `"asc"` or `"desc"`.

## 2. Metadata Labels (Labels)
*   **API**: `SYNO.SynologyDrive.Files`
*   **Method**: `label`
*   **Version**: `1`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `files` | JSON Array | Array of absolute file paths to modify. |
| `labels` | JSON Array | Array of objects: `[{"action": "add", "label_id": "id"}]`. Actions: `"add"`, `"delete"`. |
