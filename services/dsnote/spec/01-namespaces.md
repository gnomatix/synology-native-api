# Synology DS Note API Namespaces

## 1. Task Management (`SYNO.NoteStation.Todo`)
A first-class engine for managing complex tasks and sub-tasks.

### Create Task
*   **Method:** `create` | **Version:** `2`
*   **Parameters:**
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `title` | String | The task description. |
| `done` | Boolean | Completion status. |
| `priority` | Integer | 0 (None), 1 (Low), 2 (Medium), 3 (High). |
| `due_date` | Long | Epoch timestamp for the deadline. |
| `note_id` | String | ID of a note to link this task to. |
| `parent_id` | Long | ID of the parent task (for sub-tasks). |
| `star` | Boolean | Starred status. |

### Update Tasks (Batch Support)
*   **Method:** `set` | **Version:** `2`
*   **Parameters:**
    *   `object_id`: JSON Array of Todo IDs to update.
    *   Accepts all parameters from the `create` method.
