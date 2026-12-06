# Troubleshooting

Find the message the client is seeing, then follow the action. Ask clients for the endpoint, the time (UTC), the card ID and the full response body.

!!! warning "Never ask clients for credentials or card numbers"
    Clients must not send passwords, tokens, full card numbers or CVVs in tickets or chats. Card ID and last 4 are enough to investigate. If a client shares a secret, ask them to rotate it.

## Login and tokens

| Message | Cause | Action |
|---|---|---|
| `Provided Credentials are Wrong` (401) | Wrong password **or** user lacks the Business Customer role | Check role first, then offer a password reset |
| `Please wait while we process your details and activate your account.` | Registration request not yet approved | Approve the request |
| `Your account is inactive. Please contact support.` / `…not active yet…` | Account status | Activate if appropriate |
| `Token is no longer valid.` | Password or 2FA was reset by an admin, or the user disabled 2FA | Client logs in again |
| `Token has expired.` | Token older than its lifetime (60 min default) | Client should refresh or log in |
| `Too Many Attempts.` (429) | > 5 logins per minute | Client must cache and reuse tokens |
| Client gets an HTML page / redirect instead of JSON | Missing `Accept: application/json` header | Add the header |

## Card issuance

| Message | Cause | Action |
|---|---|---|
| `Card limit reached. Please upgrade your plan or delete existing cards.` | Total cards ≥ allotted cards (deactivated included) | Raise the limit if agreed |
| `Wallet not found for the selected currency and service.` | No wallet for that service/currency | Create wallet, or correct the client's `services_id` |
| `Insufficient funds!` / `Insufficient Wallet Balance…` | Amount (+ fee) exceeds available balance | Client tops up; check `holding_balance` |
| `Only EUR or GBP cards can be created by using this service.` | Prepaid service with another currency | Use an EUR/GBP wallet |
| `The selected BIN is not assigned to this wallet.` | BIN missing in the request, or not linked to that wallet | Assign BIN to wallet, or client sends a valid `bin` |
| `Select an approved KYC profile for this BIN.` | Missing/unapproved/foreign KYC profile | Check the profile status |
| `KYC profile card limit reached.` | Profile already backs its maximum active cards | Raise `card_limit` or use another profile |
| `KYC profile is not required for the selected BIN.` | `kyc_submission_id` sent for a non-KYC product | Client removes it |
| `This card product is not available yet. Please contact support.` | Commercial product without a configured funding card | Configure the BIN's provider card |
| `The card provider rejected this request…` | Issuer refused (data, limits, setup) | Check application logs for the redacted provider error |
| `An error occurred while creating the card…` (500) | Provider or internal error | Check logs; confirm whether a card was created before the client retries |

!!! danger "Check for a duplicate before telling a client to retry"
    After a `500` on card creation, load, unload or payment, confirm in the admin panel whether the card or transaction exists before advising a retry. A blind retry can issue a second card or move funds twice.

## Card operations

| Message | Cause | Action |
|---|---|---|
| `Card not found.` | Wrong ID or card belongs to another account | Verify card ownership |
| `This action is not available for this card.` / `…only available for cards from supported services.` | Feature not supported by the card's product | Explain product capabilities |
| `Insufficient wallet balance.` (load) | Wallet available balance too low | Top up |
| `Insufficient card balance.` (unload/payment) | Card available balance too low (pending holds count) | Lower amount |
| `Another update to this card is in progress.` (409) | Concurrent operations on one card | Retry after a few seconds; client should serialise per card |
| `The card must be active to make a payment.` | Card frozen or closed | Unfreeze |
| Balance looks wrong | Pending authorizations, delayed sync | Check transactions; for cardholder-verified products use refresh-details |

!!! note "Manual balance corrections are hidden from clients"
    Admin balance adjustments are excluded from the client's `GET /api/transactions`. If you correct a balance manually, tell the client, or their reconciliation will not match.

## KYC

See [KYC status handling](kyc-statuses.md).

## Transactions

| Symptom | Explanation |
|---|---|
| Client can't page past page 10 | Hard cap of 500 rows per filter — narrow the date range |
| Authorization disappeared from the list | It settled; the settlement row replaces it |
| Amount differs from authorization | Settlement amount can differ (FX, tips); see `transaction_amount` |
| Phone numbers or codes lost a leading zero / `+` | Numeric strings are sent as numbers — client must store as strings |
