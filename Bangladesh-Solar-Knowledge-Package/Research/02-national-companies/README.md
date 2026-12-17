# 02 — National Companies

Bangladeshi manufacturers, importers, distributors, wholesalers and large EPCs — who they are, what they actually sell, how to reach them, and how far the evidence goes.

**Access date:** 2026-12-13 · **Coverage:** 21 companies · **Confidence:** 17 VERIFIED, 4 PARTIALLY VERIFIED

## Files

| File | What it is |
|---|---|
| [`company-database.csv`](company-database.csv) | The dataset. One row per company, 18 fields: type, website, Facebook, phone, email, address, city, brands, product focus, dealership programme, published BDT prices, warranty claim, contact source URL, prices source URL, confidence, notes, access date. |
| [`major-companies.md`](major-companies.md) | The analysis. Top-12 ranking, who controls each channel, manufacturer vs assembler vs trader, supplier/partner shortlist, red flags, excluded entities, the BDT price evidence, numbered sources, and what could not be verified. |

## Method in brief

1. **Official site first.** Homepage → contact page → product/price page.
2. **Facebook / directory only when the site fails.** ENF Solar, Bangladesh business directories, LinkedIn and trade press. Those rows are tagged **PARTIALLY VERIFIED** and say so in the notes.
3. **No invention.** If a field could not be read from a fetched page it says `NOT FOUND`. Phone numbers were never inferred from a pattern, and no address was copied from memory.
4. **Every contact has a URL.** `contact_source` is the exact page the phone/email/address came from; `prices_source` is the page the BDT figures came from.
5. **Sellers only.** Companies verified as pure IPPs or non-solar businesses were removed from the dataset and listed with reasons in `major-companies.md` §6.

## How to read the confidence column

| Tag | Meaning here |
|---|---|
| **VERIFIED** | Contact details read from the company's own live website (or multiple corroborating sources) on 2026-12-13. |
| **PARTIALLY VERIFIED** | Contact details came from a directory, a group-level page, or a stale site. Usable as a lead, must be confirmed by phone. |
| **UNVERIFIED** | Encountered but unconfirmed. None of the 21 rows are in this state; such leads were dropped rather than listed. |

## What this folder deliberately does not claim

- That any "manufacturer" makes solar cells — none in Bangladesh do; they assemble imported cells.
- That any company's dealer programme, margin, MOQ or credit terms are known — not one publishes them.
- That published warranty terms are honoured — only Walton states precise terms.
- That stock, lead times or capacity utilisation are real — all such labels are the companies' own claims.

## Main gaps (detail in `major-companies.md` §10)

- No dealer/wholesale terms for any company; must be collected by phone or visit.
- No factory verification; manufacturing capacity claims are unconfirmed.
- Parasol Energy and Electro Solar Power have no reliable official web presence.
- Warranty honouring, branch counts, revenue and market share are unknown.
- Conglomerates with possible solar arms (Deshbandhu, PRAN-RFL, Akij) remain unverified and are excluded.

## Related workstreams

- `../04-international-suppliers/` — the panel/inverter/battery makers these companies import from.
- `../06-pricing-sourcing/` — local price vs direct China import, using the Walton and DeshSolar price points here as the local benchmark.
- `../08-warranty-aftersales/` — turns the warranty column into a real comparison.
- `../10-field-research/` — the calls and visits needed to close every gap above.
