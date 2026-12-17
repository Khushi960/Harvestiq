# Design Document: Did Girna Valley FPC pay members the market price?

**Client:** Swati Pawar, CEO, Girna Valley Farmer Producer Company Ltd.
**Status:** Revised draft, awaiting approval

Items marked (TBC) are assumptions to be confirmed against the requirements and transaction files.

## 1. Data flow

Inputs are 12 monthly transaction files from the company and daily Agmarknet prices for the same year, crops and markets.

1. Load each file unchanged and tag every row with its file name and row number.
2. Standardise dates, crop names and units (quintal and ₹ per quintal). This applies to the company files only.
3. Convert bags to quintals, identify members, then set aside invalid or duplicate rows with a reason.
4. Compare each transaction with the market price and write the output tables.

Public market data (Agmarknet) is only read. It is never edited or cleaned.

## 2. Tables

- raw_transactions: every row of the 12 files, unchanged, with file name and row number.
- clean_transactions: valid rows after standardising and bag conversion.
- set_aside_rows: invalid or duplicate rows, each with a reason.
- exceptions: rows with no member code and no mobile number.
- market_prices: Agmarknet daily prices, read only.
- results: each transaction compared with the market price.

## 3. Rules

**Bag weight:** 50 kg per bag. Exception: rows with buy point Deola centre and bag type "Gonya" use 45 kg (jute sacks). Deola rows are identified by the buy point.

**Market:** Lasalgaon is used for all purchases. Pimpalgaon is used only for sales made there.

**Members:** match by member code. If the code is blank, match by mobile number where present. Otherwise list the row in exceptions. Never match by name only.

**Blank chawl:** Rabi purchases from April to June with a blank chawl went to storage. Split them across chawls in proportion (TBC: by quantity stored per chawl). Label them "unassigned chawl".

## 4. Grades

- A grade rows are handled separately from all other grades, because exporters buy only A grade.
- Export (direct) sales are compared with A grade only.
- No grade is compared with the modal price alone. Each grade is compared with the Lasalgaon price for the same grade on the same day, shown against the minimum to maximum range (TBC).

## 5. Measures

- Export (direct) sales: the sale price is compared with the Lasalgaon maximum price on the sale day, not the modal price.
- Other sales and purchases: price paid compared with the same-day market price for the same crop and grade (TBC).
- Difference in ₹ per quintal and in %, per transaction and per member.

## 6. Checks

- Row accounting: every row of the 12 files ends in exactly one place: used, set aside with a reason, or listed as an exception. Used + set aside + exceptions must equal the total rows loaded.
- Quantities after bag conversion match the source totals.
- No transaction has a missing date, crop, or price after standardising.

## 7. Risks

- Missing or blank member codes and mobile numbers.
- Agmarknet may have no price for some days or grades.
- Blank chawl split is an estimate.
- Crop and grade names may differ between the files and Agmarknet.

## 8. Decision log

- Bag weight: 50 kg, and 45 kg for Gonya in Deola centre.
- Blank chawl: split in proportion and labelled "unassigned chawl".
- Members: code, then mobile number, then exceptions list. No name-only matching.
- Market: Lasalgaon for all purchases, Pimpalgaon only for sales made there.
- Grades: A grade handled separately because exporters buy only A grade. Other grades are compared with their own grade price and range, never the modal price alone.
- Export sales: compared with the Lasalgaon maximum on the sale day.
- Public data: read only, never edited or cleaned.
- Row accounting: every row is counted as used, set aside, or an exception, and the totals are checked.

Build does not go past the first data slice until the client approves.
