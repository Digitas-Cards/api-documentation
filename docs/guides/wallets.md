# Wallets and balances

Wallets hold your funds per currency and per service. Cards are funded from the wallet they were issued on, and unloads return funds to that same wallet.

!!! info "Wallet top-ups are not available through the API"
    You fund wallets by bank transfer to Digitas. Top-ups appear as `TOPUP` transactions once Digitas has credited them, which is not instant — allow for bank processing time when planning card issuance.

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

!!! warning "Use available balance, not `balance`"
    Card issuance and loads are checked against `balance − holding_balance`. Showing `balance` alone can make users think they have more to spend than they do.

!!! note "Several wallets can share a currency"
    You can hold more than one wallet in the same currency when you have several services. Always pick a wallet by both `currency_code` and `api_providers_id`, never by currency alone.

## Fees

Your fee schedule is set in your agreement with Digitas. Each fee below applies only if it is in your agreement; rates are not returned by the API.

| Fee | Type | When it is charged | Charged to |
|---|---|---|---|
| Card issuance fee | Flat | When a card is created | Wallet |
| Transaction fee | Flat | Each approved card authorization | Wallet |
| Decline fee | Flat | Each declined card authorization | Wallet |
| FX fee | Percentage | Card transactions in a currency different from the card currency | Wallet |
| Settlement fee | Percentage, set per card product | Card transactions on products that carry it | Wallet |
| Monthly account fee | Flat | Periodically, per wallet | Wallet |
| Monthly card fee | Flat, per active card | Periodically | Wallet |
| Top-up fee | Percentage | When a wallet top-up is credited | Deducted from the top-up |

Fees appear in transactions as `fee` and in the `fee_details` breakdown (`TRANSACTION_FEE`, `FOREX_FEE`, `SETTLEMENT_FEE`, `DECLINE_FEE`), and periodic fees as separate fee transactions.

!!! warning "Card spending fees come out of the wallet, not the card"
    When a card is used, the purchase amount is taken from the **card** balance, but transaction, FX, settlement and decline fees are taken from the **wallet** the card was issued from. A wallet at zero does not stop card spending, but it leaves fees unpaid.

!!! danger "Unpaid fees are recovered from your next top-up"
    If your wallet cannot cover a fee when it is due, the fee is recorded as unpaid (`pending_amount` on the transaction) and recovered from your wallet later, typically when it is next topped up. A top-up can therefore credit less than you expect. Keep a buffer in each wallet to cover fees.

!!! warning "Declined attempts cost money"
    Decline fees are charged per declined authorization. Repeated attempts on an empty or frozen card — for example a merchant retrying a subscription — each incur a fee. Keep cards funded, or close cards that are no longer used.

## Master balance

`GET /api/master-balance` returns the same wallets, but `balance` is the wallet balance **plus the balances of every card issued from it**. Use it for a "total funds" figure.

```json
{ "statusCode": 200, "message": "List of wallets with aggregated balance",
  "data": [ { "id": "0197…", "currency_code": "USD", "balance": 18740.55 } ] }
```

### Wallets vs master balance

| Endpoint | `balance` means | Use it for |
|---|---|---|
| `GET /api/wallets` | Money still in the wallet, not yet loaded onto any card | "Available to distribute": can I load or issue cards? |
| `GET /api/master-balance` | Wallet balance **plus** every card linked to that wallet | Your total funds with Digitas in that currency |

Example in USD: the wallet holds 10,000 and three cards hold 1,500 + 800 + 200.

- `/api/wallets` returns **10,000**.
- `/api/master-balance` returns **12,500**.
- Loading 500 onto a card lowers `/api/wallets` by 500 and leaves master balance unchanged: the money only moved inside your account.
- Card spending lowers both.

!!! warning "Do not add the two figures"
    Master balance already contains the wallet balance. Adding `/api/wallets` to it counts the wallet twice.

!!! tip "Alert on the wallet balance"
    Watch `/api/wallets` and alert your team when it falls below a threshold, so you can arrange a top-up before card loads start failing with `402`.

!!! note
    Master balance includes cards of every status, including frozen and deactivated cards that still hold a balance.
