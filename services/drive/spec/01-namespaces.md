# File Operations: SYNO.SynologyDrive.Files

> **Version note:** Versions below reflect the upper bound observed in the Android client's Retrofit interfaces. For `create` and `label`, the client does not pin a specific version integer and negotiates via `SYNO.API.Info`. Clients should resolve the effective version dynamically.

## 1. Create File/Folder
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.SynologyDrive.Files`
*   **Method**: `create`
*   **Version**: negotiated via `SYNO.API.Info`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `path` | String | Full path (e.g. `"/MyDrive/doc.txt"`). |
| `type` | String | `"file"` or `"folder"`. |
| `conflict_action` | String | `"version"`, `"autorename"`, `"stop"`. |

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
*   **Method**: `label` | **Version**: negotiated via `SYNO.API.Info`
- `files`: (JSON Array) List of file paths.
- `labels`: (JSON Array) Label actions.
