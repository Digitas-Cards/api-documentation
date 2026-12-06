# Mobile card users

*Commercial virtual products only.*

Register a person for a card so they can add it to Apple Pay or Google Pay. Each card has at most one mobile user.

## Create

`POST /api/cards/{id}/mobile-user`

| Field | Required | Rules |
|---|---|---|
| `email` | yes | Max 300. Cannot be changed later. |
| `first_name`, `last_name` | yes | Max 100 |
| `phone` | yes | E.164, e.g. `+447700900123` |
| `delivery_method` | no | `WPP` (default; web provisioning link) or `APP` |
| `access_key` + `access_code` | no | Send both or neither (WPP only). Key: 2–25 letters, digits or spaces. Code: 5–25 characters (letters, digits, `\ @ # . _ -`). Never stored by Digitas. |

```json
{
  "statusCode": 200,
  "message": "Mobile card user created successfully",
  "data": {
    "cards_id": "5c0e2b8a-…",
    "email": "jane.doe@yourcompany.com",
    "first_name": "Jane",
    "last_name": "Doe",
    "phone": "+447700900123",
    "delivery_method": "WPP",
    "provisioning_url": "https://…",
    "provisioning_url_expires_at": "2026-12-07T09:10:00Z"
  }
}
```

With `WPP`, send the cardholder `provisioning_url` (one-time, expires). They open it on their phone to add the card to their wallet app.

## Read and update

- `GET /api/cards/{id}/mobile-user` — `404 "No mobile card user exists for this card."` if none.
- `PUT /api/cards/{id}/mobile-user` — `first_name`, `last_name`, `phone`, `delivery_method` (**all required**). Returns `"Mobile card user updated successfully"`.

## Errors

| Status | Message |
|---|---|
| 404 | `Card not found.` |
| 403 | `This action is not available for this card.` |
| 422 | `The card provider rejected this request. Please check the details and try again.` |
| 500 | `An internal error occurred. Please try again later.` |
