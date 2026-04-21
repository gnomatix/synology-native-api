# Event & Task Management: SYNO.Cal

## 1. Calendar Operations
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.Cal.Cal`
*   **Version**: `5`

### List Calendars
*   **Method**: `list`

## 2. Event Management
*   **API**: `SYNO.Cal.Event`
*   **Version**: `6`

### Create Event
*   **Method**: `create`
*   **Parameters**:
    - `calendar_id`: (Integer) Target calendar.
    - `summary`: (String) Event title.
    - `dtstart`: (Long) Start timestamp.
    - `dtend`: (Long) End timestamp.

## 3. Alternative Todo Engine
*   **API**: `SYNO.Cal.Todo`
*   **Version**: `6`
*   **Methods**: `list`, `create`, `set`, `delete`, `count_todo`.
