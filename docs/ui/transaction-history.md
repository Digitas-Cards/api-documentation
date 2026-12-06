# Transaction history

## List layout

| Column | Field(s) | Display |
|---|---|---|
| Date | `created_at` | Local time of the viewer |
| Description | `merchant_name` or `description`, else a label from `transaction_type` (e.g. "Card top-up" for `CARD LOAD`) | |
| Card | `cards_id` → your stored card name / last 4 | |
| Amount | `final_amount` + `currency_code`; `transaction_amount` + `transaction_currency` as secondary line when currencies differ | Red for `DEBIT`, green for `CREDIT` |
| Status | `type` + `status` | See below |

## Status mapping

| Condition | Badge |
|---|---|
| `type = TRANSACTION_INFO`, `status = APPROVED` | Pending |
| `status = DECLINED` | Declined (show `decline_reason` on tap) |
| `transaction_type = Reversal` / `status = REVERSED` | Reversed |
| `type = SETTLEMENT_INFO`, `transaction_type = Expense` | Posted |
| `transaction_type = Refund` | Refund |
| `CARD LOAD` / `CARD UNLOAD` / `TOPUP` | Completed |
| `status = FAILED` | Failed |

## Filters

Map UI filters to query parameters: card → `cards_id`, date range → `start_date`/`end_date` (convert to UTC `Y-m-d H:i:s`), money in/out → `operation_type`, currency → `currency_code`, category → `type`.

## Paging

Use **infinite scroll / Load more** driven by `meta.has_more_pages`, not numbered pages (no total is returned). Only 10 pages (500 rows) are reachable per filter set; after page 10, show "Narrow the date range to see older transactions".

!!! warning "Pending items are replaced, not updated"
    When a purchase settles, its pending row disappears from the API and a posted row with a different `id` appears. If you cache transactions, remove pending rows whose `transaction_id` matches a settlement's `authorization_id`, or the purchase will show twice.

## Detail drawer

Merchant, MCC, country, original amount, fee breakdown (decode `fee_details`), reference (`transaction_id`), decline reason, timestamps.

## Export

For statements, have your backend page through `GET /api/transactions` month by month and build the CSV/PDF server-side.

!!! warning "Busy cards need smaller windows"
    If a single month has more than 500 transactions, page 10 will still report `has_more_pages: true`. Split that month into weeks or days and fetch again, or the statement will be incomplete.

!!! danger "Neutralise spreadsheet formulas"
    Merchant names and descriptions come from third parties. When writing CSVs, prefix any cell that starts with `=`, `+`, `-` or `@` with a single quote so it cannot run as a formula in Excel.
