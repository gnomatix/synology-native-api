# Synology DS Note (Note Station) API Overview

DS Note — Synology's Note Station — exposes a WebAPI used by the official desktop, web, and mobile Note Station clients. This document covers the conventions every DS Note endpoint inherits. Per-endpoint pages assume this context.

## Base URL & Routing

Every DS Note call is served at `POST /webapi/entry.cgi`. Routing parameters (`api`, `method`, `version`) select the specific operation.

## Authentication

Standard Synology WebAPI auth: establish a session via `SYNO.API.Auth.login` and pass the session cookie + CSRF token on every call. Use `session=NoteStation` at login to isolate the session from other DSM apps.

## Response Envelope

Every DS Note response is a `BasicVo`-shaped object:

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
  "error":   { "code": 1008 }
}
```

Source: `com.synology.dsnote.vos.api.BasicVo` (the Android client mirrors the same `BasicVo` pattern used by other Synology services).

## Error Codes

WebAPI framework codes (100–120) from [Chat's overview](../../chat/spec/00-overview.md#common-error-codes) apply. DS Note-specific codes live in the 1000–1099 range (from `com.synology.dsnote.net.ApiErrorCode`):

| Code | Constant | Meaning |
| :--- | :--- | :--- |
| 1000 | `OP_FAILED` | Generic operation failure. |
| 1001 | `LOCK_FAILED` | Could not acquire an object lock (concurrent edit). |
| 1002 | `DB_OPEN_FAILED` | Internal storage error. |
| 1008 | `OBJECT_NOT_EXIST` | Target note/notebook/todo does not exist. |
| 1012 | `NS_IS_DISABLED` | Note Station package is disabled on the DSM. |
| 1023 | `OBJECT_NO_PERMISSION` | User lacks permission on the target object. |
| 1048 | `NOTEBOOK_NOT_EXIST` | Parent notebook does not exist (on create/move). |
| 1049 | `NOTE_IN_RECYCLE` | Target note is in the recycle bin; restore it first. |

Authentication-level errors (400–411) also apply when the login context is wrong.

## Version Handling

Each namespace declares its supported versions and a "feature flag" constant for specific minimum versions — e.g., `VERSION_4_ATTACH_SEARCH = 4` in `SYNO.NoteStation.Note`, `VERSION_2_SUBTASK = 2` in `SYNO.NoteStation.Todo`. Per-endpoint pages note which version is required for which feature.

## Data-Type Conventions

- **Object IDs.** All primary identifiers (`object_id`, `notebook_id`, `parent_id`, `tag_ids[]`) are opaque **strings** (not integers). Example: `"todo_12345"`, `"notebook_abc"`.
- **Timestamps.** `ctime`, `mtime`, `due_date` — epoch **seconds** (Long).
- **JSON-in-form fields.** Complex filters (`filter`, `tag_ids`) are stringified JSON inside the form-urlencoded payload.
- **Booleans.** JSON booleans (`true`/`false`).

## Namespaces

| Namespace | Max Ver | Docs |
| :--- | :---: | :--- |
| `SYNO.NoteStation.Info` | 3 | [01-namespaces.md](01-namespaces.md#info) |
| `SYNO.NoteStation.Notebook` | 2 | [01-namespaces.md](01-namespaces.md#notebooks) |
| `SYNO.NoteStation.Note` | 4 | [02-notes.md](02-notes.md) |
| `SYNO.NoteStation.Note.Version` | 1 | [02-notes.md](02-notes.md#version-history) |
| `SYNO.NoteStation.Note.Encrypt` | 1 | [02-notes.md](02-notes.md#encryption) |
| `SYNO.NoteStation.Todo` | 2 | [01-namespaces.md](01-namespaces.md#todos) |
| `SYNO.NoteStation.Tag` | 2 | [01-namespaces.md](01-namespaces.md#tags) |
| `SYNO.NoteStation.Smart` | 1 | [01-namespaces.md](01-namespaces.md#smart-notebooks) |
| `SYNO.NoteStation.Share.Priv` | 2 | [01-namespaces.md](01-namespaces.md#sharing) |

Full method inventory in [99-complete-api-reference.md](99-complete-api-reference.md).
