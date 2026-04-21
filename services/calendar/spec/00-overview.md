# Synology Calendar API Overview

The Synology Calendar service exposes a WebAPI used by the official Synology Calendar web UI and clients. This document covers the conventions every Calendar endpoint inherits.

> **Verification status for this service:** The namespace/method/version inventory below is extracted from the server-side manifest `SYNO.Cal.lib` (JSON). No Android client was available to extract request parameter names or response Vo classes. Parameter lists and response shapes on per-endpoint pages are flagged **UNVERIFIED** where they rely on inference from the server binary `strings` output or conventions from sibling services. Capture live traffic to confirm before building dependent clients.

## Base URL & Routing

Every Calendar call is served at `POST /webapi/entry.cgi`.

## Authentication

Standard Synology WebAPI auth: establish a session via `SYNO.API.Auth.login` with `session=Calendar`, then pass the session cookie + `SynoToken` on every subsequent call. See [Chat auth](../../chat/spec/01-authentication.md) for details.

## Response Envelope

Presumed standard Synology envelope (pattern reused across all DSM WebAPI services):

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
  "error":   { "code": 120 }
}
```

**UNVERIFIED against Calendar source.** The envelope is the convention across Synology WebAPIs and is expected to hold for Calendar; confirm against live traffic.

## Common Error Codes

WebAPI framework codes (100–120) from [Chat's overview](../../chat/spec/00-overview.md#common-error-codes) apply. Calendar-specific error codes are **UNVERIFIED**.

## Data-Type Conventions

- **Calendar IDs.** `calendar_id` — 32-bit Integer (typical Synology pattern; UNVERIFIED for Calendar specifically).
- **Event/Todo IDs.** Opaque strings or 64-bit Longs — UNVERIFIED.
- **Timestamps.** `dtstart`, `dtend`, `due_date` — observed as `Long` values in server binaries. Unit (seconds vs milliseconds) is **UNVERIFIED**; iCalendar convention uses seconds.
- **iCalendar fields.** The Event namespace uses iCalendar-style property names (`summary`, `dtstart`, `dtend`, `exdate`) confirmed via binary `strings`.

## Namespaces

| Namespace | Max Ver | Purpose | Docs |
| :--- | :---: | :--- | :--- |
| `SYNO.Cal.Cal` | 5 | Calendar CRUD, sharing | [01-namespaces.md](01-namespaces.md#synocalcal) |
| `SYNO.Cal.Event` | 6 | Event management | [01-namespaces.md](01-namespaces.md#synocalevent) |
| `SYNO.Cal.Todo` | 6 | Task engine | [01-namespaces.md](01-namespaces.md#synocaltodo) |
| `SYNO.Cal.Proxy` | 5 | External integrations (Jitsi) | [01-namespaces.md](01-namespaces.md#synocalproxy) |
| `SYNO.Cal.Setting` | 5 | User/system configuration | [01-namespaces.md](01-namespaces.md#synocalsetting) |

Full method inventory in [99-complete-api-reference.md](99-complete-api-reference.md).

Source for namespace/method/version data: `webapi/SYNO.Cal.lib` (JSON manifest) extracted from the Synology Calendar server package.
