# Client onboarding checklist

Use this checklist when enabling a business client for API access. Copy it into the client's onboarding ticket.

## 1. Account

- [ ] Registration request approved (the client appears under **Customers**, not **Customer requests**).
- [ ] User has the **Business Customer** role — other roles get `401 Provided Credentials are Wrong` on API login.
- [ ] Status is **active**.
- [ ] Client has set up 2FA for web login.
- [ ] Card limit (`alloted_cards`) set to the agreed number. Remember: deactivated cards still count.
- [ ] Card issuance fee (`card_fee`) set per the agreement.

## 2. Services, wallets and products

- [ ] Required services (card issuing APIs) assigned to the client.
- [ ] One wallet per service + currency the client will use; wallet numbers generated.
- [ ] Card BINs/products assigned to the correct wallets. A product not linked to the wallet gives `The selected BIN is not assigned to this wallet.`
- [ ] For commercial virtual products: provider funding card configured on the BIN, otherwise `This card product is not available yet.`
- [ ] Initial wallet top-up received and recorded.

## 3. KYC (only if any assigned product has `requires_kyc`)

- [ ] KYC profile allowance (`alloted_kyc_profiles`) set above 0 — it is 0 by default.
- [ ] Client told: one unique email (max 29 chars) per profile; 3 active cards per profile by default.

## 4. Integration

- [ ] Client given base URL, API user email and how to set the password (never send passwords by email in plain text).
- [ ] Client has read [Architecture and security](../ui/architecture.md) — no credentials in front ends.
- [ ] Webhook URLs registered for the events they need (`GET /api/webhooks` shows them).
- [ ] `POST /api/webhooks/test` returns `status: ok` for each URL.
- [ ] Client confirms which product capabilities they will use (see [capabilities table](../getting-started/overview.md#card-product-capabilities)).

## 5. Go-live test (with the client)

- [ ] Login and token refresh work.
- [ ] Issue one low-value card; confirm wallet debit = amount + fee.
- [ ] Load and unload a small amount.
- [ ] Freeze and unfreeze.
- [ ] Show card details in the client's UI.
- [ ] A test purchase produces `TRANSACTION-INFO` webhooks and appears in `GET /api/transactions`.
- [ ] Deactivate or unload the test card.

## Security resets

If a client's credentials may be compromised, an admin can send a password-reset link or reset 2FA from the admin panel (requires the admin's own password). This **invalidates all existing API tokens** for that client — their integration will get `401 Token is no longer valid.` until it logs in again with the new password. Warn the client before doing it.
