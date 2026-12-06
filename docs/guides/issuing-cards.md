# Issuing cards

`POST /api/cards` creates a virtual card and funds it from your wallet in one step.

## Request

| Field | Required | Rules |
|---|---|---|
| `name` | yes | Card nickname shown in your dashboards (e.g. team or employee) |
| `amount` | yes | Opening balance, greater than 0, in the wallet currency |
| `services_id` | yes | A service enabled on your account (`GET /api/services`) |
| `currency_code` | yes | Wallet currency, e.g. `USD` |
| `bin` | depends | `product_code` from `GET /api/card-bins`. **Required for cardholder-verified and commercial products**; ignored for prepaid products. |
| `kyc_submission_id` | depends | Approved KYC profile ID. Required when the product has `requires_kyc: true`; must be omitted otherwise. |
| `card_email` | no | Email linked to the card (used for card notifications on some products). Defaults to your account email. |
| `expdate` | no | `YYYY-MM-DD`. Between 31 days and 4 years from today. Not supported on prepaid products. Defaults to about one year. |

```bash
curl -X POST "$BASE_URL/api/cards" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{
    "name": "Ads - Q1",
    "amount": 500,
    "services_id": "0196…",
    "currency_code": "USD",
    "bin": "E0000000",
    "kyc_submission_id": "e2a4…",
    "card_email": "ads@yourcompany.com",
    "expdate": "2028-12-31"
  }'
```

## Response

```json
{
  "statusCode": 200,
  "message": "Card created successfully",
  "data": {
    "id": "5c0e2b8a-…",
    "balance": 500,
    "name": "Ads - Q1",
    "currency": "USD",
    "status": "ACTIVATED",
    "card_no": 4821
  }
}
```

`card_no` is the last four digits. Store `id` — every other card call uses it. Card creation can take 10 seconds or more on some products; use a generous client timeout (60 s).

## What happens to your money

- The wallet is debited by **`amount` + your card issuance fee** (a flat fee in wallet currency, set in your agreement).
- The card starts with a balance of `amount`.
- One `CARD LOAD` transaction is recorded ("Card Creation and Fee Deduction").

## Rules checked, in order

1. **Account card limit** — all cards you have ever issued count, including deactivated cards.
2. **Wallet** for `currency_code` and `services_id` must exist.
3. **Available balance** (`balance − holding_balance`) must cover `amount`.
4. **Currency** — prepaid products issue EUR or GBP only.
5. **Product** — `bin` must be assigned to that wallet.
6. **KYC** — if the product requires KYC, the profile must be yours, approved, and below its active card limit.

## Errors

| Status | Message | Fix |
|---|---|---|
| 403 | `Card limit reached. Please upgrade your plan or delete existing cards.` | Ask Digitas to raise your card limit |
| 404 | `Wallet not found for the selected currency and service.` | Check `currency_code` / `services_id` against `GET /api/wallets` |
| 403 | `Insufficient funds!` | Top up the wallet or lower `amount` |
| 402 | `Insufficient Wallet Balance…` (several variants) | The amount plus the issuance fee exceeds the wallet balance |
| 403 | `Only EUR or GBP cards can be created by using this service.` | Use EUR/GBP or another service |
| 422 | `The selected BIN is not assigned to this wallet.` | Send a `bin` from `GET /api/card-bins` that belongs to this service — also returned when `bin` is missing |
| 422 | `KYC profile is not required for the selected BIN.` | Remove `kyc_submission_id` |
| 422 | `Select an approved KYC profile for this BIN.` | Send an approved profile ID |
| 422 | `KYC profile card limit reached.` (in `errors.kyc_submission_id`) | Deactivate a card on that profile or use another profile |
| 422 | `The expdate field must be more than 30 days and less than 4 years from today.` | Adjust `expdate` |
| 422 | `This card product is not available yet. Please contact support.` | Product not fully set up — contact Digitas |
| 422 | `The selected card product does not support this wallet currency.` | Use the product's currency |
| 422 | `The card provider rejected this request. Please check the details and try again.` | Check name/email/expiry; contact support if it persists |
| 400 | `Failed to create card` | Retry later |
| 500 | `An error occurred while creating the card. Please try again.` | **Check `GET /api/customer-cards` before retrying** to avoid a duplicate card |
