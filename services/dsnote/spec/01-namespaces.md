# Task Management: SYNO.NoteStation.Todo

## Overview
A first-class engine for managing complex tasks, priorities, and sub-task hierarchies.

## 1. Create Task
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.NoteStation.Todo`
*   **Method**: `create`
*   **Version**: `2`

### Request Parameters (form-data)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | String | Yes | The task description. |
| `done` | Boolean | No | Completion status (default: `false`). |
| `priority` | Integer | No | 0 (None), 1 (Low), 2 (Medium), 3 (High). |
| `due_date` | Long | No | Epoch seconds timestamp for the deadline. |
| `reminder_offset` | Long | No | Reminder trigger offset in seconds. |
| `note_id` | String | No | ID of a note to associate this task with. |
| `parent_id` | Long | No | ID of the parent task for sub-tasks. |
| `star` | Boolean | No | Starred/Favorite status. |
| `comment` | String | No | Task notes or commentary. |

## 2. Update Tasks
*   **API**: `SYNO.NoteStation.Todo`
*   **Method**: `set`
*   **Version**: `2`

### Request Parameters
- `object_id`: (Stringified JSON Array) Array of Todo IDs to update in batch.
- Supports all parameters from the `create` method.

## 3. List Tasks
*   **API**: `SYNO.NoteStation.Todo`
*   **Method**: `list`
*   **Version**: `2`

### Parameters
- `filter`: (Stringified JSON Object) Query filters for tasks.
