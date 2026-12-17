# International Suppliers — Bangladesh Channel Reality

**Workstream 04 · access date 2026-12-13 · companions: [`manufacturer-database.csv`](manufacturer-database.csv), [`moq-and-export-terms.md`](moq-and-export-terms.md)**

This note answers one question per brand: *can a Bangladeshi buyer actually get this product, from whom, and will anyone honour the warranty here?* A brand being famous globally is not evidence of a Bangladesh channel. Where the only "authorized distributor" claim comes from the distributor itself, it is tagged **UNVERIFIED** and treated as a lead, not a fact.

Confidence tags follow [`00-project/methodology.md`](../00-project/methodology.md): **VERIFIED** (manufacturer/government source, or ≥2 independent credible sources), **PARTIALLY VERIFIED** (one credible source), **UNVERIFIED** (listing/social only), **ESTIMATED** (analyst-derived).

---

## 1. The regulatory filter that matters most

Before a panel or inverter can be net-metered in Bangladesh it must appear on SREDA's approved lists. Those lists are effectively the real "who is in Bangladesh" register, and they are public:

- **Modules:** ~214 models approved at access date — including Jinko, LONGi, Trina, JA, Canadian Solar, REC, Astronergy, TW Solar (Tongwei), GCL, AIKO, Risen, OSDA, LESSO, Sunman, Yingli, and local Omera / Rahimafrooz. *Source: `nsrra.sreda.gov.bd/solar/nem/smodule`.*
- **Inverters (1-phase, 3-phase, grid-tied):** ~43 single-phase and ~235 three-phase models approved — including Huawei, Sungrow, Solis, GoodWe, Deye, Growatt, SolaX, SMA, Sofar, ZTE, Livoltek, Sunways, Chint. *Sources: `nsrra.sreda.gov.bd/solar/nem/gti1ph`, `.../gti3ph`, `solar.sreda.gov.bd/nem/gridtiedinverter.php`.*

Implication for an importer: a brand absent from these lists (Qcells, Maxeon, First Solar, Fronius) cannot be net-metered as-is, which caps its addressable market to off-grid/IPS and special-order work.

---

## 2. Confirmed channels (manufacturer-side evidence)

These are the only relationships backed by the manufacturer's own website, locator or press release.

| Brand | Category | Confirmed channel | Evidence type |
|---|---|---|---|
| **REC Group** | Panel | **Engreen Engineering Ltd.**, Banani, Dhaka — *Authorized distributor* | REC's own partner locator (`recgroup.com/en/node/22863`) |
| **Sungrow** | Inverter | **Superior Electromechanical Services** (Gulshan-1, Dhaka) and **Solarhive (BGD)** (Mohammadpur, Dhaka) | Sungrow's own where-to-buy locator |
| **Deye** | Inverter | **SolarStock BD Limited** — authorized (non-exclusive) distributor | Distributor-renewal announcement, 2026-09-14 |
| **GoodWe** | Inverter | Certified installation partners across Dhaka, Chittagong, Sylhet, Rajshahi, Jessore, Khulna | GoodWe Bangladesh country page (`en.goodwe.com/bangladesh`) |
| **Huawei FusionSolar** | Inverter/BESS | **Kingsun Estate Pte Ltd** — Value Added Partner, Huawei South Asia Digital Power; Huawei Bangladesh Academy in Dhaka | Huawei Digital Power press releases (2025-05-16, 2026-04-30) |
| **Rahimafrooz** | Battery | Local manufacturer (benchmark), not an import channel | Company sites |

**Pattern:** inverter brands document their Bangladesh channel far better than panel brands do. Of 13 panel makers examined, only **REC** names a Bangladesh distributor on its own locator.

---

## 3. Strong but self-declared / project-only (PARTIALLY VERIFIED)

| Brand | Status | Why only partial |
|---|---|---|
| **Canadian Solar** | Visco Renewables (Dhaka) self-declares "authorized distributor"; Grit Energy self-declares "country partner" | Claim is on the distributor's site, not Canadian Solar's. Request a manufacturer letter. |
| **Trina Solar** | Registered **BSREA member with a Dhaka office** (Navana Tower, Gulshan) | Corporate presence is real; a distributor-of-record is not published. |
| **JA Solar** | Used in BD's first 28 MW plant (2018) and a 48 MW n-type project (2024) | Project presence ≠ distribution appointment. |
| **LONGi** | 10 MW rooftop deal with Rahimafrooz Renewable (2023); sold everywhere | No BD distributor named by LONGi. |
| **Jinko** | Nir International Trading (importer) / Acuaz (distributor) self-declare | Jinko where-to-buy page returned 404; no first-party confirmation. |
| **Exide** | Bangladesh listed among Exide's export markets; J.B. Enterprise is a named dealer | Market listing, not an exclusive distributor. |
| **BYD / CATL / Dyness / Pylontech** | Listed by BD integrators (bdcalling, Solar Hive, Softel, Suntrigo) | Integrator listings and self-declarations only. |

---

## 4. Grey market, relabelling and counterfeit risk

Bangladesh's solar market has a documented fraud problem that directly affects an importer's positioning:

- **Relabelled wattage and mislabelled components.** A 2022 TBS investigation documented panels sold at inflated wattage ratings, undersized DC cables, and mislabelled MPPT charge controllers — with sellers admitting the average buyer cannot detect it (`tbsnews.net`, 2022-08-09).
- **Certification is mandatory but unevenly enforced.** Solar modules, inverters and lead-acid batteries sit under BSTI's compulsory Certification Marks scheme; BSTI operates a 1,000 W sun-simulator lab in Dhaka. As of 2026 BSTI was moving to add more solar PV and energy-storage items to the mandatory list (`thefinancialexpress.com.bd`, 2026-10-22; `bssnews.net`, 2026-10-13).
- **"Authorized" is marketing until proven.** Multiple BD resellers (Scube, UCC, CDS, Acuas) self-apply the label across many brands simultaneously — a tell-tale sign of a general reseller, not a brand-appointed channel.

**Practical defence for a new entrant:** buy only serial-traced stock, hold the IEC 61215/61730 certificates naming the *exact* model, register warranties in the end-customer's name, and publish the SREDA approval number on every listing. That is a differentiator in a market where the incumbent advantage is often just cheaper, unverifiable stock.

---

## 5. Best candidates for a new Bangladeshi importer

Ranked for a first-time importer who wants defensible supply, real warranty backing, and a story that survives due diligence.

**Tier 1 — start here**
1. **Deye (inverters/hybrid).** Official distributor structure already exists (SolarStock BD), SREDA-approved across the range, and hybrid inverters are the fastest-moving category. Approach Deye for a *second* non-exclusive territory or sub-distribution.
2. **Canadian Solar (panels).** Visco's self-declared distributorship can be tested directly with Canadian Solar; strong SREDA presence and Dhaka stock already exist, so the market is proven.
3. **Sungrow or GoodWe (inverters).** Both have documented BD partners and after-sales language; a sub-distributor or project-channel role is realistic.

**Tier 2 — viable with more work**
4. **Trina Solar.** Real Dhaka entity; a distribution conversation is credible. Good brand pull.
5. **Growatt / Solis.** Huge installed base and SREDA approvals, but no official channel — meaning an importer could *become* the official partner.
6. **Tongwei / TW Solar.** On the SREDA list, priced aggressively, no BD agent — a clean white-space play if you can carry certification and volume.

**Avoid for now:** Maxeon (judicial management, warranty risk), First Solar (CdTe, no BD fit), Fronius (no BD service), Qcells (no SREDA listing, no channel).

---

## 6. Gaps — what could not be verified

- **No panel maker except REC publishes a Bangladesh distributor on its own site.** All other panel "distributor" claims are distributor-side.
- **Warranty terms are not published per-country.** Every "12-yr/30-yr" or "10-yr" figure in the CSV is the global standard and is flagged *confirm BD*. No manufacturer page was found stating a Bangladesh-specific warranty or RMA address.
- **MOQ and Incoterms are not published by manufacturers.** Figures come from Alibaba/Made-in-China listings and one third-party distributor — see [`moq-and-export-terms.md`](moq-and-export-terms.md). Treat as indicative.
- **No first-party price list exists.** All prices are retail (BDT) or Alibaba indicative (USD/W); none is a manufacturer quotation.
- **Battery channels are the weakest.** Hoppecke and Trojan have no Bangladesh presence on their own locators; Pylontech, Dyness, BYD, CATL and EVE are integrator-listed or self-declared only.

---

## 7. One-line takeaway

> In Bangladesh, **inverter** brands have real, documented channels; **panel** brands mostly have resellers who *call themselves* distributors; and **battery** brands are the least documented of all. REC, Sungrow, Deye, GoodWe and Huawei are the only manufacturer-confirmed relationships found — build the import plan around them or around the white-space brands (Growatt, Solis, Tongwei, Trina) where an official appointment is still available.
