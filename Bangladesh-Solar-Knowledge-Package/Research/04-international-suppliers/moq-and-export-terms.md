# MOQ, Export Terms & Price Indications

**Workstream 04 · access date 2026-12-13**

Manufacturers do not publish MOQs, Incoterms or wholesale prices for Bangladesh. Everything below is either (a) a marketplace listing with a date and a stated basis, or (b) an explicit **NOT FOUND**. Nothing here is a quotation. Use it to size a first order and to know what to ask for — not to commit money.

---

## 1. MOQ by category

| Category | Typical MOQ | Basis / source | Confidence |
|---|---|---|---|
| **Modules** | **36 pcs = 1 pallet**; a 40HQ holds **720 pcs** (20 pallets) | Canadian Solar and LONGi Alibaba listings; Jinko 36 pcs/pallet, 20 pallets/40'HQ | PARTIALLY VERIFIED |
| **Modules (cheapest slab)** | **10,000 W** (~16 × 620 W) up to **300,000 W** for best price | LONGi Hi-MO 7 listing: USD 0.13/W at 70 kW+, USD 0.11/W at 300 kW+ | PARTIALLY VERIFIED |
| **Modules (some resellers)** | 100,000 W minimum for logo/packaging customisation | LONGi listing customisation terms | PARTIALLY VERIFIED |
| **Inverters** | **NOT FOUND** | No manufacturer or BD distributor publishes a number | — |
| **Batteries (LFP)** | **NOT FOUND** | No published MOQ; integrators quote per project | — |

**Reading this:** the real minimum for a commercial panel order is **one pallet (36 pcs)**. A 40HQ (720 pcs ≈ 450 kWp of 620 W modules) is the efficient container. Below one pallet you are buying retail.

---

## 2. Price indications (with basis and date)

| Product | Indicated price | Basis | Date | Source |
|---|---|---|---|---|
| LONGi Hi-MO 7 620 W TOPCon | **USD 0.11–0.13/W** | Alibaba, ex-works-style tiered price, freight excluded | 2026 | Alibaba listing 1601204266539 |
| Jinko Tiger Neo 620 W | **USD 0.10–0.13/W** | Alibaba, MOQ 10,000–70,000 W | 2026 | Alibaba listings |
| Astronergy 600–620 W TOPCon | **USD 0.10–0.12/W** | Alibaba, MOQ 5,000–10,000 W | 2026 | Alibaba listing 1601275403568 |
| Canadian Solar TOPBiHiKu6 595–625 W | **GBP 0.05–0.09/W** | Alibaba, 30,000 W+ volume slab | 2026 | Alibaba listing 1600968251929 |
| Yingli 610–630 W TOPCon | **EUR 0.08–0.10/W** | Alibaba, 700,000 W+ volume slab | 2026 | Alibaba listing 1601214480633 |
| AIKO ABC 605–625 W | **EUR 0.07–0.10/W** | Alibaba, volume tiers | 2026 | Alibaba listing 1601044375130 |

**Caveats that decide whether these numbers are real:**
- These are **marketplace asking prices, usually EXW or FOB China, before freight, insurance, duty, VAT and BSTI testing**. A landed cost in Bangladesh is materially higher.
- Sub-USD 0.10/W prices require **container-scale volume** (hundreds of kW) and are frequently loss-leaders or surplus stock.
- European module prices were still under pressure from surplus inventory in late 2026 (`pv-magazine.com`, 2026-11-18), so global prices are soft — but do not assume the BD landed price tracks them one-for-one, because the BDT has weakened and duty treatment changes.

**Retail triangulation (BDT, for sanity-checking only — not wholesale):**

| Module | BD retail | Source |
|---|---|---|
| LONGi 580 W | BDT 12,760 | BD retailer |
| LONGi 615 W bifacial | BDT 13,530 | BD retailer |
| JA 550 W | BDT 13,750 | BD retailer |
| Jinko Tiger Neo 580 W | BDT 14,500–16,240 | BD retailers |
| Trina 575 W | BDT 16,100 | BD retailer |
| REC Alpha Pro M 610 W | BDT 14,030 | Solar Gallery |

Divide a retail BDT price by wattage and compare with the USD/W × FX + landed cost to see a reseller's gross margin. That margin is the room a new importer competes for.

---

## 3. Incoterms — what you will actually be offered

No manufacturer publishes terms, but the commercial reality in this trade is consistent:

- **EXW (ex-works)** — you arrange everything from the factory gate. Cheapest headline price, most work, most risk.
- **FOB (free on board)** — seller delivers to the Chinese port; you pay ocean freight, insurance, duty, VAT. **The standard basis for a first-time importer.**
- **CIF (cost, insurance, freight)** — seller arranges freight to Chattogram; convenient but you lose visibility on freight cost and often overpay.
- **DDP** — rare from Chinese panel makers into Bangladesh; do not expect it.

**Recommendation:** quote everything **FOB + your own freight forwarder**, so the landed-cost model in `06-pricing-sourcing/` can see each cost line separately.

---

## 4. Certification and import gate (the part that kills margin)

A module or inverter that is cheap at FOB can still be unsellable in Bangladesh. Three gates:

1. **BSTI compulsory certification.** Solar modules, inverters and lead-acid batteries are on the mandatory Certification Marks list; imports are sample-tested at the port and released only against a BSTI report or clearance certificate. BSTI has 79 Bangladesh Standards for solar equipment and a 1,000 W sun-simulator lab in Dhaka. In 2026 BSTI proposed adding more solar PV and storage items to the mandatory list (`thefinancialexpress.com.bd`, 2026-10-22; `bssnews.net`, 2026-10-13; `legalpointbd.com`, 2026-10-04).
2. **SREDA net-metering approval.** The exact model must be on the SREDA approved list to be net-metered. If it is not, your customer cannot export to the grid — a hard commercial cap. Confirm the model number *and* wattage against `nsrra.sreda.gov.bd`.
3. **IEC 61215 / IEC 61730 certificates naming the exact model.** BSTI and project buyers ask for these; a certificate for a different model or edition does not cover your shipment.

**Also note:** NBR clarified in August 2026 that commercial importers of solar equipment can access concessional tax treatment similar to manufacturers (`thefinancialexpress.com.bd`, 2026-08-18) — worth confirming the current CPC/HS treatment with a customs broker before pricing.

---

## 5. Practical sourcing playbook

1. **Shortlist 3 brands** where an official BD appointment is still open (Growatt, Solis, Tongwei/Trina) plus 1–2 with existing channels you can sub-distribute (Deye, Canadian Solar).
2. **Request, in writing:** FOB Chattogram price at 1 pallet / 1×40HQ; MOQ; lead time; Incoterms; IEC certificates for the exact model; BSTI support; SREDA approval number.
3. **Pilot one pallet (36 pcs)** to test freight, duty, BSTI clearance and sell-through before committing to a container.
4. **Model landed cost** in `06-pricing-sourcing/models/landed_cost_model.xlsx` — do not trust the FOB number alone.
5. **Never quote a customer** until the model is confirmed on the SREDA list and the IEC certificate is in hand.

---

## 6. What is still unknown

- No manufacturer quoted a Bangladesh MOQ, Incoterm or price directly.
- Inverter and battery MOQs are **NOT FOUND** across all sources.
- Duty/VAT/CPC treatment for HS 8541.43 was not confirmed with a broker; the 2026 NBR clarification exists but the exact rate schedule was not extracted.
- Alibaba prices are indicative and often exclude certification and testing costs, which can add materially to the first order.
