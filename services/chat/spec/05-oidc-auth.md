# OIDC & SSO Authentication (`SYNO.API.Auth` v7)

## Overview
DSM 7 introduces version 7 of the `SYNO.API.Auth` namespace, which supports a modern OpenID Connect (OIDC) / OAuth 2.0 based login flow. This is the preferred method for secure, passwordless authentication for native clients.

## Login via OIDC Code (PKCE)

*   **API:** `SYNO.API.Auth`
*   **Method:** `login`
*   **Version:** `7`

### Payload Parameters
*   `type`: String (Set to `"code"`)
*   `code`: String (The authorization code obtained from the Synology SSO/OIDC provider)
*   `code_verifier`: String (The PKCE verifier matched against the code challenge used during authorization)
*   `ik_message`: String (Encrypted session metadata used by the Synology login library)
*   `session`: String (Typically `"Chat"`, `"Drive"`, etc.)
*   `device_id`: String (Unique identifier for the client device)
*   `rememberme`: String (`"1"` or `"0"`)

### Flow
1.  **Authorize**: The client initiates an OIDC authorization request to the Synology SSO Server (typically via a browser or system webview) using PKCE.
2.  **Redirect**: The server redirects back to the client with an `authorization_code`.
3.  **Exchange**: The client passes this `code` and the `code_verifier` to the `SYNO.API.Auth` v7 `login` method.
4.  **Session**: The server validates the code and returns a standard Synology `sid` (Session ID) and sets the `id` cookie.

## Benefits
- **No Password Storage**: The client library never touches the user's plaintext password.
- **Revocability**: SSO sessions can be managed and revoked centrally on the NAS.
- **Security**: Leverages industry-standard OIDC with PKCE protection.

## Secure Integration
Agents can be provisioned with a one-time OIDC code or a persistent device token, eliminating the need for plaintext password storage for service-to-service interactions.