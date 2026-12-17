# 04 — Policy & Regulation

> Access date: 2026-12-13. Confidence tags as per `00-project/methodology.md`.
> **Warning:** Bangladesh's solar tax and net-metering rules changed at least five times between June and December 2026. Treat every rate below as dated and re-confirm with NBR/customs broker and the relevant utility before committing capital.

## 1. Policy stack at a glance

| Instrument | What it does | Status | Tag |
|---|---|---|---|
| Renewable Energy Policy 2025 | 20% RE by 2030, 30% by 2040; tax incentives; RPO; certificates | In force | VERIFIED |
| Net Metering Guideline 2025 | Up to 100% of sanctioned load; single-phase allowed; quarterly settlement | In force | VERIFIED |
| Rooftop mandate for new connections (Dec 2025 circular) | Solar required for new/expanded connections above thresholds | In force (enforcement uncertain) | PARTIALLY VERIFIED |
| Tk 10.50/unit export incentive (1 Sep 2026) | Premium tariff for surplus rooftop exports, systems installed by 28 Feb 2027 | In force to 28 Feb 2030 | VERIFIED |
| Import tax concessions (SRO 159/241/338/339) | Cuts total import tax on core solar equipment | 1% window ~16 Sep 2026–14 Mar 2027 | VERIFIED |
| Income-tax exemption (SRO 400 / SRO 211) | 15-year phased / self-financed exemption | In force to 2030/2035 | PARTIALLY VERIFIED |
| Bangladesh Bank refinance (May 2026) | Tk 1,000 crore at ≤5% borrower rate | In force | VERIFIED |
| IDCOL rooftop lending | 5–5.5%, 80:20 debt:equity | In force | VERIFIED |
| National Rooftop Solar Programme | ~3,000 MW ambition | In force | PARTIALLY VERIFIED |
| Land Use Control & Agricultural Land Protection Act 2026 | Bars non-agri use of multi-crop land | In force | VERIFIED |

## 2. Net metering — the revenue rulebook

The **Net Metering Guideline 2025** (Power Division, English version hosted by SREDA/NSHD) replaced the 2018 guideline. Key provisions:

| Rule | Detail | Tag |
|---|---|---|
| Eligibility | Single- and three-phase consumers of all tariff categories, subject to clauses 3.1–3.2 | VERIFIED |
| System size | Aggregate **inverter AC output** up to **100% of sanctioned load** (was 70%); medium/EHT also limited to 80% of transformer capacity | VERIFIED |
| Metering | Bi-directional smart meter; prepaid/smart meters permitted; utility procures/tests | VERIFIED |
| Import/export accounting | Exports offset imports monthly; carry-forward | VERIFIED |
| Maintenance charge | **10% of net exported electricity** deducted as distribution maintenance charge | VERIFIED |
| Settlement | Quarterly, after March/June/September/December; residual paid at **BERC bulk tariff** for voltage level | VERIFIED |
| Payment | Bank transfer / mobile banking / cheque — not cash | VERIFIED |
| Technical standards | IEC 61727 or IEEE 1547:2018; anti-islanding IEC 62116; disconnect within 2 s; voltage −15%/+10%; frequency ±1% of 50 Hz | PARTIALLY VERIFIED (secondary summary of guideline) |
| Application | Online portal (nem.powerdivision.gov.bd) or hard copy; statutory time limits per step | VERIFIED |

**Commercial implication.** The 10% haircut plus bulk-tariff settlement means **exported units are worth materially less than self-consumed units**. A system sized to the load (not to maximise export) earns more per kWh. Any financial model must separate self-consumption from export. **ESTIMATED** from the rules.

**Tk 10.50 export incentive.** A Power Division notification dated **1 September 2026** pays **Tk 10.50 per unit exported** for rooftop systems installed **by 28 February 2027**, for **three years to 28 February 2030**, paid quarterly to a bank account. It is built as Tk 8 generation cost + 20% profit + 11.25% premium. Systems installed after 28 Feb 2027 do not qualify. **VERIFIED** (Power Division notification; SolarGreenBD; trw.co).

> This is a **time-boxed** incentive. A business that installs before the deadline captures it; one that misses it competes on the ordinary net-metering economics. Model both.

## 3. The rooftop mandate (Dec 2025)

A Power Division circular (reported Dec 2025) makes rooftop solar a condition of new electricity connections:

- Buildings with a roof of **≥1,000 sq ft** must install rooftop solar to get a new connection.
- Industrial/commercial consumers with **≥10 kW** approved load must install **≥20% of approved load** as solar.
- Three-phase connections **≥10 kW** → minimum **3 kW** solar.
- Schools/hospitals with three-phase → minimum **5 kW**.

**Tag: PARTIALLY VERIFIED** (BSS report, Dec 2025; secondary summaries). **Enforcement is unconfirmed** — utilities may apply it inconsistently, and the threshold definitions (gross vs usable roof, AC vs DC) need legal reading. This is a **demand catalyst** and a **sales argument**, but should not be modelled as a guaranteed volume driver until verified in the field (`10-field-research/`).

## 4. Import tax — the most volatile variable

### 4.1 Timeline (critical)

| Date | Instrument | Effect | Tag |
|---|---|---|---|
| Pre-2026 | Baseline | Total tax burden on modules ~**28.725%**; on structures and Li-ion up to **64.25%** | PARTIALLY VERIFIED |
| 8 Jun 2026 (eff. 1 Jul 2026) | **SRO 159** (FY2026-27 budget) | Total tax incidence **17%** (15% VAT + 2% AIT) on core solar equipment; removed most CD/RD/SD/AT | VERIFIED |
| 30 Jun 2026 | **SRO 241** | Extended the 17% treatment to EPC/RESCO imports | VERIFIED |
| 17 Aug 2026 | **NBR directive** | Fixed HS ambiguity: panels **8541.43.00**; inverters 8504.40.90 (typo) vs **8504.40.40** — product description prevails | VERIFIED |
| 16 Sep 2026 | **SRO 338/339** | Cut total import tax to **1% for 180 days** (~to 14 Mar 2027), for industrial and eligible commercial importers | VERIFIED |
| ~14 Mar 2027 | Expiry (est.) | Reverts to 17% unless extended | ESTIMATED |

**Corroboration.** Daily Sun (20 Sep 2026): NBR gazette slashed duties to **1% for six months**, scrapping 15% VAT and 2% advance tax that had pushed the total burden **as high as 64%**; covers mounting structures, inverters, BMS, SCADA/monitoring, and modules, for industrial and commercial importers. **VERIFIED**.

**Commercial importer treatment (separate from industrial).** Commercial importers pay **1% CD + 7.5% AT + 5% AIT** in the baseline; the SRO 338/339 window reduces the total to 1% for eligible importers for 180 days. **PARTIALLY VERIFIED** (NBR directive + trade press).

### 4.2 Why this matters more than anything else

At a module FOB of USD 0.11/W and BDT 123/USD, the module is ~Tk 13.5/W. A 28.7% tax adds ~Tk 3.9/W; a 1% tax adds ~Tk 0.14/W. On a 500 kW system (~2,500 panels of 200 W-equivalent, or ~800 × 620 W), the difference is **~Tk 19 lakh** — enough to change a project's IRR by several points. **ESTIMATED**. The tax window is therefore a **pricing weapon** and a **timing risk**.

### 4.3 What is *not* covered

- **Battery storage** is treated differently and is **not** included in the 1% window in the same way as modules/inverters (Olmaack summary; trw.co). Confirm HS 8507 treatment separately. **PARTIALLY VERIFIED**.
- Consumer-level VAT treatment on locally sold systems is separate from import-stage tax.
- The 1% window is for **industrial and eligible commercial importers**, not every trader.

## 5. Income tax and other incentives

| Incentive | Detail | Tag |
|---|---|---|
| SRO 400 | 15-year phased income-tax exemption for renewable projects starting commercial production Jul 2025–Jun 2030 | PARTIALLY VERIFIED (trw.co) |
| SRO 211 | Exemption for qualifying self-financed solar plants until 2035 | PARTIALLY VERIFIED (trw.co) |
| Sector summary | "9-year income tax exemptions on solar generation till 2035" | PARTIALLY VERIFIED (Sector Insight 2026) |
| RE Policy 2025 | 10-year corporate tax exemption and duty-free imports for RE components/raw materials (as summarised by IEA) | PARTIALLY VERIFIED (IEA) |

The income-tax figures conflict (9-year vs 15-year phased vs 10-year). **Do not model a specific exemption without a tax opinion.** For the financial model, use a conservative assumption and flag the upside (`09-financial-feasibility/`).

## 6. Financing policy

| Channel | Terms | Tag |
|---|---|---|
| Bangladesh Bank refinance (SFD Circular 01, 11 May 2026) | Tk 1,000 crore from Green Transformation Fund; BB charges bank 1%, borrower ≤5%; 2–5 yr; ≤Tk 5 crore/borrower; 80:20 debt:equity; ≤6 mo grace; ≥10% of project electricity from RE | VERIFIED |
| BB refinance for environment-friendly products (2009–) | Tk 1,000 crore fund; 70 products incl. net-metered rooftop solar; borrower ≤5% | VERIFIED |
| IDCOL rooftop | 5.00–5.50% p.a.; 80:20; ~1 yr grace; programme-based collateral | VERIFIED (CPD KII) |
| Commercial bank green loan | 9–14% market rate | VERIFIED (CPD KII) |
| IDCOL SHS | 6–9% | VERIFIED (CPD KII) |
| IDCOL DRS 20-20-60 | Household 20% down; aggregator finances 80%; IDCOL funds 75% of the 80% (=60% of total) | VERIFIED |

**Reality check:** the refinance window is real but **slow and collateral-heavy**. In Q4 2025 the environment-friendly scheme disbursed only **Tk 9.66 crore across 42 projects**, of which net-metered rooftop solar got **Tk 0.99 crore**. Cumulative since 2009: **Tk 1,792–1,944 crore**. **VERIFIED** (Bangladesh Bank quarterly review; The Climate Watch). Cheap money exists; access does not.

## 7. Technical and building regulation

- **BNBC 2020** governs structural and wind loading. Bangladesh has an **80 m/s** design wind zone in coastal areas (cyclone belt); rooftop mounting must be engineered accordingly, not copied from inland templates. **PARTIALLY VERIFIED** (Solaracks engineering guide).
- The **BERC Electricity Grid Code 2023** and distribution code govern interconnection.
- **No solar-readiness requirement in the building code yet** (BDPolicyLab), though the Dec 2025 connection circular partially substitutes.
- **BSTI** product standards and SREDA technical standards apply to panels, inverters, batteries and meters for the Tk 10.50 incentive.

## 8. Land and utility-scale

- The **Land Use Control and Agricultural Land Protection Act 2026** bars non-agricultural use of two-/three-/multi-crop land, with narrow national-necessity exceptions (energy under strict conditions). **VERIFIED** (trw.co).
- This pushes ground-mount toward single-crop, char, haor and floating sites, and raises land cost/risk for utility-scale.
- **Floating solar** on haors/beels/reservoirs avoids the land-food trade-off and gains 5–10% from water cooling. **PARTIALLY VERIFIED** (BDPolicyLab).

## 9. Policy risk register (summary; full register in doc 11)

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| 1% import window not extended | High | High | Price on 17% baseline; hold stock ahead of expiry; contractual tax pass-through |
| Net-metering rules tightened again | Medium | Medium | Size to self-consumption; don't sell pure-export economics |
| Tk 10.50 incentive not honoured/paid late | Medium | Medium | Don't finance on the premium; treat as upside |
| Rooftop mandate not enforced | High | Low (upside only) | Sell on economics, not mandate |
| Income-tax exemption narrower than assumed | Medium | Medium | Conservative tax in model |
| Refinance delays | High | Medium | Arrange commercial bridge; pre-qualify borrowers |
| BDT depreciation | Medium-High | High | FX clause; short quote validity; local stock |

## 10. Compliance checklist for a new entrant

1. **Company registration** (RJSC), TIN, BIN, trade licence.
2. **Importer registration** (if importing): IRC, NBR bond/licence, HS classification confirmed in writing.
3. **BSTI/SREDA product enlistment** for equipment you sell.
4. **IDCOL enlistment** as an EPC/installer if you want IDCOL financing.
5. **Utility net-metering application capability** (per utility: BPDB, DPDC, DESCO, NESCO, WZPDCL, BREB/PBS).
6. **Customs broker** relationship for HS and SRO interpretation.
7. **Tax opinion** on income-tax exemption and VAT treatment.
8. **Insurance** (installation all-risk, product liability) — rarely available locally; confirm.

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| POL-01 | Net Metering Guideline 2025 (English PDF) | https://nshd.sreda.gov.bd/uploads/p/1767673466.pdf | 2025 |
| POL-02 | Net Metering Guideline 2025 (Power Division) | https://powerdivision.gov.bd/pages/files/6948fac3559d93a15090eea0 | 2025 |
| POL-03 | IEA, Renewable Energy Policy 2025 | https://www.iea.org/policies/31620-renewable-energy-policy-2025 | 22 Apr 2026 |
| POL-04 | pv magazine, net-metering revision | https://pv-magazine.com/2025/09/10/bangladesh-revises-net-metering-rules-to-expand-solar | 10 Sep 2025 |
| POL-05 | BSS, rooftop circular | https://bssnews.net/others/344067 | Dec 2025 |
| POL-06 | BSS, 1% tax | https://bssnews.net/news/425372 | Sep 2026 |
| POL-07 | FE, NBR removes HS ambiguity | https://thefinancialexpress.com.bd/bangladesh/nbr-removes-tax-ambiguity-for-commercial-solar-importers | Aug 2026 |
| POL-08 | TBS, 1% duty order | https://tbsnews.net/nbr/most-solar-equipment-can-be-imported-1-duty-under-new-order-1544966 | Sep 2026 |
| POL-09 | Daily Sun, Tk 17,000 crore window | https://www.daily-sun.com/front-page/898735 | 20 Sep 2026 |
| POL-10 | trw.co, RE law Bangladesh | https://trw.co/renewable-energy-law-bangladesh/ | 20 Oct 2026 |
| POL-11 | Bangladesh Bank SF review Q2 2026 | https://www.bb.org.bd/pub/quaterly/greenbanking/sf%20report%20june%2026_final.pdf | 9 Sep 2026 |
| POL-12 | The Climate Watch, green finance | https://theclimatewatch.com/green-finance-surges-but-renewable-energy-gets-just-7-8-of-bangladeshs-green-lending | 27 Jul 2026 |
| POL-13 | SolarGreenBD, policy summary | https://solargreenbd.com/government-policies | 2026 |
| POL-14 | vvon, net-metering economics 2026 | https://vvon.com.bd/insights/solar-net-metering-bangladesh-2026-guide | 14 Nov 2025 |
| POL-15 | BDPolicyLab, state of BD solar | https://bdpolicylab.com/publications/the-state-of-bangladesh-solar-energy | 16 Nov 2026 |
| POL-16 | Solaracks, BD wind design | https://www.solaracks.com/resources/global-design-wind-speeds-for-solar-mounting-systems | 29 Jul 2026 |
