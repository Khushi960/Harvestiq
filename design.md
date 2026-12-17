# Design Document

## Did Girna Valley FPC pay its members the market price?

| | |
|---|---|
| **Client** | Swati Pawar, CEO, Girna Valley Farmer Producer Company Ltd. |
| **Prepared by** | Varshini A and team |
| **Version** | 2.0 (revised after client review) |
| **Status** | Revised draft, awaiting client approval |

Items marked (TBC) are assumptions to be confirmed against the requirements and transaction files.

---

## 1. Purpose and scope

This document describes how we will test whether the company paid its members the market price. It covers the data flow, tables, rules, measures, checks, risks and decisions. Build work does not go past the first data slice until the client approves this document.

## 2. Data sources

| Source | Description | Use |
|---|---|---|
| Company transaction files | 12 monthly files | Purchases from members and sales |
| Agmarknet prices | Daily public prices for the same year, crops and markets | Market benchmark |

Public market data is only read. It is never edited or cleaned.

## 3. Data flow

1. Load each company file unchanged and tag every row with its file name and row number.
2. Standardise dates, crop names and units (quintal and ₹ per quintal). This applies to the company files only.
3. Convert bags to quintals and identify members.
4. Set aside invalid or duplicate rows, each with a reason.
5. Compare each transaction with the market price and write the output tables.

## 4. Tables

| Table | Contents |
|---|---|
| raw_transactions | Every row of the 12 files, unchanged, with file name and row number |
| clean_transactions | Valid rows after standardising and bag conversion |
| set_aside_rows | Invalid or duplicate rows, each with a reason |
| exceptions | Rows with no member code and no mobile number |
| market_prices | Agmarknet daily prices, read only |
| results | Each transaction compared with the market price |

## 5. Business rules

| Rule | Treatment |
|---|---|
| Bag weight | 50 kg per bag. Exception: rows with buy point Deola centre and bag type "Gonya" use 45 kg (jute sacks). Deola rows are identified by the buy point. |
| Market | Lasalgaon for all purchases. Pimpalgaon only for sales made there. |
| Member matching | Member code first. If blank, match by mobile number where present. Otherwise list the row in exceptions. Never match by name only. |
| Blank chawl | Rabi purchases from April to June with a blank chawl went to storage. They are split across chawls in proportion (TBC: by quantity stored per chawl) and labelled "unassigned chawl". |

## 6. Grades

- A grade rows are handled separately from all other grades, because exporters buy only A grade.
- Export (direct) sales are compared with A grade only.
- No grade is compared with the modal price alone. Each grade is compared with the Lasalgaon price for the same grade on the same day, shown against the minimum to maximum range (TBC).

## 7. Measures

| Measure | Definition |
|---|---|
| Export (direct) sales | Sale price compared with the Lasalgaon maximum price on the sale day, not the modal price |
| Other transactions | Price paid compared with the same-day market price for the same crop and grade (TBC) |
| Price difference | ₹ per quintal and %, per transaction and per member |

## 8. Checks

| Check | Pass condition |
|---|---|
| Row accounting | Every row of the 12 files ends in exactly one place: used, set aside with a reason, or listed as an exception. Used + set aside + exceptions = total rows loaded. |
| Quantity | Quantities after bag conversion match the source totals |
| Completeness | No transaction has a missing date, crop or price after standardising |

## 9. Risks

| Risk | Handling |
|---|---|
| Missing member codes and mobile numbers | Listed in the exceptions table for client review |
| Agmarknet has no price for some days or grades | Flagged in results, not filled in |
| Blank chawl split is an estimate | Labelled "unassigned chawl" and documented |
| Crop and grade names differ between files and Agmarknet | Standardised for company files, mapping recorded |

## 10. Decision log

| # | Decision |
|---|---|
| 1 | Bag weight is 50 kg, and 45 kg for Gonya in Deola centre. |
| 2 | Blank chawl rows are split in proportion and labelled "unassigned chawl". |
| 3 | Members are matched by code, then mobile number, then exceptions list. No name-only matching. |
| 4 | Lasalgaon is used for all purchases. Pimpalgaon is used only for sales made there. |
| 5 | A grade is handled separately because exporters buy only A grade. Other grades are compared with their own grade price and range, never the modal price alone. |
| 6 | Export sales are compared with the Lasalgaon maximum on the sale day. |
| 7 | Public market data is read only, never edited or cleaned. |
| 8 | Every row is counted as used, set aside or an exception, and the totals are checked. |

## 11. Approval

Build work past the first data slice is paused until the client approves or gives written OK.

| | |
|---|---|
| **Sent to client on** | [date] |
| **Approved by** | |
| **Approval date** | |
