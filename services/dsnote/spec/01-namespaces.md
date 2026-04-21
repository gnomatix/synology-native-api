# Task Management: SYNO.NoteStation.Todo

## Overview
The Note Station Todo engine is a robust task management system supporting priorities, reminders, and complex sub-task hierarchies.

## 1. Create Task
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.NoteStation.Todo`
*   **Method**: `create`
*   **Version**: `2`

### Request Parameters (form-data)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `title` | String | Yes | The task description. |
| `done` | Boolean | No | Completion status. |
| `priority` | Integer | No | 0 (None), 1 (Low), 2 (Medium), 3 (High). |
| `due_date` | Long | No | Epoch seconds timestamp for the deadline. |
| `reminder_offset` | Long | No | Reminder trigger offset (seconds relative to now). |
| `note_id` | String | No | Associated note ID. |
| `parent_id` | Long | No | Parent task ID for sub-task hierarchy. |
| `star` | Boolean | No | Starred/Favorite status. |
| `comment` | String | No | Additional task notes. |

### Response Model (TodoVo)
```json
{
  "data": {
    "object_id": "todo_12345",
    "title": "Document Native API",
    "priority": 3,
    "done": false,
    "parent_id": "0"
  },
  "success": true
}
```

## 2. Batch Update Tasks
*   **Method**: `set`
*   **Version**: `2`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `object_id` | JSON Array | Array of task IDs to modify in a single request. |
| `done` | Boolean | Set completion status for all IDs. |
| `star` | Boolean | Set starred status for all IDs. |
