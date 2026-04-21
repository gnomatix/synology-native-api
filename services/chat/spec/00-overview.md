# Synology Chat API Overview

The Synology Chat service exposes a proprietary WebAPI used by the official desktop and mobile clients. This document covers the conventions every Chat endpoint inherits — auth, envelope, error codes, transport. Per-endpoint pages assume this context.

## Base URL & Routing

Every Chat call is served under `/webapi/` on the Synology NAS. Most endpoints route through the shared CGI dispatcher:

- `POST /webapi/entry.cgi` — the primary routing endpoint for Chat API calls
- `POST /webapi/auth.cgi` — authentication (login / logout)
- `GET  /webapi/query.cgi` — `SYNO.API.Info` service discovery (version negotiation)

The specific `path` segment can be resolved at runtime via `SYNO.API.Info`; in practice the paths above cover all documented endpoints.

## Request Format

Every request is `POST application/x-www-form-urlencoded` (binary payloads use multipart as noted per-endpoint).

Every request carries three routing parameters:

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `api` | String | Full namespace, e.g. `SYNO.Chat.Post`. |
| `method` | String | Action within the namespace, e.g. `create`, `list`, `delete`. |
| `version` | Integer | API version. Each namespace pins its own — see per-endpoint pages. |

## Authentication

1. Call `SYNO.API.Auth.login` (see [01-authentication.md](01-authentication.md)) to establish a session.
2. The login response sets a session cookie (`id=<sid>`) and returns a CSRF token (`synotoken`).
3. Every subsequent call must send both: cookie `id=<sid>` and header `X-SYNO-TOKEN: <synotoken>` (or form field `SynoToken=<synotoken>`).

DSM 7 also supports an **OIDC Authorization Code flow with PKCE** — see [05-oidc-auth.md](05-oidc-auth.md).

## Response Envelope

Every Chat response is a `BasicVo`-shaped JSON object:

```json
{
  "success": true,
  "data":    { /* endpoint-specific payload */ }
}
```

On failure:

```json
{
  "success": false,
  "error":   { "code": 105, "errors": null }
}
```

Source: `com.synology.dschat.data.vo.BasicVo` — `{ boolean success; ErrorCodeVo error; }` where `ErrorCodeVo = { int code; JsonElement errors; }`.

## Common Error Codes

The following codes are handled by the official Android client's `RetryInterceptor` (`com.synology.dschat.data.remote.interceptor.RetryInterceptor:66`) and are worth handling in every client:

| Code | Meaning | Recovery |
| :--- | :--- | :--- |
| 101 | Missing or invalid required parameter | Validate routing params and payload. Do not retry automatically. |
| 102 | No such API | Namespace does not exist on this DSM version. |
| 103 | No such method | Method does not exist for this version of the namespace. |
| 104 | Version not supported | Downgrade `version` and retry. |
| 105 | Not authenticated / session expired | Re-run `SYNO.API.Auth.login`; retry once. Client re-authenticates automatically here. |
| 106 | Session timeout | Same as 105. |
| 119 | Invalid `SynoToken` (CSRF) | Refresh `synotoken` from a fresh login; retry once. |
| 120 | Permission denied | User lacks access to the target resource. |

Endpoint-specific codes (e.g., `4002` "channel not found") are listed on the relevant per-endpoint page.

## Data-Type Conventions

- **64-bit IDs.** `post_id`, `thread_id`, and `cronjob_id` are `Long`. In JSON they appear as numbers but can exceed `Number.MAX_SAFE_INTEGER`; JavaScript/TypeScript clients should parse them as `BigInt` or coerce to string. Smaller IDs (`channel_id`, `user_id`) are 32-bit `int`.
- **Timestamps.** Returned in the response envelope as epoch **milliseconds** (`create_at`, `update_at`, `last_pin_at`). Request params that take timestamps (e.g., `send_at`, `remind_at`) are epoch **seconds** — mismatch documented per-endpoint.
- **Booleans in payloads.** Some older endpoints accept stringified `"true"`/`"false"`; newer endpoints take JSON booleans. Per-endpoint pages specify.
- **JSON-in-form fields.** Complex params (`has`, `labels`, filter objects) are stringified JSON inside the form-urlencoded payload.

## Real-time Event Suppression (`conn_id`)

Mutating endpoints (`Post.create`, `Channel.enter`, `Channel.view`, etc.) accept an optional `conn_id` parameter. Supplying the connection ID assigned to the current polling session prevents the server from echoing the event that *this* client just caused back down *its own* event stream, avoiding double-render. See [04-realtime-events.md](04-realtime-events.md).

## Per-Endpoint Page Template

Each endpoint documented in this service follows a consistent structure:

```
### <Method title>

> One-line description.

`POST /webapi/entry.cgi` — `<API>` method=`<method>` version=`<n>`

**Parameters** — table of name/type/required/description.
**Example** — working `curl` snippet.
**Response** — named Vo class + real JSON shape from decompiled source.
**Source** — file:line in the cached Retrofit interface.
```

Every Vo and error-code reference traces back to the decompiled Android client (`com.synology.dschat.*`). Pages without a cached response Vo are marked **UNVERIFIED** and include only request shape.
