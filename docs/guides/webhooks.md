# Webhooks

Webhooks let Digitas push events to your server as they happen, so you do not have to poll for card activity, 3-D Secure codes or KYC decisions.

## Event types

| Event | Fires when | Typical use |
|---|---|---|
| `TRANSACTION-INFO` | A card authorization is approved, declined or reversed, and when a transaction settles or is refunded | Live activity feed, push notifications, balance refresh |
| `3DS-AUTHENTICATION` | A merchant requests 3-D Secure verification on a card that uses one-time codes | Show the verification code to the cardholder in your app |
| `KYC-RESULT` | A cardholder KYC profile changes status (approved, rejected, pending review…) | Unlock card issuance, ask the cardholder to resubmit |

You register **one URL per event type**. Registering the same event again replaces its URL.

!!! tip "Tell events apart by URL"
    `TRANSACTION-INFO` and `3DS-AUTHENTICATION` payloads do not include an event name, so register a different path for each event, for example `/webhooks/digitas/transactions` and `/webhooks/digitas/3ds`.

## Securing your endpoint

Webhook requests are plain HTTPS `POST` requests with a JSON body. They are **not signed**, so protect your receiver as follows:

- [x] Use an `https://` URL. Never register a plain `http://` URL.
- [x] Include a long, random secret in the path or query string (for example `/webhooks/digitas/9f3c…`) and reject requests that do not match it.
- [x] Before taking an irreversible action (for example releasing goods), confirm the event by calling the API — `GET /api/transactions` or `GET /api/kyc/profiles/{id}`.
- [x] Treat `3DS-AUTHENTICATION` payloads as secrets: they contain a one-time code. Do not log them in plain text, and only show them to the authenticated cardholder.

## Register a webhook

`POST /api/webhooks`

| Field | Type | Required | Notes |
|---|---|---|---|
| `url` | string (URL) | yes | Your HTTPS endpoint |
| `event` | string | yes | `TRANSACTION-INFO`, `3DS-AUTHENTICATION` or `KYC-RESULT` |

```bash
curl -X POST "$BASE_URL/api/webhooks" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/webhooks/digitas/tx/9f3c1e7a","event":"TRANSACTION-INFO"}'
```

Response `200`:

```json
{
  "message": "Webhook registered",
  "data": {
    "id": "0b6f1c1e-…",
    "url": "https://example.com/webhooks/digitas/tx/9f3c1e7a",
    "event": "TRANSACTION-INFO",
    "created_at": "2026-12-01T10:00:00.000000Z",
    "updated_at": "2026-12-01T10:00:00.000000Z"
  }
}
```

!!! note
    This response does not include `statusCode`. Rely on the HTTP status.

## List and delete webhooks

`GET /api/webhooks` returns your registrations:

```json
{
  "statusCode": 200,
  "message": "List of services",
  "data": [
    { "id": "0b6f1c1e-…", "url": "https://example.com/webhooks/digitas/tx/9f3c1e7a", "event": "TRANSACTION-INFO" }
  ]
}
```

`DELETE /api/webhooks/{id}` removes one. It returns `200 "Webhook deleted successfully"`, or `404 "Webhook not found"` if the ID is not yours. Deliveries that are still waiting to be retried are dropped when you delete a webhook.

## Send a test event

`POST /api/webhooks/test` sends a sample payload to any URL straight away, so you can check your receiver before going live.

| Field | Type | Required |
|---|---|---|
| `request_url` | string (URL) | yes |
| `event` | string | yes — one of the three event types |

```json
{
  "statusCode": 200,
  "message": "Webhook sent successfully",
  "data": { "status": "ok", "response_status": 200, "response_body": "OK" }
}
```

- `data.status` is `ok` when your endpoint returned 2xx, otherwise `failed`. The API call itself still returns `200`.
- The test waits only **5 seconds** for your endpoint. If it cannot connect at all, you get `417 "An internal error occurred. Please try again later."`
- Test payloads are samples and differ slightly from live payloads (see below). Build your parser against the live shapes.

## Delivery behaviour

| Aspect | Behaviour |
|---|---|
| Method / body | `POST`, `Content-Type: application/json` |
| Timeout | 30 seconds per attempt |
| Success | Any `2xx` response |
| Retries | 3 retries after the first attempt, about 90 s, 180 s and 300 s apart |
| Ordering | **Not guaranteed.** A settlement can arrive before its authorization. |
| Guarantee | At-least-once. The same payload can arrive more than once. |

**Recommended receiver pattern:** check the URL secret, store the raw body, return `200` immediately, then process it asynchronously. Make the processing idempotent:

- Transactions: upsert by `id`. If you already hold that `id`, keep the record with the newest `updated_at`.
- KYC: upsert by `kyc_submission_id`.
- 3DS: de-duplicate on `cards_id` + `verification_code`.

## Payloads

### TRANSACTION-INFO

```json
{
  "id": "9a1d7f62-…",
  "transaction_id": "TXN-48213345",
  "auth_txn_id": null,
  "cards_id": "5c0e2b8a-…",
  "amount": 25.40,
  "fee": 0.30,
  "final_amount": 25.70,
  "fee_details": "[{\"type\":\"TRANSACTION_FEE\",\"amount\":0.3}]",
  "currency_code": "USD",
  "transaction_amount": 23.10,
  "transaction_currency": "EUR",
  "merchant_name": "ACME SOFTWARE",
  "merchant_country": "IE",
  "mcc": "5734",
  "description": "ACME SOFTWARE DUBLIN",
  "type": "TRANSACTION_INFO",
  "transaction_type": "Authorization",
  "operation_type": "DEBIT",
  "status": "APPROVED",
  "decline_reason": null,
  "pending_amount": 25.70,
  "card_available_balance": 474.30,
  "card_current_balance": 500.00,
  "created_at": "2026-12-01T10:02:11.000000Z",
  "updated_at": "2026-12-01T10:02:11.000000Z"
}
```

| Field | Meaning |
|---|---|
| `id` | Digitas transaction ID. Use it as your primary key. |
| `transaction_id` | Network/processor reference |
| `auth_txn_id` | On settlements: the reference of the authorization being settled |
| `cards_id` | The card the transaction belongs to |
| `amount`, `fee`, `final_amount`, `currency_code` | Amount in the card/wallet currency, fee charged, and total |
| `transaction_amount`, `transaction_currency` | Original merchant amount and currency |
| `fee_details` | **JSON-encoded string** listing fee components. Decode it before use. |
| `type` | `TRANSACTION_INFO` (authorization stage) or `SETTLEMENT_INFO` (posted/cleared) |
| `transaction_type` | `Authorization`, `Reversal`, `Expense` (settled purchase) or `Refund` |
| `operation_type` | `DEBIT` or `CREDIT` |
| `status` | `APPROVED` or `DECLINED` for authorizations; `COMPLETED` for settlements |
| `decline_reason` | Text reason when declined, otherwise `null` |
| `card_available_balance`, `card_current_balance`, `pending_amount` | Card balances after the event. Only present on some card programs. |

!!! warning "Optional fields"
    `mcc`, `auth_txn_id`, `pending_amount` and the card balance fields are present only on some card programs and stages. Make your parser tolerate missing keys. Amounts may arrive as numbers or numeric strings.

#### Lifecycle of a card purchase

```mermaid
sequenceDiagram
    participant M as Merchant
    participant D as Digitas
    participant C as Your server
    M->>D: Authorization request
    D-->>C: TRANSACTION-INFO (type TRANSACTION_INFO, Authorization, APPROVED)
    Note over C: Show as "Pending"
    M->>D: Clearing (hours to days later)
    D-->>C: TRANSACTION-INFO (type SETTLEMENT_INFO, Expense, COMPLETED, auth_txn_id → authorization)
    Note over C: Mark as "Posted", replace pending row
```

A cancelled authorization arrives as `transaction_type: "Reversal"` with `operation_type: "CREDIT"`. A merchant refund arrives as a settlement with `transaction_type: "Refund"`.

### 3DS-AUTHENTICATION

```json
{
  "cards_id": "5c0e2b8a-…",
  "user_name": "Jane Doe",
  "verification_code": "482913",
  "merchant_name": "ACME STORE",
  "transaction_amount": 120.00,
  "transaction_currency": "EUR",
  "last4_digits": "4821"
}
```

Show `verification_code` to the cardholder (for example as a push notification) so they can complete checkout. Codes are short-lived.

### KYC-RESULT

```json
{
  "event": "KYC-RESULT",
  "kyc_submission_id": "e2a4…",
  "cardholder_id": "ch_7781…",
  "status": 1,
  "status_label": "Approved",
  "approved_at": "2026-12-01T11:00:00+00:00",
  "rejected_at": null,
  "reject_reasons": null
}
```

| `status` | `status_label` | What to do |
|---|---|---|
| 0 | `Submitted` | Wait |
| 1 | `Approved` | Profile can be used to issue cards |
| 2 | `Rejected` | Show `reject_reasons` and let the cardholder correct and resubmit |
| 3 | `PendingReview` | Manual review in progress — wait |
| 4 | `RejectedFinal` | Cannot be resubmitted. Contact Digitas support. |
| 5, 6 | `AccountOpening`, `AccountOpeningAlt` | Account being opened — wait |

`status_label` is a code, not display text. Map it to your own wording.

## Delivery logs

`GET /api/webhook-logs` returns the payloads that were sent to you, newest first. Use it to replay events you missed.

| Query parameter | Type | Notes |
|---|---|---|
| `cards_id` | string | Only payloads for this card |
| `start_date`, `end_date` | `Y-m-d H:i:s` | Filter by send time |
| `top` | integer 1–500 | Default 100 |

```json
{
  "statusCode": 200,
  "message": "Webhook log payloads retrieved successfully",
  "data": [ { "id": "9a1d7f62-…", "type": "TRANSACTION_INFO", "status": "APPROVED" } ]
}
```

Each delivery attempt is logged, so a payload that was retried appears once per attempt. De-duplicate as described above.
