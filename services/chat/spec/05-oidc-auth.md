# OIDC & SSO Authentication (SYNO.API.Auth v7)

## Overview
DSM 7 introduces version 7 of the `SYNO.API.Auth` namespace, which supports a modern OpenID Connect (OIDC) / OAuth 2.0 based login flow. This enables secure, passwordless authentication for native clients using the Authorization Code flow with PKCE.

## 1. Authorization Request (Step 1)

*   **Endpoint**: `/sso/OIDC/authorize`
*   **Method**: GET

### Query Parameters
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `client_id` | String | The application ID from Synology SSO Server. |
| `redirect_uri` | String | The registered callback URL. |
| `response_type` | String | Set to `"code"`. |
| `scope` | String | `"openid profile email"`. |
| `code_challenge` | String | Base64URL-encoded SHA256 hash of the verifier. |
| `code_challenge_method` | String | Set to `"S256"`. |

## 2. Token Exchange (Step 2)

*   **Endpoint**: `/webapi/auth.cgi`
*   **API**: `SYNO.API.Auth`
*   **Method**: `login`
*   **Version**: `7`

### Request Parameters (form-data)
| Parameter | Type | Description |
| :--- | :--- | :--- |
| `type` | String | Set to `"code"`. |
| `code` | String | The code returned in the callback. |
| `code_verifier` | String | The plaintext PKCE verifier. |
| `session` | String | Session isolation (`"Chat"`, `"Drive"`, etc.). |
| `device_id` | String | Unique client identifier. |

### Response Schema
Yields a standard Synology `sid` and `SynoToken` for native API access.
