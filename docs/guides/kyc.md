# KYC profiles

Card products with `requires_kyc: true` can only be issued against an **approved KYC profile** — a verified identity of the person who will use the card. One profile can back up to 3 active cards by default.

```mermaid
stateDiagram-v2
    [*] --> Draft: POST /kyc/submit
    Draft --> Submitted: provider accepted
    Draft --> ProviderRejected: provider refused data
    Draft --> ProviderUnavailable: provider unreachable
    ProviderRejected --> Submitted: POST /kyc/profiles/{id}/update
    ProviderUnavailable --> Submitted: POST /kyc/profiles/{id}/update
    Submitted --> PendingReview
    PendingReview --> Approved
    PendingReview --> Rejected
    Submitted --> Approved
    Submitted --> Rejected
    Rejected --> Submitted: correct & resubmit
    Submitted --> RejectedFinal
    Approved --> [*]
```

!!! info "Before you start"
    KYC profiles are limited per business account and the limit starts at 0. Ask Digitas to enable KYC profiles on your account. Every profile you create counts, including ones that failed to submit.

## Document requirements

The KYC provider checks every document against these rules. Share them with cardholders before they start.

| Document | Requirements |
|---|---|
| Identity document (`id_type` 1–4) | Shows the holder's **nationality** and a **photo**, and is **valid (not expired)**. All three are required. For passports, include the photo page and the signature page. |
| Proof of address | Usually only requested when the address cannot be found on a map or resolves only to a general area. Must show the address in **English (Latin) characters**, even if the rest of the document is in another language. |
| Selfie | May be requested as a photo of the holder **holding their ID**. |

!!! warning "Name must be readable in English"
    If the ID document does not show the holder's name in Latin characters, include an accepted document that does (for example a passport). Unreadable nationality or name details are a common reason for rejection.

!!! note "Review times"
    The KYC provider aims to complete most reviews within 0–3 business days. This is a target, not a guarantee — some profiles go to manual review and take longer. Wait for the `KYC-RESULT` webhook rather than promising cardholders a time.

!!! note "Required fields can change"
    The KYC provider sometimes makes optional fields mandatory (for example `source_of_fund`, `living_country` and `street` became mandatory in July 2026). Digitas updates the API validation and these docs when this happens; watch for announcements and keep your forms in sync.

## Recommended flow

1. Upload each document with `POST /api/kyc/upload-document` and keep the returned `file_id`s. *(Optional: you can also send files directly with the submit call.)*
2. Submit the profile with `POST /api/kyc/submit`.
3. Wait for the `KYC-RESULT` [webhook](webhooks.md) or poll `GET /api/kyc/profiles/{id}`.
4. When `status` is `1` (Approved), use the profile `id` as `kyc_submission_id` when [issuing cards](issuing-cards.md).

## Upload a document

`POST /api/kyc/upload-document` — `multipart/form-data`

| Field | Required | Rules |
|---|---|---|
| `services_id` | yes | A service that supports KYC |
| `bin` | yes | `product_code` of a product with `requires_kyc: true` assigned to your wallet |
| `document_type` | yes | `id_front`, `id_back`, `selfie` or `proof_of_address` |
| `document` | yes | Max 5 MB. Images: jpg, jpeg, png, bmp, gif, webp. `proof_of_address` also accepts pdf. |

```json
{ "statusCode": 200, "message": "Document uploaded successfully.", "data": { "file_id": "KYCFLc1c0ebb320260331135907" } }
```

Map the returned `file_id` to the submit field:

| `document_type` | Submit field |
|---|---|
| `id_front` | `id_front_file_id` |
| `id_back` | `id_back_file_id` |
| `selfie` | `selfie_file_id` |
| `proof_of_address` | `attachment_file_id` |

!!! warning "The document type is not stored with the file ID"
    Nothing checks that a file ID uploaded as `selfie` is sent as `selfie_file_id`. Keep track of which `file_id` belongs to which document on your side; sending one in the wrong field leads to a rejection during review.

!!! note "File IDs are reusable but tied to your account"
    A `file_id` can be reused on a later submission or resubmission by the same business account — useful when only one document needs replacing. File IDs from another account are rejected.

| Status | Message |
|---|---|
| 403 | `This action is only available for cards from supported services.` |
| 422 | `KYC document upload is not required for the selected BIN.` |
| 422 | `The selected BIN is not assigned to this wallet.` |
| 422 | `The selected document type does not allow this file format.` |
| 422 | `The KYC provider did not return a document file ID.` |
| 500 | The KYC provider could not be reached. Retry the upload later. |

## Submit a profile

`POST /api/kyc/submit` — `multipart/form-data`

| Field | Required | Rules / values |
|---|---|---|
| `label` | no | Your own reference, max 255 |
| `first_name`, `last_name` | yes | Letters, spaces, `'` and `-` only |
| `gender` | yes | `1` Male, `2` Female |
| `date_of_birth` | yes | `YYYY-MM-DD`, before today |
| `id_type` | yes | `1` Identity card, `2` Passport, `3` Driver's licence, `4` Residence permit |
| `id_number` | yes | Document number |
| `occupation` | yes | Integer 1–13 (see below) |
| `source_of_fund` | yes | Integer 1–10 (see below) |
| `nationality` | yes | ISO 3166-1 alpha-2, e.g. `PK` |
| `country_of_residence` | yes | ISO alpha-2 |
| `living_country` | yes | ISO alpha-2 |
| `email` | yes | **Unique per profile**, max **29** characters |
| `area_code` | yes | `+` and 1–4 digits, e.g. `+92` |
| `phone` | yes | Local number, 6–20 digits, no country code |
| `province` | no | |
| `city`, `postal_code`, `street`, `address` | yes | |
| `id_front` **or** `id_front_file_id` | yes | One of the two |
| `id_back` / `id_back_file_id` | no | |
| `selfie` / `selfie_file_id` | no | |
| `proof_of_address` / `attachment_file_id` | no | Image or PDF |

If you send both a file and its `*_file_id`, the file wins. File IDs must come from uploads made by your own account.

!!! warning "Email: unique and 29 characters at most"
    Each KYC profile needs an email address that has never been used for another KYC submission, and it must be **29 characters or fewer**. Many corporate addresses are longer — check this before your users fill in the rest of the form.

!!! warning "Send codes, not labels"
    `occupation`, `source_of_fund`, `gender` and `id_type` take the **numeric codes** listed on this page. Sending a label such as `"Salary"` is rejected. Build your dropdowns from the code tables and submit the code.

!!! warning "Countries must be ISO alpha-2 codes"
    `nationality`, `country_of_residence` and `living_country` accept two-letter codes only (`GB`, not `GBR`, `United Kingdom` or a numeric ID).

!!! note "How the phone number is submitted"
    Send `area_code` (for example `+44`) and `phone` (local digits) separately. When `living_country` is a country Digitas has a dialling code for, that country's code is used for verification instead of `area_code`, and any leading country digits or zeros are removed from `phone`. Your stored values are kept exactly as sent. Make sure the phone number belongs to the country in `living_country`.

!!! tip "Names must match the ID document"
    `first_name` and `last_name` allow only Latin letters, spaces, apostrophes and hyphens. Ask users to enter their name exactly as on the document; transliterate other scripts before submitting. Name mismatches are a common reason for rejection.

??? note "Occupation codes"
    | Code | Occupation |
    |---|---|
    | 1 | Government officials |
    | 2 | Government workers |
    | 3 | State-owned enterprise executives |
    | 4 | State-owned enterprise employees |
    | 5 | Private business owners and executives |
    | 6 | Private business employees |
    | 7 | NGO executives |
    | 8 | NGO employees |
    | 9 | Sole traders |
    | 10 | Retirees |
    | 11 | Students |
    | 12 | Unemployed |
    | 13 | Freelancers |

??? note "Source of funds codes"
    | Code | Source |
    |---|---|
    | 1 | Salary / employment income |
    | 2 | Pension / retirement benefits |
    | 3 | Financial support from immediate family |
    | 4 | Business profits |
    | 5 | Income from sole proprietorship |
    | 6 | Proceeds from personal investments |
    | 7 | Dividends / share distributions |
    | 8 | Loan proceeds |
    | 9 | Inheritance |
    | 10 | Donation / gift |

Success `200` — `"KYC profile submitted successfully."` with the profile in `data`.

### Submit errors

| Status | Where | Message | What to do |
|---|---|---|---|
| 422 | `errors.kyc` | `KYC profile limit reached. Contact admin.` | Ask Digitas to raise your profile limit |
| 422 | `errors.email` | `This email has already been used for a KYC submission. Use a unique email address for each KYC submission.` | Use a different email |
| 422 | `errors.kyc` | `One or more KYC document uploads could not be verified. Please upload the document again.` | Re-upload documents |
| 422 | `errors.kyc` | `The KYC provider rejected the submission: …` | Fix the data shown and [update](#update-and-resubmit) |
| 422 | `errors.kyc` | `Your KYC profile and documents were saved, but the KYC provider is currently unavailable. Please try again.` | [Update](#update-and-resubmit) later without changes |
| 422 | `errors.<field>` | Field validation messages | Fix the field |

!!! warning "Failed submissions still create a profile"
    When the KYC provider rejects or cannot be reached, the profile is **saved** (and counts toward your limit) but its ID is not in the error response. Call `GET /api/kyc/profiles`, find the newest profile with `local_status` `provider_rejected` or `provider_unavailable`, and resubmit it with the update endpoint instead of submitting a new one.

## Read profiles

- `GET /api/kyc/profiles` — all profiles, newest first, each with `active_cards_count`.
- `GET /api/kyc/profiles/{id}` — one profile with its linked cards. `404 "KYC profile not found."` if it is not yours. Each linked card has only `id`, `name`, `product_code`, `currency`, `status` and `created_at`; use [`GET /api/customer-cards`](managing-cards.md#list-cards) for full card details.
- `GET /api/kyc/profiles/{id}/documents/{document}` — downloads a stored document (`id-front`, `id-back`, `selfie`, `proof-of-address`). The `document_urls` object on a profile lists the available links.

!!! note "Document downloads return the file, not JSON"
    A successful response is the raw image or PDF with its own `Content-Type`. Only errors (`404 KYC document not found.`) use the JSON envelope. Like every other endpoint, the download requires your Bearer token, so `document_urls` links cannot be used directly in an `<img>` tag — proxy them through your backend.

!!! warning "Personal data in responses"
    Profile responses contain identity data. Do not log full response bodies, and show profiles only to staff who need them.

Key profile fields:

| Field | Meaning |
|---|---|
| `id` | Use as `kyc_submission_id` |
| `status` | Review status (see below). `null` until the provider accepts the profile. |
| `local_status` | Submission state: `draft`, `submitted`, `provider_rejected`, `provider_unavailable` |
| `provider_error` | Why the last submission failed, if it did |
| `reject_reasons` | Reasons given when `status` is Rejected |
| `card_limit` | Maximum active cards for this profile |
| `submitted_at`, `approved_at`, `rejected_at` | Timestamps |

| `status` | Meaning | Can issue cards | Can edit |
|---|---|---|---|
| `null` | Not yet accepted by the provider | No | Yes |
| 0 | Submitted | No | No |
| 1 | Approved | **Yes** | No |
| 2 | Rejected | No | Yes |
| 3 | Pending review | No | No |
| 4 | Rejected – final | No | No |
| 5, 6 | Account opening in progress | No | No |

!!! note "Phone and postal codes may come back as numbers"
    `area_code`, `phone` and `postal_code` can be returned as JSON numbers, losing the `+` and leading zeros. Keep the values you submitted rather than re-reading them from the API. See [Numbers in responses](../getting-started/responses-and-errors.md#numbers-in-responses).

## Update and resubmit

`POST /api/kyc/profiles/{id}/update` — same fields as submit, but every document is optional; omitted documents keep their existing files.

Allowed when the profile has not been accepted yet (`draft`, `provider_rejected`, `provider_unavailable`) or was rejected with `status` 2.

!!! warning "Approved and in-review profiles cannot be changed"
    Once a profile is submitted and approved or under review, you cannot edit it — for example to update an address. Create a new profile instead (this uses another slot of your KYC profile allowance).

!!! note "Field changes are saved even if resubmission fails"
    If the update fails at the KYC provider, the corrected fields are still saved on the profile. Fix any remaining problem and call update again; you do not need to resend unchanged documents.

| Status | Message |
|---|---|
| 200 | `KYC profile resubmitted successfully.` |
| 403 | `This KYC profile cannot be edited.` |
| 404 | `KYC profile not found.` |
| 422 | Same as submit |
