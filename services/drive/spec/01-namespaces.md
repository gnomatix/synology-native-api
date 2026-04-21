# Synology Drive API Namespaces

## 1. File Operations (`SYNO.SynologyDrive.Files`)

### Create Folder
*   **Method:** `create` | **Version:** `8`
*   **Parameters:**
    *   `path`: Full destination path (e.g., `"/MyDrive/Work/NewFolder"`).
    *   `type`: Set to `"folder"`.
    *   `conflict_action`: `"autorename"`, `"overwrite"`, or `"stop"`.

### Label / Tag Files
*   **Method:** `label` | **Version:** `1`
*   **Parameters:**
    *   `files`: JSON Array of file paths.
    *   `labels`: JSON Array of objects, e.g., `[{"action": "add", "label_id": "123"}]`.

## 2. Labels Management (`SYNO.SynologyDrive.Labels`)
Used to manage the global set of labels/tags available in the Drive ecosystem.
