# Endpoint index

All paths are relative to `$BASE_URL`. Every endpoint except login needs `Authorization: Bearer <token>`. Always send `Accept: application/json`.

## Authentication

| Method | Path | Guide |
|---|---|---|
| POST | `/api/login` | [Authentication](../getting-started/authentication.md#log-in) |
| POST | `/api/refresh` | [Authentication](../getting-started/authentication.md#refresh-a-token) |

## Reference data and wallets

| Method | Path | Guide |
|---|---|---|
| GET | `/api/services` | [Reference data](../guides/reference-data.md#services) |
| GET | `/api/card-bins` | [Reference data](../guides/reference-data.md#card-products-bins) |
| GET | `/api/currencies` | [Reference data](../guides/reference-data.md#currencies) |
| GET | `/api/wallets` | [Wallets](../guides/wallets.md#list-wallets) |
| GET | `/api/master-balance` | [Wallets](../guides/wallets.md#master-balance) |

## KYC

| Method | Path | Guide |
|---|---|---|
| POST | `/api/kyc/upload-document` | [KYC](../guides/kyc.md#upload-a-document) |
| POST | `/api/kyc/submit` | [KYC](../guides/kyc.md#submit-a-profile) |
| GET | `/api/kyc/profiles` | [KYC](../guides/kyc.md#read-profiles) |
| GET | `/api/kyc/profiles/{id}` | [KYC](../guides/kyc.md#read-profiles) |
| GET | `/api/kyc/profiles/{id}/documents/{document}` | [KYC](../guides/kyc.md#read-profiles) |
| POST | `/api/kyc/profiles/{id}/update` | [KYC](../guides/kyc.md#update-and-resubmit) |

## Cards

| Method | Path | Guide |
|---|---|---|
| POST | `/api/cards` | [Issuing cards](../guides/issuing-cards.md) |
| GET | `/api/customer-cards` | [Managing cards](../guides/managing-cards.md#list-cards) |
| GET | `/api/cards/freeze/{id}` | [Managing cards](../guides/managing-cards.md#freeze-and-unfreeze) |
| GET | `/api/cards/activate/{id}` | [Managing cards](../guides/managing-cards.md#freeze-and-unfreeze) |
| GET | `/api/cards/virtual-image/{id}` | [Managing cards](../guides/managing-cards.md#show-card-number-and-cvv) |
| POST | `/api/cards/regenerate-cvv/{id}` | [Managing cards](../guides/managing-cards.md#regenerate-cvv-commercial-virtual-products) |
| POST | `/api/cards/update-email` | [Managing cards](../guides/managing-cards.md#update-card-email-or-phone-cardholder-verified-products) |
| POST | `/api/cards/update-phone` | [Managing cards](../guides/managing-cards.md#update-card-email-or-phone-cardholder-verified-products) |
| POST | `/api/cards/refresh-details` | [Managing cards](../guides/managing-cards.md#refresh-card-details-cardholder-verified-products) |
| POST | `/api/cards/load` | [Loading and unloading](../guides/load-unload.md#load-top-up-a-card) |
| POST | `/api/cards/unload` | [Loading and unloading](../guides/load-unload.md#unload-withdraw-from-a-card) |
| POST | `/api/cards/{id}/payments` | [Supplier payments](../guides/supplier-payments.md) |
| GET | `/api/payments/{id}` | [Supplier payments](../guides/supplier-payments.md#track-a-payment) |
| POST / GET / PUT | `/api/cards/{id}/mobile-user` | [Mobile card users](../guides/mobile-users.md) |

## Transactions and webhooks

| Method | Path | Guide |
|---|---|---|
| GET | `/api/transactions` | [Transactions](../guides/transactions.md) |
| POST | `/api/webhooks` | [Webhooks](../guides/webhooks.md#register-a-webhook) |
| GET | `/api/webhooks` | [Webhooks](../guides/webhooks.md#list-and-delete-webhooks) |
| DELETE | `/api/webhooks/{id}` | [Webhooks](../guides/webhooks.md#list-and-delete-webhooks) |
| POST | `/api/webhooks/test` | [Webhooks](../guides/webhooks.md#send-a-test-event) |
| GET | `/api/webhook-logs` | [Webhooks](../guides/webhooks.md#delivery-logs) |
