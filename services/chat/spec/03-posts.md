# Posts & Messages: SYNO.Chat.Post

## Overview
The `SYNO.Chat.Post` namespace manages the message lifecycle. It supports standard text, threading, reactions, pinning, and reminders.

## 1. Create Post
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.Chat.Post`
*   **Method**: `create`
*   **Version**: `5`

### Request Parameters (form-data)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | Yes | Target channel ID. |
| `message` | String | Yes | Message body (plain or pre-encrypted). |
| `type` | String | Yes | Typically `"1"` for standard text. |
| `is_thread` | Boolean | No | `true` if message is a thread reply. |
| `thread_id` | Long | No | Parent post ID (Required if `is_thread` is true). |
| `conn_id` | String | No | Active Connection ID to suppress server echo. |
| `mobile_token` | String | No | Client token for mobile push notifications. |

## 2. Edit/Update Post
*   **Method**: `set` | **Version**: `5`
- `post_id`: (Long) ID of message to edit.
- `message`: (String) New message body.

## 3. Delete Post
*   **Method**: `delete` | **Version**: `8`
- `post_id`: (Long) ID of message to remove.

## 4. Pin/Unpin Post
*   **Method**: `pin` / `unpin` | **Version**: `2`
- `post_id`: (Long) ID of message to anchor.

## 5. Star/Unstar Post
*   **Method**: `star` / `unstar` | **Version**: `2`
- `post_id`: (Long) Personal favorite.

## 6. Forward Post
*   **Method**: `forward` | **Version**: `1`
- `post_id`: (Long) Source message.
- `channel_ids`: (String) Comma-separated target channel IDs.

## 7. List Posts (History)
*   **Method**: `list` | **Version**: `5`
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `channel_id` | Integer | Target channel. |
| `post_id` | Long | Cursor. Fetches messages relative to this ID. |
| `prev_count` | Integer | Older messages to fetch. |
| `next_count` | Integer | Newer messages to fetch. |
| `has` | JSON Array | Filter for specific post types (e.g. `["thread"]`). |
