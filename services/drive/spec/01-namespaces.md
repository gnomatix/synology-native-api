# File Management: SYNO.SynologyDrive.Files

## 1. Create Folder
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.SynologyDrive.Files`
*   **Method**: `create`
*   **Version**: `8`

### Request Parameters
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `path` | String | Yes | Destination path (e.g., `"/MyDrive/Subdir"`). |
| `type` | String | Yes | Set to `"folder"`. |
| `conflict_action` | String | Yes | `"autorename"`, `"overwrite"`, or `"stop"`. |
| `mute` | Boolean | No | Suppress system notifications. |

## 2. File Labeling (Tagging)
*   **Method**: `label`
*   **Version**: `1`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `files` | JSON Array | List of absolute file paths to modify. |
| `labels` | JSON Array | Array of label commands, e.g.: `[{"action": "add", "label_id": "id"}]`. |
