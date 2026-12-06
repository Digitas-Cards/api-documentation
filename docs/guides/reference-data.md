# Reference data

Lookups you need before issuing cards. They change rarely — cache them on your backend for a few minutes.

## Services

`GET /api/services` — the card issuing services enabled on your account.

```json
{ "statusCode": 200, "message": "List of services",
  "data": [ { "id": "0196…", "name": "Virtual cards – USD" } ] }
```

Pass `id` as `services_id` when issuing cards and uploading KYC documents.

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

## Currencies

`GET /api/currencies` → `data: [ { "currency_code": "USD" }, … ]` — all currencies the platform supports. Your wallets determine which you can actually use.
