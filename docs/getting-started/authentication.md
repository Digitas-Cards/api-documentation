# Authentication

The API uses short-lived JSON Web Tokens (JWT). You log in with your business account email and password, then send the token as a Bearer token.

!!! warning "Server-side only"
    Call the API from your backend. Never put credentials or tokens in a browser or mobile app. See [Architecture and security](../ui/architecture.md).

## Log in

`POST /api/login` — rate limited to **5 requests per minute**.

| Field | Type | Required |
|---|---|---|
| `email` | string (email) | yes |
| `password` | string | yes |

```bash
curl -X POST "$BASE_URL/api/login" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"email":"api@yourcompany.com","password":"••••••••"}'
```

Response `200`:

```json
{
  "statusCode": 200,
  "message": "Successfully Login",
  "data": {
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOi…",
    "token_type": "bearer",
    "expires_in": 3600,
    "id": "0196…",
    "name": "Jane Admin",
    "email": "api@yourcompany.com",
    "business_name": "Your Company Ltd",
    "balances": [
      { "id": "…", "wallet_no": "…", "currency_code": "USD", "balance": 12500.00 }
    ]
  }
}
```

`expires_in` is in seconds (60 minutes by default).

!!! warning "Login is rate-limited to 5 per minute"
    Logging in on every request will quickly lock your integration out with `429 Too Many Attempts.` Log in once, cache the token on your server and share it across workers.

!!! note "`balances` is a snapshot"
    The wallet list returned at login reflects balances at that moment. Call `GET /api/wallets` when you need current figures.

### Login errors

| Status | Message | Meaning |
|---|---|---|
| 400 | `Validation Error` | Missing or malformed email/password (`data` lists the fields) |
| 401 | `Provided Credentials are Wrong` | Wrong credentials, or the user is not an API-enabled business account |
| 403 | `Please wait while we process your details and activate your account.` | Account registration not yet approved |
| 403 | `Your account is inactive. Please contact support.` | Account deactivated |
| 403 | `Your account is not active yet. Please contact support.` | Account not yet activated |
| 429 | `Too Many Attempts.` | More than 5 logins in a minute |

!!! note "Login validation errors use status 400"
    Unlike other endpoints, which return `422` for invalid input, login returns `400 Validation Error` with the field errors in `data`.

!!! info "Wrong role looks like a wrong password"
    For security, a valid login for a user who is not enabled for API access returns the same `401 Provided Credentials are Wrong` as a bad password. If your credentials are correct and you still get this, ask Digitas to check that the user is set up as a business API user.

!!! info "API logins use email and password only"
    The web dashboard requires two-factor authentication, but API logins do not. Treat the API user's password like a production secret: store it in a secrets manager, never in code or chat, and use a dedicated API user rather than a person's dashboard login.

## Call the API

```bash
curl "$BASE_URL/api/wallets" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json"
```

!!! warning "Always send `Accept: application/json`"
    Without it, some validation errors are returned as a redirect instead of a JSON `422`.

## Refresh a token

`POST /api/refresh` — send the current (or recently expired) token as the Bearer token. Rate limited to 30 per minute. Tokens can be refreshed for up to **14 days** after they were first issued; after that, log in again.

```json
{
  "statusCode": 200,
  "message": "Token refreshed successfully.",
  "data": { "token": "eyJ0eXAi…", "token_type": "bearer", "expires_in": 3600 }
}
```

Use the new token from then on; the old one stops working.

!!! warning "Refresh once, then switch"
    The first refresh invalidates the old token, so other workers that try to refresh with the same old token get a `401`. Refresh from a single place (for example a scheduled job or a lock) and share the new token.

!!! note "Refresh window"
    A token can be refreshed within 14 days of when it was **first issued**, not 14 days from the last refresh. After that, log in again.

## 401 responses

| Message | What to do |
|---|---|
| `Token has expired.` | Refresh, or log in again |
| `Token is invalid.` / `Token is missing or malformed.` | Check the `Authorization: Bearer …` header |
| `Token is no longer valid.` | Your credentials or 2FA were reset. Log in again with the current password. |
| `Unauthenticated.` | No token sent |
| `Unable to refresh token.` | Log in again |

!!! danger "Security resets revoke every token"
    When Digitas resets your API user's password or two-factor authentication — for example after a suspected compromise — **all existing tokens stop working immediately** with `401 Token is no longer valid.`, and refreshing them also fails. Your integration must log in again with the new password. Make sure your on-call team knows how to update the stored credentials.

**Recommended token logic:** cache one token for your whole backend, refresh it a few minutes before `expires_in` elapses, and on any `401` log in once and retry the request once.
