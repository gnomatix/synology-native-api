# WebDAV Server webapi Namespaces

The `SYNO.WebDAV.*` namespaces are a narrow, **admin-only** proprietary surface for managing the Synology WebDAV Server package from within DSM. Both namespaces require administrator authentication. For the standard protocol endpoints served by this package (RFC 4918 WebDAV / RFC 4791 CalDAV / RFC 6352 CardDAV), see [00-overview.md](00-overview.md).

---

## SYNO.WebDAV.Common

Server-level configuration — HTTP/HTTPS ports, anonymous access, connection limits, RFC 4918 "Depth: infinity" toggle.

Max version: `1`. `authLevel: 1`. Admin-only.

### Get Configuration

`POST /webapi/entry.cgi` — `SYNO.WebDAV.Common` method=`get` version=`1`

#### Parameters

Only the routing triple (`api`, `method`, `version`).

#### Response

Returns the current WebDAV Server configuration. Based on configuration keys surfaced in `SYNO.WebDAV.so` binary strings, the response is expected to include:

| Field | Type | Description |
| :--- | :--- | :--- |
| `enable_http` | Boolean | Is HTTP transport enabled? |
| `http_port` | Integer | HTTP listen port. |
| `enable_https` | Boolean | Is HTTPS transport enabled? |
| `https_port` | Integer | HTTPS listen port. |
| `enable_anonymous` | Boolean | Is anonymous access allowed? |
| `enable_depth_infinity` | Boolean | Allow `Depth: infinity` on PROPFIND? |
| `max_connections` | Integer | Connection limit. |

Field names are **derived from binary strings** in `SYNO.WebDAV.so`; exact JSON key casing/presence requires live verification.

> **Source:** `SYNO.WebDAV.lib` → `SYNO.WebDAV.Common.methods.1.get`. Binary cross-reference: `webdav.cpp` symbols + string literals in `SYNO.WebDAV.so`.

### Set Configuration

`POST /webapi/entry.cgi` — `SYNO.WebDAV.Common` method=`set` version=`1`

#### Parameters

Any subset of the configuration keys returned by `get`. Send only the fields being changed.

#### Response

Standard `{success: true}` envelope. **UNVERIFIED** whether the updated config is echoed in `data`.

> **Source:** `SYNO.WebDAV.lib` → `SYNO.WebDAV.Common.methods.1.set` (with `grantByUser: true, grantable: true`).

---

## SYNO.WebDAV.CalDAV.Calendar

List and delete calendar resources served by the CalDAV endpoint. This is a management view from DSM; it does not replace the standard RFC 4791 REPORT/PROPFIND-based discovery that CalDAV clients use.

Max version: `1`. `authLevel: 1`. Admin-only.

### List Calendars

`POST /webapi/entry.cgi` — `SYNO.WebDAV.CalDAV.Calendar` method=`list` version=`1`

#### Parameters

Only the routing triple.

#### Response

Returns the calendars served by the CalDAV endpoint. Response shape **UNVERIFIED** (no Android client); likely includes per-calendar name, path, owner, and URL.

> **Source:** `SYNO.WebDAV.lib` → `SYNO.WebDAV.CalDAV.Calendar.methods.1.list`.

### Delete Calendar

`POST /webapi/entry.cgi` — `SYNO.WebDAV.CalDAV.Calendar` method=`delete` version=`1`

#### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `calendarname` | String | yes | Name of the calendar to delete. Extracted from `caldav_calendar.cpp` binary strings; exact field name and whether other identifiers are also accepted is **UNVERIFIED**. |

#### Response

Standard `{success: true}` envelope.

> **Source:** `SYNO.WebDAV.lib` → `SYNO.WebDAV.CalDAV.Calendar.methods.1.delete` (with `grantByUser: true, grantable: true`).
