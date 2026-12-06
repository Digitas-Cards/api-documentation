# Glossary

Authorization
:   A merchant's request to approve a purchase. Funds are held but not yet taken. Appears as `type: TRANSACTION_INFO`.

Available balance
:   For wallets: `balance − holding_balance`. For cards: balance minus pending authorizations.

BIN / card product
:   The card range a card is issued from. Identified in the API by `product_code` (sent as `bin`).

Business Customer
:   The account role required for API access.

Card issuance fee
:   Flat fee charged to the wallet when a card is created.

Commercial virtual product
:   Card product supporting supplier payments, CVV regeneration and mobile-wallet users.

KYC profile
:   A verified cardholder identity used to issue cards on KYC-required products.

Load / unload
:   Moving funds from wallet to card / card to wallet. No fee.

Master balance
:   Wallet balance plus all card balances issued from it.

MCC
:   Merchant category code — the type of merchant (e.g. 5734 software).

Reversal
:   Cancellation of an authorization; funds are released back to the card.

Service
:   A card issuing service enabled on an account (`services_id`).

Settlement
:   The final posting of a purchase or refund. Appears as `type: SETTLEMENT_INFO`.

Webhook
:   An HTTPS POST Digitas sends to the client when an event happens.
