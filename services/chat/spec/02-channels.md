# Channels: SYNO.Chat.Channel

Channels are the top-level conversation container. The `SYNO.Chat.Channel` namespace covers discovery, membership, state (archive/read), and promotion of DMs to named channels. Named-channel creation lives in the sub-namespace `SYNO.Chat.Channel.Named`.

Global conventions (envelope, auth, common errors) live in [00-overview.md](00-overview.md).

## List Joined Channels

> Retrieve the channels the authenticated user is a member of.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`list` version=`5`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `api`, `method`, `version` | — | yes | Routing params (see overview). |
| `conn_id` | String | no | Active polling connection ID. Passed through to polling-echo suppression; rarely needed on reads. |

### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.Chat.Channel' \
  --data-urlencode 'method=list' \
  --data-urlencode 'version=5'
```

### Response — `ChannelsVo`

```json
{
  "success": true,
  "data": {
    "channels": [
      {
        "channel_id": 42,
        "creator_id": 7,
        "name": "general",
        "type": "public",
        "purpose": "Team-wide announcements",
        "is_joined": true,
        "is_star": false,
        "encrypted": false,
        "members": [7, 11, 19],
        "total_member_count": 3,
        "last_post_at": 1704387654200,
        "last_view_at": 1704387650000,
        "unread": 0,
        "unread_mention": 0
      }
    ]
  }
}
```

Other fields present on each channel: `channel_key_enc` (base64 for encrypted channels), `invitor_id`, `unread_comment`, `unread_mention_comment`, `subscribes` (List&lt;Long&gt;), `last_view_comment_at`, `last_hide_at`, `hide_global_at`, `channel_order_time`, `preferences` (notification prefs object), and `unread_thread_map` (thread_id → unread count). See `ChannelVo.kt` for the full schema.

> **Source:** `WebApiService.java:267` `listChannels()`. Response fields from `com.synology.dschat.data.vo.chat.ChannelVo` and `ChannelsVo`.

## Get Single Channel

> Fetch metadata for one channel.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`get` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Target channel ID. |

### Response — `ChannelSingleVo`

```json
{
  "success": true,
  "data": { "channel": { /* ChannelVo */ } }
}
```

> **Source:** `WebApiService.java:192` `getChannel()`.

## Create Named Channel

> Create a new public or private named channel.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel.Named` method=`create` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `name` | String | yes | Channel name. Public channels use the name directly; private channels use it as the display name. |
| `purpose` | String | no | Description / topic. |
| `type` | String | yes | `"public"` or `"private"`. |

### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.Chat.Channel.Named' \
  --data-urlencode 'method=create' \
  --data-urlencode 'version=1' \
  --data-urlencode 'name=release-notes' \
  --data-urlencode 'purpose=Release coordination' \
  --data-urlencode 'type=public'
```

### Response — `NamedVo`

Returns the standard envelope with the created channel's data.

> **Source:** `WebApiService.java:102` `createNamed(@Body Named)`. The Android client uses a JSON body (`@Body`) rather than `@Field` annotations; form-urlencoded submission with the same field names is the documented wire equivalent.

## Join Channel

> Add the authenticated user to a channel they have permission to join.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`join` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Target channel. |
| `channel_key_enc` | String | no | Required for encrypted channels — the user's copy of the channel key, encrypted under their public key. |

> **Source:** `WebApiService.java:247` `joinNamed()`.

## Leave Channel

> Remove the authenticated user from a channel.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`disjoin` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Target channel. |

> **Source:** `WebApiService.java:154` `disjoin()`.

## Enter Channel

> Mark a channel as the currently-active view. Updates the user's `last_view_at` cursor.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`enter` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Target channel. |
| `conn_id` | String | no | Polling connection ID (echo suppression). |

> **Source:** `WebApiService.java:169` `enterChannel()`.

## View Channel (mark read)

> Mark the channel as read up to the latest message and retrieve updated unread state.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`view` version=`3`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Target channel. |
| `conn_id` | String | no | Polling connection ID. |

### Response — `ChannelViewVo`

Includes updated `unread`, `unread_mention`, and per-thread unread counts.

> **Source:** `WebApiService.java:439` `viewChannel()`.

## Archive / Unarchive Channel

> Archive a channel (hides it from active channel lists) or restore it.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`archive` \| `unarchive` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Target channel. |

> **Source:** `WebApiService.java:72` `archiveChannel()`.

## Promote (DM → Named Channel)

> Convert an anonymous DM conversation into a named channel.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`promote` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Source DM channel. |
| `name` | String | yes | New channel name. |
| `purpose` | String | no | Description. |

> **Source:** `WebApiService.java:322` `promoteChannel()`.

## Search Channels

> Full-text search across channels the user can see.

`POST /webapi/entry.cgi` — `SYNO.Chat.Channel` method=`search` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `keyword` | String | yes | Search string. |
| `offset` | Integer | no | Pagination offset. |
| `limit` | Integer | no | Page size. |

### Response — `SearchVo`

> **Source:** `WebApiService.java:341` `search()` with `@FieldMap` params.
