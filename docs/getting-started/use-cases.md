# Use-case diagrams

These diagrams show how the main Digitas Cards API use cases fit together. Each one links to the guide with the full request and response details.

**Reading the diagrams:** <span class="dc-legend dc-legend--api">API call</span> <span class="dc-legend dc-legend--async">asynchronous event</span> <span class="dc-legend dc-legend--ok">success</span> <span class="dc-legend dc-legend--stop">error or final failure</span>

## 1. The card programme at a glance

Most integrations follow this path, from first login to reporting. KYC is only needed for BINs that require it.

```mermaid
flowchart TB
    classDef async fill:#f7883a33,stroke:#f7883a,stroke-dasharray:4 3
    classDef decision fill:#66376f26,stroke:#66376f

    subgraph setup [" 1 · Set up "]
        direction LR
        A([Log in<br/>POST /api/login]) --> B[Reference data<br/>services · currencies · card BINs] --> C[Wallets<br/>GET /api/wallets]
    end
    subgraph onboard [" 2 · Onboard the cardholder "]
        direction LR
        D{BIN requires<br/>KYC?}:::decision -- yes --> E[Submit KYC<br/>POST /api/kyc/submit] --> F[[KYC-RESULT<br/>webhook]]:::async --> FA([Approved profile])
        D -- no --> FN([No KYC needed])
    end
    subgraph operate [" 3 · Issue and operate "]
        direction LR
        G[Issue card<br/>POST /api/cards] --> H[Load / unload<br/>POST /api/cards/load] --> I[[TRANSACTION-INFO<br/>3DS-AUTHENTICATION]]:::async --> J[Report<br/>GET /api/transactions]
        G --> K[Manage card<br/>freeze · activate · details]
    end
    setup --> onboard --> operate
```

## 2. Authentication and token refresh

Keep the token on your server. Refresh before it expires, and log in again if refresh fails. See [Authentication](authentication.md).

```mermaid
sequenceDiagram
    autonumber
    participant App as Your backend
    participant API as Digitas Cards API

    App->>API: POST /api/login (email, password)
    API-->>App: 200 access_token + expires_in
    loop Every API call
        App->>API: Request with Authorization: Bearer <token>
        API-->>App: 200 response
    end
    Note over App: Shortly before expires_in
    App->>API: POST /api/refresh
    alt Inside refresh window
        API-->>App: 200 new access_token
    else Token expired, invalid or revoked
        API-->>App: 401 statusCode 401
        App->>API: POST /api/login again
    end
```

## 3. Cardholder onboarding (KYC)

Upload documents first, then submit the profile with the returned file IDs. The review result arrives by webhook. See [KYC profiles](../guides/kyc.md).

```mermaid
sequenceDiagram
    autonumber
    actor Holder as Cardholder
    participant App as Your backend
    participant API as Digitas Cards API

    Holder->>App: Personal details + ID, selfie, proof of address
    loop Each document
        App->>API: POST /api/kyc/upload-document
        API-->>App: 200 file_id
    end
    App->>API: POST /api/kyc/submit (details + *_file_id)
    alt Accepted by the KYC provider
        API-->>App: 200 profile (local_status = submitted, status = 0)
    else Provider refused the data
        API-->>App: 422 errors (profile saved as provider_rejected)
        App->>API: POST /api/kyc/profiles/{id}/update with fixes
    end
    Note over API: Review takes place
    API--)App: KYC-RESULT webhook (status_label)
    App->>Holder: Approved → offer card / Rejected → ask to resubmit
```

The review status moves through these states. Only a fixable rejection goes back to the cardholder.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Submitted: submit accepted
    Submitted --> PendingReview: manual review
    PendingReview --> Approved
    PendingReview --> Rejected
    Submitted --> Approved
    Submitted --> Rejected: fixable
    Submitted --> RejectedFinal: not fixable
    Rejected --> Submitted: update and resubmit
    Approved --> [*]: issue cards up to card_limit
    RejectedFinal --> [*]: contact Digitas

    classDef good fill:#1e8e3e33,stroke:#1e8e3e
    classDef bad fill:#e8443933,stroke:#e84439
    class Approved good
    class RejectedFinal bad
```

## 4. Issuing a card

The API checks these rules in order and stops at the first failure. See [Issuing cards](../guides/issuing-cards.md).

```mermaid
flowchart TD
    classDef decision fill:#66376f26,stroke:#66376f
    classDef stop fill:#e8443933,stroke:#e84439
    classDef ok fill:#1e8e3e33,stroke:#1e8e3e

    S([POST /api/cards]) --> V{Fields valid?<br/>bin / card_email when the service needs them}:::decision
    V -- no --> E422[422 validation errors]:::stop
    V -- yes --> L{Card limit left?}:::decision
    L -- no --> E403a[403 Card limit reached]:::stop
    L -- yes --> W{Wallet for service<br/>and currency?}:::decision
    W -- no --> E404[404 Wallet not found]:::stop
    W -- yes --> F{Available balance<br/>≥ amount?}:::decision
    F -- no --> E403b[403 Insufficient funds!]:::stop
    F -- yes --> B{BIN assigned<br/>to wallet?}:::decision
    B -- no --> E422b[422 BIN not assigned]:::stop
    B -- yes --> K{BIN requires KYC?}:::decision
    K -- yes, no approved profile --> E422c[422 Select an approved KYC profile]:::stop
    K -- no / approved profile --> OK[200 Card created]:::ok
```

## 5. A card purchase, end to end

When a cardholder pays, Digitas decides on the authorization and tells you what happened. Some cards also ask for a one-time 3-D Secure code. See [Transactions](../guides/transactions.md) and [Webhooks](../guides/webhooks.md).

```mermaid
sequenceDiagram
    autonumber
    actor Holder as Cardholder
    participant Shop as Merchant
    participant API as Digitas Cards
    participant App as Your backend

    Holder->>Shop: Pays online with the card
    opt Merchant requests 3-D Secure
        API--)App: 3DS-AUTHENTICATION (verification_code)
        App->>Holder: Show code in your app only
        Holder->>Shop: Enters code
    end
    Shop->>API: Authorization request
    API->>API: Check card balance and status
    API-->>Shop: Approve or decline
    API--)App: TRANSACTION-INFO (status, amount, balances)
    App->>Holder: Push notification / activity feed
    Note over API,App: Later: settlement or refund sends another TRANSACTION-INFO
```

## 6. Moving money between wallet and card

Loading moves funds from your wallet to the card; unloading moves unspent card balance back. See [Loading and unloading](../guides/load-unload.md).

```mermaid
flowchart LR

    W[(Wallet<br/>balance)] -- "POST /api/cards/load<br/>amount" --> C[(Card<br/>balance)]
    C -- "POST /api/cards/unload<br/>amount ≤ card balance" --> W
    W -. "fees and card spend<br/>reflected in GET /api/transactions" .-> R[Transaction history]
```

## 7. Receiving webhooks reliably

Answer quickly with a `2xx`, then do the work in the background. Failed deliveries are retried. See [Webhooks](../guides/webhooks.md).

```mermaid
sequenceDiagram
    autonumber
    participant API as Digitas Cards
    participant Hook as Your webhook endpoint
    participant Queue as Your job queue

    API->>Hook: POST JSON event (30 s timeout)
    Hook->>Hook: Verify X-Digitas-Signature
    Hook->>Queue: Store event, deduplicate
    Hook-->>API: 2xx immediately
    Queue->>Queue: Update balances, notify cardholder
    alt Non-2xx or timeout
        API->>Hook: Retry after 90 s, then 180 s, then 300 s
    end
    Note over Hook: Missed events can be reviewed with GET /api/webhook-logs
```
