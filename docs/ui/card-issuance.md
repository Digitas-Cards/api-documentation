# Card issuance flow

**Who uses it:** a finance/admin user creating cards for teams, or an end user requesting their own card.

## Screen

```
┌─────────────────────────────── New card ───────────────────────────────┐
│ Card name           [ Marketing – Google Ads                 ]         │
│ Card product        [ Online ads & SaaS (USD)          ▼ ]             │
│                     ⓘ Requires a verified cardholder                    │
│ Cardholder          [ Jane Doe · Verified · 1 of 3 cards  ▼ ]           │
│ Opening balance     [   500.00 ] USD    Available: 12,500.00 USD        │
│ Card email          [ ads@yourcompany.com                   ]           │
│ Expiry              [ Dec 2028 ▼ ]                                      │
│                                                                         │
│ Summary: 500.00 card balance + 5.00 issuance fee = 505.00 USD           │
│                                         [ Cancel ]  [ Create card ]     │
└─────────────────────────────────────────────────────────────────────────┘
```

## How to populate it

| Control | Source |
|---|---|
| Card product | `GET /api/card-bins` joined with `GET /api/services` and `GET /api/wallets`. Show `recommended_usage`; group by currency. |
| "Requires a verified cardholder" | `requires_kyc` |
| Cardholder picker | Only when `requires_kyc`. List profiles from `GET /api/kyc/profiles` where `status = 1` and `active_cards_count < card_limit`. Disable full ones with a tooltip. Offer **Verify a new cardholder** → [KYC onboarding](kyc-onboarding.md). |
| Available | Wallet `balance − holding_balance` for the product's service + currency |
| Fee line | Your issuance fee from your Digitas agreement (configure it in your app) |
| Expiry | Hide for prepaid products. Otherwise allow 1 month – 4 years; default 12 months. |

!!! warning "Capabilities and fees come from your configuration"
    The API does not return product capabilities, your issuance fee or your remaining card allowance. Store them in your own configuration (agreed with Digitas) so the form can show the right fields and the full cost before submit.

## Client-side validation

- Amount > 0 and amount + fee ≤ available.
- Card email is a valid address.
- Disable **Create card** after the first click and show a progress state — issuing can take 10+ seconds.

## After submit

| Result | UI |
|---|---|
| `200` | Success toast, navigate to the [card management screen](card-management.md) for the new `id` |
| `403 Card limit reached…` | Explain the limit; link to support |
| `403 Insufficient funds!` / `402` | Show available balance and how to top up the wallet |
| `422` KYC messages | Return focus to the cardholder picker |
| `5xx` / timeout | "We're checking whether the card was created…" — your backend re-reads `GET /api/customer-cards` before allowing a retry |

## Bulk issuance (admin)

Upload a CSV (name, amount, product, cardholder) → your backend queues one `POST /api/cards` per row sequentially → show per-row status.

!!! warning "Run bulk issuance one card at a time"
    Never send rows in parallel against the same KYC profile or wallet. Check the total (amounts + fees) against available balance and your remaining card allowance **before** starting, and make the job resumable: a failure halfway should not re-issue cards that already succeeded.
