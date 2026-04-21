# Synology WebDAV Server API Overview

## Scope

Synology **WebDAV Server** is the DSM package that exposes standards-compliant DAV endpoints on the NAS:

- **WebDAV** (RFC 4918) at `/dav/`
- **CalDAV** (RFC 4791) at `/caldav/`
- **CardDAV** (RFC 6352) at `/carddav/`

These are **standard protocols** — use any RFC-compliant DAV client. They do **not** require Synology-specific documentation beyond configuring the server's ports and enabled protocols.

The `SYNO.WebDAV.*` **webapi namespaces** documented here are a narrow, proprietary management surface for controlling the DAV server's configuration and listing/deleting calendar resources from within DSM. They are not the protocol endpoints themselves.

## Base URL & Routing

`SYNO.WebDAV.*` methods are served at `POST /webapi/entry.cgi`.

Standard DAV protocol requests (PROPFIND, REPORT, MKCALENDAR, PUT, etc.) go to `/dav/`, `/caldav/`, `/carddav/` and are not documented here.

## Authentication

Standard Synology WebAPI auth for the management methods — session cookie + `SynoToken`. Per the `SYNO.WebDAV.lib` manifest, both namespaces set `authLevel: 1` and restrict access to administrator accounts (`admin.local`, `admin.ldap`, `admin.domain`).

## Response Envelope

Standard Synology `{success, data, error}` envelope. Field-level detail in the response payloads is **UNVERIFIED** against cached source.

## Namespaces

| Namespace | Max Ver | Purpose | Docs |
| :--- | :---: | :--- | :--- |
| `SYNO.WebDAV.Common` | 1 | HTTP/HTTPS/anonymous/connection-limit configuration | [01-namespaces.md](01-namespaces.md#synowebdavcommon) |
| `SYNO.WebDAV.CalDAV.Calendar` | 1 | List and delete CalDAV calendar resources | [01-namespaces.md](01-namespaces.md#synowebdavcaldavcalendar) |

Source: `/var/packages/WebDAVServer/target/webapi/SYNO.WebDAV.lib` (JSON manifest) and the associated `SYNO.WebDAV.so` server binary.
