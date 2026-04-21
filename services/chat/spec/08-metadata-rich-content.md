# Metadata & Rich Content: Hashtags and Stickers

## 1. Hashtags
Management of post-level hashtags for searchability.

*   **API**: `SYNO.Chat.Post.Hashtag`
*   **Method**: `set` / `delete`
*   **Version**: `1`

### Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `post_id` | Long | Target message ID. |
| `hashtag` | String | The hashtag string (without the # prefix). |

## 2. Stickers
Retrieving the global sticker set available for reactions and messages.

*   **API**: `SYNO.Chat.Sticker`
*   **Method**: `list`
*   **Version**: `1`

### Response Schema
Returns a collection of sticker sets, each containing an array of stickers with their corresponding `sticker_id` and `sticker_name`.
