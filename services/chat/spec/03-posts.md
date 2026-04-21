# Posts & Messages: SYNO.Chat.Post

## Overview
The `SYNO.Chat.Post` namespace manages the creation, modification, and retrieval of messages within channels and threads.

## 1. Create Post (Send Message)
Sends a new message. Supports threading and connection-id suppression.

*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.Chat.Post`
*   **Method**: `create`
*   **Version**: `5`

### Request Parameters (form-data)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | Yes | The target channel ID. |
| `message` | String | Yes | Plaintext or ciphertext message content. |
| `type` | String | Yes | Use `"1"` for standard text. |
| `is_thread` | Boolean | No | Set `true` to reply to a thread. |
| `thread_id` | Long | No | The parent `post_id` (Required if `is_thread` is true). |
| `conn_id` | String | No | The active Connection ID. Prevents the server from echoing the message back to the sender in the polling stream. |
| `mobile_token` | String | No | Optional token for mobile delivery context. |

### Response Schema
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
Retrieves historical messages for a channel with cursor-based pagination.

*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.Chat.Post`
*   **Method**: `list`
*   **Version**: `5`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `channel_id` | Integer | Target channel. |
| `post_id` | Long | The cursor. Fetches messages relative to this ID. |
| `prev_count` | Integer | Count of older messages to fetch. |
| `next_count` | Integer | Count of newer messages to fetch. |
| `has` | JSON Array | Filter for specific post types (e.g. `["thread"]`). |
