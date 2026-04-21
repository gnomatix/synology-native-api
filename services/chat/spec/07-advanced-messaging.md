# Advanced Messaging: Scheduling, Polls, and Reminders

## 1. Scheduled Posts
Create messages to be sent at a future timestamp.

*   **API**: `SYNO.Chat.Post.Schedule`
*   **Method**: `create`
*   **Version**: `1`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `channel_id` | Long | Target channel ID. |
| `message` | String | The message content. |
| `send_at` | Long | Epoch seconds for the scheduled delivery time. |

## 2. Polls (Votes)
Manage interactive polls within a channel.

*   **API**: `SYNO.Chat.Post.Vote`
*   **Method**: `create`
*   **Version**: `1`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `post_id` | Long | The ID of the post containing the poll. |
| `text` | String | The option text to add (for `createVoteOption`). |
| `choice_ids`| String | Comma-separated list of IDs (for `vote` method). |

## 3. Reminders
Native message reminders.

*   **API**: `SYNO.Chat.Post.Reminder`
*   **Method**: `set`
*   **Version**: `1`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `post_id` | Long | ID of the message to remind about. |
| `remind_at` | Long | Epoch seconds for the reminder trigger. |
