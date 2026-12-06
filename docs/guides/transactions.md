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

Results are newest first. **At most 500 records (10 pages × 50) are reachable per filter set** — to go further back, narrow the date range and page again. Without dates, all history is searched.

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

Use `meta.has_more_pages` to decide whether to show "Load more". There is no total count.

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

`fee_details` is a JSON-encoded **string** — decode it. Fee types include `TRANSACTION_FEE`, `FOREX_FEE`, `SETTLEMENT_FEE` and `DECLINE_FEE`.

!!! tip "No double counting"
    Once a purchase settles, its authorization row is hidden from this endpoint, so each purchase appears once. Pending and declined authorizations without a settlement are still listed.

## Errors

| Status | Message |
|---|---|
| 422 | `The page field must not be greater than 10.` |
| 422 | `The end date field must be a date after or equal to start date.` |
| 422 | `The start date field must match the format Y-m-d H:i:s.` |
| 422 | `The selected cards id is invalid.` |
| 417 | `An internal error occurred. Please try again later.` |
