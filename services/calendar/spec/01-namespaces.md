# Event & Task Management: SYNO.Cal

## 1. Event Operations (SYNO.Cal.Event)
*   **Endpoint**: `/webapi/entry.cgi`
*   **Version**: `6`

### Create Event
*   **Method**: `create`
*   **Parameters**:
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `calendar_id` | Integer | Target calendar identifier. |
| `summary` | String | Title of the event. |
| `dtstart` | Long | Start timestamp (epoch seconds). |
| `dtend` | Long | End timestamp (epoch seconds). |

## 2. Integrated Todo Management (SYNO.Cal.Todo)
Synology Calendar maintains an independent task engine from Note Station.
*   **Version**: `6`
*   **Methods**: `list`, `create`, `set`, `delete`, `count_todo`.
