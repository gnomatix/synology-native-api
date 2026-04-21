# Synology Drive API Overview

The Synology Drive service exposes a proprietary WebAPI used by the official desktop, web, and mobile Drive clients. This document covers the conventions every Drive endpoint inherits. Per-endpoint pages assume this context.

## Base URL & Routing

Every Drive call is served at `POST /webapi/entry.cgi`. Routing parameters (`api`, `method`, `version`) identify the specific call, same as other Synology WebAPIs.

## Authentication

Same as other DSM services — establish a session via `SYNO.API.Auth.login` and pass the session cookie (`id=<sid>`) plus CSRF header (`X-SYNO-TOKEN: <synotoken>`) on every call. Use `session=SynologyDrive` at login to isolate the Drive session from other apps.

## Response Envelope

Drive responses use an extended envelope. The deserializer class is `com.synology.sylib.syapi.webapi.vos.response.BasicResponseVo`:

```json
{
  "success": true,
  "api":     "SYNO.SynologyDrive.Files",
  "method":  "get",
  "version": 5,
  "data":    { /* endpoint-specific payload */ }
}
```

On failure:

```json
{
  "success": false,
  "error":   { "code": 104, "errors": null }
}
```

The `api`/`method`/`version` fields echo the request and may be absent on some error responses. Clients should treat them as informational — `success` + `error.code` are the only fields load-bearing for control flow. Field population as observed on the client side; live traffic may return the bare `{success, data, error}` form used by other Synology services.

## Version Negotiation

Many Drive methods in the Android client are either **pinned** (e.g., `upload` → v8: `Math.min(8, api.getMaxVersion())`) or **negotiated** (no `setVersionComputer()` call — version resolves to whatever `SYNO.API.Info` returns for the namespace). Per-endpoint pages note which behaviour applies.

For forward-compatibility, clients should call `SYNO.API.Info` once at startup and use the returned `maxVersion` for each namespace.

## Common Error Codes

See the Chat service's [common error codes](../../chat/spec/00-overview.md#common-error-codes) — the WebAPI framework codes (100–120) apply identically. Drive-specific codes appear in the 800000+ range (inherited from the shared Synology file-services error set); consult `ErrorCodeVo.errors` for richer detail when present.

## Data-Type Conventions

- **Paths.** All `path` parameters are absolute within the user's Drive namespace, e.g., `/MyDrive/folder/doc.txt`. Team-folder paths start with the team-folder root (`/team-folders/Engineering/...`).
- **File IDs.** `file_id` is an opaque string identifier. Prefer it over paths for stable references across renames/moves.
- **Timestamps.** `modified_time`, `create_time` — epoch seconds (Long).
- **Sizes.** Byte counts (Long).
- **JSON-in-form fields.** Parameters like `files[]` and `labels[]` are stringified JSON arrays inside the form-urlencoded body.

## Namespaces

| Namespace | Docs |
| :--- | :--- |
| `SYNO.SynologyDrive.Files` | [01-namespaces.md](01-namespaces.md) |
| `SYNO.SynologyDrive.Sharing` | [02-sharing.md](02-sharing.md) |
| `SYNO.SynologyDrive.AdvanceSharing` | [02-sharing.md](02-sharing.md) |
| `SYNO.SynologyDrive.TeamFolders` | [02-sharing.md](02-sharing.md) |
| `SYNO.SynologyDrive.Revisions` | [03-revisions-notifications.md](03-revisions-notifications.md) |
| `SYNO.SynologyDrive.Notifications` | [03-revisions-notifications.md](03-revisions-notifications.md) |
| `SYNO.SynologyDrive.Profiles` | [03-revisions-notifications.md](03-revisions-notifications.md) |

Full method inventory in [99-complete-api-reference.md](99-complete-api-reference.md).
