# OIDC / SSO Authentication (SYNO.API.Auth v7)

DSM 7 supports a standard OpenID Connect (OIDC) Authorization Code flow with PKCE against the Synology SSO Server. This gives native clients a passwordless, browser-mediated login path — useful for integrations running against DSMs that enforce OIDC/SAML.

Global conventions (envelope, common error codes) live in [00-overview.md](00-overview.md). Password-based login is in [01-authentication.md](01-authentication.md).

## Flow Overview

1. Client generates a PKCE pair: `code_verifier` (random 43–128 char string) and `code_challenge = BASE64URL(SHA256(code_verifier))`.
2. Client opens a browser to `/sso/OIDC/authorize` with the challenge.
3. User authenticates (native DSM auth or federated IdP).
4. Browser is redirected to the client's `redirect_uri` with `?code=<auth-code>`.
5. Client POSTs the code and verifier to `auth.cgi` and receives a standard Synology session (`sid`, `synotoken`).

## Step 1: Authorization Request

`GET /sso/OIDC/authorize`

### Query parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `client_id` | String | yes | Application ID registered with the DSM SSO Server. |
| `redirect_uri` | String | yes | Registered callback URL. |
| `response_type` | String | yes | Must be `code`. |
| `scope` | String | yes | Space-separated scopes. Typical: `openid profile email`. |
| `code_challenge` | String | yes | BASE64URL-encoded SHA-256 of the verifier. |
| `code_challenge_method` | String | yes | Must be `S256`. |
| `state` | String | recommended | Opaque client state — echoed back on redirect; verify to mitigate CSRF. |

### Expected redirect

```
<redirect_uri>?code=<auth-code>&state=<opaque>
```

## Step 2: Token Exchange

`POST /webapi/auth.cgi` — `SYNO.API.Auth` method=`login` version=`7`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `api` | String | yes | `SYNO.API.Auth` |
| `method` | String | yes | `login` |
| `version` | Integer | yes | `7` |
| `type` | String | yes | Must be `code`. Indicates OIDC exchange rather than password login. |
| `code` | String | yes | Authorization code from the redirect. |
| `code_verifier` | String | yes | The plaintext PKCE verifier. |
| `session` | String | yes | Session namespace (e.g., `"Chat"`). Same semantics as v6. |
| `device_id` | String | no | Unique client identifier; used by DSM's "trusted devices" feature. |

### Example

```bash
curl -sS -c cookies.txt -X POST 'https://nas.example.com/webapi/auth.cgi' \
  --data-urlencode 'api=SYNO.API.Auth' \
  --data-urlencode 'method=login' \
  --data-urlencode 'version=7' \
  --data-urlencode 'type=code' \
  --data-urlencode "code=${AUTH_CODE}" \
  --data-urlencode "code_verifier=${PKCE_VERIFIER}" \
  --data-urlencode 'session=Chat' \
  --data-urlencode "device_id=${CLIENT_DEVICE_ID}"
```

### Response

Same envelope as the v6 password login (see [01-authentication.md](01-authentication.md)):

```json
{
  "success": true,
  "data": {
    "sid": "A1B2C3D4E5",
    "synotoken": "abc123...",
    "did": "<device-uuid>"
  }
}
```

After this step, authentication and request pattern are identical to the v6 flow — cookie `id=<sid>` + header `X-SYNO-TOKEN: <synotoken>` on every subsequent call.

## Notes & Caveats

- **Version 7 acceptance is DSM-dependent.** Older DSM builds reject `version=7` with error 104; fall back to v6 + password or prompt the user to upgrade.
- **Endpoint path may vary.** Some deployments expose the SSO authorize path at `/sso/oauth2/authorize` or similar; confirm against the target DSM's SSO Server configuration.
- **UNVERIFIED against cached artifacts.** The OIDC flow is documented from prior community research and Synology SSO Server documentation rather than decompiled Chat-client source. The parameter names above (`type=code`, `code_verifier`, `device_id`) align with standard OIDC PKCE conventions but should be confirmed against live DSM traffic before shipping.
