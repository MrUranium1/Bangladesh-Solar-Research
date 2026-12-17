# Import Cost Inputs — Solar Modules, Hybrid Inverters, Lithium Batteries (China → Bangladesh)

> **Scope:** desk-research input sheet for the landed-cost model. Covers HS classification, the duty/tax stack, assessable-value mechanics, sea/air freight, Chattogram port and clearing costs, Chattogram→Dhaka inland leg, banking and FX, insurance, import barriers, and China FOB benchmarks.
> **Access date:** 2026-12-13 (all live sources). **Reporting currency:** USD; local costs in BDT at **BDT 124.74 / USD** (Bangladesh Bank weighted average, 10 Dec 2026) unless stated.
> **Evidence tags:** `VERIFIED` · `PARTIALLY VERIFIED` · `UNVERIFIED` · `ESTIMATED` — per `00-project/methodology.md`. Source keys `[S##]` are resolved in §18.

> ⚠️ **This is not a customs ruling.** Rates changed three times between June and September 2026. Every tax figure below must be re-confirmed by a licensed customs broker against the specific HS line and importer status on the day of the Bill of Entry. See §16.

---

## 1. The single most important thing on this page

The tax treatment is **time-boxed and status-dependent**.

| Who you are | Rate you should get (Dec 2026) | Legal basis | Expires |
|---|---|---|---|
| Industrial user importing for **its own** solar plant | **1% CD only** (RD/SD/VAT/AT/AIT waived) | SRO 191 (capital machinery) + SRO 159 (8 Jun 2026) | Machinery route: ongoing; verify |
| Commercial importer with **BSREA co-signed undertaking** | **1% total** (CD only; all other taxes waived) | SRO 338 / 339, gazetted **16 Sep 2026** | **~15 Mar 2027** (180 days) |
| Commercial importer, **no** undertaking | **13.575%** TTI (1% CD + 7.5% AT + 5% AIT; AT/AIT adjustable) | SRO 159 (8 Jun 2026), restated in NBR circular 17 Aug 2026 | Table-2 items (batteries, mounting) lapse **30 Jun 2028**; headline to 2031 |
| Worst case actually seen at port (pre-Sep 2026) | **17%** headline, **~38% effective** after valuation uplift | Field misinterpretation + weight-based valuation | Superseded by SRO 338/339 |

**The 180-day clock is the headline risk.** A commercial importer who lands a container in April 2027 without the undertaking pays ~13.6% instead of 1% — roughly **12.6 percentage points of CIF**, which on a 40HQ of panels is ~USD 6,000–7,000. [S4][S9][S10]

---

## 2. HS classification

| Product | HS (2026 tariff) | Notes | Tag |
|---|---|---|---|
| Solar PV modules / panels (assembled) | **8541.43.00** | The line named in both the capital-machinery and RE notifications. NBR says product description prevails over a wrong code. | VERIFIED [S5][S6] |
| PV cells, not assembled into modules | 8541.40.00 | Lower TTI than finished modules historically (27.5% vs 28.73% in FY26) — the "assembly margin" problem. | VERIFIED [S8][S9] |
| Hybrid / string inverter | **8504.40.40** | SRO 159 Table-1 *printed* 8504.40.90 by mistake; NBR 17 Aug 2026 clarified 8504.40.40 and said description prevails. | VERIFIED [S5][S6] |
| Lithium-ion battery / pack / BESS | **8507.60.00** | Highest historical TTI of the three (61.80% in FY26). Confirm whether cells vs pack changes the line. | PARTIALLY VERIFIED [S8][S9] |
| Mounting structures | 7308 / 7610 (steel/aluminium) | Historically the worst-treated accessory (58.6–64.25% TTI). Now inside the 1% facility per Sep 2026 order. | PARTIALLY VERIFIED [S8][S11] |

> **Classification is where money leaks.** A part declared as the finished machine, or a battery pack declared as cells, can move the TTI by tens of percent. The Customs Act 2023 provides a binding **advance ruling** on classification and valuation — worth the fee for repeat imports. [S39]

---

## 3. The duty/tax stack, product by product

### 3.1 What each tax is charged on (the cascade)

| Tax | Base | Rate (typical) | Recoverable? |
|---|---|---|---|
| Customs duty (CD) | Assessable Value (AV) | 0/1/5/10/15/25% by HS | No — real cost |
| Regulatory duty (RD) | AV | ~3% when applied | No — real cost |
| Supplementary duty (SD) | AV + CD + RD | varies | No — real cost |
| VAT | AV + CD + RD + SD | 15% | Yes, input credit if VAT-registered |
| Advance income tax (AIT) | AV | 2–5% | Yes, credit vs income tax |
| Advance tax (AT, advance VAT) | AV + CD + RD + SD | 7.5% commercial | Yes, adjustable in VAT return |

AV = **CIF + 1% landing charge**, converted at the **customs** exchange rate on the Bill of Entry date (not the bank TT rate). If insurance is not separately shown, customs imputes **1% of FOB**. [S26][S39]

Worked cascade on Tk 100,000 AV, CD 1% + AT 7.5% + AIT 5% (the commercial-importer RE case):

| Step | Base | Rate | Tax (Tk) |
|---|---|---|---|
| CD | 100,000 | 1% | 1,000 |
| AT | 101,000 | 7.5% | 7,575 |
| AIT | 100,000 | 5% | 5,000 |
| **TTI** | | | **13,575 → 13.575%** |

If instead CD 25/RD 3/SD 20/VAT 15/AIT 5/AT 7.5 (generic consumer goods), the same TTI is **~93%** — this is the number to keep out of the solar case. [S39][S40]

### 3.2 Historical TTI by product (for the model's "before" column)

| Product | FY2024-25 | FY2025-26 | FY2026-27 (legal, no undertaking) | Tag |
|---|---|---|---|---|
| PV modules (8541.43) | ~28.7% | **28.73%** | 13.575% (or 1% w/ undertaking) | VERIFIED [S9][S10] |
| PV cells (8541.40) | ~27.5% | **27.5%** | 13.575% | VERIFIED [S8] |
| Inverters (8504.40) | ~37% → 28.73% | **28.73%** (CD cut 10%→1%) | 13.575% (or 1%) | PARTIALLY VERIFIED [S8][S9] |
| Li-ion battery (8507.60) | ~61.8% | **61.80%** | 13.575% (or 1%) | VERIFIED [S8][S9] |
| Mounting structures | ~58.6% | **64.25%** | 1% (inside Sep facility) | PARTIALLY VERIFIED [S8][S11] |

**Reality check vs paper:** BSREA reports that in FY2026-27, after the June SRO, customs still cleared inverters at **~38% effective** because of value uplift and misclassification, before the September order reset the rate to 1%. Budget the paper rate *plus* a valuation-risk buffer (§4). [S8]

---

## 4. The hidden cost: weight-based customs valuation

This is the item most likely to blow the model.

- BSREA: customs assess solar panels at **~USD 3.0/kg** rather than transaction value. A **650–700 W panel invoiced at ~USD 50 is assessed at ~USD 110** — a ~120% uplift to the duty base. [S8]
- Because duty is ad valorem, a 120% uplift on the base multiplies the *tax*, not just the value: at a 13.575% rate the effective tax on the true invoice rises to ~30% of FOB.
- The uplift hits low-USD/W, high-kg panels hardest — i.e. exactly the cheap TOPCon modules the business case depends on.

**Model instruction:** carry two duty-base scenarios for modules — (a) transaction value, (b) USD 3.0/kg floor — and take the higher. Panel weight for a 590–620 W TOPCon module is typically **27–32 kg**; confirm per SKU. [S8][S38]

---

## 5. Sea freight — China → Chattogram

> Market as of **Dec 2026** is in a rate-spike / congestion phase (Red Sea diversion knock-on + Bangladesh port congestion). Quotes move weekly; treat as a band, not a price.

| Lane / mode | 20GP | 40GP / 40HQ | Transit | Tag |
|---|---|---|---|---|
| Shanghai → Chattogram | USD 2,880–4,230 | USD 3,350–6,200 | 10–22 days (direct ~9–12) | PARTIALLY VERIFIED [S35] |
| Ningbo → Chattogram | similar band | similar band | 11–24 days | PARTIALLY VERIFIED [S35] |
| Shekou / South China → Chattogram | similar band | similar band | 12–25 days | PARTIALLY VERIFIED [S35] |
| LCL (per CBM, min 1–2 CBM) | — | — | +7–10 days consolidation | UNVERIFIED (USD 10–86/CBM spread) [S35] |

**Notes**
- The wide 40HQ spread reflects peak-season surcharges and spot spikes; a contract rate booked 4–6 weeks ahead is typically at the low end.
- A 40HQ carries roughly **620–700 modules** of 550–620 W (≈ **340–430 kW** per container) — use this to sanity-check per-watt freight. At USD 4,000/40HQ over ~380 kW that is **~USD 0.010–0.012/W** of freight, i.e. ~9–10% of a USD 0.115/W module.
- Chattogram congestion is material: in Dec 2026 a large share of vessels waited >48h, which shows up as demurrage and detention (§7). [S37]

---

## 6. Air freight — China → Dhaka (HGK/DAC)

| Weight break | USD/kg | Transit | Tag |
|---|---|---|---|
| 45–100 kg | 6.0–8.0 | 3–5 days | UNVERIFIED (forwarder quotes) [S35] |
| 100–300 kg | 4.0–6.0 | 3–5 days | UNVERIFIED [S35] |
| 300–500 kg | 3.0–4.5 | 3–6 days | UNVERIFIED [S35] |
| 500 kg+ | 2.1–3.2 | 4–6 days | UNVERIFIED [S35] |

**When air makes sense:** only for high-value, low-weight, urgent items — a handful of hybrid inverters for a live project, or warranty spares. Air is **economically irrational for panels** (a 30 kg panel at USD 3/kg = USD 90/kg-equivalent vs USD 68 panel value). Air for batteries is constrained by IATA lithium-battery rules (state of charge, packaging, dangerous-goods surcharge) — confirm with the forwarder. [S35]

---

## 7. Chattogram port, clearing and demurrage

| Item | Amount | Basis | Tag |
|---|---|---|---|
| THC / terminal handling, 20ft | ~USD 43 pre-Sep-2025 → **USD 70+** after CPA tariff revision | CPA tariff (first revision since 1986) | PARTIALLY VERIFIED [S37] |
| THC / terminal handling, 40ft | proportionally higher | CPA tariff | PARTIALLY VERIFIED [S37] |
| Document processing / automated assessment fee | small fixed fee per Bill of Entry | Customs fees schedule | PARTIALLY VERIFIED [S27] |
| PSI service charge (if PSI applies) | **1% of value** | Customs Act 1969 s.25C (legacy; PSI largely superseded) | PARTIALLY VERIFIED [S27] |
| Container scanning | per container | Customs fees schedule | PARTIALLY VERIFIED [S27] |
| Free time at port | **4 days** | CPA | PARTIALLY VERIFIED [S37] |
| Demurrage after free time | **~USD 6/container/day, rising to ~USD 6.90** | CPA | PARTIALLY VERIFIED [S37] |
| Off-dock ICD handling | **+9.85%** from 21 Sep 2026 (diesel hike) | BICDA circular | VERIFIED [S31] |
| C&F agent commission | **slab on assessable value, +15% VAT on commission**; commonly ~0.5–2% of AV | NBR customs practice; confirm slab with agent | PARTIALLY VERIFIED [S32][S33] |
| C&F TDS | **10%** on agent commission, collected by Customs Commissioner at clearance (s.122 ITA 2023) | Income Tax Act 2023 | VERIFIED [S33] |

**Budget rule of thumb:** port + clearing + C&F all-in typically lands at **1.5–3% of CIF** for a clean FCL consignment, and **5–8%+** if demurrage or a valuation dispute occurs. Tag: ESTIMATED (derived from the line items above).

---

## 8. Inland leg — Chattogram → Dhaka

| Mode | 20ft | 40ft | Notes | Tag |
|---|---|---|---|---|
| Road (prime mover, market) | **~Tk 26,000+** per trip | higher | Rose from Tk 20–22k after Sep 2026 diesel hike (+17.4% to Tk 135/L) | VERIFIED [S29] |
| Carrier inland tariff (Maersk, import, CY) | **USD 610** | **USD 1,070–1,100** | Effective 10 Mar 2026; carrier-controlled, includes mandatory surcharges | VERIFIED [S28] |
| Rail (Chattogram Port → Kamalapur ICD) | Tk 9,700–16,100 (2016 tariff, under revision) | up to Tk 22,600 (2016) | BR moving to USD-linked pricing; expect an increase | VERIFIED [S30] |
| River barge (Pangaon) | quote-based | quote-based | Suits Dhaka-city clusters; schedule-constrained | UNVERIFIED [S28-adjacent] |

For the model, use **USD 610/20ft or USD 1,100/40ft** as the carrier inland charge if buying CIF-to-Dhaka, or **~Tk 26,000–35,000** if arranging road haulage yourself. [S28][S29]

---

## 9. Banking: LC, margin and FX

### 9.1 LC opening charges

| Charge | Rate | Tag |
|---|---|---|
| LC opening commission (1st quarter, >USD 10k) | **0.10–0.25%** of LC value | VERIFIED [S21] |
| LC opening commission (≤USD 10k) | 0.20% (min) | VERIFIED [S21] |
| Subsequent quarters | 0.10–0.25% per quarter | VERIFIED [S21] |
| SWIFT / courier | fixed per message | VERIFIED [S21] |
| Amendment / extension | fixed fee + commission | VERIFIED [S21] |
| VAT on charges | 15% as per NBR rules | VERIFIED [S21] |

All-in LC cost for a 90-day usance is typically **0.3–0.8% of LC value** including commissions, SWIFT, and amendment risk. Tag: ESTIMATED.

### 9.2 Cash margin — the real constraint

- Bangladesh Bank **does not publish one universal margin grid**. FEPD-1 Circular No. 30 (13 Aug 2026) is the consolidated import circular and does **not** set a single cash-margin pair; margins come from specific circulars or the bank's own credit sanction. [S24]
- Post-2024 tightening: capital-machinery LC margins rose sharply; importers report moving from 30–40% to **often 100%** for some goods. BB says a 100% capital-machinery margin "does not apply universally" and is bank/client-specific. [S22]
- Nov 2026: BB set a **minimum cash margin for 10 named items**, valid to **15 Mar 2027** — verify whether solar equipment is on that list. [S23]
- **Plan for 100% margin** on a first-time importer with no relationship; negotiate down with collateral/history. This is a working-capital issue, not a tax issue, but it is what kills deals.

### 9.3 FX

| Date | BDT/USD | Note | Tag |
|---|---|---|---|
| End-Dec 2025 | 122.33 | | VERIFIED [S20] |
| Jan 2026 | 122.35 | | VERIFIED [S20] |
| Nov 2026 | 124.75 | | VERIFIED [S20] |
| **10 Dec 2026** | **124.74** | BB weighted average | VERIFIED [S20] |
| 12-month change | **~+2.0%** depreciation | | ESTIMATED [S20] |

Customs uses its **own** published rate for the Bill of Entry date, which can differ from the market rate by a few tenths of a taka. Do not use the bank TT rate for the duty base. [S26]

---

## 10. Insurance and Incoterms

| Item | Value | Tag |
|---|---|---|
| Marine cargo, ICC(A) all-risk | **0.10–0.5% of insured value** | PARTIALLY VERIFIED [S25] |
| ICC(B) named perils | 0.08–0.3% | PARTIALLY VERIFIED [S25] |
| ICC(C) basic | 0.05–0.2% | PARTIALLY VERIFIED [S25] |
| Insured value convention | **CIF + 10%** | VERIFIED [S25][S26] |
| War / strikes / nuclear | excluded unless added | PARTIALLY VERIFIED [S25] |

**Incoterms decision**

| Term | Who bears | Implication for this business |
|---|---|---|
| **FOB** China port | Buyer books freight + insurance | Most control, best for negotiating freight; buyer carries transit risk. **Recommended for a commercial importer.** |
| **CIF** Chattogram | Seller books freight/insurance to port | Simple, but seller's insurance may be minimum-cover and freight may be marked up. |
| **DDP** Dhaka | Seller bears everything incl. BD duty | Rare from Chinese suppliers for BD; if offered, price hides a large tax/valuation risk premium and you lose the input-VAT credit. Avoid for a registered importer. |

Insurance at 0.3% of CIF+10% on a USD 48k CIF shipment is ~USD 160 — small, but uninsured Chattogram pilferage/monsoon damage is a real tail risk. [S25]

---

## 11. Import barriers and compliance

| Barrier | Status for solar | Action required | Tag |
|---|---|---|---|
| **BSTI compulsory certification (CM)** | PV modules and inverters are on the **315-product mandatory CM list** (PV devices BDS IEC 60904; modules BDS IEC 61215/61730; inverters BDS IEC 62109/61727/62116) | CM licence / test report before clearance; BSTI opened a Dhaka module lab Nov 2025 | VERIFIED [S13][S14][S15] |
| **SREDA NOC / undertaking** | Required to claim RE duty concession; undertaking that goods are for own plant / not for resale | Co-signed undertaking for the 1% facility; test report from accredited lab | VERIFIED [S12] |
| **Import Policy Order restricted list** | Solar modules/inverters were added to restricted items requiring standards compliance | Confirm current IPO annex | PARTIALLY VERIFIED [S13] |
| **PSI (pre-shipment inspection)** | Legacy regime; charge 1% of value where it applies | Confirm if still required for China-origin solar | PARTIALLY VERIFIED [S27] |
| **Bond / licence** | Commercial import licence + TIN + VAT registration + IRC | Standard; no special solar licence beyond BSTI/SREDA | ESTIMATED |
| **Quota** | No quota identified | — | UNVERIFIED (assumed none) |
| **Anti-dumping / countervailing** | **No AD/CVD action by Bangladesh** — WTO semi-annual report for H1 2026 is NIL | None now; monitor (India has AD duties, BD does not) | VERIFIED [S16] |
| **Testing lead time** | 3–6 months reported for approval; SANEM asks for 7–15 day statutory limit | Factor into project schedule | VERIFIED [S34] |

---

## 12. China FOB benchmarks

### 12.1 Modules — separate the *index* from the *quote*

| Benchmark | USD/W | Basis | Tag |
|---|---|---|---|
| **InfoLink TOPCon, outside-China average (9 Dec 2026)** | **0.114** | Weekly spot index, FOB | VERIFIED [S17] |
| InfoLink China domestic (RMB 0.65–0.76/W) | ~0.09–0.11 | Domestic, ex-VAT | PARTIALLY VERIFIED [S17] |
| PVinsights module spot (Dec 2026) | ~0.09–0.13 | Weekly spot, mono | PARTIALLY VERIFIED [S18] |
| BNEF-derived "FOB China large order" claim (via dlxnsolar) | 0.27–0.32 | **Irreconcilable with index** — see §15 | UNVERIFIED (likely erroneous) [S38] |
| Alibaba / Made-in-China: Jinko 550–590 W | ~0.13–0.15 | Per-panel USD 73–84 | UNVERIFIED (marketplace) [S38] |

**Model input:** use **USD 0.115/W FOB** for a TOPCon 550–620 W module at container volume, and stress-test at **0.13** (marketplace/retail) and **0.10** (index trough). Tag ESTIMATED for the blended assumption.

### 12.2 Hybrid inverters

| Benchmark | Price | Tag |
|---|---|---|
| Deye 8 kW hybrid (SUN-8K-SG04LP1), marketplace | ~EUR 1,392–1,435 | UNVERIFIED [S38] |
| Deye 8 kW retail (India, landed) | ~INR 238,999 | UNVERIFIED (retail, not FOB) [S38] |
| **Model assumption, 8 kW hybrid FOB China** | **USD 700–1,000/unit** (≈ USD 90–125/kW) | ESTIMATED [S38] |

Inverter is ~20% of a rooftop system's cost per RANCON (via Daily Star) — a useful cross-check on the module-heavy cost stack. [S9]

### 12.3 Lithium / LiFePO4

| Benchmark | Price | Tag |
|---|---|---|
| **BNEF 2026 battery pack survey (global, volume-weighted)** | **USD 117/kWh** (up 5% y/y) | VERIFIED [S19] |
| China LFP pack (BNEF: China prices up 2% on storage demand) | below global average | PARTIALLY VERIFIED [S19] |
| Marketplace: 15 kWh LiFePO4 all-in-one | ~CNY 4,675–5,146 (≈ USD 650–715 → ~USD 43–48/kWh) | UNVERIFIED [S38] |
| Marketplace: complete 8 kW + 10 kWh system | ~SGD 3,000 | UNVERIFIED [S38] |

**Model input:** use **USD 110–120/kWh** for a branded LFP pack (BNEF-anchored) and **USD 45–70/kWh** for an unbranded Chinese rack battery, and note the gap is warranty/quality, not physics. Tag ESTIMATED.

---

## 13. Worked landed-cost illustration (modules only, 40HQ)

Assumptions: 650 × 590 W = **383.5 kW**; FOB USD 0.115/W = **USD 44,103** (≈ USD 67.8/panel); freight USD 4,000/40HQ; insurance 0.3% of CIF+10%; BDT 124.74.

| Line | USD | Note |
|---|---|---|
| FOB | 44,103 | 383.5 kW × 0.115 |
| Ocean freight | 4,000 | 40HQ, mid-band |
| Insurance | ~159 | 0.3% × (CIF × 1.1) |
| **CIF** | **~48,262** | |
| Landing charge 1% | ~483 | part of AV |
| **Assessable Value** | **~48,745** | ×124.74 = **Tk 6.08m** |
| Duty @ 1% (with undertaking) | ~487 | Tk 60,800 |
| Duty @ 13.575% (no undertaking) | ~6,617 | Tk 825,000 |
| **Landed (1%)** | **~49,232 → USD 0.128/W** | |
| **Landed (13.575%)** | **~55,362 → USD 0.144/W** | |
| **Landed (17% + 120% weight uplift)** | **~63,000 → USD 0.164/W+** | tail case |

Add port/clearing 1.5–3% of CIF (~USD 750–1,450) and inland USD 1,100/40HQ to get door-delivered Dhaka.

**Read:** even at 13.575% the module lands at ~USD 0.144/W ex-port — well below the Tk 14–15/W (≈ USD 0.112–0.120/W) that SANEM says Chinese *components* cost locally, and far below the Tk 20–21/W local assembly cost. The tax stack is not what makes local assembly uncompetitive — the global module price is. [S34]

---

## 14. Conflicting evidence (report, do not average)

1. **Module FOB price.** InfoLink says **USD 0.114/W** (9 Dec 2026); dlxnsolar citing BNEF says **USD 0.27–0.32/W**. These cannot both be right for the same product/date. InfoLink is a primary index with a published methodology; the BNEF-derived figure is a secondary citation of a report not accessed. **Use 0.114, flag 0.27–0.32 as unverified/likely a different basis (e.g. US landed, or pre-2024 vintage).** [S17][S38]
2. **Commercial-importer tax rate.** NBR's own 17 Aug 2026 circular says **1% CD + 7.5% AT + 5% AIT (13.575%)**. BSREA and the FE report the rate as a flat **17%**, and the Daily Star says VAT+AIT left a **17%** burden. Most likely explanation: 17% was the pre-September field outcome, and 13.575% is the legal rate under SRO 159 — but the two are reported as if simultaneous. **Model both; confirm at the port.** [S5][S7][S8][S9]
3. **What the 1% facility waives.** Some sources say "1% total, all other taxes waived"; others say "1% CD, with AT/AIT adjustable." For an *industrial user* the first is right (SRO 191 route). For a *commercial importer* the second is right (SRO 159), unless the BSREA undertaking under SRO 338/339 applies. **This is the single biggest ambiguity in the file.** [S2][S3][S4][S5]
4. **LC margin.** "100% for capital machinery" (importers) vs "not universal, bank-specific" (Bangladesh Bank). Both are true: there is no universal grid, but practice is tight. [S22][S24]
5. **Freight level.** 40HQ Chattogram quotes span **USD 3,350–6,200** for the same lane/week — a 85% spread. Do not quote a single number to an investor without a date and a forwarder. [S35]

---

## 15. What to confirm with a customs broker (do this before any PO)

1. **Exact HS line** for each SKU (module 8541.43.00; inverter 8504.40.40; battery 8507.60.00; mounting) and the **current CPC** to declare.
2. **Is the 1% facility (SRO 338/339) still live on my Bill of Entry date?** If after ~15 Mar 2027, what is the fallback rate?
3. **Does my importer status qualify** — industrial user (own plant) vs commercial importer — and **what exactly does the BSREA co-signed undertaking require** (text, signatory, refund clawback if resold)?
4. **Valuation basis:** will customs accept my invoice, or apply the **USD 3.0/kg** panel floor? Get a pre-assessment or advance ruling for a repeat SKU.
5. **BSTI CM licence status** for the specific model (BDS IEC 61215/61730, 62109/61727/62116) and whether a test report from the manufacturer's accredited lab is accepted.
6. **SREDA NOC** requirement and whether the 1% facility needs it in addition to the BSREA undertaking.
7. **All local charges in writing** — THC, docs, scanning, C&F commission slab, off-dock ICD, demurrage free days — from the actual C&F agent and the named off-dock.
8. **LC margin and commission** from my bank, in writing, including whether solar equipment is on the Nov 2026 10-item margin list.
9. **Whether AT/AIT are actually adjustable** in my VAT/income-tax position, and the cash-flow lag.
10. **Anti-dumping status** re-confirmed (currently NIL, but monitor).

---

## 16. Gaps / not found

- No published **NBR circular number** for the Nov 2026 10-item LC-margin list was retrievable — only the news report. Confirm with bank.
- **C&F commission slab table** not obtained from a primary NBR document; the slab is practice-based. Confirm with the agent.
- **Exact SRO 338/339 text** not read directly (paywalled/PDF); status inferred from NBR, TBS, Daily Star, FE and bdpolicylab synthesis. Treat the 180-day expiry as **PARTIALLY VERIFIED**.
- **Air freight and LCL** numbers are forwarder-quote bands, not index data — UNVERIFIED.
- **Battery HS treatment** (cells vs pack vs BESS) not confirmed line-by-line.

---

## 17. Headline numbers for the model (one block)

```
FX_BDT_USD            = 124.74        (BB, 10 Dec 2026)
MODULE_FOB_USD_W      = 0.115         (InfoLink TOPCon, 9 Dec 2026)
INVERTER_FOB_USD_KW   = 90–125        (ESTIMATED)
BATTERY_USD_KWH       = 110–120       (BNEF 2026) / 45–70 (unbranded)
FREIGHT_40HQ_USD      = 3,350–6,200   (Dec 2026 band)
FREIGHT_20GP_USD      = 2,880–4,230
INLAND_40FT_USD       = 1,070–1,100   (Maersk) / Tk 26k+ road
INSURANCE_PCT_CIF     = 0.10–0.50%
DUTY_TTI_WITH_UNDERTAKING   = 1.0%    (to ~15 Mar 2027)
DUTY_TTI_COMMERCIAL         = 13.575%
DUTY_TTI_TAIL               = 17% + valuation uplift (up to ~38% effective)
VALUATION_FLOOR_MODULE     = USD 3.0/kg (BSREA-reported)
```

---

## 18. Source key (register IDs in `00-project/source-register.csv`)

| Key | Register ID | Source | Date |
|---|---|---|---|
| S1 | SRC-IMP-001 | NBR FY2026-27 budget speech | Jun 2026 |
| S2 | SRC-IMP-002 | SRO 159 (renewable energy) | 8 Jun 2026 |
| S3 | SRC-IMP-003 | SRO 191 (capital machinery) | 2026 |
| S4 | SRC-IMP-004 | SRO 338 / 339 (1% facility) | 16 Sep 2026 |
| S5 | SRC-IMP-005 | NBR circular s.266 (BSS) | 17 Aug 2026 |
| S6 | SRC-IMP-006 | FE: NBR clears release | 17 Aug 2026 |
| S7 | SRC-IMP-007 | TBS: NBR clarifies 1% duty | 17 Aug 2026 |
| S8 | SRC-IMP-008 | FE: high customs duties dwarf rooftop solar (BSREA) | 21 Jul 2026 |
| S9 | SRC-IMP-009 | Daily Star: can BD build solar manufacturing | 31 Oct 2026 |
| S10 | SRC-IMP-010 | CPD: RE in the National Budget 2026-27 | May 2026 |
| S11 | SRC-IMP-011 | IEEFA: rooftop solar transition | 18 Dec 2023 |
| S12 | SRC-IMP-012 | Renewable Energy Policy 2025 (SREDA) | Jun 2025 |
| S13 | SRC-IMP-013 | Bangladesh Trade Portal: 315 mandatory products | 29 Jun 2025 |
| S14 | SRC-IMP-014 | SREDA: standards for net metering | 10 Feb 2026 |
| S15 | SRC-IMP-015 | pv magazine: BSTI solar lab | 10 Nov 2025 |
| S16 | SRC-IMP-016 | WTO trade remedies: Bangladesh NIL | 29 Jun 2026 |
| S17 | SRC-IMP-017 | InfoLink spot price | 9 Dec 2026 |
| S18 | SRC-IMP-018 | PVinsights | Dec 2026 |
| S19 | SRC-IMP-019 | BNEF battery price survey | 1 Dec 2026 |
| S20 | SRC-IMP-020 | Bangladesh Bank exchange rate | 10 Dec 2026 |
| S21 | SRC-IMP-021 | Bank Asia schedule of charges | 14 Jul 2026 |
| S22 | SRC-IMP-022 | TBS: financing crunch / LC margins | 5 Sep 2026 |
| S23 | SRC-IMP-023 | Daily VOA: BB minimum margin 10 items | 9 Nov 2026 |
| S24 | SRC-IMP-024 | TradeFinanceBD: FEPD Circular 30 | 13 Aug 2026 |
| S25 | SRC-IMP-025 | Sino-Shipping: cargo insurance | 6 Mar 2026 |
| S26 | SRC-IMP-026 | SmartAccountantBD: assessable value | 3 Dec 2026 |
| S27 | SRC-IMP-027 | Bangladesh Customs: fees & charges | n.d. |
| S28 | SRC-IMP-028 | Maersk inland tariff Dhaka via Chattogram | 10 Mar 2026 |
| S29 | SRC-IMP-029 | TBS: fuel hike squeezes exporters | 23 Sep 2026 |
| S30 | SRC-IMP-030 | BSS: railway container charges | 30 Nov 2026 |
| S31 | SRC-IMP-031 | TBS: private ICDs raise charges 9.85% | 21 Sep 2026 |
| S32 | SRC-IMP-032 | TaxConsultantBD: C&F commission | 19 Nov 2026 |
| S33 | SRC-IMP-033 | SmartAccountantBD: C&F TDS s.122 | 3 Dec 2026 |
| S34 | SRC-IMP-034 | SANEM via TBS/Daily Star | 9 Dec 2026 |
| S35 | SRC-IMP-035 | Forwarder quotes (Sino-Shipping / GoodHope / CMA CGM) | Dec 2026 |
| S36 | SRC-IMP-036 | CMA CGM local charges (Chattogram) | 2026 |
| S37 | SRC-IMP-037 | Chattogram Port Authority tariff | Sep 2025 |
| S38 | SRC-IMP-038 | Alibaba / Made-in-China / dlxnsolar | Dec 2026 |
| S39 | SRC-IMP-039 | bdadvocacy: customs duty 2026 & calculator | 21 Oct 2026 |
| S40 | SRC-IMP-040 | shobfree: import duty calculator | 5 Nov 2026 |
