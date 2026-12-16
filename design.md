# Design Document: Did Girna Valley FPC pay members the market price?

**Client:** Swati Pawar, CEO, Girna Valley Farmer Producer Company Ltd.
**Status:** Draft, awaiting approval
**Sent to client on:** ______
**Approval / written OK received on:** ______

> Column names and rules marked (TBC) are assumptions to confirm against the requirements document and transaction files.

## Data flow

- **Input files:** 12 monthly transaction files from the client, plus Agmarknet daily market prices for the same year, crops and markets.
- **Cleaning steps:** combine the months; standardise dates, crop names and units (to quintal and ₹/quintal); flag duplicates and missing or invalid values; match each transaction to a market price.
- **Output tables:** clean transactions, clean market prices, price comparison, exceptions, summary.

**Tools:** Polars (cleaning), Pandera (checks), DuckDB (tables), PyArrow (Parquet files).

**First data slice:** one month and one crop, from input to comparison. No build work goes beyond this until approval or written OK is received.

## Tables

| Table | One row per | Main columns (TBC) |
|---|---|---|
| `transactions_clean` | member sale | txn_id, date, member_id, crop, variety, grade, quantity_qtl, rate_paid, amount_paid, source_file |
| `market_prices_clean` | date, market, crop, variety, grade | date, market, crop, variety, grade, min_price, max_price, modal_price |
| `price_comparison` | matched sale | txn_id, market, price_date, modal_price, rate_paid, difference, result |
| `exceptions` | problem found | source_file, row_number, issue |
| `summary` | month and crop | quantity, amount_paid, market_value, difference, percent_matched |

**Matching rule (TBC):** same date, crop and variety at the client's chosen reference market. If there is no price that day, use the latest one from the previous 3 days and flag it. Otherwise mark the sale "unmatched".

## Measures

- **Market price:** Agmarknet modal price, ₹/quintal (TBC)
- **Difference per quintal:** rate_paid − modal_price
- **Difference in ₹:** difference per quintal × quantity_qtl
- **Overall difference %:** (total paid − total market value) ÷ total market value × 100, on matched sales only
- **Result:** Above, At or Below market (At = within ±1%, TBC)
- **Coverage:** matched quantity ÷ total quantity

## Checks

- All 12 files are loaded, and row counts and totals match the source files.
- No duplicate transaction IDs.
- Quantity and rate are greater than zero.
- quantity × rate equals amount paid, allowing for rounding and recorded deductions.
- All dates fall within the reporting year.
- min_price ≤ modal_price ≤ max_price.
- Unmatched and excluded rows are counted and reported, never silently dropped.
- A few sample comparisons are verified by hand against Agmarknet.

## Questions for approval

1. Which market(s) should count as the market price?
2. Should we compare against the modal price?
3. Is the rate paid before or after deductions such as commission and transport?
4. Which reporting year and report format do you need?
