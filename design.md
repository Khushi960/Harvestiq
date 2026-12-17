# Design Document: Did Girna Valley FPC pay members the market price?

**Client:** Swati Pawar, CEO, Girna Valley Farmer Producer Company Ltd.
**Status:** Revised draft, awaiting approval

Items marked (TBC) are assumptions to be confirmed against the requirements and transaction files.

## 1. Data flow

Inputs are 12 monthly transaction files from the company and daily Agmarknet prices for the same year, crops and markets.

1. Load each file unchanged and tag every row with its file name and row number.
2. Standardise dates, crop names and units (quintal and ₹ per quintal).
3. Convert bags to quintals, identify members, then set aside invalid or duplicate rows with a reason.
4. Match each valid purchase or sale to its reference price (section 5).
5. Produce the comparison, exceptions and summary tables.

Tools: Polars (cleaning), Pandera (checks), DuckDB (tables), PyArrow (Parquet).

## 2. Tables and how they are built

| Table | One row per | Main columns (TBC) | Built from |
|---|---|---|---|
| transactions_raw | source file row | source_file, row_number, original columns | The 12 files, unchanged |
| transactions_clean | valid purchase or sale | txn_id, date, txn_type, buy_point, sale_market, member_code, mobile, crop, season, grade, bag_type, bags, bag_kg, quantity_qtl, rate, amount, chawl, source_file, row_number | Raw rows that pass the checks |
| market_prices_clean | date, market, crop, variety, grade | min_price, max_price, modal_price | Agmarknet downloads for Lasalgaon and Pimpalgaon |
| price_comparison | valid purchase or sale | txn_id, txn_type, market, price_date, price_basis, reference_price, rate, difference, result, match_status | Clean rows joined to clean prices |
| exceptions | rejected or flagged row | source_file, row_number, reason | Rows that fail a check or need listing |
| summary | month, crop and transaction type | quantity, amount, market_value, difference, coverage | Totals from price_comparison |

**Reference market:** Lasalgaon for all purchases. Pimpalgaon only for sales made there. Export (direct) sales are compared with the Lasalgaon maximum on the sale day.

**Date matching:** use the price on the transaction date. For non-export rows with no price that day, use the latest one from the previous 3 days and flag it (assumption A1). Otherwise mark the row unmatched.

**Bag weight:** 50 kg per bag, except Gonya at the Deola centre, which is a 45 kg jute sack. Deola rows are identified by the buy point. Quantity in quintals = bags × bag kg ÷ 100.

**Blank chawl:** Rabi purchases from April to June with a blank chawl went to storage, split across chawls in proportion. They are labelled "unassigned chawl".

**Member identity:** use the member code. If missing, match by mobile number. If that is not possible, list the row. Names alone are never used to match.

## 3. How every row is accounted for

Each source row is identified by file name and row number and ends in exactly one group.

| Group | Meaning |
|---|---|
| Matched | Valid purchase or sale with a reference price |
| Unmatched | Valid purchase or sale with no suitable reference price |
| Duplicate | Repeat of a sale already counted |
| Excluded | Missing or invalid values, or a non-sale line such as a header or total |

For every file: **source rows = matched + unmatched + duplicate + excluded**. The run stops if this does not balance. No row is dropped silently.

## 4. Checks

- All 12 files are loaded, and row counts and amount totals agree with the source files.
- Transaction IDs are unique.
- Quantity and rate are greater than zero.
- Quantity × rate equals the amount, allowing for rounding and recorded deductions.
- All dates fall within the reporting year.
- Gonya rows at Deola use 45 kg; all other bags use 50 kg.
- No member is matched by name only; a mobile number shared by two members is listed, not matched.
- Market prices satisfy minimum ≤ modal ≤ maximum.
- The join does not create extra copies of any row.
- A sample of comparisons is verified by hand against Agmarknet.

## 5. Measures

| Measure | Definition |
|---|---|
| Reference price, export sales | Lasalgaon maximum on the sale day |
| Reference price, other rows | Top grade to maximum, middle grade to modal, lowest grade to minimum (assumption A2) |
| Difference per quintal | rate − reference price |
| Difference in ₹ | difference per quintal × quantity_qtl |
| Overall difference % | (amount − market value) ÷ market value × 100, matched rows only, purchases and sales reported separately |
| Result | Above, At or Below market; At means within ±1% (assumption A3) |
| Coverage | matched quantity ÷ valid quantity |

Market value is reference price × quantity. Rates are compared on the same basis, before or after deductions (TBC).

## 6. Source of public market data

Prices come from Agmarknet (agmarknet.gov.in), the Government of India's agricultural marketing portal, which reports daily minimum, maximum and modal prices by market and commodity. Each downloaded file is kept unchanged, with the download date, markets, crops and date range recorded.

## 7. Risks

| Risk | Effect | How we handle it |
|---|---|---|
| No price on some days or markets | Sales cannot be compared | 3-day fallback, flagged; report coverage |
| Crop, variety or grade names differ | Wrong or missed matches | Mapping table for client review |
| Mixed units | Large price errors | Convert to quintal and check for outliers |
| Unclear deductions | Payments look too low or high | Confirm the basis before comparing |
| Wrong reference market | Misleading conclusion | Apply the Lasalgaon and Pimpalgaon rule and show the market in results |
| Member data is sensitive | Privacy exposure | Use mobile numbers only for matching, show member codes in outputs and keep client files out of the public repository |

## 8. First slice and approval

The first slice covers one month and one crop, from input to comparison. We will not build past it until the client approves this document.

Questions for approval:

1. Which grade names do your files use, and which price should each one be compared with?
2. Is the rate recorded before or after deductions such as commission and transport?
3. Which reporting year and report format do you need?

## 9. Decision log

| No. | Assumption | Status |
|---|---|---|
| A1 | The 3-day price fallback applies to non-export rows only; export sales use the sale day or stay unmatched | To confirm |
| A2 | Top, middle and lowest grades compare with the maximum, modal and minimum price | To confirm |
| A3 | A difference within ±1% counts as At market | To confirm |
| A4 | "Gonya" is identified from the bag type in the files | To confirm |
| A5 | Unassigned chawl quantities are reported as one group, not re-split by us | To confirm |
| A6 | A blank chawl outside Rabi April to June is listed in exceptions but still price-compared | To confirm |
| A7 | Rows with no member code and no mobile match are listed and still price-compared | To confirm |

**Approval received on:** ______
