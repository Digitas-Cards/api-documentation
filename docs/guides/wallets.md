# Wallets and balances

Wallets hold your funds per currency and per service. Cards are funded from the wallet they were issued on, and unloads return funds to that same wallet.

You top up wallets by bank transfer to Digitas; top-ups appear as `TOPUP` transactions.

## List wallets

`GET /api/wallets`

```json
{
  "statusCode": 200,
  "message": "List of wallets",
  "data": [
    {
      "id": "0197…",
      "wallet_no": "…",
      "currency_code": "USD",
      "balance": 12500.00,
      "holding_balance": 0,
      "api_providers_id": "0196…",
      "created_at": "2026-01-10T09:00:00.000000Z",
      "updated_at": "2026-12-01T10:02:11.000000Z"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `balance` | Wallet balance |
| `holding_balance` | Amount reserved and not spendable |
| `balance − holding_balance` | **Available** to issue or load cards |
| `api_providers_id` | The service (`services_id`) this wallet belongs to |

An account with no wallets returns `200` with an empty array.

## Master balance

`GET /api/master-balance` returns the same wallets, but `balance` is the wallet balance **plus the balances of every card issued from it**. Use it for a "total funds" figure.

```json
{ "statusCode": 200, "message": "List of wallets with aggregated balance",
  "data": [ { "id": "0197…", "currency_code": "USD", "balance": 18740.55 } ] }
```

!!! note
    Master balance includes cards of every status, including frozen and deactivated cards that still hold a balance.
