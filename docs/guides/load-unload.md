# Loading and unloading

Move funds between a card and the wallet it was issued from. **No fee** is charged for loads or unloads.

## Load (top up) a card

`POST /api/cards/load`

| Field | Required | Rules |
|---|---|---|
| `cards_id` | yes | Your card ID |
| `amount` | yes | Greater than 0, in card currency |

```json
{ "statusCode": 200, "message": "Card recharged successfully",
  "data": { "cards_id": "5c0e2b8a-…", "balance": 550, "amount_loaded": 50, "currency_code": "USD" } }
```

!!! note "The message varies by product"
    Successful loads return `"Card loaded successfully"` or `"Card recharged successfully"` depending on the card product. Check the HTTP status, not the text.

Wallet debited by `amount`; card credited; a `CARD LOAD` transaction is recorded.

## Unload (withdraw) from a card

`POST /api/cards/unload` — same body.

```json
{ "statusCode": 200, "message": "Card unloaded successfully",
  "data": { "cards_id": "5c0e2b8a-…", "balance": 500, "amount_unloaded": 50, "currency_code": "USD" } }
```

Card debited; wallet credited; a `CARD UNLOAD` transaction is recorded.

!!! warning "Pending purchases are not withdrawable"
    You can only unload the card's **available** balance. Funds held by pending authorizations stay on the card until they settle or are released, so an unload of the full `balance` can fail with `Insufficient card balance.`

## Errors

| Status | Message | Fix |
|---|---|---|
| 404 | `Card not found.` / `Wallet not found.` | Check `cards_id` |
| 402 | `Insufficient wallet balance.` | Top up the wallet (load) |
| 402 / 422 | `Insufficient card balance.` | Lower the amount (unload) |
| 409 | `Another update to this card is in progress. Please try again.` | Retry after a few seconds |
| 422 | `The card provider rejected this request. Please check the details and try again.` | Contact support if it persists |
| 500 | `An error occurred while loading/unloading the card. Please try again.` | Check balance before retrying |
| 417 | `An internal error occurred. Please try again later.` | Check balance before retrying |

!!! tip "One operation per card at a time"
    Loads and unloads on the same card are not designed to run in parallel; some products reject concurrent changes with `409`. Queue operations per card on your side.

!!! warning "Avoid double moves"
    If a load or unload times out or returns 5xx, call `GET /api/customer-cards?cards_id=…` and `GET /api/transactions?cards_id=…` before retrying. The funds may already have moved.
