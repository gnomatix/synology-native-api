# Chat Interactions: Reactions, Pins, and Stars

## 1. Post Reactions
Allows users to add emoji reactions to specific messages.

*   **API**: `SYNO.Chat.Post.Reaction`
*   **Method**: `set` (to add) / `delete` (to remove)
*   **Version**: `1`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `post_id` | Long | ID of the target message. |
| `sticker_id` | Integer | ID of the emoji/sticker. |
| `sticker_name`| String | Alternative to `sticker_id` for named emojis. |

## 2. Pinning Messages
Pins a post to the top of a channel.

*   **API**: `SYNO.Chat.Post`
*   **Method**: `pin` / `unpin`
*   **Version**: `2`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `post_id` | Long | ID of the message to pin/unpin. |

## 3. Starring Messages
Personal favorites/stars for individual users.

*   **API**: `SYNO.Chat.Post`
*   **Method**: `star` / `unstar`
*   **Version**: `2`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `post_id` | Long | ID of the message to star/unstar. |
