# Channels (`SYNO.Chat.Channel`)

## Overview
The `SYNO.Chat.Channel` namespace and its sub-namespaces (`Named`, `Anonymous`, `Member`, `Preference`) handle all aspects of conversation routing, creation, and metadata.

## 1. List Channels
Fetches the list of channels the authenticated user is a member of.

*   **API:** `SYNO.Chat.Channel`
*   **Method:** `list`
*   **Version:** `5`

## 2. Create Named Channel
Creates a standard, persistent channel.

*   **API:** `SYNO.Chat.Channel.Named`
*   **Method:** `create`
*   **Version:** `1`

### Payload Parameters
*   `name`: String (The display name of the channel)
*   `purpose`: String (Description or topic of the channel)
*   `type`: String (Usually `"public"` or `"private"`)

## 3. Join/Enter Channel
Before a user can view or interact with a channel, they must explicitly join or enter it.

*   **API:** `SYNO.Chat.Channel`
*   **Method:** `enter`
*   **Version:** `2`

### Payload Parameters
*   `channel_id`: Integer
*   `conn_id`: String (The active real-time connection ID, used to broadcast the "User joined" event)

## 4. Get Channel Members
*   **API:** `SYNO.Chat.Channel.Member`
*   **Method:** `get`
*   **Version:** `1`

### Payload Parameters
*   `channel_id`: Integer