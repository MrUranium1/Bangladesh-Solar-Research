# Central Index & Research Dashboard

> Last updated: 2026-12-13 · Desk research complete · Field phase not started
> **Start here:** [`12-final-strategy/final-feasibility-report.md`](12-final-strategy/final-feasibility-report.md) — verdict and the eleven answers.
> **How to read the evidence:** [`00-project/methodology.md`](00-project/methodology.md) · **What is still unknown:** [`00-project/open-questions.md`](00-project/open-questions.md)

## Research status

| # | Workstream | Deliverables | Status | Confidence | Notes |
|---|---|---|---|---|---|
| 01 | Market research | [Overview](01-market-research/01-market-overview.md) · [Demand](01-market-research/02-demand-and-growth.md) · [Segments](01-market-research/03-customer-segments.md) · [Policy](01-market-research/04-policy-and-regulation.md) · [Opportunities](01-market-research/05-opportunities.md) | 🟢 Complete | Mixed | Capacity totals conflict by ±300 MW; reported, not averaged |
| 02 | National companies | [Database](02-national-companies/company-database.csv) · [Analysis](02-national-companies/major-companies.md) | 🟢 Complete | 17 VERIFIED / 4 PARTIALLY | 21 companies; only 2 publish BDT prices |
| 03 | Local & small businesses | [Database](03-local-businesses/local-sellers-database.csv) · [Analysis](03-local-businesses/district-suppliers.md) · [Verification log](03-local-businesses/verification-log.md) | 🟢 Complete | Mostly UNVERIFIED | 30 sellers, 11 cities; desk-verified only |
| 04 | International suppliers | [Database](04-international-suppliers/manufacturer-database.csv) · [Analysis](04-international-suppliers/README.md) · [MOQ & export terms](04-international-suppliers/moq-and-export-terms.md) | 🟢 Complete | Mixed | 32 brands; 5 manufacturer-confirmed BD channels |
| 05 | Product research | [Catalogue](05-product-research/product-comparison-catalogue.md) · [Panels](05-product-research/panel-technology.md) · [Inverters](05-product-research/inverter-selection.md) · [Batteries](05-product-research/battery-storage.md) · [BOS](05-product-research/bos-mounting-and-quality.md) | 🟢 Complete | Mixed | Specs verified; prices are market bands |
| 06 | Pricing & sourcing | [Import inputs](06-pricing-sourcing/import-cost-inputs.md) · [Customs](06-pricing-sourcing/customs-and-taxes.md) · [Local vs import](06-pricing-sourcing/local-vs-china-import-analysis.md) · [Model](06-pricing-sourcing/models/landed_cost_model.xlsx) | 🟢 Complete | Mixed | Duty stack time-boxed to ~15 Mar 2027 |
| 07 | Technical research | [Operations guide](07-technical-research/technical-operations-guide.md) | 🟢 Complete | Mixed | Design arithmetic worked; BNBC table secondary |
| 08 | Warranty & after-sales | [Comparison](08-warranty-aftersales/warranty-comparison.md) | 🟢 Complete | Mixed | Only REC has a manufacturer-listed BD distributor |
| 09 | Financial feasibility | [Model](09-financial-feasibility/models/solar_financial_model.xlsx) · [Report](09-financial-feasibility/financial-feasibility.md) | 🟢 Complete | ESTIMATED drivers | Three scenarios, live formulas, LibreOffice-verified |
| 10 | Field research | [Plan & interview guides](10-field-research/field-research-plan.md) | 🟡 Plan only | — | **No fieldwork has been done** |
| 11 | Risk assessment | [Register](11-risk-assessment/risk-register.md) | 🟢 Complete | Mixed | 40 risks, L×I scored, top 10 ranked |
| 12 | Final strategy | [Report](12-final-strategy/final-feasibility-report.md) | 🟢 Complete | — | Conditional GO; retail-first, import-last |
| 13 | Appendices | [README](13-appendices/README.md) · [Master contacts](13-appendices/data/master-contact-list.csv) · [Calculations](13-appendices/calculation-notes.md) · [Verification](13-appendices/supplier-verification-checklist.md) · [Limits](13-appendices/limits-and-assumptions.md) | 🟢 Complete | — | 83 organisations consolidated |

Legend: ⬜ not started · 🟡 partial / plan only · 🟢 complete · 🔵 reviewed

## Document map

### 00 — Project governance
- [Methodology & confidence scale](00-project/methodology.md)
- [Source register](00-project/source-register.csv) — 204 rows; `cited_as` maps document-local IDs (MKT-16, POL-11, T-08…) to the row. IDs that point to another project document instead of an external URL (PT-08, INV-05/06, BAT-06/07, BOS-09/10) deliberately have no row
- [Research log](00-project/research-log.md) — chronological and reproducible
- [Open questions / evidence gaps](00-project/open-questions.md) — 40 questions with status, impact and method to close
- [Glossary](00-project/glossary.md)

### 01 — Market research
Power system, demand, load-shedding, segments, policy, net metering, tax timeline, rooftop mandate, opportunities.

### 02 — National companies
21 Bangladeshi manufacturers, importers, distributors and EPCs; contacts, brands, published prices, warranty claims.

### 03 — Local & small businesses
30 district and Dhaka-market sellers; the "IPS with a solar input" pattern; restocking via Dhaka courier.

### 04 — International suppliers
32 panel, inverter and battery brands; manufacturer-confirmed Bangladesh channels; MOQs and export terms; SREDA listing as filter.

### 05 — Product research
Technology choice, model-level catalogue, price bands, and engineering guidance for panels, inverters, batteries and BOS.

### 06 — Pricing & sourcing
Duty/VAT stack, freight and clearing, valuation floor, import vs local at four order sizes, live landed-cost workbook.

### 07 — Technical research
Five-gate EPC process, survey, string/protection design, BNBC wind, waterproofing, commissioning, net metering, O&M, failure modes.

### 08 — Warranty & after-sales
Global terms vs Bangladesh reality by brand; consumer law; warranty reserve and after-sales business design.

### 09 — Financial feasibility
Three scenarios (small retail, medium installer, large distributor) with monthly Year 1, 3-year summary, capital, payback, sensitivity.

### 10 — Field research
Four-week plan, 10 research questions, interview guides, budget, kill criteria. **Executable, not executed.**

### 11 — Risk assessment
40 risks by category, L×I scored, heat map, risk appetite, monitoring cadence.

### 12 — Final strategy
Eleven questions answered; conditional GO; city, capital, team, product, pricing, roadmap, kill criteria.

### 13 — Appendices
Consolidated contact table, hand-checkable calculations, supplier verification procedure, limits and assumptions.

## Key findings

1. **The market is real and delivery-constrained.** ~1.5–1.8 GW installed against a 10 GW by-2030 target; 101 of 104 evenings shed in Jul–Oct 2026, average 1,110 MW. Demand is not the problem; engineering, finance and service are.
2. **Solar is bought for continuity, not carbon.** A factory loses ~Tk 310 per unserved kWh against a Tk 10.40 retail tariff; household backup is the residential driver. Sell reliability, not "green".
3. **The best entry is a service-led residential/SME hybrid installer**, not an importer or utility developer. Modelled: Tk 2.22 crore Year-1 revenue, 9.6% net margin, Tk 28 lakh capital, ~1.1-year payback.
4. **Medium C&I EPC is the thinnest model.** 18.8% gross margin, 5.4% EBITDA, 2.5% net, payback beyond three years. A 3% price cut takes profit to near zero. It only works at ≥20–22% margin and <10% opex.
5. **Importing only pays at container scale.** Landed Tk 19.82/W at 13.575% duty vs Tk 46.50/W local retail; break-even at ~10–15 panels vs retail, but the "saving" at container volume is the distributor margin you must then earn.
6. **The duty window is the single biggest external risk.** 1% facility to ~15 Mar 2027; reversion to 13.575% costs ~Tk 2.6/W, about Tk 10 lakh per container. Price on the higher rate.
7. **Most "authorised distributor" claims are self-declared.** Only REC (Engreen), Sungrow (Superior/Solarhive), Deye (SolarStock), GoodWe and Huawei have manufacturer-published BD channels.
8. **SREDA's lists are the market gate.** ~214 module models and ~280 inverters approved for net metering; an unlisted model cannot be net-metered, which caps its market.
9. **No one makes cells in Bangladesh.** Omera, Rahimafrooz, Walton and Parasol assemble imported cells; local modules cost Tk 20–21/W vs Tk 14–15/W imported cells.
10. **After-sales is the moat and the biggest hidden cost.** ~46% of solar home systems are non-functional (CPD 2026), 77.3% of repairs are battery faults. Reserve 2–3% of revenue and publish a real policy.
11. **Capital access, not demand, decides which model you can attempt.** Concessional money (BB ≤5%, IDCOL 5–5.5%) is slow and collateral-heavy; commercial is 9–14%. A first-time entrant should plan on founder equity.

## Critical caveats

- **No field verification.** No call, visit, quote or product test. Prices are bands from published sources, not offers.
- **Policy is moving.** Tax and net-metering rules changed at least five times between June and December 2026. Figures are dated 2026-12-13.
- **Conflicting official totals.** Installed capacity, rooftop capacity and income-tax exemption duration differ by source; the project reports the conflict rather than picking a number.
- **Warranty behaviour is largely unverified.** Only global terms are public; local RMA routes exist for a handful of brands.
- **The financial model is a planning tool.** Drivers are ESTIMATED; the workbook is built so they can be replaced.
- **Not legal, tax or customs advice.** Engage a licensed professional before committing capital.

## Reading paths

| If you are… | Read |
|---|---|
| Deciding whether to invest | [Final report](12-final-strategy/final-feasibility-report.md) → [Financial feasibility](09-financial-feasibility/financial-feasibility.md) → [Risks](11-risk-assessment/risk-register.md) |
| Choosing a supplier | [National database](02-national-companies/company-database.csv) → [International database](04-international-suppliers/manufacturer-database.csv) → [Verification checklist](13-appendices/supplier-verification-checklist.md) |
| Deciding whether to import | [Local vs China analysis](06-pricing-sourcing/local-vs-china-import-analysis.md) → [Landed-cost model](06-pricing-sourcing/models/landed_cost_model.xlsx) → [Customs](06-pricing-sourcing/customs-and-taxes.md) |
| Planning operations | [Technical guide](07-technical-research/technical-operations-guide.md) → [Warranty](08-warranty-aftersales/warranty-comparison.md) → [Product notes](05-product-research/README.md) |
| About to spend money on research | [Field plan](10-field-research/field-research-plan.md) → [Open questions](00-project/open-questions.md) |
