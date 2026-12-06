# Responses and errors

## Response envelope

Most responses use this envelope. The HTTP status always matches `statusCode`.

```json
{
  "statusCode": 200,
  "message": "Card created successfully",
  "data": { }
}
```

!!! warning "Empty `data` is not consistent"
    When there is nothing to return, `data` may be `{}`, `[]` or `null` depending on the endpoint and card product. Use the HTTP status, not the shape of `data`, to decide success, and null-check `data` before reading fields from it.

A few responses add fields — for example `GET /api/transactions` adds `meta` for pagination — and `POST /api/webhooks` returns only `message` and `data`.

## Validation errors (422)

Request validation errors use this shape (no `statusCode`):

```json
{
  "message": "The amount field must be greater than 0. (and 1 more error)",
  "errors": {
    "amount": ["The amount field must be greater than 0."],
    "cards_id": ["The cards id field is required."]
  }
}
```

Show the per-field messages under `errors` next to the matching form fields.

!!! warning "Two different 422 shapes"
    Business-rule failures that are also `422` (for example `"The selected BIN is not assigned to this wallet."`) use the normal envelope with `statusCode` and `message` instead. Handle both: if the body has `errors`, it is field validation; otherwise read `message`.

!!! danger "Send `Accept: application/json` on every request"
    Without this header, a validation failure can come back as an HTTP `302` redirect to an HTML page instead of a JSON `422`. Most HTTP clients will follow the redirect and you will see a confusing `200` HTML response.

## Status codes

| Status | Meaning | Typical action |
|---|---|---|
| 200 | Success | — |
| 400 | Bad request / provider could not process | Show `message`; check the request |
| 401 | Authentication problem | Refresh or log in again ([Authentication](authentication.md)) |
| 402 | Insufficient balance | Ask for a smaller amount or top up the wallet |
| 403 | Not allowed — limit reached, feature not available for this card, or account restriction | Show `message`; do not retry |
| 404 | Not found, or not yours | Check the ID |
| 409 | Another update to this card is in progress | Retry after a few seconds |
| 417 | Unexpected internal error | Retry later; contact support if it persists |
| 422 | Validation or business-rule failure | Fix the input |
| 429 | Rate limit exceeded | Back off and retry |
| 500 | Internal or card-provider error | Check state before retrying any money movement |

!!! tip "Rely on the status code, not the message text"
    Messages are meant for people and can differ between card products for the same outcome (for example `"Card loaded successfully"` vs `"Card recharged successfully"`). Branch your code on the HTTP status and use `message` only for display and logs.

## Numbers in responses

!!! danger "Numeric-looking strings are sent as JSON numbers"
    The API converts any value that looks like a number into a JSON number. This affects more than amounts:

    - Amounts may arrive as `196.5` rather than `"196.50"`. Format them for display yourself; never rely on trailing zeros.
    - Identifiers and codes made only of digits — phone numbers, postal codes, merchant category codes, card last 4, CVVs, references — may arrive as numbers.
    - **Leading zeros and a leading `+` are lost**: `"+92"` → `92`, `"0123"` → `123`, `"012"` (CVV) → `12`.
    - Very long digit strings can exceed the safe integer range in JavaScript and lose precision.

    Parse these fields as strings where your JSON library allows it, store them as strings, and re-pad fixed-length values (card last 4 to 4 digits, CVV to 3 digits) before display.

## Timestamps

Timestamps are ISO 8601 in UTC, for example `2026-12-01T10:02:11.000000Z`. Date filters in query strings use `Y-m-d H:i:s` (UTC).

!!! note "Convert local dates to UTC"
    Filters such as "transactions on 1 December" must be converted from the user's time zone to UTC before you send them, or records near midnight will be missed or included twice.
