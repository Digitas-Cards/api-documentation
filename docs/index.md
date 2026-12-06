# Digitas Cards Developer Docs

Digitas Cards lets businesses issue and manage virtual payment cards for their own customers, staff or suppliers, funded from wallets held with Digitas.

These docs are written for three audiences:

<div class="grid cards" markdown>

-   :material-api: **Developers integrating the API**

    ---

    Authenticate, issue cards, move funds and receive events.

    [:octicons-arrow-right-24: Getting started](getting-started/index.md)

-   :material-monitor-cellphone: **Product and front-end teams**

    ---

    Screen-by-screen recipes for building card, wallet and KYC experiences on top of the API.

    [:octicons-arrow-right-24: UI use cases](ui/index.md)

-   :material-headset: **Digitas operations and client success**

    ---

    Onboarding checklists, troubleshooting by error message and KYC/webhook support playbooks.

    [:octicons-arrow-right-24: Operations](operations/index.md)

-   :material-book-open-variant: **Reference**

    ---

    Every endpoint at a glance, plus the interactive OpenAPI explorer.

    [:octicons-arrow-right-24: API reference](reference/index.md)

</div>

## What you can build

| Use case | Main endpoints |
|---|---|
| Issue a virtual card to an employee or customer | `POST /api/kyc/submit`, `POST /api/cards` |
| Top up or withdraw from a card | `POST /api/cards/load`, `POST /api/cards/unload` |
| Freeze / unfreeze a card from your app | `GET /api/cards/freeze/{id}`, `GET /api/cards/activate/{id}` |
| Show card details securely | `GET /api/cards/virtual-image/{id}` |
| Pay a supplier directly from a card | `POST /api/cards/{id}/payments` |
| Show balances and statements | `GET /api/wallets`, `GET /api/master-balance`, `GET /api/transactions` |
| React to card activity in real time | `POST /api/webhooks` |

!!! info "Need access?"
    API credentials, the base URL for your environment and the card programs enabled on your account are provided by Digitas during onboarding. Contact your account manager if you do not have them.
