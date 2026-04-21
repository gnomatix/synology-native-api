# Authentication (`SYNO.API.Auth`)

## Overview
Authentication is not handled by a Chat-specific endpoint, but rather by the standard DSM authentication API used across all Synology applications.

## Login Request

*   **API:** `SYNO.API.Auth`
*   **Method:** `login`
*   **Version:** `6` (or `3` on older DSM versions)

### Payload Parameters
*   `account`: String (Username)
*   `passwd`: String (Password)
*   `session`: String (Typically `"Chat"` to isolate the session context)
*   `format`: String (Set to `"cookie"`)
*   `enable_syno_token`: String (Set to `"yes"` to enable CSRF protection)
*   `enable_device_token`: String (Optional, `"yes"` for mobile emulation)
*   `device_name`: String (Optional)
*   `device_id`: String (Optional)

### Response
Returns a JSON object containing:
*   `sid`: The Session ID. This is typically set automatically as an `id` cookie by the server response.
*   `synotoken`: The CSRF token. This must be extracted and included in all subsequent API requests (either as a query parameter `?SynoToken=...` or in the request body).

## Logout Request

*   **API:** `SYNO.API.Auth`
*   **Method:** `logout`
*   **Version:** `1`

### Payload Parameters
*   `session`: String (`"Chat"`)