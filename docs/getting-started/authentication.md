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

### Login errors

| Status | Message | Meaning |
|---|---|---|
| 400 | `Validation Error` | Missing or malformed email/password (`data` lists the fields) |
| 401 | `Provided Credentials are Wrong` | Wrong credentials, or the user is not an API-enabled business account |
| 403 | `Please wait while we process your details and activate your account.` | Account registration not yet approved |
| 403 | `Your account is inactive. Please contact support.` | Account deactivated |
| 403 | `Your account is not active yet. Please contact support.` | Account not yet activated |
| 429 | `Too Many Attempts.` | More than 5 logins in a minute |

## Call the API

```bash
curl "$BASE_URL/api/wallets" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json"
```

!!! important "Always send `Accept: application/json`"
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

## 401 responses

| Message | What to do |
|---|---|
| `Token has expired.` | Refresh, or log in again |
| `Token is invalid.` / `Token is missing or malformed.` | Check the `Authorization: Bearer …` header |
| `Token is no longer valid.` | Your credentials or 2FA were reset by Digitas. Log in again with the current password. |
| `Unauthenticated.` | No token sent |
| `Unable to refresh token.` | Log in again |

**Recommended token logic:** cache one token for your whole backend, refresh it a few minutes before `expires_in` elapses, and on any `401` log in once and retry the request once.
