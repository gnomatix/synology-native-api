# Synology Chat API Overview

## Base API Structure
The Synology Chat API is served under the `/webapi/` path on the Synology NAS. The exact routing path is typically resolved dynamically by first calling `SYNO.API.Info`, but most Chat endpoints route through standard CGI entry points (like `entry.cgi` or `query.cgi`).

## Standard Request Format
Requests are uniformly sent as HTTP POST with `application/x-www-form-urlencoded` payloads (or multipart if uploading files). 

Every API request requires three core routing parameters:
*   `api`: The specific API namespace (e.g., `SYNO.Chat.Post`, `SYNO.Chat.Channel`).
*   `method`: The specific action to perform (e.g., `create`, `list`, `delete`).
*   `version`: The API version (an integer, e.g., `1`, `2`, or `5`, depending on the namespace capabilities).

## Authentication & CSRF
Requests must be authenticated using the session cookie (`id`), which is obtained via the standard `SYNO.API.Auth` login method. To prevent CSRF, a `SynoToken` is also returned during login and must be passed in headers or as a parameter (`SynoToken=...`) for subsequent requests.

## Data Types & Conventions
*   **Identifiers**: 
    *   `channel_id`: Integer
    *   `user_id`: Integer
    *   `post_id`: Long Integer (64-bit)
    *   `thread_id`: Long Integer (64-bit)
*   **Booleans**: Often passed as stringified booleans (`"true"`/`"false"`) or integers in the form payload depending on the endpoint version.
*   **JSON Serialization**: Complex fields (like `has` filters or `options`) are passed as stringified JSON arrays/objects within the form payload.