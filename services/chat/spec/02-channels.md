# Channels: SYNO.Chat.Channel

## Overview
The `SYNO.Chat.Channel` namespace manages conversation routing, creation, and metadata for both named channels and anonymous (DM) conversations.

## 1. List Channels
Fetches the list of channels the authenticated user is a member of.

*   **Endpoint**: `/webapi/entry.cgi`
*   **API**: `SYNO.Chat.Channel`
*   **Method**: `list`
*   **Version**: `5`

### Response Schema
```json
{
  "data": {
    "channels": [
      {
        "channel_id": 1,
        "name": "General",
        "type": 1
      }
    ]
  },
  "success": true
}
```

## 2. Create Named Channel
*   **API**: `SYNO.Chat.Channel.Named`
*   **Method**: `create`
*   **Version**: `1`

### Parameters
- `name`: (String) Display name.
- `purpose`: (String) Description.
- `type`: (String) `"public"` or `"private"`.

## 3. Join Channel
*   **API**: `SYNO.Chat.Channel`
*   **Method**: `join`
*   **Version**: `1`

### Parameters
- `channel_id`: (Integer) Target channel.
