# Authentication: SYNO.API.Auth

## Overview
Authentication for Synology Chat is handled through the global Synology WebAPI Authentication service. A successful login yields a session cookie (`id`) and a CSRF token (`SynoToken`) required for subsequent calls.

## Standard Login (User/Pass)

*   **Endpoint**: `/webapi/auth.cgi`
*   **API**: `SYNO.API.Auth`
*   **Method**: `login`
*   **Version**: `6` (DSM 7 Standard)

### Request Parameters (form-data)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `account` | String | Yes | Username. |
| `passwd` | String | Yes | Password. |
| `session` | String | Yes | Session isolation ID (use `"Chat"`). |
| `format` | String | Yes | Set to `"cookie"`. |
| `enable_syno_token` | String | Yes | Set to `"yes"` for CSRF protection. |

### Response Schema
```json
{
  "data": {
    "sid": "TransientSessionID",
    "synotoken": "CSRFTokenString"
  },
  "success": true
}
```

## Logout

*   **Endpoint**: `/webapi/auth.cgi`
*   **API**: `SYNO.API.Auth`
*   **Method**: `logout`
*   **Version**: `1`

### Request Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `session` | String | The session ID to terminate (`"Chat"`). |
