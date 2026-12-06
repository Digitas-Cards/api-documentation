# Supplier payments

*Commercial virtual products only.*

Pay a supplier directly from a card's available balance, without sharing card details with the supplier.

## Create a payment

`POST /api/cards/{id}/payments`

| Field | Required | Rules |
|---|---|---|
| `amount` | yes | Greater than 0, max 2 decimals, in card currency |
| `creditor_name` | yes | Supplier name, max 70 |
| `creditor_email` | no | Max 254 |
| `creditor_supplier_id` | no | Your supplier reference, max 35 |
| `requested_execution_date` | no | `YYYY-MM-DD`, today or later (default today) |
| `remittance_information` | no | Invoice number or note, max 140 |

```json
{
  "statusCode": 200,
  "message": "Payment submitted successfully",
  "data": {
    "id": "0199…",
    "cards_id": "5c0e2b8a-…",
    "status": "SUBMITTED",
    "amount": 1250.00,
    "currency": "USD",
    "creditor": { "name": "Acme Supplies Ltd", "email": "billing@acme.example", "supplier_id": "SUP-0042" },
    "end_to_end_id": "…",
    "requested_execution_date": "2026-12-08",
    "created_at": "2026-12-06T09:10:00.000000Z",
    "updated_at": "2026-12-06T09:10:00.000000Z"
  }
}
```

!!! note "Funded from the card, not the wallet"
    The payment uses the card's available balance; your wallet is not debited again. The card's `balance` in `GET /api/customer-cards` updates only once the payment is reconciled, usually within about 15 minutes — until then, it looks higher than the money actually left.

!!! warning "Use exact amounts"
    `amount` accepts at most 2 decimal places and is always in the **card's** currency. Convert supplier invoices in other currencies before submitting.

## Track a payment

`GET /api/payments/{id}` returns the same shape.

!!! note "Status updates are periodic"
    Statuses are refreshed from the card issuer about every 10 minutes; calling this endpoint more often returns the same stored value. Poll every few minutes at most, and stop once the status is final.

!!! warning "No webhook for payment status"
    Supplier payments do not send webhooks. Store the payment `id` and poll until the status is final.

| Status | Final | Meaning |
|---|---|---|
| `PENDING`, `SUBMITTED` and other in-progress values | No | Being processed |
| `SETTLED` | Yes | Paid |
| `DECLINED`, `REJECTED` | Yes | Not paid — check supplier details |
| `FAILED` | Yes | Could not be submitted |

!!! danger "Payments cannot be cancelled through the API"
    Once submitted, a payment cannot be recalled with the API. Confirm the supplier name, amount and execution date with the user before submitting.

## Errors

| Status | Message |
|---|---|
| 404 | `Card not found.` / `Payment not found.` |
| 403 | `This action is not available for this card.` |
| 422 | `The card must be active to make a payment.` |
| 422 | `Insufficient card balance.` |
| 422 | `The card provider rejected this payment. Please check the details and try again.` |
| 500 | `An internal error occurred. Please try again later.` |
