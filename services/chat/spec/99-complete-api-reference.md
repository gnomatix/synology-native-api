# Synology Chat: Complete API Reference

Exhaustive inventory of every verified endpoint. Each entry links to its detailed page for parameters, examples, and response shapes. Endpoints marked **UNVERIFIED** are inferred (typically from community research) but do not appear in the decompiled client's typed Retrofit interface.

See [00-overview.md](00-overview.md) for global conventions.

## Authentication — `SYNO.API.Auth`

Endpoint: `/webapi/auth.cgi`

| Method | Ver | Purpose | Docs |
| :--- | :---: | :--- | :--- |
| `login` | 6 | Password login | [01](01-authentication.md#login) |
| `login` | 7 | OIDC + PKCE | [05](05-oidc-auth.md#step-2-token-exchange) |
| `logout` | 1 | End session | [01](01-authentication.md#logout) |

## Channels — `SYNO.Chat.Channel`

Endpoint: `/webapi/entry.cgi`

| Method | Ver | Purpose | Docs |
| :--- | :---: | :--- | :--- |
| `list` | 5 | List joined channels | [02](02-channels.md#list-joined-channels) |
| `get` | 1 | Fetch a single channel | [02](02-channels.md#get-single-channel) |
| `join` | 1 | Join a channel | [02](02-channels.md#join-channel) |
| `disjoin` | 1 | Leave a channel | [02](02-channels.md#leave-channel) |
| `enter` | 1 | Mark channel active | [02](02-channels.md#enter-channel) |
| `view` | 3 | Mark channel read | [02](02-channels.md#view-channel-mark-read) |
| `archive` | 1 | Archive channel | [02](02-channels.md#archive--unarchive-channel) |
| `unarchive` | 1 | Restore archived channel | [02](02-channels.md#archive--unarchive-channel) |
| `promote` | 1 | DM → named channel | [02](02-channels.md#promote-dm--named-channel) |
| `search` | 1 | Search channels | [02](02-channels.md#search-channels) |

Related sub-namespaces (methods verified in source; detail docs pending):

- `SYNO.Chat.Channel.Named` — `create` (v1) — [02](02-channels.md#create-named-channel)
- `SYNO.Chat.Channel.Anonymous` — `initiate` (v1) — start DM/anonymous channel
- `SYNO.Chat.Channel.Member` — `invite` (v1), `kick` (v1)
- `SYNO.Chat.Channel.Hashtag`
- `SYNO.Chat.Channel.Chatbot`

## Posts — `SYNO.Chat.Post`

Endpoint: `/webapi/entry.cgi`

| Method | Ver | Purpose | Docs |
| :--- | :---: | :--- | :--- |
| `create` | 5 | Send message | [03](03-posts.md#create-post) |
| `set` | 5 | Edit message | [03](03-posts.md#edit-post) |
| `delete` | 8 | Delete message | [03](03-posts.md#delete-post) |
| `list` | 5 | Channel history | [03](03-posts.md#list-posts-history) |
| `list_thread` | 1 | User's active threads | [03](03-posts.md#list-threads) |
| `forward` | 1 | Forward to other channels | [03](03-posts.md#forward-post) |
| `pin` \| `unpin` | 2 | Channel pin | [03](03-posts.md#pin--unpin-post) |
| `star` \| `unstar` | 2 | Personal star | [03](03-posts.md#star--unstar-post) |
| `stick` \| `unstick` | 1 | Channel-wide sticky | [03](03-posts.md#stick--unstick-post) |
| `get_read_status` | 1 | Who has seen a post | [03](03-posts.md#get-read-status) |
| `list_editable` | 1 | Edit-history metadata | [03](03-posts.md#list-editable) |

### Post sub-namespaces

- **`SYNO.Chat.Post.Reaction`** — `set`, `delete` (v1) — [06](06-interactions.md)
- **`SYNO.Chat.Post.Schedule`** — `create`, `list`, `delete` (v1) — [07](07-advanced-messaging.md#scheduled-posts--synochatpostschedule). `delete` uses `cronjob_id`, not `post_id`.
- **`SYNO.Chat.Post.Vote`** — `create`, `vote`, `edit`, `close` (v1) — [07](07-advanced-messaging.md#polls--votes--synochatpostvote)
- **`SYNO.Chat.Post.Reminder`** — `set`, `get`, `delete` (v1) — [07](07-advanced-messaging.md#reminders--synochatpostreminder)
- **`SYNO.Chat.Post.Hashtag`** — `set`, `delete` (v1) — [08](08-metadata-rich-content.md#hashtags--synochatposthashtag)
- **`SYNO.Chat.Post.Attachment`** — `trigger` (v1) — [08](08-metadata-rich-content.md#bot-attachments--synochatpostattachment)
- **`SYNO.Chat.Post.Subscribe`** — `subscribe`, `unsubscribe` (v1) — following/unfollowing a thread for notifications. Methods verified at `WebApiService.java:407`, `:423`; parameters UNVERIFIED.
- **`SYNO.Chat.Post.File`** — file upload and attachment-metadata endpoints surfaced by the `StreamService` (binary transport, multipart). **Parameters UNVERIFIED** — confirm against live traffic.

## User — `SYNO.Chat.User`

Endpoint: `/webapi/entry.cgi`

| Method | Ver | Purpose | Notes |
| :--- | :---: | :--- | :--- |
| `get` | 1 | Current user profile | Returns `MyUserVo`. |
| `set` | 1 | Update profile (`nickname`, `description`, `email`, `remove_avatar`) | |
| `list` | 1 | List team members | |
| `login` | 1 | User-level login within Chat | |
| `update_key` | 1 | Rotate encryption keys (`public_key`, `private_key_enc`, `conn_id`) | |
| `change_password` | 1 | Change user password | |
| `notify_encrypt` | 1 | Encryption-key change notification | |
| `bot`, `human` | 1 | Bot/human account-type helpers | |
| `polling` | 1 | Long-polling transport | **UNVERIFIED** — identity inferred. See [04](04-realtime-events.md). |

Related sub-namespaces:

- **`SYNO.Chat.User.Avatar`** — avatar retrieval/upload; binary transport via `StreamService.java:24`.
- **`SYNO.Chat.User.Preference`** — `get_preference`, `set_preference` (v1).

## Stickers — `SYNO.Chat.Sticker`

| Method | Ver | Purpose | Docs |
| :--- | :---: | :--- | :--- |
| `list` | 1 | Sticker catalogue | [08](08-metadata-rich-content.md#stickers--synochatsticker) |

Sticker images served via `GET /sc/stickers/{sticker_id}/{size}` (`StreamService.java:30`).

## Chat External — `SYNO.Chat.External`

`POST /webapi/entry.cgi` — `SYNO.Chat.External` method=`incoming` version=`1`

The public webhook endpoint used by the Synology Chat "incoming webhooks" integration. Authenticated by URL-embedded token rather than session cookie. Form payload: `payload={"text":"..."}`. This is the one Chat endpoint Synology documents publicly; see Synology's Chat Integration Guide for details.

## Miscellaneous / Undocumented

The decompiled client references additional endpoints that are not yet documented in this spec. They are verified to exist but their request/response shapes have not been extracted:

- `SYNO.Chat.Archive` — message archival
- `SYNO.Chat.WebHookSlash` — slash-command webhook management
- `SYNO.Chat.Misc` — misc utilities

Parameters and response shapes for these namespaces are **UNVERIFIED** pending further source review or traffic capture.
