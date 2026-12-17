# Research Log

> Chronological record of the desk study. All work was done on **2026-12-13**; times are approximate and show the order of work, not wall-clock precision.
> This is a reproducibility record: what was searched, what was written, and what was deliberately left out.

## Method in one paragraph

The project was split into 13 workstreams. Each workstream searched public sources from a fixed list of starting points (BPDB, BERC, SREDA, NBR, Bangladesh Bank, IDCOL, manufacturer sites, news archives, research institutes), captured the source URL and publication date, and wrote a document with claim-level confidence tags. Four supplier/import workstreams were researched in parallel; the market, financial, risk and strategy workstreams were done sequentially so each could use the previous output. Every number in the financial models is either a cited input or a labelled estimate.

## Timeline

| Time | Workstream | What was done | Output |
|---|---|---|---|
| ~12:00 | Scaffolding | Folder structure 00–13, methodology, confidence scale, source register created; project registered in OpenCode Projects. | `README.md`, `INDEX.md`, `00-project/methodology.md`, `00-project/source-register.csv` |
| ~12:10 | 01 Market | BPDB capacity and demand; load-shedding record; CLEAN FY2025-26; BERC tariff; RE Policy 2025; net-metering guideline; rooftop mandate; import tax timeline. | five documents in `01-market-research/` |
| ~12:30 | 02 National (parallel) | 21 companies screened; websites, contacts, brands, published prices, warranty claims; SREDA/IDCOL cross-checks. | `company-database.csv` (17 VERIFIED / 4 PARTIALLY VERIFIED), `major-companies.md` |
| ~12:30 | 03 Local (parallel) | 30 sellers across 11 cities; market geography (Gulistan, Nababpur, Kazipara, Chattogram, Khulna); price evidence. | `local-sellers-database.csv`, `district-suppliers.md`, `verification-log.md` |
| ~12:30 | 04 International (parallel) | 32 brands; manufacturer locators; BD distributor confirmation; MOQ and export terms; SREDA listing as filter. | `manufacturer-database.csv`, `README.md`, `moq-and-export-terms.md` |
| ~12:30 | 06 Import costs (parallel) | Duty stack (SRO 159, SRO 191, SRO 338/339), valuation floor, freight, insurance, LC, clearing, inland; 40 sourced inputs. | `import-cost-inputs.md`, `customs-and-taxes.md` |
| ~13:00 | 06 Model | Landed-cost workbook built with formulas; five sheets; recalculated in LibreOffice to verify outputs. | `models/landed_cost_model.xlsx` |
| ~13:20 | 06 Analysis | Tier comparison at 8 / 35 / 150 / 650 panels; three duty regimes; break-even against local purchase. | `local-vs-china-import-analysis.md` |
| ~13:30 | 05 Products | Catalogue of panels, inverters, batteries, BOS with prices, warranty and supplier demands; then technology notes on TOPCon, inverter selection, LFP storage. | `product-comparison-catalogue.md`, `README.md`, three technology notes |
| ~14:00 | 07 Technical | Five-gate EPC process, survey, string/protection design, BNBC wind, waterproofing, commissioning tests, net-metering process, O&M, PR benchmarks, failure modes. | `technical-operations-guide.md` |
| ~14:00 | 09 Financial | Three-scenario workbook, monthly Year-1 build, 3-year summary, capital/returns, sensitivity; four reference bugs found and fixed; recalculated and checked. | `models/solar_financial_model.xlsx` |
| ~14:20 | 09 Report | Interpretation of the three scenarios, financing constraint, unit economics, shock table. | `financial-feasibility.md` |
| ~14:30 | 10 Field plan | Ten research questions, four-week schedule, interview guides, budget Tk 1.30 lakh, kill criteria. | `field-research-plan.md` |
| ~14:35 | 11 Risk | Full register by category, scored L×I, heat map, risk appetite, monitoring cadence. | `risk-register.md` |
| ~14:40 | 12 Strategy | Eleven questions answered; phased entry; city, capital, team, product, pricing; 18-month roadmap; kill criteria. | `final-feasibility-report.md` |
| ~14:50 | 00 Questions | 40 open questions with status, impact and method to close. | `open-questions.md` |
| ~15:00 | 13 Appendices | Master contact list (83 entities), calculation notes, supplier verification checklist, limits, glossary. | `13-appendices/`, `00-project/glossary.md` |
| ~15:10 | Consolidation | Source register rebuilt to 179 rows with `cited_as` aliases; INDEX statuses and links corrected; cross-document consistency pass. | `source-register.csv`, `INDEX.md` |
| ~15:20 | Source audit | Every URL in sections 05, 07, 08 and 12 re-checked (67 links). Replaced weak or dead secondary links with primary documents: Jinko manufacturer datasheet (T-08, W-03), IEC 62446-1/-3 and 61215-2 webstore pages, Stäubli MA231 for MC4 torque, NREL O&M guidance for cleaning water, BNBC 2020 gazette for wind speeds. Re-tagged installer-practice torque values UNVERIFIED; corrected the valuation-floor arithmetic (USD 4,500 → ~USD 2,000 of extra duty); added the 32.4 kg weight sensitivity. | 07, 08, 06 analysis, 13 calculation notes |
| ~15:35 | Close-out | Added T-18 (pv magazine summary of a 250-study review: cleaning water 0.31–4.95 L/m², avg 2.1) so the water-budget claim rests on a primary-reported figure; resynced the register to 204 rows with 05/07/08 aliases and fixed the missing BOS-01 alias; corrected the landed-cost workbook number format that displayed FOB USD/W as a percentage; added the container-load assumption to limits. Re-verified every document-local source ID resolves. | `source-register.csv`, 07, `landed_cost_model.xlsx`, `limits-and-assumptions.md` |

## Searches that failed, and what was done instead

| Attempt | Result | Workaround |
|---|---|---|
| Official SREDA installed-capacity total on one date | Conflicting totals across SREDA, IRENA and BPDB; no single reconciled figure | Report the range and the conflict; flag as open question A1 |
| Local distributor B2B prices | No company publishes dealer price, MOQ or credit terms | Used retail price lists and market reporting; queued for field price audit R1 |
| Manufacturer warranty behaviour in Bangladesh | Only global terms published; no local RMA data | Documented global terms; flagged as open question C5; built a warranty reserve into the model |
| Income-tax exemption duration | Sources say 9, 10 and 15 years | Modelled 25% tax; exemption treated as upside only |
| Real Bill of Entry for a solar shipment | Not public | Built the duty stack from SROs and news reporting; field plan R3 obtains two BoEs |
| Factory site visits | Not possible in desk phase | Relied on company claims, marked UNVERIFIED; field plan includes factory checks |

## Decisions recorded

1. **Date lock.** All access dates are 2026-12-13. Later changes are dated separately.
2. **No fabrication.** Where a fact was unavailable, the document says so. Contacts are as published and were not dialled.
3. **Models over prose.** Landed cost and financial conclusions are computed in workbooks, not typed into text. Documents quote the workbook output and say so.
4. **Conservative tax.** No solar income-tax exemption in the base case, despite it likely existing in some form.
5. **Local comparator is a purchase price.** The import "saving" is explicitly described as the distributor margin the importer must earn, not free money.
6. **No fake fieldwork.** `10-field-research/` is a plan. It contains no invented interviews.
7. **Report conflicts, do not average.** Capacity, rooftop and exemption figures are shown as published, with scope notes.

## What a reviewer should check first

1. `12-final-strategy/final-feasibility-report.md` §3 — the eleven answers.
2. `09-financial-feasibility/financial-feasibility.md` §1 and the workbook Summary sheet — do the numbers agree?
3. `06-pricing-sourcing/local-vs-china-import-analysis.md` — is the comparison fair?
4. `00-project/open-questions.md` — are the high-impact unknowns honestly stated?
5. `13-appendices/supplier-verification-checklist.md` — is the verification standard rigorous enough?
