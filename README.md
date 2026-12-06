# Digitas Cards Developer Docs

Source for the Digitas Cards API documentation site (MkDocs Material), published to GitHub Pages at https://digitas-cards.github.io/api-documentation/ by `.github/workflows/deploy-docs.yml` on every push to `main`. Pull requests get a strict build check.

## Local preview

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/mkdocs serve
```

Open http://127.0.0.1:8000.

## Structure

- `docs/getting-started/` – overview, auth, errors, quickstart
- `docs/guides/` – endpoint guides
- `docs/ui/` – UI implementation use cases for client product teams
- `docs/operations/` – playbooks for Digitas operations
- `docs/reference/` – endpoint index and OpenAPI explorer
- `docs/assets/openapi.json` – copied from `digitas-laravel/storage/api-docs/api-docs.json`

## Updating the OpenAPI spec

In `digitas-laravel` run `php artisan l5-swagger:generate`, then copy `storage/api-docs/api-docs.json` to `docs/assets/openapi.json`.

## Branding

Logo, favicon and colours come from the digitascards.com site (`digitas-laravel/public/front`). Theme overrides live in `docs/assets/extra.css`.

## Writing rules

- Describe behaviour as the code implements it.
- Keep wording provider-neutral: refer to "card products", "the KYC provider" or "the card issuer", never internal provider names or IDs.
- Never include real credentials, card numbers or customer data in examples.
