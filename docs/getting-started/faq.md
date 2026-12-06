# Frequently asked questions

Questions business clients ask most often when evaluating or integrating the API.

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
    Webhooks are not signed. Use an HTTPS URL with a long random secret in the path, and confirm important events through the API before acting on them. See [Securing your endpoint](../guides/webhooks.md#securing-your-endpoint).
