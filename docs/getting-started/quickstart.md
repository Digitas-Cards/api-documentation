# Quickstart

Issue and fund your first card in five calls. You need API credentials and a funded wallet.

!!! info "Before you start"
    - Your wallet must be funded. Wallet top-ups are made by bank transfer to Digitas, not through the API.
    - Use a test environment and low amounts for your first run — every card you issue counts toward your account card limit, even after you close it.

## 1. Log in

```bash
TOKEN=$(curl -s -X POST "$BASE_URL/api/login" \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"email":"api@yourcompany.com","password":"••••••••"}' | jq -r .data.token)
```

## 2. Find your service, wallet and card product

```bash
curl -s "$BASE_URL/api/services"  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
curl -s "$BASE_URL/api/wallets"   -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
curl -s "$BASE_URL/api/card-bins" -H "Authorization: Bearer $TOKEN" -H "Accept: application/json"
```

Note:

- the `id` of the service you will issue on (`services_id`);
- a wallet for that service with enough `balance` in the currency you want;
- the `product_code` of the card product (`bin`), and whether it has `requires_kyc: true`.

If the product requires KYC, create and get approval for a KYC profile first — see [KYC profiles](../guides/kyc.md).

## 3. Issue a card

```bash
curl -s -X POST "$BASE_URL/api/cards" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{
    "name": "Marketing - Jane Doe",
    "amount": 100,
    "services_id": "<service id>",
    "currency_code": "USD",
    "bin": "<product_code>",
    "card_email": "jane.doe@yourcompany.com"
  }'
```

```json
{
  "statusCode": 200,
  "message": "Card created successfully",
  "data": { "id": "5c0e2b8a-…", "balance": 100, "name": "Marketing - Jane Doe", "currency": "USD", "status": "ACTIVATED", "card_no": 4821 }
}
```

The wallet is debited by `amount` plus your card issuance fee.

!!! note "Card creation can be slow"
    Issuing can take 10 seconds or more on some products. Use a client timeout of at least 60 seconds, and if it times out, check `GET /api/customer-cards` before trying again so you do not create a duplicate card.

## 4. Top up the card

```bash
curl -s -X POST "$BASE_URL/api/cards/load" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"cards_id":"5c0e2b8a-…","amount":50}'
```

## 5. Subscribe to card activity

```bash
curl -s -X POST "$BASE_URL/api/webhooks" \
  -H "Authorization: Bearer $TOKEN" -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/webhooks/digitas","event":"TRANSACTION-INFO"}'
```

Save `data.signing_secret` from the response and [verify the signature](../guides/webhooks.md#verify-a-signature) of every delivery.

Next: read [Issuing cards](../guides/issuing-cards.md) for every rule and error, and [UI use cases](../ui/index.md) to design your screens.
