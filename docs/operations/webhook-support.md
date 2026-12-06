# Webhook delivery issues

Use this when a client reports "we are not receiving notifications" or "we received the same event twice".

## Quick facts

| Item | Value |
|---|---|
| Events | `TRANSACTION-INFO`, `3DS-AUTHENTICATION`, `KYC-RESULT` |
| Registrations | One URL per event per client account |
| Timeout | 30 s per attempt (test endpoint: 5 s) |
| Retries | 3, at about 90 s, 180 s and 300 s |
| Success | Client returns any 2xx |
| Signing | None. Clients authenticate requests with a secret in the URL. |
| Ordering | Not guaranteed; duplicates possible |

!!! warning "Webhook logs don't show delivery results to clients"
    Clients see only the payloads in `GET /api/webhook-logs`, not whether delivery succeeded. Check `client_response` in the `webhook_logs` table for the actual outcome before replying.

## Triage steps

1. **Is a webhook registered?** Ask the client to call `GET /api/webhooks`, or check the client's webhooks in the admin. The event they expect must be listed with the correct URL.
2. **Is the client account eligible?** Transaction and 3DS events are sent only to business client accounts, not to individual customer accounts.
3. **Did we try to send it?** Ask the client to call `GET /api/webhook-logs` (optionally with `cards_id`). Internally, the `webhook_logs` table records every attempt with `client_url` and `client_response` ("Attempt N succeeded/failed: …").
4. **Did their endpoint accept it?**
    - `cURL error 28` / timeout → their endpoint is slower than 30 s. They should return 200 first and process later.
    - `4xx` → their endpoint rejected it (wrong path, auth, firewall, body parsing).
    - `5xx` → their server errored.
    - Connection refused / DNS → URL wrong or endpoint not public.
5. **Ask them to run a test:** `POST /api/webhooks/test` with their URL. `data.status = failed` plus `response_status` tells you what their server returned.
6. **After all retries fail** the event is not re-sent automatically. The client can recover it from `GET /api/webhook-logs` or by re-reading `GET /api/transactions`.

!!! danger "There is no manual redelivery"
    Operations cannot re-send a failed webhook. Don't promise a client that missed events will be delivered again — point them to the logs and API instead.

## Common client questions

**"We got the same transaction twice."**
Expected: retries, and the authorization and settlement are separate events. Tell them to upsert by `id` and use `type`/`transaction_type` to tell stages apart.

**"Settlement arrived before the authorization."**
Ordering is not guaranteed. Link by `auth_txn_id` → `transaction_id`.

**"How do we verify the request came from Digitas?"**
Requests are not signed. Recommend an HTTPS URL with a long random secret in the path, and checking important events against the API before acting.

**"Which event is this?"**
`TRANSACTION-INFO` and `3DS-AUTHENTICATION` bodies do not name the event. Recommend a separate URL per event.
