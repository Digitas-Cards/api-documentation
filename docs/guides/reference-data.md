# Reference data

Lookups you need before issuing cards. They change rarely — cache them on your backend for a few minutes.

## Services

`GET /api/services` — the card issuing services enabled on your account.

```json
{ "statusCode": 200, "message": "List of services",
  "data": [ { "id": "0196…", "name": "Virtual cards – USD" } ] }
```

Pass `id` as `services_id` when issuing cards and uploading KYC documents.

!!! note "Service names are descriptive only"
    `name` is a human-readable label and can change. Store and compare services by `id`.

## Card products (BINs)

`GET /api/card-bins` — card products assigned to your account.

```json
{ "statusCode": 200, "message": "List of card bins",
  "data": [ {
    "id": "0197…",
    "product_code": "E0000000",
    "bin": 539502,
    "countries_id": "…",
    "recommended_usage": "Online advertising and SaaS",
    "requires_kyc": true
  } ] }
```

| Field | Use |
|---|---|
| `product_code` | Send as `bin` when issuing a card or uploading KYC documents |
| `bin` | First digits of card numbers from this product (display only) |
| `recommended_usage` | Guidance on what merchants the product is suited for — show it in your product picker |
| `requires_kyc` | `true` → issuing needs an approved `kyc_submission_id` |

!!! warning "A product is tied to specific wallets"
    A product listed here is assigned to particular wallets on your account. Issuing with a `product_code` that is not linked to the wallet for your chosen `services_id` and `currency_code` fails with `The selected BIN is not assigned to this wallet.` If you are unsure which wallet a product belongs to, ask Digitas.

!!! note "`bin` is not a full card number range"
    `bin` is for display (for example "Cards starting 539502"). Never use it to build or validate card numbers.

## Currencies

`GET /api/currencies` → `data: [ { "currency_code": "USD" }, … ]`

!!! warning "Not your usable currencies"
    This lists every currency the platform knows, not the currencies enabled on your account. Build currency pickers from your wallets (`GET /api/wallets`) instead.
