# Transactions

`GET /api/transactions` lists every balance movement on your account: purchases, refunds, card loads and unloads, wallet top-ups and fees.

## Query parameters

| Parameter | Rules |
|---|---|
| `cards_id` | One card |
| `type` | `TOPUP`, `ACCOUNT_TRANSFER`, `TRANSACTION_INFO`, `SETTLEMENT_INFO`, `CARD_FEE` |
| `operation_type` | `CREDIT`, `DEBIT`, `ACCOUNT_TRANSFER` |
| `currency_code` | 3 letters |
| `start_date`, `end_date` | `Y-m-d H:i:s` in UTC; `end_date` ≥ `start_date` |
| `per_page` | 1–50 (default 50) |
| `page` | 1–10 |

Results are newest first.

!!! warning "At most 500 records per query"
    Only 10 pages of 50 can be read for one set of filters; `page=11` returns `422`. To read further back, split the period into smaller date ranges (for example one week or month at a time) and page through each.

!!! tip "Always send a date range"
    Without `start_date`, all history is searched. Sending a range keeps responses fast and lets you reach older records within the 500-row limit.

```bash
curl "$BASE_URL/api/transactions?cards_id=5c0e2b8a-…&start_date=2026-11-01%2000:00:00&end_date=2026-11-30%2023:59:59&page=1" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
```

## Response

```json
{
  "statusCode": 200,
  "message": "List of all transactions",
  "data": [ {
    "id": "9a1d7f62-…",
    "transaction_id": "TXN-48213345",
    "authorization_id": "…",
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
    "mcc": 5734,
    "description": "ACME SOFTWARE DUBLIN",
    "type": "SETTLEMENT_INFO",
    "transaction_type": "Expense",
    "operation_type": "DEBIT",
    "status": "COMPLETED",
    "decline_reason": null,
    "pending_amount": null,
    "card_available_balance": 474.30,
    "card_current_balance": 474.30,
    "created_at": "2026-12-02T03:10:00.000000Z",
    "updated_at": "2026-12-02T03:10:00.000000Z"
  } ],
  "meta": { "current_page": 1, "per_page": 50, "has_more_pages": false, "max_per_page": 50, "max_accessible_records": 500 }
}
```

Use `meta.has_more_pages` to decide whether to show "Load more".

!!! note "No total count"
    The response does not include the total number of transactions or pages. Do not design UIs with "page 3 of 12" or a total row count.

!!! note "New rows shift pages"
    New transactions appear at the top while you page, which can push an item from page 1 onto page 2. De-duplicate by `id` when combining pages.

## Reading a transaction

| `type` | Meaning |
|---|---|
| `TOPUP` | Wallet funded by Digitas |
| `TRANSACTION_INFO` | Card authorization (pending purchase, decline or reversal) |
| `SETTLEMENT_INFO` | Settled purchase (`Expense`) or refund (`Refund`) |
| `CARD_FEE` | Card fee |
| `ACCOUNT_TRANSFER` | Transfer between accounts |

Common `transaction_type` values: `CARD LOAD`, `CARD UNLOAD`, `ACCOUNT_TOPUP`, `Authorization`, `Reversal`, `Expense`, `Refund`, `MONTHLY_FEE`.

Common `status` values: `APPROVED`, `DECLINED`, `PENDING`, `COMPLETED`, `REVERSED`, `FAILED`.

!!! warning "`fee_details` is a string"
    `fee_details` is JSON encoded inside a string (or `null`) — decode it before use. Fee types include `TRANSACTION_FEE`, `FOREX_FEE`, `SETTLEMENT_FEE` and `DECLINE_FEE`.

!!! note "Value lists are not exhaustive"
    `transaction_type` and `status` can contain values passed through from card networks that are not listed here. Show unknown values as-is rather than failing.

!!! note "Optional fields"
    `mcc`, `pending_amount` and the card balance fields are filled only for card transactions on some products. Expect `null`.

!!! warning "`pending_amount` means unpaid fees"
    `pending_amount` is **not** the amount of a pending purchase. It is the part of this transaction's fees that could not be collected because your wallet balance was too low at the time. Unpaid fees are recovered from your wallet later, typically when it is next topped up. See [Fees](wallets.md#fees).

!!! tip "No double counting"
    Once a purchase settles, its authorization row is hidden from this endpoint, so each purchase appears once. Pending and declined authorizations without a settlement are still listed.

!!! warning "Rows can disappear between calls"
    Because settled authorizations are hidden, a "pending" row you saw earlier can vanish and be replaced by a settlement row with a different `id`. Link them with `authorization_id` rather than expecting the original row to change status.

## Spend analytics

You can build spend breakdowns (by category, merchant, country or cardholder) from this endpoint. The API returns the merchant category code (`mcc`), not a category name, so you map MCCs to categories that fit your product.

**Fetch completed spend** for one currency and period (add `cards_id` for one cardholder):

```
GET /api/transactions?type=SETTLEMENT_INFO&currency_code=EUR
    &start_date=2026-11-01 00:00:00&end_date=2026-11-30 23:59:59&page=1
```

**Starter MCC mapping:**

| Category | MCCs |
|---|---|
| Groceries | 5411, 5422, 5441, 5451, 5499 |
| Restaurants | 5812, 5813, 5814 |
| Transport and fuel | 4111, 4121, 4131, 4789, 5541, 5542 |
| Travel and hotels | 3000–3350, 3501–3999, 4511, 4722, 7011 |
| Shopping | 5311, 5651, 5691, 5732, 5942, 5999 |
| Digital and subscriptions | 4899, 5815–5818, 7372 |
| Utilities and telecom | 4812, 4814, 4900 |
| Health | 5912, 8011, 8062, 8099 |
| Other | Anything else, or `mcc` is `null` |

**Aggregate on your backend:**

```js
function spendByCategory(transactions, categoryForMcc) {
  const totals = {};
  for (const t of transactions) {
    if (t.status === 'DECLINED' || t.transaction_type === 'Refund') continue;
    const category = categoryForMcc(t.mcc);
    totals[category] = (totals[category] || 0) + Math.abs(Number(t.amount));
  }
  return totals; // { Groceries: 412.5, Restaurants: 96.2, ... }
}
```

!!! warning "Do not rely on the sign of amounts"
    Depending on the card product, a purchase can be stored as a positive or a negative number. Use `operation_type` and `transaction_type` (`Expense`, `Refund`) for the direction, and the absolute value for the size. Subtract refunds from the category if you want net spend.

!!! tip "Keep one currency per chart"
    Totals across currencies are meaningless. Filter by `currency_code`, or convert on your side before adding.

!!! tip "Use webhooks for live dashboards"
    Each query returns at most 500 rows. For live charts, store every `TRANSACTION-INFO` webhook in your own database and run analytics there. Use this endpoint for a daily reconciliation and for backfills, in small date windows.

Other views from the same data: top merchants (`merchant_name`), spend by country (`merchant_country`), spend per cardholder (`cards_id`), foreign-currency spend and FX fees (`transaction_currency` differs from `currency_code`), declines by reason (`status = DECLINED`, `decline_reason`), and fees paid (`fee`).

## Errors

| Status | Message |
|---|---|
| 422 | `The page field must not be greater than 10.` |
| 422 | `The end date field must be a date after or equal to start date.` |
| 422 | `The start date field must match the format Y-m-d H:i:s.` |
| 422 | `The selected cards id is invalid.` |
| 417 | `An internal error occurred. Please try again later.` |
