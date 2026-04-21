# Authentication: SYNO.API.Auth

## Overview
Authentication for Synology Chat is managed via the standard DSM WebAPI Authentication service. A successful login sequence establishes the session context and CSRF protection required for all subsequent Chat operations.

## 1. Login (CGI)

*   **Endpoint**: `/webapi/auth.cgi`
*   **API**: `SYNO.API.Auth`
*   **Method**: `login`
*   **Version**: `6`

### Request Parameters (form-data)
| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `account` | String | Yes | Username or LDAP identity. |
| `passwd` | String | Yes | Password. |
| `session` | String | Yes | Session namespace. Use `"Chat"` for isolation. |
| `format` | String | Yes | Use `"cookie"`. |
| `enable_syno_token` | String | No | Set to `"yes"` to return a CSRF SynoToken. |

### Response Schema (JSON)
```json
{
  "data": {
    "sid": "TransientSessionIDString",
    "synotoken": "RequiredForPOSTRequests"
  },
  "success": true
}
```

## 2. Logout

*   **Endpoint**: `/webapi/auth.cgi`
*   **API**: `SYNO.API.Auth`
*   **Method**: `logout`
*   **Version**: `1`

### Parameters
- `session`: String (`"Chat"`).
