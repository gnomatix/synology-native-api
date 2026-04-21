# Posts & Messages: SYNO.Chat.Post

## Overview
The `SYNO.Chat.Post` namespace manages the message lifecycle within Synology Chat. It supports standard text, threading, and real-time echo suppression.

## 1. Create Post
*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.Chat.Post`
*   **Method**: `create`
*   **Version**: `5`

### Request Parameters (form-data)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | Yes | The destination channel ID. |
| `message` | String | Yes | Message body (plain or pre-encrypted). |
| `type` | String | Yes | Typically `"1"` for standard text messages. |
| `is_thread` | Boolean | No | Indicates if message is a thread reply. |
| `thread_id` | Long | No | ID of the parent post (required if `is_thread` is true). |
| `conn_id` | String | No | Active Connection ID to suppress server echo to sender. |
| `mobile_token` | String | No | Client token for mobile notification context. |

### Response Model (ApiPostVo)
```json
{
  "data": {
    "post_id": 123456789,
    "time": 1713650000
  },
  "success": true
}
```

## 2. List Posts (History)
Retrieves a paginated list of messages for a channel.

*   **Endpoint**: `/webapi/entry.cgi`
*   **Method**: `list`
*   **Version**: `5`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `channel_id` | Integer | Target channel. |
| `post_id` | Long | The cursor. Fetches results relative to this ID. |
| `prev_count` | Integer | Number of historical messages to fetch. |
| `next_count` | Integer | Number of newer messages to fetch. |
| `has` | JSON Array | Filters (e.g., `["thread"]` to filter thread contents). |

### Response Model (PostsVo)
Returns a JSON array of `PostVo` objects including `creator_id`, `create_at`, and `message` content.
