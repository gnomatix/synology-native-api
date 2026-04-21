# Authentication: SYNO.API.Auth

Chat authentication uses the standard DSM WebAPI auth namespace. A successful login sets the session cookie and returns the CSRF token needed for every subsequent Chat call. DSM 7 also supports OIDC with PKCE; see [05-oidc-auth.md](05-oidc-auth.md).

Global conventions (envelope, common error codes) are in [00-overview.md](00-overview.md).

## Login

> Establish a session for the Chat namespace.

`POST /webapi/auth.cgi` — `SYNO.API.Auth` method=`login` version=`6`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `api` | String | yes | `SYNO.API.Auth` |
| `method` | String | yes | `login` |
| `version` | Integer | yes | `6` |
| `account` | String | yes | Local username, LDAP DN, or domain account. |
| `passwd` | String | yes | Plaintext password over HTTPS. When end-to-end encrypted login is required, see `SYNO.API.Encryption` (out of scope for this doc — Chat clients use this fallback only on first setup). |
| `session` | String | yes | Session namespace. Use `"Chat"` so that a Chat session is isolated from other DSM apps. |
| `format` | String | yes | `"cookie"` (server-set cookie) or `"sid"` (sid returned in body). Cookie is preferred. |
| `enable_syno_token` | String | no | `"yes"` to receive a `synotoken` CSRF token in the response. **Required** for subsequent authenticated calls. |

### Example

```bash
curl -sS -c cookies.txt -X POST 'https://nas.example.com/webapi/auth.cgi' \
  --data-urlencode 'api=SYNO.API.Auth' \
  --data-urlencode 'method=login' \
  --data-urlencode 'version=6' \
  --data-urlencode 'account=alice' \
  --data-urlencode 'passwd=correct horse battery staple' \
  --data-urlencode 'session=Chat' \
  --data-urlencode 'format=cookie' \
  --data-urlencode 'enable_syno_token=yes'
```

### Response

```json
{
  "success": true,
  "data": {
    "sid": "A1B2C3D4E5",
    "did": "<device-uuid>",
    "synotoken": "abc123..."
  }
}
```

- `sid` — also set as the `id` cookie by `Set-Cookie`.
- `synotoken` — CSRF token. Send on every subsequent call as `X-SYNO-TOKEN: <synotoken>` (or form field `SynoToken=<synotoken>`).
- `did` — device ID, used when DSM is configured to remember trusted devices.

### Errors (in addition to common codes)

| Code | Meaning |
| :--- | :--- |
| 400 | Invalid credentials. |
| 401 | Account disabled. |
| 402 | Insufficient privilege (e.g., Chat access revoked). |
| 403 | OTP required — retry with `otp_code`. |
| 404 | OTP failed. |
| 407 | Max login tries exceeded; account temporarily locked. |

> **Source:** Method name and version from `RetryInterceptor.java:137` (`"SYNO.API.Auth"`, `"login"`, `6`). Response shape from `LoginVo.SidVo` (`sid`, `did`, `synotoken` fields observed in the decompiled login path).

## Logout

> Invalidate the current Chat session.

`POST /webapi/auth.cgi` — `SYNO.API.Auth` method=`logout` version=`1`

### Parameters

| Name | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `api` | String | yes | `SYNO.API.Auth` |
| `method` | String | yes | `logout` |
| `version` | Integer | yes | `1` |
| `session` | String | yes | `"Chat"` (must match the session namespace used at login). |

### Example

```bash
curl -sS -b cookies.txt -X POST 'https://nas.example.com/webapi/auth.cgi' \
  -H 'X-SYNO-TOKEN: <synotoken>' \
  --data-urlencode 'api=SYNO.API.Auth' \
  --data-urlencode 'method=logout' \
  --data-urlencode 'version=1' \
  --data-urlencode 'session=Chat'
```

### Response

```json
{ "success": true }
```

> **Source:** `WebApiService.java:310` `logout(@Path, @Body Auth)`.
