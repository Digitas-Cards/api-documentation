# Managing cards

## List cards

`GET /api/customer-cards`

| Query | Values |
|---|---|
| `status` | `ACTIVATED`, `FREEZED`, `DEACTIVATED` |
| `cards_id` | One card |
| `card_email` | Cards linked to this email |

```json
{
  "statusCode": 200,
  "message": "Customer Card List",
  "data": [ {
    "id": "5c0e2b8a-…",
    "name": "Ads - Q1",
    "card_no": 4821,
    "product_code": "E0000000",
    "card_email": "ads@yourcompany.com",
    "card_zone_number": null,
    "card_phone_number": null,
    "balance": 474.30,
    "used_amount": 25.70,
    "total_amount": 500,
    "settle_amount": 25.70,
    "currency": "USD",
    "services_id": "0196…",
    "status": "ACTIVATED"
  } ]
}
```

!!! warning "No cards is a 404"
    When nothing matches, the endpoint returns **`404 "Cards not found"`**, not `200` with an empty list. Treat this as "no cards" in your UI, not as an error.

!!! note "Not paginated"
    All matching cards are returned in one response. With many cards, filter by `status` or `card_email`, and cache the list on your side.

!!! note "`balance` may lag behind the issuer"
    Card balances are updated from transaction events and can briefly trail the card issuer's own figures, especially while authorizations are pending. On cardholder-verified products, use [refresh card details](#refresh-card-details-cardholder-verified-products) for an up-to-date reading.

Card statuses:

| Status | Meaning |
|---|---|
| `ACTIVATED` | Card can be used |
| `FREEZED` | Temporarily blocked; can be re-activated |
| `DEACTIVATED` | Closed permanently |

## Freeze and unfreeze

- `GET /api/cards/freeze/{id}` → `data: { "cards_id": "…", "status": "FREEZED" }`
- `GET /api/cards/activate/{id}` → `data: { "cards_id": "…", "status": "ACTIVATED" }`

Frozen cards decline new purchases; the balance stays on the card.

!!! danger "These are GET requests that change the card"
    Freeze and activate use `GET` but change the card's state. Never call them from link previews, prefetching, crawlers or retry-on-GET middleware, and require an explicit user action (button + confirmation) in your UI.

!!! note "Already-active cards"
    Activating a card that is already active may return `200` with `"Card is already active"` and `data: null` on some products. Treat it as success.

!!! warning "Frozen does not mean closed"
    Freezing does not cancel recurring payments already authorized, and refunds can still arrive. To retire a card, unload its balance first and ask Digitas to deactivate it.

## Show card number and CVV

`GET /api/cards/virtual-image/{id}` returns sensitive card details for display to the cardholder.

```json
{
  "statusCode": 200,
  "message": "Virtual card information retrieved",
  "data": {
    "card_number": "5395020000004821",
    "cvv": "123",
    "expiry_date": "12/28",
    "card_holder_name": "ads@yourcompany.com"
  }
}
```

| Product type | Returned |
|---|---|
| Prepaid | `card_number`, `expiry_date`, `cvv`, `static_password` |
| Cardholder-verified | `card_number`, `cvv`, `expiry_date`, `card_holder_name` |
| Commercial virtual | `card_number`, `expiry_date`, `cvv: null`, `cvv_regeneration_available: true` |

!!! danger "PCI data"
    Never store or log these values. Fetch them on demand, show them only to the authenticated cardholder, mask by default and hide again after a short time. `card_number` and `cvv` may arrive as JSON numbers — convert to strings and left-pad `cvv` to 3 digits.

## Regenerate CVV (commercial virtual products)

`POST /api/cards/regenerate-cvv/{id}` — issues a new CVV; **the previous CVV stops working immediately**.

```json
{ "statusCode": 200, "message": "A new CVV has been issued. The previous CVV no longer works.",
  "data": { "cards_id": "…", "cvv": "731", "expiry_date": "2028-12" } }
```

!!! warning "The old CVV stops working immediately"
    Subscriptions and saved checkouts that use the old CVV may start failing. Ask the cardholder to confirm, and show the new CVV once — it cannot be read again later; regenerating is the only way to get a CVV on these products.

## Update card email or phone (cardholder-verified products)

| Endpoint | Body |
|---|---|
| `POST /api/cards/update-email` | `cards_id`, `card_email` |
| `POST /api/cards/update-phone` | `cards_id`, `zone_number` (starts with `+`), `phone_number` (digits) |

Success messages: `"Card email updated successfully"`, `"Card phone updated successfully"`.

!!! note "Phone format differs from KYC"
    Here `zone_number` is the country code **with** `+` (for example `+44`) and `phone_number` is digits only. Validate both before sending.

## Refresh card details (cardholder-verified products)

`POST /api/cards/refresh-details` with `cards_id` re-reads the card from the issuer and updates balance, spend totals and status:

```json
{ "statusCode": 200, "message": "Card details refreshed successfully.",
  "data": { "id": "…", "name": "Ads - Q1", "card_no": "4821", "balance": 474.3, "used_amount": 25.7,
            "total_amount": 500, "settle_amount": 25.7, "currency": "USD", "services_id": "…", "status": "ACTIVATED" } }
```

Use it when a card's balance looks out of date.

!!! note "Business API users only"
    This endpoint returns `403 This action is only available for business customers.` for any other user type.

## Errors

| Status | Message |
|---|---|
| 404 | `Card not found.` |
| 403 | `This action is not available for this card.` / `This action is only available for cards from supported services.` |
| 403 | `This action is only available for business customers.` |
| 409 | `Another update to this card is in progress. Please try again.` |
| 422 | `The card provider rejected this request. Please check the details and try again.` |
| 417 / 500 | `An internal error occurred. Please try again later.` |
