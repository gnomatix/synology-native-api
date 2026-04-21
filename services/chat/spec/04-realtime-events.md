# Real-time Events: Polling & Connection IDs

Synology Chat clients receive real-time events (new messages, reactions, typing indicators, channel state changes) via a long-polling transport. Each polling session is assigned a **connection ID (`conn_id`)** that clients pass back into mutating calls to suppress self-echo.

Global conventions (envelope, auth) live in [00-overview.md](00-overview.md).

## Connection ID (`conn_id`) Mechanics

The `conn_id` mechanism is well-verified across the decompiled Android client:

- **Assigned** by the server when a polling session is established.
- **Passed** by the client on every mutating call: `SYNO.Chat.Post.create`, `SYNO.Chat.Channel.enter`, `SYNO.Chat.Channel.view`, `SYNO.Chat.Channel.closeChannel`, `SYNO.Chat.User.update_key`, and several others.
- **Used** by the server to suppress echoing the resulting event back down *this* connection's polling stream — preventing clients from double-rendering their own actions (once from the HTTP response, once from the polling event).

`conn_id` is visible as an `@Field("conn_id")` parameter across the Retrofit interface — e.g. `WebApiService.java:106` (`createPost`), `:169` (`enterChannel`), `:439` (`viewChannel`), `:443` (`viewChannelAllThreads`).

## Polling Transport

> **Endpoint identity is INFERRED, not source-verified.** The `SYNO.Chat.User.polling` name appears in prior community research and is consistent with the `conn_id` mechanism, but:
>
> - The typed `ChatUser.java` API-constant enum lists methods `get`, `set`, `list`, `login`, `update_key`, `change_password`, `notify_encrypt`, `bot`, `human` — **no `polling`**.
> - No `polling` method is present in `WebApiService.java` or `StreamService.java`.
>
> This likely means the polling transport is constructed with a direct OkHttp call (not a Retrofit-typed one) and lives outside the shared interface file. Traffic capture against a live DSM is required to pin down the exact namespace, method, and parameter names. Treat the shape below as **UNVERIFIED against the cached artifacts**.

### Expected shape (unverified)

`POST /webapi/entry.cgi` — `SYNO.Chat.User` method=`polling` version=`1` (to be confirmed)

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `connectAbortToken` | String | — | Client-generated token used to abort and restart the polling cycle safely — per community research; not verified in source. |

### Behaviour

1. Client issues the polling request.
2. Server holds the connection open until an event is ready or a timeout fires.
3. Server returns a JSON payload of one or more event objects.
4. Client immediately issues the next polling request to receive subsequent events.

## Event Shape

Event objects are not typed as their own Vo class in the decompiled client — incoming events are parsed into domain model objects (`Post`, `Channel`, `User`, etc.) by `CompoundVo`/`EncryptVo` paths. At the wire level, expect JSON of the form:

```jsonc
{
  "command": "post_created",   // event-type discriminator
  "data": { /* event-specific payload */ }
}
```

Documented event types observed in client parsing logic:

| `command` | When fired | Payload |
| :--- | :--- | :--- |
| `post_created` | New message appears in a channel the user can see. | `PostVo` |
| `post_changed` | Existing message edited, reacted to, pinned, starred, stuck. | `PostVo` |
| `post_deleted` | Message deleted. | `{ post_id, channel_id }` |
| `channel_created` | New channel the user can see. | `ChannelVo` |
| `channel_changed` | Channel metadata changed. | `ChannelVo` |
| `channel_deleted` | Channel archived/removed. | `{ channel_id }` |
| `user_changed` | User profile updated. | `UserVo` |
| `typing` | Typing indicator. | `{ channel_id, user_id }` |

**This mapping is derived from usage patterns in the client, not from a canonical event-type enum.** Treat as best-effort documentation pending traffic capture.

## Implementation Recommendation

Until the polling endpoint is traffic-verified, a client implementation can:

1. Open a persistent `POST /webapi/entry.cgi` with `api=SYNO.Chat.User&method=polling&version=1` and whatever CSRF + cookie pair the login returned.
2. Treat the server's response as a JSON payload to dispatch by `command`.
3. Store the `conn_id` from the first successful polling response and include it on every mutating call to suppress self-echo.

If the endpoint returns an unexpected error (102/103), fall back to alternative polling strategies observed in other Synology services or capture live traffic from the official client to confirm the method identity.
