# Appendices

> Access date 2026-12-13. This folder holds the working material behind the report: consolidated data, calculation notes, the glossary, and the verification procedures the field phase should follow.

## Contents

| File | What it is |
|---|---|
| [`data/master-contact-list.csv`](data/master-contact-list.csv) | All 83 named organisations from workstreams 02–04 in one table: 21 national, 30 local, 32 international. Same fields, so they can be sorted and filtered together. |
| [`data/`](data/) | Working data directory. The master list is generated from the three source databases in `02-`, `03-` and `04-`; those remain the authoritative versions with their own notes. |
| [`calculation-notes.md`](calculation-notes.md) | The arithmetic behind the two models: full landed-cost chain for one 40HQ, the duty-regime comparison, the financial model's revenue/cost/tax chain, string sizing, battery sizing and O&M pricing. Every number can be reproduced by hand. |
| [`supplier-verification-checklist.md`](supplier-verification-checklist.md) | Step-by-step procedure for qualifying a supplier and a product before money leaves the country: documents to demand, SREDA lookup, serial checks, LC practice, red flags. |
| [`limits-and-assumptions.md`](limits-and-assumptions.md) | One-page statement of what this study is and is not, so a reader does not mistake planning scenarios for forecasts. |
| [`../00-project/glossary.md`](../00-project/glossary.md) | Acronyms and terms used across the project (IPS, NEM, SREDA, SRO, TOPCon, LC, C&I…). |
| [`../00-project/source-register.csv`](../00-project/source-register.csv) | The canonical source list, 204 rows, with the `cited_as` column mapping document-local IDs (MKT-16, POL-11, T-08…) to the register row. IDs that point to another project document rather than an external URL (PT-08, INV-05/06, BAT-06/07, BOS-09/10) have no row. |

## How `master-contact-list.csv` was built

It is a mechanical merge, not new research:

| Column | National (02) | Local (03) | International (04) |
|---|---|---|---|
| `entity` | company_name | business_name | manufacturer |
| `phone`, `email` | as published | phone only | not applicable |
| `address` | registered address | area / market | Bangladesh distributor |
| `published_prices` | published_prices_bdt | indicative_prices_bdt | public_price_indication |
| `confidence` | row confidence | row confidence | row confidence |

No row was added, removed or re-scored in the merge. Counts: 21 + 30 + 32 = 83.

**Known limitations carried over from the source databases:** phone numbers are as published, not dialled; local prices are asking prices, not quotes; international rows describe the manufacturer and its *claimed or documented* Bangladesh channel, not a commercial offer. Where a field was unavailable it is blank rather than guessed.
