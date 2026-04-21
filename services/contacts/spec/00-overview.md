# Synology Contacts API Overview

The Synology Contacts service exposes a WebAPI used by the official Contacts web UI. This document covers the conventions every Contacts endpoint inherits.

> **Verification status for this service:** The namespace/method/version inventory below is extracted from the server-side manifest `SYNO.Contacts.lib` (JSON) — 7 namespaces, 69 methods total. Binary symbols in `SYNO.Contacts.so` confirm a subset of method names (e.g., `GetPhoto_v1`, `ShareAddressbook_v1`, `TogglePerson_v1`). Request parameter names and response Vo shapes are **largely UNVERIFIED** because no Android Contacts client was available during the initial research pass. Live traffic capture or deeper binary analysis is required to promote UNVERIFIED entries to Tier 1.

## Base URL & Routing

Every Contacts call is served at `POST /webapi/entry.cgi`.

## Authentication

Standard Synology WebAPI auth: `SYNO.API.Auth.login` with `session=Contacts`, then pass the session cookie + `SynoToken` on every call.

## Response Envelope

Presumed standard Synology envelope (UNVERIFIED against Contacts specifically):

```json
{ "success": true, "data": { /* ... */ } }
```

```json
{ "success": false, "error": { "code": 120 } }
```

## Common Error Codes

WebAPI framework codes (100–120) from [Chat's overview](../../chat/spec/00-overview.md#common-error-codes) apply. Contacts-specific codes are **UNVERIFIED**.

## Admin-Only Namespaces

The `SYNO.Contacts.lib` manifest marks several namespaces/methods with `allowUser: ["admin.local", "admin.ldap", "admin.domain"]`. These are restricted to administrator accounts:

- `SYNO.Contacts.Info` — server capability/timezone discovery.
- `SYNO.Contacts.AdminSetting` — server-wide contacts configuration.

Standard user accounts will receive error code 120 (permission denied) when calling these.

## Entity Model

Contacts supports three kinds of entity, distinguishable in the client API via `toggle_*` methods:

- **Person** — individual contact (`toggle_person`). Backed by `contacts::vcard_object::Person` in the C++ codebase.
- **Group** — contact group (`toggle_group`).
- **Member** — group membership (`toggle_member`).

The underlying data format is vCard (stored and exchanged as vCard/JSON hybrid payloads).

## Namespaces

| Namespace | Max Ver | Purpose | Docs |
| :--- | :---: | :--- | :--- |
| `SYNO.Contacts.Contact` | 2 | Contact CRUD | [01-namespaces.md](01-namespaces.md#synocontactscontact) |
| `SYNO.Contacts.Addressbook` | 1 | Address book management | [01-namespaces.md](01-namespaces.md#synocontactsaddressbook) |
| `SYNO.Contacts.Label` | 2 | Contact labels/tags | [01-namespaces.md](01-namespaces.md#synocontactslabel) |
| `SYNO.Contacts.ExternalSource` | 1 | CardDAV and LDAP sync sources | [01-namespaces.md](01-namespaces.md#synocontactsexternalsource) |
| `SYNO.Contacts.OU` | 1 | Organizational units | [01-namespaces.md](01-namespaces.md#synocontactsou) |
| `SYNO.Contacts.Info` | 2 (admin) | Server capability discovery | [01-namespaces.md](01-namespaces.md#synocontactsinfo) |
| `SYNO.Contacts.AdminSetting` | 1 (admin) | Server-wide settings | [01-namespaces.md](01-namespaces.md#synocontactsadminsetting) |

Full method inventory in [99-complete-api-reference.md](99-complete-api-reference.md).

Source: `/var/packages/Contacts/target/webapi/SYNO.Contacts.lib`.
