# Error and empty states

Map API responses to user-friendly messages in your backend, and keep the original `message` in your logs for support.

!!! warning "Don't show raw API messages to end users"
    API messages are written for integrators and can mention internal concepts (BINs, services, wallets). Translate them into your product's language and keep the original for support tickets.

## Empty states

| Situation | API behaviour | Show |
|---|---|---|
| No cards yet | `GET /api/customer-cards` → `404 "Cards not found"` | "No cards yet" + **Create card** |
| No transactions | `200` with empty `data` | "No activity in this period" |
| No KYC profiles | `200` with empty `data` | "Verify a cardholder to issue cards on this product" |
| No wallets | `200` with empty `data` | "Your account is being set up — contact your account manager" |

## Error copy

| API response | User message | Extra UI |
|---|---|---|
| `401` (any) | *(none — your backend re-authenticates)* | If it persists: "Service temporarily unavailable" |
| `402` / `403 Insufficient funds!` / `Insufficient wallet balance.` | "There isn't enough balance in your {currency} wallet." | Show available balance, top-up instructions |
| `Insufficient card balance.` | "This card doesn't have enough available balance." | Show card balance |
| `403 Card limit reached…` | "You've reached your card limit." | Contact support |
| `403 This action is not available for this card.` | "This card doesn't support that action." | Hide the button next time |
| `404 Card not found.` | "We couldn't find this card." | Back to list |
| `409 Another update to this card is in progress…` | "This card is being updated. Try again in a moment." | Auto-retry once after 3 s |
| `422` with `errors` | Inline field errors | Focus first invalid field |
| `422 The card provider rejected this request…` | "The card issuer declined this request. Check the details or contact support." | |
| `429` | "Too many requests — please wait a moment." | |
| `417` / `500` | "Something went wrong on our side. Please try again." | For money movements, re-check balance before allowing retry |
| Network timeout | "Still working…" | Re-check state; never blind-retry money movements |

## Money-movement safety

For loads, unloads, card creation and payments, after any 5xx/timeout:

1. Disable the action.
2. Re-read the card (`GET /api/customer-cards?cards_id=…`) and recent transactions.
3. If the movement happened, show success; otherwise re-enable **Try again**.
