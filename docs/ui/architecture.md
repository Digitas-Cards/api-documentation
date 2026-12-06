# Architecture and security

Every UI use case in these docs follows the same architecture. Read this page before designing any screen.

## The golden rule: backend-for-frontend

**Your web or mobile app never calls the Digitas API directly.** Your Digitas API credentials give access to every card and wallet on your business account, so they must stay on your server.

```mermaid
flowchart LR
    U[Cardholder / staff<br/>web or mobile app] -- "your session / your auth" --> B[Your backend]
    B -- "Bearer JWT (server-side only)" --> D[Digitas Cards API]
    D -- webhooks --> B
    B -- push / WebSocket --> U
```

Your backend:

1. Authenticates **your** users with your own login system.
2. Maps each of your users to the Digitas resources they may see (cards, KYC profiles, wallets). Store the Digitas IDs (`cards_id`, `kyc_submission_id`) against your user records.
3. Checks that mapping on **every** request before calling Digitas. For example, a user may only freeze a card whose `cards_id` belongs to them.
4. Holds the Digitas access token, refreshes it, and calls the API.
5. Returns only the fields the screen needs.

!!! danger "Never"
    - Ship Digitas credentials or tokens in a mobile app, browser bundle or public config.
    - Pass a card ID from the client straight through to Digitas without checking ownership.
    - Store or log full card numbers (PAN) or CVV on your servers. Use the card image endpoint (see [Card management](card-management.md)) to display them.

!!! warning "The API does not separate your users"
    Every card, wallet and KYC profile on your business account is reachable with one token. The ownership checks in step 3 are entirely your responsibility — test them as carefully as login.

## Token handling on your backend

- Log in once with `POST /api/login` and cache the token in server memory or a secrets store.
- Refresh before expiry with `POST /api/refresh`. On any `401`, log in again once, then retry the request once.
- Logins are rate-limited (5 per minute), so share a single token across your backend workers instead of logging in per request.

See [Authentication](../getting-started/authentication.md).

## Sensitive card data

| Data | Where it can live |
|---|---|
| Card ID, last 4 digits, expiry month/year, status | Your database and UI |
| Full card number, CVV | Only on screen, rendered from the virtual card image endpoint, for the authenticated cardholder, for a short time |
| 3-D Secure one-time codes | Push notification / in-app only; never logged |
| KYC documents | Upload straight through to Digitas; do not keep copies longer than you need to |

## Money movements

Loads, unloads and supplier payments move real funds.

- Ask for an explicit confirmation step in the UI showing amount, currency, fee (where known) and destination.
- Disable the submit button after the first tap, and send each operation from your backend **once**. If a request times out, check the card balance or transactions before retrying, so you do not move funds twice.
- Run bulk operations (for example topping up 200 cards) as a queued job on your side, one card at a time, recording each result before moving on.

## Environments

Develop and test against the environment and credentials Digitas gives you for testing, and switch to production credentials only after go-live sign-off (see [Client onboarding checklist](../operations/client-onboarding.md)).
