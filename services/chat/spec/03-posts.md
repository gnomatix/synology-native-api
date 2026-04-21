# Posts & Messages (`SYNO.Chat.Post`)

## 1. Create Post (Send Message)
Sends a native message to a channel or thread.

*   **API:** `SYNO.Chat.Post`
*   **Method:** `create`
*   **Version:** `5`

### Payload Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `channel_id` | Integer | ID of the target channel. |
| `message` | String | Plaintext or pre-encrypted message body. |
| `type` | String | Typically `"1"` for standard text. |
| `is_thread` | Boolean | `true` if this is a reply to a thread. |
| `thread_id` | Long | The `post_id` of the thread root (required if `is_thread` is true). |
| `conn_id` | String | Active connection ID to suppress echoing the message back to the sender. |
| `mobile_token`| String | Optional token for mobile push notifications. |

## 2. List Posts (History)
Retrieves messages from a channel with cursor-based pagination.

*   **API:** `SYNO.Chat.Post`
*   **Method:** `list`
*   **Version:** `5`

### Payload Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `channel_id` | Integer | ID of the channel to fetch. |
| `post_id` | Long | The cursor. fetches messages relative to this ID. |
| `prev_count` | Integer | Number of older messages to fetch. |
| `next_count` | Integer | Number of newer messages to fetch. |
