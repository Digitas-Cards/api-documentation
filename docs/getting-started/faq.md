# Frequently asked questions

Questions business clients ask most often when evaluating or integrating the API.

## Getting started

??? question "Is the API available to every account?"
    No. Only active **Business Customer** accounts can log in through the API. One API login manages all of your cardholders, cards and wallets.

??? question "What is the end-to-end flow?"
    1. Log in with your API user (`POST /api/login`) and keep the token on your backend.
    2. Create a cardholder: upload documents, then submit a [KYC profile](../guides/kyc.md). Store the returned `kyc_submission_id` against your customer.
    3. Wait for approval: subscribe to the `KYC-RESULT` [webhook](../guides/webhooks.md), and poll `GET /api/kyc/profiles/{id}` as a backup.
    4. When the profile is approved, [issue a card](../guides/issuing-cards.md) with `POST /api/cards` and that `kyc_submission_id`.
    5. [Load the card](../guides/load-unload.md): the amount and fees are taken from your wallet in the card's currency.
    6. Track spending through the `TRANSACTION-INFO` webhook and `GET /api/transactions`.

## Funding and money movement

??? question "How does the master account work?"
    1. You fund your **wallet** (the master account) by bank transfer to Digitas.
    2. Through the API you check balances (`GET /api/wallets`, `GET /api/master-balance`).
    3. You create cards with `POST /api/cards`. The opening `amount` plus the card issuance fee is moved from the wallet to the new card.
    4. You top cards up from the wallet with `POST /api/cards/load`, and move unused funds back with `POST /api/cards/unload`.
    5. You monitor cards and spending with `GET /api/customer-cards`, `GET /api/transactions` and [webhooks](../guides/webhooks.md).

    Everything after step 1 can be automated through the API.

??? question "Can wallet top-ups be automated?"
    No. Wallets are funded by bank transfer to Digitas and credited after the transfer is received. Plan for bank processing time and keep a buffer in each wallet.

??? question "Is allocating funds to a card instant?"
    Yes. Card creation, loads and unloads are processed synchronously: when the API returns `200`, the wallet, the card balance and the transaction records have been updated.

??? question "Why did my top-up credit less than I sent?"
    Two possible reasons: a top-up fee in your agreement, or **unpaid card fees** being recovered. Card transaction and decline fees are charged to the wallet; if the wallet could not cover them at the time, they are collected from the next top-up. See [Fees](../guides/wallets.md#fees).

??? question "Where does a refund or reversal go?"
    Back to the **card**, not the wallet. Unload the card to return the funds to your wallet. See [Refunds and reversals](../guides/load-unload.md#refunds-and-reversals).

## Cards

??? question "Can cards be created through the API?"
    Yes, with `POST /api/cards`. For products that require KYC, the cardholder needs an approved [KYC profile](../guides/kyc.md) first.

??? question "Can I close a card through the API?"
    Not yet. Unload the balance, freeze the card, and ask Digitas to deactivate it. Closed cards still count toward your card limit.

??? question "Why does the same purchase appear twice?"
    A card purchase has two stages: an **authorization** (pending) and a **settlement** (posted). Webhooks are sent for both. In `GET /api/transactions` the authorization is hidden once the settlement exists, so each purchase appears once there. If you store webhook events, replace the pending row with the settled one using `auth_txn_id`. See [Lifecycle of a card purchase](../guides/webhooks.md#lifecycle-of-a-card-purchase).

??? question "Why was a purchase declined?"
    Check `decline_reason` on the transaction. Common causes are an insufficient card balance (pending holds reduce the available balance), a frozen card, or merchant restrictions on the card product. Each declined attempt may carry a decline fee.

??? question "Can we set spending limits on a card (per transaction, daily, monthly)?"
    Not through the API. There is no endpoint to read or change per-transaction, daily or monthly limits. A card can only spend what has been loaded onto it, so **the loaded balance is the limit**: control spending by loading only what the cardholder may spend, and unload the rest.

    Each card product also has maximums set by the card issuer (for example the maximum card balance). These are fixed per product, not per card. Ask Digitas for the values for your products.

??? question "Can a cardholder send money to another card?"
    No. There is no card-to-card or person-to-person transfer, and it cannot be built on top of the API: moving money between two cards needs a payment service that the card scheme allows for that purpose.

    What you can do is move **your own** funds between your cards through the wallet: unload card A (money returns to your wallet), then load card B. Both cards must use the same wallet currency. Each load and unload is a separate operation and can carry fees.

??? question "What is the virtual-image endpoint for?"
    `GET /api/cards/virtual-image/{id}` returns the card's full number, CVV and expiry so the cardholder can see them, for example to pay online. Digitas does not store these details; they are fetched from the card issuer on each call. See [Show card number and CVV](../guides/managing-cards.md#show-card-number-and-cvv).

??? question "What is the difference between `/api/wallets` and `/api/master-balance`?"
    `/api/wallets` is the money not yet loaded onto cards. `/api/master-balance` is that plus everything on the cards linked to the wallet. See [Wallets vs master balance](../guides/wallets.md#wallets-vs-master-balance).

??? question "Can we show cardholders their spending by category?"
    Yes. Each card transaction carries a merchant category code (`mcc`) that you map to your own categories. See [Spend analytics](../guides/transactions.md#spend-analytics).

## KYC

??? question "How long does KYC take?"
    The KYC provider aims to complete most reviews within 0–3 business days. Some profiles go to manual review and take longer. Use the `KYC-RESULT` webhook to be notified.

??? question "Why was a KYC profile rejected?"
    The most common reasons are unreadable nationality or name details on the ID, a name not shown in English characters, an expired document, or missing required fields. The profile's `reject_reasons` explain the decision. See [Document requirements](../guides/kyc.md#document-requirements).

??? question "Can one person have several KYC profiles?"
    Each profile needs its own unique email address, and each counts toward your KYC profile allowance. One approved profile can back up to 3 active cards by default, which is usually enough.

## Security

??? question "Does the API require two-factor authentication?"
    No. API logins use email and password; the web dashboard requires 2FA. Keep API credentials in a secrets manager and use a dedicated API user.

??? question "How do we verify webhooks come from Digitas?"
    Every webhook is signed. Check the `X-Digitas-Signature` header with the signing secret returned when you registered the webhook. See [Verify a signature](../guides/webhooks.md#verify-a-signature).

??? question "We registered webhooks before signing was added. How do we get the secret?"
    Call `POST /api/webhooks` again with the same `event` and `url`. The response includes the webhook's `signing_secret`; your registration and URL do not change.
