# Bangladesh Solar Business Research

**Project ID:** Bangladesh Solar Business Research
**Created:** 2026-12-13
**Status:** Desk research complete (2026-12-13) → see [`INDEX.md`](INDEX.md) for the dashboard and [`12-final-strategy/final-feasibility-report.md`](12-final-strategy/final-feasibility-report.md) for the verdict
**Owner:** Business development / investor review

## Mission

Determine — with evidence — whether a solar energy business in Bangladesh is financially worthwhile, and if so, which model (retail, distribution, import/wholesale, EPC/installation), which products, which suppliers, which customers and how much capital it requires.

## Scope

- Bangladesh market size, demand, segments, policy and regulation
- National companies, distributors, local sellers and installation businesses
- International manufacturers (panels, inverters, batteries) and their real presence in Bangladesh
- Product technology and climate suitability
- Local purchase vs. direct China import, full landed-cost economics
- Technical operations, maintenance, failures, repairability
- Warranty and after-sales reality in Bangladesh
- Financial feasibility (small / medium / large scenarios) with a working spreadsheet
- Risks, field-research plan and final Go/No-Go strategy

## Evidence standards

Every factual claim is tagged:

| Tag | Meaning |
|---|---|
| **VERIFIED** | Confirmed on a primary source (manufacturer, government, official distributor) or two independent credible sources, URL recorded |
| **PARTIALLY VERIFIED** | Single credible source, or secondary source consistent with primary but not fully cross-checked |
| **UNVERIFIED** | Claim encountered but not confirmed; treat as a lead only |
| **ESTIMATED** | Analyst calculation or assumption, clearly derived and labelled |

Prices record the **access date**. Contacts record the **exact source URL**. Nothing is invented. Gaps are stated explicitly in [`00-project/open-questions.md`](00-project/open-questions.md).

> **Important limitation:** This desk research cannot replace field verification. Phone numbers, dealer margins, stock availability and warranty behaviour must be confirmed by direct calls/visits (see `10-field-research/`). All prices are volatile — Bangladesh's solar market moved sharply in 2024–2026 due to currency, duty and global module-price changes.

## How to navigate

Start at [`INDEX.md`](INDEX.md). The folder numbers match the 12 research workstreams. Raw data lives in CSV/XLSX under each section's `data/` or `models/` folder; narrative analysis lives in Markdown.

## Reproducing the financial model

`09-financial-feasibility/models/solar_financial_model.xlsx` contains live formulas (no hardcoded results). Each scenario sheet has a yellow **DRIVERS** block — change those cells and the month-by-month Year 1, the 3-year summary and the Summary sheet all recalculate. The **Sensitivity** sheet flexes price and volume on the medium case. For the import side, `06-pricing-sourcing/models/landed_cost_model.xlsx` has an **Inputs** sheet (FX, FOB, freight, duty regime, valuation floor) that drives every tier and the 40HQ breakdown. Both workbooks are verified by recalculating in LibreOffice, not by trusting cached values.

## Disclaimer

This is a feasibility study, not investment, legal, tax or engineering advice. Verify duties, VAT, company registration, import permits and warranty terms with a licensed Bangladeshi consultant, customs broker and the relevant authority before committing capital.
