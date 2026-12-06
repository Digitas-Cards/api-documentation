# Platform overview

## Core objects

```mermaid
flowchart TD
    A[Business account<br/>your API login] --> W1[Wallet · USD]
    A --> W2[Wallet · EUR]
    A --> K[KYC profiles<br/>verified cardholders]
    W1 --> C1[Card]
    W1 --> C2[Card]
    W2 --> C3[Card]
    K -. required by some card products .-> C1
    C1 --> T[Transactions]
```

| Object | What it is |
|---|---|
| **Business account** | Your company's account with Digitas. You authenticate as this account; every card, wallet and KYC profile you create belongs to it. |
| **Service** | A card issuing service (card program family) enabled on your account. Returned by `GET /api/services`; you pass its `id` as `services_id`. |
| **Wallet** | A balance in one currency for one service. You fund wallets by bank transfer to Digitas; cards are funded from wallets. |
| **Card BIN / product** | A specific card product you may issue (`product_code`). Some products require a verified cardholder (`requires_kyc: true`). |
| **KYC profile** | A verified cardholder identity. Needed before issuing cards on products that require KYC. Each profile can back a limited number of active cards (3 by default). |
| **Card** | A virtual card with its own balance, loaded from its wallet. |
| **Transaction** | Any balance movement: card loads/unloads, purchases, refunds, fees and top-ups. |

## Card product capabilities

Card products differ in what they support. Digitas confirms the capabilities of each product during onboarding.

| Capability | Prepaid products | Cardholder-verified products | Commercial virtual products |
|---|---|---|---|
| Currencies | EUR, GBP | Per product | Per product |
| Requires `bin` on issue | No | Yes | Yes |
| KYC profile required | No | When the product has `requires_kyc` | When the product has `requires_kyc` |
| Custom expiry date | No | Yes | Yes (month precision) |
| Load / unload | Yes | Yes | Yes |
| Freeze / activate | Yes | Yes | Yes |
| View card number & CVV | Yes (plus static password) | Yes | Number only — use **Regenerate CVV** |
| Update card email / phone | — | Yes | — |
| Refresh card details | — | Yes | — |
| Supplier payments | — | — | Yes |
| Mobile wallet (Apple Pay / Google Pay) user | — | — | Yes |
| 3-D Secure codes by webhook | Yes | — | — |

!!! warning "The API does not tell you a product's capabilities"
    `GET /api/card-bins` does not say which operations a product supports. Record the capabilities Digitas confirms for each `product_code` in your own configuration and use them to hide unsupported actions. Calling an unsupported operation returns `403` with `"This action is not available for this card."` or `"This action is only available for cards from supported services."`

## Limits set by Digitas

| Limit | Default | Changed by |
|---|---|---|
| Cards per business account | Set per account (all cards, including deactivated, count) | Your account manager |
| KYC profiles per business account | 0 until enabled | Your account manager |
| Active cards per KYC profile | 3 | Your account manager |
| Card issuance fee | Flat amount per card, in wallet currency | Your agreement |

!!! warning "Deactivated cards still count toward your card limit"
    The account card limit counts every card ever issued, including closed ones. Plan your limit with Digitas based on total cards over time, not cards in use.

!!! note "Limits are not exposed by the API"
    There is no endpoint that returns your remaining card or KYC profile allowance. You find out when a request fails with a limit message, so track usage on your side and agree limits with your account manager in advance.

## Environments and base URL

Digitas provides a base URL and credentials for each environment you are enabled on. In these docs `$BASE_URL` stands for that URL; all paths start with `/api`.
