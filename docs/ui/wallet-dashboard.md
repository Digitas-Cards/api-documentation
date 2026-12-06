# Wallet dashboard

**Who uses it:** finance admins monitoring funds.

```
┌──────────────────── Funds ────────────────────┐
│  USD wallet            EUR wallet             │
│  Available 12,500.00   Available 3,200.00     │
│  On cards   6,240.55   On cards     810.00    │
│  Total     18,740.55   Total      4,010.00    │
│  [ New card ] [ Top-up instructions ]         │
└───────────────────────────────────────────────┘
```

| Figure | Calculation |
|---|---|
| Available | `GET /api/wallets` → `balance − holding_balance` |
| Total | `GET /api/master-balance` → `balance` for the same wallet `id` |
| On cards | Total − wallet `balance` |

- Show one tile per wallet. If an account has two wallets in the same currency (different services), label them by service name from `GET /api/services` (match `api_providers_id`).
!!! warning "Card totals include closed and frozen cards"
    Master balance adds up card balances of every status, including deactivated cards that still hold money. Label it "Held on cards" rather than "Available to spend".

- **Top-up instructions:** wallets are funded by bank transfer to Digitas. Show the bank details from your agreement and the `wallet_no` as reference.
- **Low balance alert:** let admins set a threshold per wallet; check it when your backend refreshes balances (e.g. after each `TRANSACTION-INFO` webhook or every 15 minutes).
- Wallet activity: `GET /api/transactions?type=TOPUP` for top-ups, and `operation_type` filters for money in/out.
