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

`data` can be an object, an array, or empty (`{}`, `[]` or `null`). Use the HTTP status, not the shape of `data`, to decide success.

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

Business-rule failures that are also `422` (for example `"The selected BIN is not assigned to this wallet."`) use the normal envelope instead. Handle both shapes: if the body has `errors`, it is field validation; otherwise read `message`.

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

## Numbers in responses

The API converts numeric-looking strings to JSON numbers. Plan for this in your parser:

- Amounts may arrive as numbers (`196.5`) rather than strings (`"196.50"`). Format them for display yourself.
- Identifiers and codes that are all digits — phone numbers, postal codes, merchant category codes, last-4 card digits, references — may arrive as numbers. **Leading zeros and a leading `+` can be lost** (for example `"+92"` → `92`, `"0123"` → `123`).

Store such fields as strings on your side and, where it matters (card last 4, postal codes), re-pad them.

## Timestamps

Timestamps are ISO 8601 in UTC, for example `2026-12-01T10:02:11.000000Z`. Date filters in query strings use `Y-m-d H:i:s` (UTC).
