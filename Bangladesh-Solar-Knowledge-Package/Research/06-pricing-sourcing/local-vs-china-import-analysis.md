# Local Purchase vs Direct China Import — The Break-Even

> **Access date 2026-12-13.** All figures are model outputs from [`models/landed_cost_model.xlsx`](models/landed_cost_model.xlsx), which carries live formulas. This document explains the result; it does not replace the model.
> Currency: BDT 124.74 / USD (Bangladesh Bank, 10 Dec 2026). Panel basis: 590 W n-type TOPCon, 30 kg, FOB USD 0.115/W.

## 1. Bottom line

**Direct import only becomes rational at container scale, and the saving is the distributor's margin — which you then have to earn by doing the distributor's work.**

| Order size | Landed cost, direct import (13.575% duty) | Local purchase price (what you'd pay) | Cheaper route |
|---|---|---|---|
| 8 panels (4.7 kW) | **Tk 64.19/W** | Tk 46.50/W retail, delivered | **Local** |
| 35 panels (20.7 kW) | **Tk 25.05/W** | Tk 46.50/W retail, delivered | Import, but on a thin, fragile basis |
| 150 panels (88.5 kW) | **Tk 21.67/W** | Tk 37.50/W wholesale, delivered | Import |
| 650 panels (40HQ, 383.5 kW) | **Tk 19.82/W** | Tk 33.50/W container-volume, delivered | Import — by ~41% |

The break-even is **around 10–15 panels**: below that, fixed freight, clearing and inland costs per panel swamp the FOB advantage. Above ~35 panels the import route wins on paper at any duty rate modelled, because the local retail margin (Tk 46.50/W) is far above the fully landed import cost (Tk 25/W).

But "wins on paper" is doing a lot of work. The local price you are beating **includes** the local supplier's duty payment, clearing, BSTI/SREDA compliance, stock, credit, warranty and service. If you import, you pay for all of those yourself, plus the risks in §6. The honest comparison is not "Tk 19.82 vs Tk 33.50" — it is **"Tk 19.82 plus the cost of becoming a distributor" vs "Tk 33.50 and someone else carries it."**

## 2. What the model actually computes

For each order tier, the full stack:

```
FOB goods
+ ocean/air freight
+ marine insurance (0.30% of CIF+10%)
= CIF
+ 1% landing charge
= assessable value (AV)
   — with a customs valuation floor test: MAX(invoice, weight x USD 3.0/kg)
+ customs duty (1% / 13.575% / 17%, switchable)
+ port handling, off-dock, C&F commission, clearing
+ LC/banking (0.5% of FOB)
+ inland Chattogram to Dhaka
= landed cost at your Dhaka door
```

Every one of those lines is a formula in the workbook, not a typed number. Change FX, freight or the duty regime and the whole table moves.

## 3. The duty regime dominates everything else

Same 40HQ of panels, three duty scenarios:

| Duty regime | Landed BDT/W | Landed BDT/panel | Total landed (650 panels) | Tag |
|---|---|---|---|---|
| **1% facility** (SRO 338/339, to ~15 Mar 2027, with BSREA undertaking) | **17.24** | 10,173 | Tk 66.1 lakh | PARTIALLY VERIFIED |
| **13.575%** commercial importer (1% CD + 7.5% AT + 5% AIT) | **19.82** | 11,697 | Tk 76.0 lakh | VERIFIED |
| **17%** headline / pre-Sep-2026 field outcome | **20.53** | 12,112 | Tk 78.7 lakh | PARTIALLY VERIFIED |

The spread between the best and worst duty case is **Tk 3.29/W**, or about **Tk 21 lakh on a single container**. That is larger than most importers' net margin on the container. **The duty window, not the FOB price, is the swing variable in this business.**

Two further points the model makes visible:

- **The valuation floor is real money.** At USD 3.0/kg, a 30 kg panel is assessed at USD 90 even though the invoice is USD 67.85 — a 32.7% uplift to the duty base. On a 650-panel container the floor adds **USD 14,398 to the duty base**, costing about **USD 1,950 of extra duty** (≈USD 2,100 with the 1% C&F charge), or **Tk 2.6 lakh per container** at 13.575%. The model applies the floor automatically via `MAX()`; if customs accepts your invoice, the saving is immediate. Using the 32.4 kg weight of the 620 W Jinko reference module would raise the floor by a further USD 7.2/panel (≈Tk 0.22/W landed).
- **Port and clearing are not trivial.** At 2% of CIF plus 1% C&F commission plus fixed charges, they add ~4.6% to the landed cost of a container — more than the LC cost and half the freight.

## 4. Break-even arithmetic

**Break-even panel count vs local retail.** The import cost per panel is:

```
landed_per_panel = FOB_panel + freight_per_panel + insurance + duty + clearing + inland
```

At 35 panels by LCL, freight+clearing+inland ≈ USD 1,170, or **USD 33/panel**, versus USD 7/panel at 650 panels. That fixed-cost dilution is why the curve falls steeply between 8 and 35 panels and flattens after 150.

- At **8 panels**, landed is Tk 64/W — worse than retail (Tk 46.50).
- At **35 panels**, landed is Tk 25/W — better than retail.
- The crossover sits at roughly **10–15 panels** (ESTIMATED by interpolation), but it is highly sensitive to the freight quote. A cheap LCL consolidation can pull it down; an air shipment pushes it up.

**Break-even vs local wholesale.** A distributor buying 150 panels locally pays ~Tk 36–37.50/W. Importing 150 panels lands at Tk 21.67/W. Importing wins by ~42%, which is approximately the wholesale margin. The distributor is not overcharging; that margin pays for stock, credit, warranty and sales.

**Break-even vs local container price.** At 650 panels, local container price ~Tk 32/W versus landed Tk 19.82/W. The ~Tk 12/W gap is the importer-distributor gross margin — which is exactly the prize, and exactly the work.

## 5. When local purchase wins even at volume

1. **Small or urgent orders.** Under ~15 panels, import is strictly worse once freight is real.
2. **You need it this week.** Local stock is immediate; import is 10–25 days transit plus 3–7 days clearing plus inland.
3. **Warranty and service.** A local distributor absorbs RMA. If you import, *you* are the warranty address — and panel/battery failures are not rare in Bangladesh heat and humidity.
4. **Compliance is already done.** The local supplier has BSTI CM licence, SREDA listing and HS certainty. Importing means you own those obligations, and BSTI testing can take 3–6 months.
5. **Credit.** Local distributors offer 15–60 day terms; importing requires cash or LC margin up front (often 100% for a first-time importer).
6. **VAT position.** If you are not VAT-registered, the input VAT credit is worthless, and the "1% total" case may not apply to you at all.
7. **FX and price risk.** You pay in USD now and sell in BDT over the next 3–6 months. A 5% depreciation wipes out a chunk of the margin.

## 6. Costs the model does not capture — and they are large

| Hidden cost | Rough size | Why it matters |
|---|---|---|
| **LC cash margin** | Often **100%** for a first-time importer; 30–50% with relationship | On a Tk 76 lakh container, that is up to Tk 76 lakh of locked cash *before* you sell anything |
| **Working-capital cost** | 9–14% p.a. commercial | Six months of stock at 12% ≈ 6% of goods value |
| **Valuation dispute / demurrage** | 5–8% of CIF in a bad clearance | Chattogram congestion and USD 3/kg disputes are common |
| **BSTI / SREDA compliance** | Testing, licence, time | 3–6 months; without it you cannot net-meter or legally sell some categories |
| **Dead stock / model obsolescence** | 5–15% of a container in a fast-moving wattage market | 590 W becomes 620 W becomes 700 W within a year |
| **Warranty reserve** | 1.5–3% of revenue (ESTIMATED) | You are the warrantor |
| **Sales and service cost** | 8–15% of revenue | Local price includes this; your import price does not |
| **FX exposure** | ±2–5% over a stock cycle | BDT depreciated ~2% in 12 months to Dec 2026 |

Add these and the apparent 41% saving on a container compresses to a **normal trading margin** — perhaps 10–20% net if executed well, negative if executed badly. That is the correct expectation for a new importer.

## 7. The decision rule this evidence supports

**Do not import to save money on your own projects.** Import only when you intend to become a distributor, and only when all four conditions hold:

1. **Volume:** you can commit to at least a **20GP or 40HQ** (roughly 300–650 panels) per cycle, or consolidate with other buyers.
2. **Compliance:** you have (or will get) BSTI CM licensing, SREDA listing and a customs broker who will put the HS line and duty treatment in writing.
3. **Capital:** you can fund the LC margin and carry 3–6 months of stock without borrowing at retail rates.
4. **Channel:** you have identified buyers for the container *before* it ships — your own EPC pipeline plus 3–5 dealers.

If any of those is missing, **buy locally and compete on installation, financing and service** — where the margin is actually defensible.

### The sequencing implication

- **Year 1:** buy locally (wholesale, 35–150 panel lots). Preserve capital, learn the products, build references. Accept the Tk 25–37/W cost as the price of not carrying import risk.
- **Year 2:** if installation volume exceeds ~150–200 kW/month, move to direct import on the best-selling SKU only, with a named customs broker and a confirmed duty ruling. Keep buying locally the long tail.
- **Year 3:** only then consider container-scale distribution with dealer credit.

## 8. What would change this conclusion

| Change | Effect |
|---|---|
| 1% facility expires (~15 Mar 2027) and is not extended | Landed cost +Tk 2.6/W; break-even volume rises; local becomes relatively more attractive |
| BDT depreciates >5% | Import cost rises in taka; local stock (already paid for) wins short-term |
| Freight normalises to USD 2,500/40HQ | Landed cost falls ~Tk 0.7/W; break-even volume falls |
| Customs enforces USD 3/kg floor universally | Landed cost +Tk 1–1.5/W at 13.575% |
| A local distributor offers 60-day credit at 9% | Local effective cost falls; import's advantage narrows |
| Module wattage jumps to 700 W+ | Existing 590 W stock devalues; importers holding stock lose |

## 9. How to replace these estimates with evidence

Open `models/landed_cost_model.xlsx` → **Quotes_Log** and enter, for each real quote you obtain:

- supplier, Incoterm, quantity, unit price, freight, duty regime, quote date.

The sheet computes the landed BDT/W beside the quote so you can compare suppliers on one basis. The model's credibility depends on filling that log; until then, every number above is a **dated estimate**, not a quotation.

## Sources

| ID | Source | URL | Date |
|---|---|---|---|
| IMP-17 | InfoLink TOPCon spot price | https://www.infolink-group.com/ | 9 Dec 2026 |
| IMP-20 | Bangladesh Bank exchange rate | https://www.bb.org.bd/ | 10 Dec 2026 |
| IMP-04 | SRO 338/339 — 1% facility | https://www.nbr.gov.bd/ | 16 Sep 2026 |
| IMP-08 | FE/BSREA — customs valuation at USD 3/kg | https://today.thefinancialexpress.com.bd/ | 21 Jul 2026 |
| IMP-28 | Maersk inland tariff | https://www.maersk.com/ | 10 Mar 2026 |
| IMP-35 | Forwarder freight quotes | https://www.sino-shipping.com/ | Dec 2026 |
| IMP-34 | SANEM — local vs imported module cost | https://www.tbsnews.net/ | 9 Dec 2026 |
| MKT-16 | SolQis retail panel prices | https://solqis.com/solar-panel-price-bangladesh | 11 Aug 2026 |
| POL-08 | TBS — 1% duty order | https://tbsnews.net/nbr/most-solar-equipment-can-be-imported-1-duty-under-new-order-1544966 | Sep 2026 |
