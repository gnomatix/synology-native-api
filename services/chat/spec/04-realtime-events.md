# Real-time Events & Polling (`SYNO.Chat.User`)

## Overview
Unlike simple REST APIs, Synology Chat requires a persistent connection to receive incoming messages, typing indicators, and state changes in real-time. This is handled via a polling mechanism (often upgraded to WebSockets depending on NAS configuration).

## 1. Initiate Polling
*   **API:** `SYNO.Chat.User`
*   **Method:** `polling`
*   **Version:** `1`

### Payload Parameters
*   `connectAbortToken`: String (A client-generated token used to safely abort and restart polling cycles)

### Behavior
1. The client issues the `polling` request.
2. The server holds the request open (long-polling) until an event occurs or a timeout is reached.
3. When an event occurs (e.g., a new message in a channel), the server responds with a JSON array of event objects.
4. The client immediately issues a new `polling` request to wait for the next event.

## 2. The `conn_id` Lifecycle
When the polling connection is established, the client is assigned a `conn_id` (Connection ID) by the server. 

**Critical Implementation Detail:**
This `conn_id` must be stored and passed into mutable actions (like `Post_create` or `Channel_enter`). By providing the `conn_id` to the `create` method, the Chat server knows *which* client initiated the action and will actively suppress echoing that specific event back down the polling pipeline to that client, preventing double-rendering of messages.