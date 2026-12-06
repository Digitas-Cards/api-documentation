# Webhooks

Webhooks let Digitas push events to your server as they happen, so you do not have to poll for card activity, 3-D Secure codes or KYC decisions.

## Event types

| Event | Fires when | Typical use |
|---|---|---|
| `TRANSACTION-INFO` | A card authorization is approved, declined or reversed, and when a transaction settles or is refunded | Live activity feed, push notifications, balance refresh |
| `3DS-AUTHENTICATION` | A merchant requests 3-D Secure verification on a card that uses one-time codes | Show the verification code to the cardholder in your app |
| `KYC-RESULT` | A cardholder KYC profile changes status (approved, rejected, pending review…) | Unlock card issuance, ask the cardholder to resubmit |

You register **one URL per event type**. Registering the same event again replaces its URL.

!!! tip "Tell events apart with the `X-Digitas-Event` header"
    `TRANSACTION-INFO` and `3DS-AUTHENTICATION` bodies do not include an event name. Every delivery carries the event in the `X-Digitas-Event` header, so one endpoint can receive all three events.

## Securing your endpoint

Every webhook is an HTTPS `POST` with a JSON body, **signed** with a secret that belongs to that webhook registration. Verify the signature on every request and reject anything that fails.

### Delivery headers

| Header | Value |
|---|---|
| `X-Digitas-Event` | `TRANSACTION-INFO`, `3DS-AUTHENTICATION` or `KYC-RESULT` |
| `X-Digitas-Webhook-Id` | Unique ID for this delivery attempt |
| `X-Digitas-Timestamp` | Unix time (seconds) when the attempt was signed |
| `X-Digitas-Signature` | `v1=` followed by the hex HMAC-SHA256 of `{timestamp}.{raw body}`, keyed with your signing secret |

### Verify a signature

1. Read the **raw request body** exactly as received. Do not parse and re-serialize the JSON first: any change to spacing or escaping breaks the signature.
2. Build the signed string: the `X-Digitas-Timestamp` value, a dot, then the raw body.
3. Compute HMAC-SHA256 of that string with your signing secret, as lowercase hex, and prefix `v1=`.
4. Compare it with `X-Digitas-Signature` using a constant-time comparison.
5. Reject the request if the timestamp is more than 5 minutes away from your clock.

=== "Node.js"

    ```js
    import crypto from 'node:crypto';

    // rawBody must be the unparsed body, e.g. express.raw({ type: 'application/json' })
    function isValidDigitasWebhook(rawBody, headers, secret) {
      const timestamp = headers['x-digitas-timestamp'];
      const signature = headers['x-digitas-signature'] || '';
      if (!timestamp || Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;

      const expected = 'v1=' + crypto
        .createHmac('sha256', secret)
        .update(`${timestamp}.${rawBody}`)
        .digest('hex');

      return signature.length === expected.length
        && crypto.timingSafeEqual(Buffer.from(signature), Buffer.from(expected));
    }
    ```

=== "PHP"

    ```php
    function isValidDigitasWebhook(string $rawBody, string $timestamp, string $signature, string $secret): bool
    {
        if (abs(time() - (int) $timestamp) > 300) {
            return false;
        }

        $expected = 'v1='.hash_hmac('sha256', $timestamp.'.'.$rawBody, $secret);

        return hash_equals($expected, $signature);
    }

    // $rawBody = file_get_contents('php://input');
    ```

=== "Python"

    ```python
    import hashlib, hmac, time

    def is_valid_digitas_webhook(raw_body: bytes, timestamp: str, signature: str, secret: str) -> bool:
        if abs(time.time() - int(timestamp)) > 300:
            return False
        signed = timestamp.encode() + b"." + raw_body
        expected = "v1=" + hmac.new(secret.encode(), signed, hashlib.sha256).hexdigest()
        return hmac.compare_digest(expected, signature)
    ```

!!! note "Retries are signed again"
    Each retry gets a new `X-Digitas-Webhook-Id`, a new timestamp and a new signature, while the body stays the same. Use the body's IDs, not the delivery ID, to de-duplicate.

!!! warning "Keep the signing secret on your server"
    Store it like a password, in a secrets manager. If it leaks, [rotate it](#rotate-the-signing-secret).

Also:

- [x] Before taking an irreversible action (for example releasing goods), you can still confirm the event through the API: `GET /api/transactions` or `GET /api/kyc/profiles/{id}`.
- [x] Treat `3DS-AUTHENTICATION` payloads as secrets: they contain a one-time code. Do not log them in plain text, and only show them to the authenticated cardholder.

## Register a webhook

`POST /api/webhooks`

| Field | Type | Required | Notes |
|---|---|---|---|
| `url` | string (URL) | yes | Your endpoint. Must start with `https://`; max 255 characters. |
| `event` | string | yes | `TRANSACTION-INFO`, `3DS-AUTHENTICATION` or `KYC-RESULT` |
| `rotate_secret` | boolean | no | `true` replaces the signing secret of an existing registration |

```bash
curl -X POST "$BASE_URL/api/webhooks" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/webhooks/digitas","event":"TRANSACTION-INFO"}'
```

Response `200`:

```json
{
  "message": "Webhook registered",
  "data": {
    "id": "0b6f1c1e-…",
    "url": "https://example.com/webhooks/digitas",
    "event": "TRANSACTION-INFO",
    "signing_secret": "whsec_…",
    "created_at": "2026-12-01T10:00:00.000000Z",
    "updated_at": "2026-12-01T10:00:00.000000Z"
  }
}
```

!!! note "Different response shape"
    This response does not include `statusCode`. Rely on the HTTP status.

!!! warning "Save `signing_secret`"
    The signing secret is returned only by this endpoint, never by `GET /api/webhooks`. Store it in your secrets manager. Each event registration has its own secret.

!!! note "Getting the secret again"
    Calling `POST /api/webhooks` again for the same event, without `rotate_secret`, returns the **same** secret. Use this to read the secret of a webhook registered before signing was introduced.

A URL that is not `https://` is rejected with `422` and `The url field must be a valid https URL.`

### Rotate the signing secret

Send `POST /api/webhooks` for the same event with `"rotate_secret": true`. The response contains the new secret.

!!! danger "Rotation takes effect immediately"
    The old secret stops being used at once, and there is no overlap period. Deploy the new secret to your receiver straight away; until then, deliveries will fail your verification. If you rotate, briefly accept either secret on your side while you deploy.

!!! warning "One URL per event"
    Registering an event that is already registered **replaces** its URL straight away. If you run several environments or systems, they cannot each register their own URL for the same event on the same Digitas account — fan the events out from one receiver instead.

## List and delete webhooks

`GET /api/webhooks` returns your registrations:

```json
{
  "statusCode": 200,
  "message": "List of services",
  "data": [
    { "id": "0b6f1c1e-…", "url": "https://example.com/webhooks/digitas", "event": "TRANSACTION-INFO" }
  ]
}
```

The list never includes the signing secret.

`DELETE /api/webhooks/{id}` removes one. It returns `200 "Webhook deleted successfully"`, or `404 "Webhook not found"` if the ID is not yours.

!!! warning "Deleting or changing a webhook affects pending retries"
    Retries are sent to the URL registered **at the time of the retry**. Deleting a webhook drops any deliveries still waiting to be retried, and changing the URL sends them to the new URL.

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
!!! warning "Test payloads differ from live ones"
    Test events are fixed samples. For example, the `TRANSACTION-INFO` sample includes `including_fee` and uses `type: SALE`, which live events never do, and the 3DS sample has no `cards_id`. Build your parser against the [live payloads](#payloads) below and use the test only to check connectivity.

!!! note "Tests are not logged or retried"
    Test sends are one-off: they are not retried and do not appear in [delivery logs](#delivery-logs).

## Delivery behaviour

| Aspect | Behaviour |
|---|---|
| Method / body | `POST`, `Content-Type: application/json` |
| Timeout | 30 seconds per attempt |
| Success | Any `2xx` response |
| Retries | 3 retries after the first attempt, about 90 s, 180 s and 300 s apart |
| Ordering | **Not guaranteed.** A settlement can arrive before its authorization. |
| Guarantee | At-least-once. The same payload can arrive more than once. |

!!! danger "Failed events are not re-sent after the last retry"
    After the 4th failed attempt (about 10 minutes), the event is dropped and there is no redelivery endpoint. Recover missed events from [delivery logs](#delivery-logs) or by re-reading `GET /api/transactions` and `GET /api/kyc/profiles`. Monitor your receiver's availability.

!!! warning "Respond within 30 seconds"
    Slow receivers cause timeouts, which count as failures and trigger duplicate deliveries. Acknowledge first, process later.

**Recommended receiver pattern:** verify the signature, store the raw body, return `200` immediately, then process it asynchronously. Make the processing idempotent:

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
  "pending_amount": 0,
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
| `card_available_balance`, `card_current_balance` | Card balances reported by the card issuer after the event. Only present on some card programs. |
| `pending_amount` | Fees for this transaction that could **not** be collected because your wallet balance was too low. `0` or `null` when fees were paid. See [Fees](wallets.md#fees). |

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

!!! note "Reversals return money to the card, not the wallet"
    A reversed authorization releases the held amount back to the **card's** available balance. It is not credited to your wallet. Unload the card if you want the funds back in the wallet.

!!! warning "Card balances in webhooks can be slightly stale"
    `card_available_balance` and `card_current_balance` are read from the card issuer when the event is processed. If the issuer is briefly unavailable, the event is still delivered with the last known balance and the card is refreshed shortly afterwards. For an exact figure, read the card again rather than relying on the webhook snapshot.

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

Show `verification_code` to the cardholder (for example as a push notification) so they can complete checkout.

!!! warning "Codes are time-sensitive and only sent for some products"
    The code expires quickly, and a delivery delayed by retries may arrive too late — respond to the webhook fast and push it immediately. 3-D Secure codes are only sent by webhook for prepaid products.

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

!!! note "`status_label` is a code"
    Values such as `PendingReview` are identifiers, not display text. Map `status` to your own wording.

!!! note "Sent for every profile change"
    You can receive several `KYC-RESULT` events for one profile (for example Pending review, then Approved). Because delivery order is not guaranteed, confirm the current state with `GET /api/kyc/profiles/{id}` before acting on a status change.

## Delivery logs

`GET /api/webhook-logs` returns the payloads that were sent to your endpoints, newest first. Use it to replay events you missed.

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

!!! warning "Logs contain payloads only"
    Entries show the payload sent, not whether delivery succeeded, the attempt number or your server's response. A retried payload appears once per attempt, so de-duplicate as described above. Contact Digitas support for delivery outcomes.

!!! note "Filtering"
    `cards_id` filtering works for card events only. Dates use the time the event was sent, in UTC.
