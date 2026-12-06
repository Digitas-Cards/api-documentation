# Card management screen

```
┌──────────────────────────── Marketing – Google Ads ──────────────────────┐
│  ┌───────────────────────────┐   Balance        474.30 USD               │
│  │  VISA/MC       •••• 4821  │   Spent           25.70 USD               │
│  │  Jane Doe        12/28    │   Status        ● Active                   │
│  └───────────────────────────┘                                           │
│  [ Show details ] [ Top up ] [ Withdraw ] [ Freeze ] [ Add to wallet ]    │
│                                                                           │
│  Recent activity                                                          │
│  ACME SOFTWARE          Pending   −23.10 EUR   (−25.70 USD)   2 Dec      │
│  Card top-up            Posted    +50.00 USD                  1 Dec      │
└───────────────────────────────────────────────────────────────────────────┘
```

## Data

| Element | Source |
|---|---|
| Name, last 4, balance, spent, status | `GET /api/customer-cards?cards_id=…` (`name`, `card_no`, `balance`, `used_amount`, `status`) |
| Recent activity | `GET /api/transactions?cards_id=…&per_page=10` — see [Transaction history](transaction-history.md) |
| Live updates | `TRANSACTION-INFO` webhooks — see [Real-time updates](real-time-updates.md) |
| Refresh button (cardholder-verified products) | `POST /api/cards/refresh-details` |

## Actions

| Button | Endpoint | UX notes |
|---|---|---|
| **Show details** | `GET /api/cards/virtual-image/{id}` | Require re-authentication (PIN/biometric). Show number/CVV for ~30 s, with copy buttons, then mask again. Do not cache. |
| **Regenerate CVV** (commercial products) | `POST /api/cards/regenerate-cvv/{id}` | Shown instead of CVV when `cvv` is `null`. Confirm: "Your old CVV will stop working." Display the new CVV once. |
| **Top up** | `POST /api/cards/load` | Amount sheet showing wallet available balance. Confirm step. |
| **Withdraw** | `POST /api/cards/unload` | Max = card balance; explain pending amounts are not withdrawable. |
| **Freeze / Unfreeze** | `GET /api/cards/freeze/{id}` / `GET /api/cards/activate/{id}` | Toggle with confirmation. Optimistic UI, revert on error. |
| **Add to wallet** (commercial products) | `POST /api/cards/{id}/mobile-user` | Collect name, email, phone; send the `provisioning_url` to the cardholder's phone. |
| **Pay supplier** (commercial products) | `POST /api/cards/{id}/payments` | See below |
| **Edit contact** (cardholder-verified products) | `POST /api/cards/update-email`, `update-phone` | |

Hide buttons the card's product does not support (see [capabilities](../getting-started/overview.md#card-product-capabilities)) rather than letting users hit a 403.

!!! danger "Showing card details is a PCI-sensitive action"
    Require a fresh authentication step, show the number only to the cardholder or an authorised admin, never put it in logs, analytics, error trackers or screenshots, and let your backend pass the response straight through without storing it.

!!! warning "Freeze/unfreeze must be explicit"
    These endpoints are `GET` requests that change the card. Trigger them only from a confirmed button press on your backend — never from a link, preview or page load.

## Status badge

| `status` | Badge | Allowed actions |
|---|---|---|
| `ACTIVATED` | ● Active (green) | All |
| `FREEZED` | ❄ Frozen (blue) | Unfreeze, Show details, Withdraw |
| `DEACTIVATED` | Closed (grey) | View history only |

!!! note "Closing cards"
    There is no API endpoint to close a card. Provide a "Request closure" action that unloads the balance and notifies Digitas, and keep the card visible as *Closure requested* until its status changes.

## Supplier payment form (commercial products)

Fields: Supplier name\*, Supplier email, Supplier reference, Amount\*, Pay on (date ≥ today), Invoice / note (140 chars). After submit, show a payment card with status `SUBMITTED` and poll `GET /api/payments/{id}` from your backend (every few minutes) until `SETTLED`, `DECLINED`, `REJECTED` or `FAILED`.
