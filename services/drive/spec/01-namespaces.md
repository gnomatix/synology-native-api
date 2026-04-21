# File Operations: SYNO.SynologyDrive.Files

## 1. Create File/Folder
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.SynologyDrive.Files`
*   **Method**: `create`
*   **Version**: `8`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `path` | String | Full path (e.g. `"/MyDrive/doc.txt"`). |
| `type` | String | `"file"` or `"folder"`. |
| `conflict_action` | String | `"version"`, `"autorename"`, `"overwrite"`, `"stop"`. |

## 2. Upload File
*   **Method**: `upload` | **Version**: `8`
- `path`: (String) Destination.
- `conflict_action`: (String) Action on collision.
- `modified_time`: (Long) Epoch seconds.

## 3. Search Files
*   **Method**: `search` | **Version**: `4`
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `keyword` | String | Search string. |
| `location` | String | Search scope (e.g., `"MyDrive"`). |
| `file_type` | String | Filter (image, document, music, video). |
| `owner` | String | User ID or name. |

## 4. Metadata Labeling
*   **Method**: `label` | **Version**: `1`
- `files`: (JSON Array) List of file paths.
- `labels`: (JSON Array) Label actions.
