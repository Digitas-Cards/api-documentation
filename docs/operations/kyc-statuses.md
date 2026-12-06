# KYC status handling

Each KYC profile has two status fields. Check both.

## `local_status` — did the submission reach the KYC provider?

| Value | Meaning | Action |
|---|---|---|
| `draft` | Saved, submission not completed | Client resubmits via update endpoint |
| `submitted` | Accepted by the provider; see `status` | Wait for review |
| `provider_rejected` | Provider refused the data; reason in `provider_error` | Client fixes the data and resubmits via update |
| `provider_unavailable` | Provider could not be reached | Client resubmits later unchanged |

Profiles in `draft`, `provider_rejected` and `provider_unavailable` still count toward the client's KYC profile allowance. Clients must **resubmit the existing profile**, not create new ones.

## `status` — review outcome

| Code | Label | Meaning | Client can |
|---|---|---|---|
| — | `null` | Not yet accepted | Edit & resubmit |
| 0 | Submitted | Awaiting review | Wait |
| 1 | Approved | Verified | Issue cards (up to `card_limit` active) |
| 2 | Rejected | Fixable rejection; see `reject_reasons` | Edit & resubmit |
| 3 | Pending review | Manual review | Wait |
| 4 | Rejected – final | Cannot be resubmitted | Contact Digitas; new profile needed |
| 5 / 6 | Account opening | Being set up | Wait |

## Common rejection causes

- Nationality or ID details unreadable, or the image is unclear or cropped.
- Name not shown in English (Latin) characters and no supporting document provided.
- Missing `living_country` or other newly mandatory fields (provider error `Field required`).
- `source_of_fund` sent as text instead of its numeric code (provider error `Input should be a valid integer`).
- Name doesn't match the ID document exactly (spacing, middle names).
- Blurry, cropped or expired ID images; missing back side for ID cards.
- Selfie doesn't match the document photo.
- Proof of address unreadable, outdated or in another person's name.
- Email reused across profiles (each profile needs its own email, max 29 characters).

## Profile limit questions

`KYC profile limit reached. Contact admin.` means the client has used its allowance — including failed drafts. Before raising the limit, check for stuck `provider_rejected` / `provider_unavailable` profiles that the client should resubmit instead.

!!! warning "Status 4 is final"
    A profile in *Rejected – final* cannot be edited or resubmitted, by the client or by Digitas through the API. The cardholder needs a new profile with a new, unique email, which uses another allowance slot.

## Reviewing documents

In the admin panel, open the client's KYC profiles to preview ID front/back, selfie and proof of address. Clients can download their own documents via `GET /api/kyc/profiles/{id}/documents/{document}`.

!!! danger "Identity documents are personal data"
    View documents only when needed for the case, never download them to personal devices, and do not attach them to tickets or chats.
