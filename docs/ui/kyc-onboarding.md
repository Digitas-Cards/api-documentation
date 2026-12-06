# Cardholder onboarding (KYC)

**Who uses it:** your employee or customer who will hold a card on a KYC-required product, or your admin entering details on their behalf.

**Outcome:** an approved KYC profile ID you store against your user, ready for [card issuance](card-issuance.md).

## Screen flow

```mermaid
flowchart LR
    A[1. Personal details] --> B[2. Contact & address]
    B --> C[3. Identity document]
    C --> D[4. Selfie & proof of address]
    D --> E[5. Review & submit]
    E --> F{Result}
    F -- submitted --> G[Under review]
    F -- 422 --> E
    G -- KYC-RESULT Approved --> H[Get your card]
    G -- Rejected --> A
```

## Step 1 — Personal details

| UI control | API field | Notes |
|---|---|---|
| First name / Last name | `first_name`, `last_name` | Latin letters, spaces, `'` and `-` only. Validate as they type. Match the ID document exactly. |
| Gender (select) | `gender` | Male = `1`, Female = `2` |
| Date of birth (date picker) | `date_of_birth` | Max date = yesterday |
| Nationality (country picker) | `nationality` | Send ISO alpha-2 (`GB`), display country names |
| Occupation (select) | `occupation` | 13 options — see [codes](../guides/kyc.md#submit-a-profile) |
| Source of funds (select) | `source_of_fund` | 10 options |

## Step 2 — Contact and address

| UI control | API field | Notes |
|---|---|---|
| Email | `email` | **Max 29 characters** and unique per profile. Tell the user up front. |
| Phone (country-code + number widget) | `area_code`, `phone` | Use a phone input library (e.g. intl-tel-input). Send `area_code` as `+44` and `phone` as local digits without the country code or spaces. |
| Country of residence | `country_of_residence` | alpha-2 |
| Country currently living in | `living_country` | alpha-2; default to residence |
| Street, Address, City, Postal code | `street`, `address`, `city`, `postal_code` | Required |
| Province / state | `province` | Optional |

!!! warning "Set `maxlength=29` on the email field"
    Longer addresses are rejected only after the user has filled in the whole form. Enforce the limit in the input and explain it in helper text.

!!! note "Keep the phone split client-side"
    Store `area_code` and `phone` exactly as the user entered them in your own database. They may come back from the API as numbers without the `+` or leading zeros.

## Step 3 — Identity document

| UI control | API field |
|---|---|
| Document type: ID card / Passport / Driving licence / Residence permit | `id_type` `1`–`4` |
| Document number | `id_number` — label it **Passport No.** when Passport is chosen |
| Front photo | `id_front` → upload → `id_front_file_id` |
| Back photo | `id_back` → `id_back_file_id` (hide for passports) |

!!! tip "Show the document rules on this step"
    Before capture, tell the user the document must show their **nationality**, a **photo**, and be **unexpired**; passports need the photo and signature pages. See [Document requirements](../guides/kyc.md#document-requirements).

## Step 4 — Selfie and proof of address

- Selfie camera capture → `selfie_file_id`.
- Proof of address (utility bill, bank statement; image or PDF) → `attachment_file_id`. Tell users the address must appear in English characters.
- Selfie: if requested, ask the user to hold their ID next to their face.

!!! tip "Help users take usable photos"
    Show a frame overlay for ID capture, ask for all four corners to be visible, and warn about glare and blur before upload. Poor images are a common reason for rejection and cost a resubmission.

**Upload as soon as each file is picked** (via your backend → `POST /api/kyc/upload-document`) and keep the `file_id`. This gives instant feedback on bad formats and makes the final submit fast. Client-side checks: max 5 MB; jpg, png, webp, gif, bmp; PDF only for proof of address.

## Step 5 — Review and submit

Show a summary, a consent checkbox, then submit (`POST /api/kyc/submit` with all fields + file IDs).

| Response | UI |
|---|---|
| `200` | "Thanks — we're verifying your details." Save profile `id` and `status`. |
| `422` with `errors.<field>` | Jump to the step containing the field and show the message inline. |
| `422` `errors.email` (already used) | Highlight email: "Use a different email for this cardholder." |
| `422` provider rejected / unavailable | Show the message. Your backend should find the saved profile (`GET /api/kyc/profiles`) and offer **Try again**, which calls the update endpoint — never create a second profile. |
| `422` profile limit reached | "We can't verify new cardholders right now. Please contact support." Alert your ops team. |

!!! danger "Don't let users create duplicate profiles"
    Every submission, including failed ones, uses one of your limited KYC profile slots. Disable the submit button after the first click, and route **Try again** to the update endpoint for the saved profile.

## Under review screen

- Status pill: **Under review**. Explain that verification usually needs manual review.
- Update automatically from the `KYC-RESULT` webhook ([Real-time updates](real-time-updates.md)).

!!! note "Don't promise a turnaround time"
    Review can be automatic or manual and timing varies. Avoid "you'll be verified in minutes" copy; say you will notify the user when it's done.

| `status` | Screen |
|---|---|
| 1 Approved | "You're verified" → **Get card** button |
| 2 Rejected | List `reject_reasons`, button **Fix and resubmit** opens the form prefilled (update endpoint) |
| 4 Rejected final | "We couldn't verify you. Contact support." No resubmit button |
| 0, 3, 5, 6 | Under review |

## Admin variant

For back-office users onboarding many cardholders, show a table from `GET /api/kyc/profiles` with columns *Label · Name · Status · Active cards / limit · Submitted at* and filters by status. Use `label` for your internal reference (employee ID).
