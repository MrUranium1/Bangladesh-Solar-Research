# Customs & Taxes — Solar Modules, Hybrid Inverters, Lithium Batteries (Bangladesh)

> **Deep-dive companion to** `import-cost-inputs.md`. This file owns the legal/timeline detail and the exact citations; the input sheet owns the numbers for the model.
> **Access date:** 2026-12-13. **Status at time of writing:** the 1% facility under SROs 338/339 is live and expires **~15 March 2027**.
> **Tags:** `VERIFIED` · `PARTIALLY VERIFIED` · `UNVERIFIED` · `ESTIMATED`. Source keys `[S##]` resolve in `import-cost-inputs.md` §18.

---

## 1. Bottom line

Three regimes are in play at once, and *which one you get depends on who you are and when you clear*:

| Regime | Instrument | Rate | Who | Validity | Confidence |
|---|---|---|---|---|---|
| **A. Industrial-user / capital machinery** | SRO 191 + SRO 159 | **1% CD** only | Manufacturer importing for its **own** plant | Ongoing (verify) | PARTIALLY VERIFIED [S3][S5] |
| **B. 1% facility** | SRO 338 / 339 (gazetted **16 Sep 2026**) | **1% total** (CD only; RD/SD/VAT/AT/AIT waived) | Commercial importer with **BSREA co-signed undertaking** | **180 days → ~15 Mar 2027** | PARTIALLY VERIFIED [S4][S9] |
| **C. Standing commercial rate** | SRO 159 (8 Jun 2026) | **13.575%** (1% CD + 7.5% AT + 5% AIT) | Commercial importer, no undertaking | Table-1 to 2031; batteries/mounting (Table-2) to 30 Jun 2028 | PARTIALLY VERIFIED [S2][S5] |
| **(D) Field outcome seen pre-Sep 2026** | misapplied | **17%** headline, **~38% effective** | Commercial importers | Superseded by B | VERIFIED as reported [S7][S8][S9] |

**Decision-relevant sentence:** a commercial importer who wants the 1% rate must (a) clear before mid-March 2027 *and* (b) hold a BSREA co-signed undertaking. Otherwise the model must use **13.575%**, and should carry a buffer because settlement practice has produced effective rates far above the paper rate.

---

## 2. How the Bangladesh import tax works (the machinery you are optimising)

### 2.1 Assessable value

Under **s.27 Customs Act 2023** and the Customs Valuation Rules:

1. Take **CIF** (cost + insurance + freight) in foreign currency.
2. Convert at the **customs exchange rate** on the Bill of Entry date — *not* the bank TT rate.
3. If insurance is not separately evidenced, add **1% of FOB** as imputed insurance.
4. Add a statutory **1% landing charge** on CIF.
5. The result is the **Assessable Value (AV)**.

> Bangladesh Customs' own example: C&F Tk 100 → insurance Tk 1 → CIF Tk 101 → landing charge Tk 1.01 → **AV Tk 102.01**. [S26][S27]

### 2.2 The tax cascade

| Tax | Base | Typical rate | Nature |
|---|---|---|---|
| CD | AV | 0/1/5/10/15/25% | real cost |
| RD | AV | ~3% when applied | real cost |
| SD | AV + CD + RD | varies | real cost |
| VAT | AV + CD + RD + SD | 15% | creditable |
| AIT | AV | 2–5% | creditable vs income tax |
| AT | AV + CD + RD + SD | 7.5% (commercial) | adjustable in VAT |

Because VAT/AT/SD sit on *cumulative* bases, the **Total Tax Incidence (TTI)** is not the sum of the rates. On generic consumer goods (25/3/20/15/5/7.5) the TTI is **~93%**; on the solar commercial case (1/0/0/0/5/7.5) it is **13.575%**. [S39][S40]

### 2.3 Creditable vs sunk

For a **VAT-registered commercial importer**, VAT and AT are input credits and AIT is a credit against income tax — so the *economic* cost is CD + RD + SD, while the *cash at the port* is all six. For an **industrial user** consuming the goods in its own plant, the credits may not be recoverable in the same way; model cash and economic cost separately. Tag: ESTIMATED (depends on the entity's VAT position).

---

## 3. Regime A — industrial user / capital machinery (SRO 191 + SRO 159)

- The capital-machinery notification (SRO 191) has long given **1% CD with other taxes waived** to industrial enterprises importing machinery for their own use.
- The **8 June 2026** renewable-energy notification (SRO 159) lists solar PV/modules/panels under HS **8541.43.00** and covers inverters, mounting, lithium cells/packs, BESS, BMS and plant-monitoring systems.
- The **17 Aug 2026 NBR circular** (issued under **s.266 Customs Act 2023**) confirmed:
  - Panels can be declared under the **capital-machinery CPC**; other solar items under the **RE notification CPC** in the same Bill of Entry.
  - A manufacturing company building a solar plant may import **all** required equipment at **1% CD**.
  - The HS typo (8504.40.90 printed vs 8504.40.40 correct) does **not** deny the inverter benefit — **product description prevails**. [S5][S6]

**Who this excludes:** a pure trader/reseller. The undertaking requirement (goods for own plant, not for sale) is the boundary. See §7.

---

## 4. Regime B — the 1% facility (SRO 338 / 339, 16 Sep 2026)

### 4.1 What it does

- Cuts the **total** import tax on eligible solar equipment to **1% (CD only)** — RD, SD, VAT, AT and AIT waived — for **180 days**.
- Covers panels, inverters and **mounting structures**, plus the battery/storage items in the June notification.
- Gazette date **16 Sep 2026** → expiry **~15 March 2027** (16 Sep + 180 days).
- Requires a **BSREA co-signed undertaking** for commercial importers. [S4][S8][S9]

### 4.2 Why it exists

The June 2026 budget speech promised to set CD/RD/SD/AT on key solar equipment **"at zero per cent."** The implementing SRO did not deliver zero — the practical commercial outcome was 13.575%, and at the port it was reported as 17% and even ~38% effective after valuation uplift. The September order was the political fix: a genuine 1% window, but time-limited and gated by an industry-body undertaking. [S1][S7][S8][S9]

### 4.3 The trap

- **It is a window, not a policy.** Come mid-March 2027 the rate snaps back to 13.575% (or whatever replaces SRO 159). A shipment stuck in Chattogram on the wrong side of the date pays the higher rate.
- **The undertaking has teeth.** A BSREA co-signature typically means the association is exposed if the goods are resold rather than installed; expect scrutiny of the end-use declaration and a clawback clause.
- **It may not survive a budget.** The FY2027-28 budget (June 2027) could extend, widen or kill it. Do not build a 5-year model on 1%.

---

## 5. Regime C — standing commercial rate (SRO 159, 8 Jun 2026)

- **13.575% TTI** = 1% CD + 7.5% AT + 5% AIT, with AT/AIT adjustable.
- **Table-1** items (the headline solar list) run to **30 June 2031**; **Table-2** items (reported to include batteries and mounting) lapse **30 June 2028**. [S2][S9]
- This is the **fallback** the model must use for anything landing after ~15 Mar 2027.

> **Conflict to hold open:** NBR's 17 Aug circular describes the commercial rate as 1% + 7.5% + 5% (=13.575%). BSREA/FE describe it as a flat **17%**, and the Daily Star says VAT+AIT left **17%**. The most coherent reading is that 17% was the *field* outcome before September, and 13.575% is the *legal* rate — but the sources do not say this explicitly. Model both (see §10). [S5][S7][S8][S9]

---

## 6. Historical timeline, 2023 → 2026

| Date | Event | Effect on solar imports | Source |
|---|---|---|---|
| **2023** | Baseline, no RE-specific relief | Rooftop accessories taxed **11.2–58.6%**; rooftop hit harder than utility-scale (which had waivers) | IEEFA [S11] |
| **Jun 2024 (FY2024-25 budget)** | Raw-material duty zeroed for local module assembly | Cells 27.5% vs finished modules 28.73% — only **1.23 pp** assembly margin | CPD / DS [S9][S10] |
| **Jun 2025 (FY2025-26 budget)** | Inverter CD cut **10% → 1%** | Inverter TTI falls to **28.73%**; modules 28.73%, cells 27.5%, Li-ion **61.80%**, mounting **64.25%** | CPD / FE [S8][S10] |
| **1 Jun 2026 (FY2026-27 budget speech)** | FM proposes CD/RD/SD/AT on key RE equipment **"at zero per cent"** | Expectation of zero; not what the SRO delivered | NBR [S1] |
| **8 Jun 2026** | **SRO 159** implements RE concessions; capital-machinery SRO also covers panels | Commercial: 1%+7.5%+5% (13.575%); industrial: 1% CD | NBR [S2][S5] |
| **Jul 2026** | Importers report customs applying **17%**, effective **~38%** after USD 3.0/kg valuation | Dispute escalates; BSREA documents weight-based uplift | FE [S8] |
| **17 Aug 2026** | **NBR circular (s.266 Customs Act 2023)** | HS codes clarified; description prevails; commercial 1%+7.5%+5%; industrial 1% | BSS/FE/TBS [S5][S6][S7] |
| **16 Sep 2026** | **SRO 338 / 339** gazetted | **1% total for 180 days**, BSREA undertaking required | TBS/DS/bdpolicylab [S4][S9] |
| **Dec 2026 (now)** | 1% window open; ~90 days left | Confirm date and undertaking before booking | — |
| **~15 Mar 2027** | **1% window closes** | Revert to 13.575% (or successor) | ESTIMATED from 180-day term [S4] |
| **Jun 2027** | FY2027-28 budget | Could extend/alter; unknown | — |

---

## 7. Exemption mechanics — who can actually claim what

### 7.1 Renewable Energy Policy 2025 (SREDA)

Policy clause **8.2.4**: RE equipment/machinery and related raw materials **not manufactured locally** may be free of CD and VAT **if imported with a test report from an accredited laboratory**, on an **undertaking to SREDA** that the items will be installed in the importer's own plant and **not sold** in the local market or used otherwise. Clause **8.2.6** extends CD incentives to the project developer. [S12]

**Implication:** the exemption is an **end-use** concession, not a product concession. A trader cannot claim it on goods destined for resale. This is the legal root of the BSREA-undertaking gate in SRO 338/339.

### 7.2 BSTI compulsory certification

- PV modules and inverters are on the **315-product mandatory CM list**. Standards: modules **BDS IEC 61215 / 61730**; inverters **BDS IEC 62109 / 61727 / 62116**; batteries **BDS IEC 61427-1**; charge controllers **BDS IEC 62509**. [S13][S14]
- BSTI opened a **solar module test lab in Dhaka (Nov 2025)**; before that it relied on BUET/UIU/BCSIR. [S15]
- **Practical effect:** no CM licence / accepted test report → goods can be held even if the duty rate is right. Approval lead time reported at **3–6 months**. [S34]

### 7.3 SREDA NOC

Required in practice to claim the RE concession and to connect net-metered systems. Confirm whether the SRO 338/339 facility needs SREDA NOC *in addition to* the BSREA undertaking — the sources do not say. [S12]

### 7.4 Advance ruling

**Customs Act 2023** provides a binding advance ruling on classification and valuation. For a repeat SKU (a specific 590 W TOPCon module, a specific 8 kW inverter) this is the cheapest insurance against a 38% surprise. [S39]

---

## 8. The valuation fight (why paper rates lie)

- **Statute:** value is transaction value (s.27), with dutiable additions (selling commission, packing, assists, royalties) and exclusions (buying commission, post-importation installation, local inland freight, BD duties). [S39]
- **Practice:** BSREA reports customs using a **USD 3.0/kg** reference for panels, valuing a ~USD 50 panel at **~USD 110**. [S8]
- **Arithmetic of the harm:** a 120% base uplift at a 13.575% rate turns ~13.6% of FOB into ~30% of FOB. At the 1% facility the harm is proportionally smaller but still real (1% of a double base = 2% of FOB).
- **Mitigation:** advance ruling; clean commercial invoice with insurance shown separately; consistency across invoice/B-L/packing list; a broker who will pre-assess.

---

## 9. Anti-dumping, safeguards, quotas

- **No anti-dumping or countervailing action by Bangladesh** against Chinese solar products. Bangladesh's WTO semi-annual report for **H1 2026 is NIL**. [S16]
- No safeguard or quota identified. India and the US have AD/CVD exposure; Bangladesh does not — a (temporary) sourcing advantage.
- **Monitor:** as local assembly grows (Radiant, others exporting), a domestic industry could petition for protection. Low probability in 2027, non-zero by 2029.

---

## 10. Conflicting evidence (explicit)

| # | Claim A | Claim B | Assessment |
|---|---|---|---|
| 1 | Commercial rate = **13.575%** (NBR circular 17 Aug: 1% CD + 7.5% AT + 5% AIT) | Commercial rate = **17%** (BSREA/FE; Daily Star "VAT + AIT") | Likely 17% = pre-Sep field outcome, 13.575% = legal. **Model both.** [S5][S7][S8][S9] |
| 2 | 1% facility = **1% total, all else waived** | 1% = **CD only, AT/AIT adjustable** | True for *industrial user* (SRO 191) vs *commercial importer* (SRO 159). Read the undertaking. [S2][S3][S4] |
| 3 | Budget promised **zero** | SRO delivered 13.575–17% | Promise vs implementation gap is the documented cause of the Sep 2026 order. [S1][S8] |
| 4 | Battery/mounting relief runs to **2031** | Table-2 items lapse **30 Jun 2028** | Table-1 vs Table-2 split. Verify which table each SKU sits in. [S2][S9] |
| 5 | Weight valuation is **USD 3.0/kg** | Transaction value is the legal norm | Both true: law says transaction value, practice uses reference. Dispute per shipment. [S8][S39] |

---

## 11. Verification checklist (before any PO)

1. Get the **SRO 338/339 gazette PDF** and read the exact eligibility list, undertaking text, and expiry date.
2. Confirm **importer status** (industrial user vs commercial) in writing with the broker.
3. Confirm **BSTI CM** status for each model; obtain the manufacturer's IEC test reports.
4. Confirm **SREDA NOC** requirement for your end-use.
5. Get a **pre-assessment** or advance ruling on the module SKU's valuation basis.
6. Confirm the **fallback rate** that will apply if clearance slips past mid-March 2027.
7. Confirm **Table-1 vs Table-2** placement for batteries and mounting.
8. Re-check the **Nov 2026 10-item LC margin** list (valid to 15 Mar 2027) against your goods.
9. Re-check **anti-dumping** status before each annual budget.

---

## 12. Citation list (primary where possible)

- **NBR** — FY2026-27 budget speech; tariff schedule 2026-27; SRO 159 (8 Jun 2026); SRO 191; SRO 338/339 (16 Sep 2026); circular of 17 Aug 2026 under s.266 Customs Act 2023. `nbr.gov.bd`
- **Customs Act 2023** — s.27 (assessable value), s.266 (NBR powers); Customs Valuation Rules. `nbr.gov.bd`, `bangladeshcustoms.gov.bd`
- **CPD** — *Renewable Energy in the National Budget 2026-27* (May 2026). `cpd.org.bd`
- **BSREA** — via The Financial Express, 21 Jul 2026 (`thefinancialexpress.com.bd`); via TBS, 17 Aug 2026 (`tbsnews.net`)
- **The Daily Star** — 31 Oct 2026 (TTI history, 180-day order); 9 Dec 2026 (SANEM)
- **BSS** — 17 Aug 2026 (NBR circular). `bssnews.net`
- **bdpolicylab** — synthesis of the 2026 SRO timeline. `bdpolicylab.com`
- **WTO Trade Remedies Data Portal** — Bangladesh AD report NIL, H1 2026. `trade-remedies.wto.org`
- **SREDA** — Renewable Energy Policy 2025; net-metering standards page. `sreda.gov.bd`
- **Bangladesh Trade Portal / BSTI** — 315 mandatory CM products; BDS IEC standards. `bangladeshtradeportal.gov.bd`, `bsti.gov.bd`
- **pv magazine** — 10 Nov 2025 (BSTI solar lab)
- **IEEFA** — *Towards a rooftop solar transition in Bangladesh*, 18 Dec 2023

> Every URL above is logged with access date **2026-12-13** in `00-project/source-register.csv` (ids `SRC-IMP-001` … `SRC-IMP-040`).
