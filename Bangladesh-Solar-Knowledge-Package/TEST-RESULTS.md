# Skill Test Results

> Test date: 2026-12-14. Research baseline: 2026-12-13. All file paths below are relative to the package root.

## Portability test

- Copied the entire package from the original project location to `/tmp/opencode/pkgtest/Bangladesh-Solar-Knowledge-Package` while working from `/tmp` (outside the original project).
- Resolved the knowledge base from the skill file's own directory: `Research/INDEX.md` exists and reads as the central dashboard.
- Verified all high-value targets resolve: final report, financial model, landed-cost model, product catalogue, warranty comparison, risk register, field plan, supplier checklist, source register, both XLSX workbooks.
- Confirmed `SKILL.md`, `README.md` and `INSTALLATION.md` contain no machine-specific absolute paths.
- Research folder copied intact: 43 files. No symlinks or references to the original workstation.
- Result: **PASS**

## Realistic question tests

### 1. "Should we source panels locally or import from China?"

**Answer:** Buy locally for small/urgent orders; import only at container scale and only if the business is prepared to become a distributor.

| Order | Import landed (13.575% duty) | Local purchase | Cheaper |
|---|---:|---:|---|
| 8 panels | Tk 64.19/W | Tk 46.50/W retail | Local |
| 35 panels | Tk 25.05/W | Tk 46.50/W retail | Import, fragile |
| 150 panels | Tk 21.67/W | Tk 37.50/W wholesale | Import |
| 650 panels / 40HQ | Tk 19.82/W | Tk 33.50/W container lot | Import (~41%) |

Break-even is **10–15 panels (ESTIMATED)**. The Tk 19.82/W import number excludes the cost of doing the distributor's job: duty/clearing, BSTI/SREDA compliance, stock, credit, warranty and service. Duty regime is the swing variable: 1% facility → Tk 17.24/W; 13.575% → Tk 19.82/W; 17% → Tk 20.53/W — a Tk 3.29/W / ~Tk 21 lakh spread per container. The 1% facility runs to ~15 Mar 2027 (PARTIALLY VERIFIED) and must be re-checked before any order.

**Evidence:** `Research/06-pricing-sourcing/local-vs-china-import-analysis.md` (VERIFIED / PARTIALLY VERIFIED / ESTIMATED as labelled), `Research/06-pricing-sourcing/models/landed_cost_model.xlsx`, `Research/12-final-strategy/final-feasibility-report.md` Q7. Original sources include Bangladesh Bank FX (10 Dec 2026), InfoLink FOB (9 Dec 2026) and SRO 159 / SRO 338-339, all linked in the research files.

### 2. "How should we evaluate a supplier with a low price but weak after-sales support?"

**Answer:** Treat weak after-sales as an unquantified liability, not a discount. Hold the supplier until it passes the verification gate.

- A price 25–30% below the market band is an explicit red flag (`Research/13-appendices/supplier-verification-checklist.md` §1, §7). Local reference bands are Tk 27–50/W retail and Tk 32–36/W wholesale (PARTIALLY VERIFIED).
- Demand: current-year manufacturer authorisation; model-level IEC 61215/61730 certificate naming the exact model and factory; SREDA approval number; a warranty that names the Bangladesh entity, RMA address, who pays freight and the turnaround; serial-number registration; reference customers; and payment by LC/CAD, never 100% T/T in advance to a new supplier.
- The research's operating rule: **"underwrite the importer, never the brochure"** (`Research/08-warranty-aftersales/warranty-comparison.md`). A 30-year panel promise from a trading house is worth less than a 12-year promise with a named local distributor (opinion grounded in PARTIALLY VERIFIED / UNVERIFIED warranty evidence).
- Bangladesh context: ~46% of solar home systems are non-functional and battery faults cause 77.3% of repairs — VERIFIED (CPD 2025 survey). After-sales is a core product.
- Decision: prefer a modestly higher quote with a named local RMA route and swap stock unless the cheap supplier closes every documentation and service gap in writing.
- Missing evidence: the specific supplier's actual RMA record, stock and quote — not in the research (open question C5 / field plan R1).

**Evidence:** `Research/13-appendices/supplier-verification-checklist.md`, `Research/08-warranty-aftersales/warranty-comparison.md` §1–§5, `Research/00-project/open-questions.md`, `Research/10-field-research/field-research-plan.md`.

### 3. "What happens when an imported panel fails in Bangladesh?"

**Answer:** In practice the importer/EPC is the warranty address, not the foreign manufacturer.

- The manufacturer's 12/30-year document is a promise to its distributor. Enforcement needs that distributor to still exist, hold the brand and ship a replacement — PARTIALLY VERIFIED (`Research/08-warranty-aftersales/warranty-comparison.md` §1).
- Typical settlement is a credit note against a new order; labour, crane, freight and removal/reinstallation are usually excluded — PARTIALLY VERIFIED.
- Performance warranties are measured at STC in a lab; no routine in-country 30-year claim service was found — UNVERIFIED / NOT FOUND. For Jinko, LONGi, Trina, JA, Canadian, Astronergy and TW, no manufacturer-owned Bangladesh service entity was found. REC is the only catalogue panel brand with a manufacturer-published BD distributor (Engreen Engineering, Banani/Gulshan) — VERIFIED (REC partner locator).
- Practical path: keep the serial range, model-level IEC certificate, SREDA approval, commissioning test pack and flash/EL records; check the claim against the warranty exclusions; expect to fund logistics. Consumer complaint mechanisms exist (Consumer Rights Protection Act 2009; DNCRP hotline 16121 — PARTIALLY VERIFIED), but the physical replacement still needs a local route.
- Business implication: reserve **2–3% of contract value** for warranty (ESTIMATED) and stock critical spares; a brand with no Bangladesh RMA route is a higher-cost product even at a lower invoice price.
- Missing evidence: no local RMA turnaround data by brand — open question C5.

**Evidence:** `Research/08-warranty-aftersales/warranty-comparison.md` §1–§2 and sources W-03, W-12, W-13, W-16; `Research/13-appendices/supplier-verification-checklist.md`; `Research/00-project/open-questions.md`.

### 4. "Which solar products should we consider selling first?"

**Answer:** Start with SREDA-listed, widely stocked equipment that a small installer can actually support: n-type TOPCon Tier-1 panels, hybrid inverters and LFP batteries.

| Category | First products | Rationale |
|---|---|---|
| Panels | Jinko / LONGi / Trina / JA / Canadian / Astronergy 550–620 W TOPCon; REC for premium tenders | SREDA-listed, widely stocked, 12/30-year terms, competitive (VERIFIED / PARTIALLY VERIFIED) |
| Inverters | Hybrid Deye, GoodWe, Growatt, Solis; C&I Huawei, Sungrow, GoodWe | Availability, documented BD channels and price bands (VERIFIED / PARTIALLY VERIFIED) |
| Batteries | LFP: Pylontech, Dyness, BYD, Huawei; Deye/HiTHIUM for value | Cycle life and usable kWh; lead-acid only for backup (VERIFIED / PARTIALLY VERIFIED) |
| BOS | Local galvanised structure; imported DC/AC protection | Cost where local is competitive, quality where it matters (ESTIMATED) |
| Avoid | Unbranded/relabelled panels, fake MC4s, under-rated DC cable, Maxeon, First Solar | Safety, warranty and net-metering eligibility; Maxeon distress; no BD channel for First Solar |

The research stresses that **verification discipline matters more than brand selection**: model-level IEC certificate, SREDA approval number, serial range and capacity test on arrival. Commercially, the recommended first offer is a residential/SME hybrid system, not a panel-only retail counter.

**Evidence:** `Research/12-final-strategy/final-feasibility-report.md` Q6 and verdict, `Research/05-product-research/product-comparison-catalogue.md`, `Research/05-product-research/panel-technology.md`, `Research/05-product-research/inverter-selection.md`, `Research/05-product-research/battery-storage.md`.

### 5. "Is a proposed business decision actually supported by our research?" (tested with a deliberately weak proposal)

**Proposal tested:** "Start with Tk 30 lakh by importing one 40HQ of 620 W panels and selling them retail."

**Verdict: NOT SUPPORTED as stated.**

- A 650-panel 40HQ lands at about **Tk 76 lakh** at 13.575% duty — before LC margin, working capital, stock and selling cost (`Research/06-pricing-sourcing/local-vs-china-import-analysis.md`). The budget cannot fund the container, let alone the business.
- The modelled small retailer needs **Tk 28.1 lakh** (capex Tk 15 lakh + working capital Tk 13.1 lakh) and makes 9.6% net in Year 1 with 1.1-year payback; the strategy recommends **~Tk 45 lakh** to include a survival buffer (`Research/09-financial-feasibility/financial-feasibility.md`, `Research/12-final-strategy/final-feasibility-report.md`).
- The large importer/distributor case needs **Tk 2.37 crore**, half debt, and pays back in 2.7 years — and that is a Phase 3 model requiring a channel, compliance and a duty ruling.
- The duty window (1% to ~15 Mar 2027) may close; the research treats a written ruling and confirmed buyer pipeline as preconditions to import.
- What **is** supported: a CONDITIONAL GO for a phased residential/SME hybrid retailer-installer using locally purchased Tier-1 equipment, adding C&I EPC later, and importing only at scale.
- Missing evidence before revisiting: actual distributor quotes, a written customs ruling, confirmed SREDA/IEC model listings, local RMA terms, and the buyer pipeline.

**Evidence:** `Research/12-final-strategy/final-feasibility-report.md`, `Research/09-financial-feasibility/financial-feasibility.md`, `Research/09-financial-feasibility/models/solar_financial_model.xlsx`, `Research/06-pricing-sourcing/local-vs-china-import-analysis.md`, `Research/13-appendices/limits-and-assumptions.md`.

**Note:** If a different decision is proposed, the skill re-runs this test against the same files; it does not treat "the research is positive overall" as support for a specific unsupported plan.

## Overall result

**PASS** on portability, knowledge retrieval, evidence tagging, source citation, Bangladesh-specific framing, critical challenge and gap identification. All five answers cite research files first and original sources where the research records them; none invents a price, contact, warranty or supplier relationship.
