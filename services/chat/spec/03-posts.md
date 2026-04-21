# Posts & Messages (`SYNO.Chat.Post`)

## Overview
The `SYNO.Chat.Post` namespace is the core engine for sending, retrieving, and managing messages within channels.

## 1. Create Post (Send Message)
*   **API:** `SYNO.Chat.Post`
*   **Method:** `create`
*   **Version:** `5`

### Payload Parameters
*   `channel_id`: Integer (The ID of the target channel)
*   `type`: String or Integer (Typically `"1"` for standard text messages)
*   `message`: String (The plaintext message body. If the channel is encrypted, this must be the pre-encrypted ciphertext).
*   `is_thread`: Boolean (Indicates if this message is a reply to an existing thread)
*   `thread_id`: Long Integer (Optional. Required if `is_thread` is true, denoting the parent `post_id`)
*   `conn_id`: String (The active real-time connection ID. Including this prevents the server from echoing the message back to the sender as a "new message" event).
*   `mobile_token`: String (Optional, for mobile clients)

## 2. List Posts (Fetch History)
Retrieves historical messages for a specific channel. Uses cursor-based pagination.

*   **API:** `SYNO.Chat.Post`
*   **Method:** `list`
*   **Version:** `5`

### Payload Parameters
*   `channel_id`: Integer
*   `post_id`: Long Integer (Optional. The cursor. If omitted, fetches the most recent messages).
*   `prev_count`: Integer (Number of older messages to fetch relative to the `post_id`)
*   `next_count`: Integer (Number of newer messages to fetch relative to the `post_id`)
*   `has`: JSON Array String (Optional. e.g., `'["thread"]'` to filter results)
*   `thread_id`: Long Integer (Optional. If provided, fetches history within that specific thread instead of the main channel).

## 3. Delete Post
*   **API:** `SYNO.Chat.Post`
*   **Method:** `delete`
*   **Version:** `8`

### Payload Parameters
*   `post_id`: Long Integer