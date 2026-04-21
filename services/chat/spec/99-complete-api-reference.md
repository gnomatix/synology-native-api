# Synology Chat: Full Implementation Reference

This document provides the exhaustive mapping of every internal API method and parameter identified within the Synology Chat application.

## 1. Authentication & System (`SYNO.API.Auth`)
**Endpoint**: `/webapi/auth.cgi`
- `login` (v6): `account`, `passwd`, `session="Chat"`, `format="cookie"`, `enable_syno_token="yes"`.
- `logout` (v1): `session="Chat"`.

## 2. Channel Management (`SYNO.Chat.Channel`)
**Endpoint**: `/webapi/entry.cgi`

### List & Discovery
- `list` (v5): Retrieves joined channels. Parameters: `conn_id` (optional).
- `get` (v1): `channel_id` (Integer).
- `search` (v1): Global search. Parameters: `keyword`, `offset`, `limit`.

### Membership & State
- `create` (v1): `name`, `purpose`, `type` ("public"/"private").
- `join` (v1) / `disjoin` (v1): `channel_id`.
- `invite` (v1): `channel_id`, `user_ids` (Stringified JSON), `channel_key_encs`.
- `kick` (v1): `channel_id`, `user_ids`.
- `archive` (v1) / `unarchive` (v1): `channel_id`.
- `promote` (v1): Convert DM to named channel. `channel_id`, `name`, `purpose`.
- `enter` (v1): `channel_id`, `conn_id`.
- `view` (v3): `channel_id`, `conn_id`. Marks channel as read.

## 3. Post & Message Engine (`SYNO.Chat.Post`)
**Endpoint**: `/webapi/entry.cgi`

### Core Message CRUD
- `create` (v5): `channel_id`, `message`, `type`, `is_thread`, `thread_id`, `conn_id`, `mobile_token`.
- `set` (v5): Edit message. `post_id`, `message`.
- `delete` (v1): `post_id`.
- `list` (v5): `channel_id`, `post_id` (cursor), `thread_id`, `prev_count`, `next_count`, `has` (JSON array).
- `forward` (v1): `post_id`, `channel_ids` (comma-separated).

### Interactions & Metadata
- `pin` (v1) / `unpin` (v1): `post_id`.
- `star` (v1) / `unstar` (v1): `post_id`.
- `stick` (v1) / `unstick` (v1): `post_id`. Native top-level "sticking".
- `get_read_status` (v1): `post_id`. Returns detailed "seen by" metrics.
- `list_editable` (v1): `channel_id`. Fetch edit history for messages.

### Advanced Features
- **Reactions**: `SYNO.Chat.Post.Reaction` (v1) -> `set`/`delete`. Params: `post_id`, `sticker_id`, `sticker_name`.
- **Scheduled**: `SYNO.Chat.Post.Schedule` (v1) -> `create`. Params: `channel_id`, `message`, `send_at`.
- **Polls**: `SYNO.Chat.Post.Vote` (v1) -> `vote`. Params: `post_id`, `choice_ids`.
- **Hashtags**: `SYNO.Chat.Post.Hashtag` (v1) -> `set`. Params: `post_id`, `hashtag`.
- **Reminders**: `SYNO.Chat.Post.Reminder` (v1) -> `set`. Params: `post_id`, `remind_at`.

## 4. User & Real-time (`SYNO.Chat.User`)
**Endpoint**: `/webapi/entry.cgi`
- `get` (v1): Current user profile.
- `set` (v1): `nickname`, `description`, `email`, `remove_avatar` (Boolean).
- `polling` (v1): `connectAbortToken`. Long-polling transport.
- `update_key` (v1): `conn_id`, `public_key`, `private_key_enc`.

## 5. Attachment Handling (`SYNO.Chat.Post.Attachment`)
- `trigger` (v1): `post_id`, `payload`. For bot interactions.
