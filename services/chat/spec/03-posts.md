# Posts & Messages: SYNO.Chat.Post

The `SYNO.Chat.Post` namespace manages the message lifecycle — create, edit, delete, list, thread, pin, star, stick, forward, and read-receipt queries.

Sub-namespaces `SYNO.Chat.Post.Reaction`, `Schedule`, `Vote`, `Hashtag`, `Reminder`, and `Attachment` are documented in [06-interactions.md](06-interactions.md), [07-advanced-messaging.md](07-advanced-messaging.md), and [08-metadata-rich-content.md](08-metadata-rich-content.md).

Global conventions (envelope, auth, common error codes) live in [00-overview.md](00-overview.md).

## Create Post

> Send a new message to a channel or thread.

| Field | Value |
| :--- | :--- |
| **HTTP** | `POST /webapi/entry.cgi` |
| **API** | `SYNO.Chat.Post` |
| **Method** | `create` |
| **Version** | `5` |
| **Auth** | Session cookie (`id`) + CSRF `SynoToken` |
| **Content-Type** | `application/x-www-form-urlencoded` |

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `api` | String | yes | `SYNO.Chat.Post` |
| `method` | String | yes | `create` |
| `version` | Integer | yes | `5` |
| `channel_id` | Integer | yes | Target channel ID. |
| `message` | String | yes | Message body (plain text; encrypted channels use a separate key-exchanged form). |
| `type` | String | yes | Message type discriminator. `"1"` for standard text. |
| `is_thread` | Boolean | no | `true` when replying inside a thread. |
| `thread_id` | Long | conditional | Parent post ID. **Required** when `is_thread=true`. |
| `conn_id` | String | no | Active polling connection ID. Suppresses server echo of this post back to the originating client. See [04-realtime-events.md](04-realtime-events.md). |
| `mobile_token` | String | no | Client push-notification token (APNs/FCM routing). |

### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.Chat.Post' \
  --data-urlencode 'method=create' \
  --data-urlencode 'version=5' \
  --data-urlencode 'channel_id=42' \
  --data-urlencode 'type=1' \
  --data-urlencode 'message=Hello from the Native API'
```

### Response — `ApiPostVo` (wraps `PostVo`)

```json
{
  "success": true,
  "data": {
    "post_id": 17043876542000001,
    "channel_id": 42,
    "creator_id": 7,
    "type": "1",
    "message": "Hello from the Native API",
    "create_at": 1704387654200,
    "update_at": 1704387654200,
    "thread_id": 0,
    "comment_count": 0,
    "mentions": [],
    "hashtags": [],
    "is_star": false,
    "is_sticky": false,
    "last_pin_at": 0,
    "reactions": []
  }
}
```

`post_id` and `thread_id` are 64-bit Longs — use `BigInt` (or string coercion) in JavaScript. Timestamps are epoch milliseconds.

Additional fields the server may populate: `bot` (object if authored by a bot), `file_props`, `url_props[]`, `hashtags_additional[]`, `system_props` (for `type` values indicating system messages), `mobile_token`, `props` — see `PostVo.java`.

### Endpoint-Specific Errors

On top of the common codes in [00-overview.md](00-overview.md#common-error-codes):

| Code | Meaning |
| :--- | :--- |
| 4002 | Channel not found or user is not a member. |

> **Source:** Request schema from `WebApiService.java:106` `createPost()` (Retrofit `@Field` annotations). Response from `ApiPostVo` → `PostVo` (`com.synology.dschat.data.vo.chat.PostVo`). Error envelope from `BasicVo`.

## Edit Post

> Replace the text of an existing message.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`set` version=`5`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Message to edit. |
| `message` | String | yes | New message body. |
| `channel_id` | Integer | no | Original channel (the client includes it). |
| `thread_id` | Long | no | Include when editing a thread reply. |

### Response — `BasicVo`

```json
{ "success": true }
```

Edits are visible to other clients via the polling stream (`message_edited` event shape).

> **Source:** `WebApiService.java:352` `setPost()`.

## Delete Post

> Remove a message. The author can delete their own posts; channel admins can delete any post in the channel.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`delete` version=`8`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Message to delete. |

### Response — `BasicVo`

```json
{ "success": true }
```

> **Source:** `WebApiService.java:126` `deletePost()`. Version `8` is the value passed by the Android client at call sites.

## Pin / Unpin Post

> Attach a message to the channel's pinned-messages list, or remove it.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`pin` \| `unpin` version=`2`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |

> **Source:** `WebApiService.java:318` `pin()` and the corresponding `unpin()` call. Pinned-message events populate the channel's `last_pin_at` field.

## Star / Unstar Post

> Personal favorite — visible only to the starring user.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`star` \| `unstar` version=`2`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |

> **Source:** `WebApiService.java:399` `starPost()`, `419` `unstarPost()`.

## Stick / Unstick Post

> Sticks a message at the top of the channel view for all members (distinct from personal star and channel-wide pin).

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`stick` \| `unstick` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |

> **Source:** `WebApiService.java:403` `stickPost()`, `415` `unStickPost()`. Populates the `is_sticky` field on `PostVo`.

## Forward Post

> Copy a message into one or more other channels.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`forward` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Source message. |
| `channel_ids` | String | yes | Comma-separated list of target channel IDs. |

> **Source:** `WebApiService.java:185` `forwardPost()`.

## List Posts (history)

> Paginated channel history, anchored by a cursor post.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`list` version=`5`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Target channel. |
| `post_id` | Long | no | Cursor post. Messages are fetched relative to this ID. Omit to start from the latest. |
| `thread_id` | Long | no | Restrict to a single thread. |
| `prev_count` | Integer | yes | Number of older messages to fetch (can be 0). |
| `next_count` | Integer | yes | Number of newer messages to fetch (can be 0). |
| `has` | String | no | Stringified JSON array of post-type filters, e.g. `["thread"]`, `["sticker"]`, `["file"]`. Filters to posts that have the listed facets. |

### Example — fetch 50 messages older than a cursor

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/entry.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.Chat.Post' \
  --data-urlencode 'method=list' \
  --data-urlencode 'version=5' \
  --data-urlencode 'channel_id=42' \
  --data-urlencode 'post_id=17043876542000001' \
  --data-urlencode 'prev_count=50' \
  --data-urlencode 'next_count=0'
```

### Response — `PostsVo`

```json
{
  "success": true,
  "data": {
    "posts": [ /* PostVo, ... */ ],
    "has_more_prev": true,
    "has_more_next": false
  }
}
```

> **Source:** `WebApiService.java:279` `listPosts()`. `has` is declared as `List<String>` in the Retrofit signature; serialization to a stringified JSON array is handled by the standard client.

## List Threads

> Fetch the user's active threads across all channels.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`list_thread` version=`1`

### Parameters

Supplied via `@FieldMap` — documented keys include `offset`, `limit`, and pagination cursors. Exact parameter set not enumerated in the Retrofit signature; confirm live.

### Response — `SearchVo`

> **Source:** `WebApiService.java:295` `listThread(@FieldMap Map)`. Parameter list is UNVERIFIED — the `@FieldMap` erases individual field annotations.

## Get Read Status

> Retrieve "seen by" metrics for a post.

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`get_read_status` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `post_id` | Long | yes | Target message. |

### Response — `ReadStatusVo`

Contains the list of user IDs who have read the post and timestamps.

> **Source:** `WebApiService.java:181` `fetchReadStatus()`.

## List Editable

> Fetch the edit-history metadata for messages in a channel (used by the client to render "edited" indicators and grant edit permission).

`POST /webapi/entry.cgi` — `SYNO.Chat.Post` method=`list_editable` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `channel_id` | Integer | yes | Target channel. |

### Response — `ListEditableVo`

> **Source:** `WebApiService.java:271` `listEditable()`.
