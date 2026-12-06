# Real-time updates

**Goal:** card activity, 3-D Secure codes and KYC decisions appear in your app within seconds, without the app polling Digitas.

## Pattern

```mermaid
flowchart LR
    D[Digitas] -- webhook POST --> R[Your webhook receiver]
    R --> Q[(Your queue / DB)]
    Q --> P[Push service<br/>FCM / APNs / WebSocket]
    P --> A[Your web or mobile app]
    A -- REST --> B[Your backend]
    B -- "API (reconcile)" --> D
```

1. Your backend receives the [webhook](../guides/webhooks.md), stores it and returns `200` straight away.
2. A worker maps `cards_id` to **your** user and pushes a notification or a WebSocket message.
3. The app updates its screen from your backend, never directly from the webhook.

## Recipes

### Purchase notification

On `TRANSACTION-INFO` with `type = TRANSACTION_INFO` and `status = APPROVED`:

> **ACME SOFTWARE** · €23.10
> Charged USD 25.70 to card •••• 4821

Use `transaction_amount`/`transaction_currency` for the merchant amount and `final_amount`/`currency_code` for what was charged. If `card_available_balance` is present, update the balance shown on the card tile immediately. Otherwise refresh balances from your backend.

### Declined purchase

On `status = DECLINED`, notify the cardholder and show `decline_reason` in the transaction detail. Common causes are insufficient card balance, a frozen card or merchant restrictions — offer a **Top up card** shortcut when the balance is low.

### Pending vs posted

Show authorizations as **Pending**. When a `SETTLEMENT_INFO` event arrives whose `auth_txn_id` matches a pending item's `transaction_id`, mark that item **Posted** (and update the amount if it changed). Drop pending items that receive a `Reversal`.

### 3-D Secure code

On `3DS-AUTHENTICATION`, send a high-priority push:

> Your verification code for **ACME STORE** (€120.00) is **482913**

Show the code only inside the authenticated app. Do not put it in SMS previews or analytics.

### KYC decision

On `KYC-RESULT`:

- `Approved` → enable the **Get card** button.
- `Rejected` → open the KYC form prefilled, with `reject_reasons` shown at the top.
- `RejectedFinal` → show a "contact support" state.

!!! warning "Webhooks can arrive out of order"
    A settlement can arrive before its authorization, and the same event can arrive twice. Make every handler idempotent and order-independent, as described in [Webhooks](../guides/webhooks.md#delivery-behaviour).

## Fallback polling

Webhooks are at-least-once but can be delayed by retries (up to about 10 minutes). When a user opens the card or transactions screen, refresh from `GET /api/transactions` through your backend so the screen is correct even if an event is late.
